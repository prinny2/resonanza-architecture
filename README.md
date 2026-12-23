# ResonAnza: architecture

ResonAnza ([resonanza.com.br](https://resonanza.com.br)) is an AI geoscience platform that turns decades of public oil-exploration records into groundwater maps near Brazil's onshore oil fields. **Orquestra** is the machine that reads the records. This repository documents the architecture: the well-record pipeline, the bottom-hole temperature correction, and the rules that keep every number honest. The product code is private; I'm happy to walk through it in an interview.

Built by [Vinícius Freire](https://www.linkedin.com/in/viniciuspaesfreire/) · [portfolio](https://prinny2.github.io) · study stage, no paying customers yet.

## Where it stands (08/12/2026)

### Data read so far

| Source | Count |
|---|---:|
| Documents from the oil regulator's (ANP) public well folders, processed (about 19,900 are scans, read by OCR) | 52,564 (from 17,695 wells) |
| Well-log files (LAS, DLIS, LIS) | 20,521 |
| Water wells from the national groundwater registry (SIAGAS) | 156,075 |
| … of which with salinity (electrical conductivity and dissolved solids) | 138,990 |
| Onshore sedimentary basins covered | 24 |

### Results

**1. The Açu aquifer, Potiguar basin.** Top, base and thickness of the Açu Formation on a 1-km grid, built from formation tops that the pipeline found in the scanned reports of **451 oil wells** (each top keeps its file, page and the text it came from). The method is kriging of the wells, with gradient boosting on the residual.

- **Blind test** with 15-km spatial blocks (5 folds): **24 m median error** on the top of the aquifer, 42 m mean absolute error. That holds near the oil fields, where the wells are; far from them the error is larger.
- **Against published studies** the model does worse than in the blind test: thickness comes out about **84 m thinner** than 9 published electrical soundings, and the base about **84 m too deep** compared with 7 published wells that reach the basement. Both numbers are reported, not tuned away.
- **Calibrated uncertainty:** the raw 90% intervals were too wide near wells and too narrow at the base. After calibrating by distance to the nearest well, they cover about **89%** in nested cross-validation.
- **Best next measurement:** the map ranks where one new well would cut the total uncertainty most (expected information gain), separately for the whole basin and for the oil fields.

<img src="docs/mapa-acu-2026-12-08.png" alt="Açu aquifer, Potiguar basin: depth to top, thickness and 90% uncertainty of the top on a 1-km grid, with the 451 wells that have a formation top" width="100%">

*Açu aquifer on a 1-km grid, 08/12/2026: depth to top, thickness, and uncertainty of the top. Black dots are the 451 wells with a formation top (labels in Portuguese).*

**2. A documentation gap in well records.** In **447** wells the pipeline read the Açu top from the file, and about **7,600** more go deeper than the predicted top. Among the 447, the file records casing set below the top of the aquifer in **67**, and below the base read from the file in **11** (52 have no documented base). Cement above the top is documented in 2. That is a gap in what the public records say, not evidence of contamination: a casing that is missing from the OCR text may still exist. *(Corrected 11/12/2026: an earlier rule replaced a missing base with the top and reported 63.)*

**3. Geothermal gradients.** 4,798 bottom-hole temperature readings from **4,236 wells** in the onshore basins, with Horner correction where the record supports it. With the surface temperature pinned to the local climate normal, the main basins come out at about **26–29 °C/km**. That replaces an older verdict built on 5–12 wells per basin (see [Measured vs. modeled](#measured-vs-modeled)).

**4. In progress: a hydrochemical base.** Water analyses from formation tests (ions, interval, test type), read from the well folders of about **1,700 wells** and audited (ionic balance, contamination by drilling fluid). It is built as an asset of its own, useful whether or not the log-based method below ever works.

**5. A negative result.** ResonAnza Deep tries to read water salinity at depth from petroleum well logs. So far, **salinity from logs does not yet beat depth alone**. It stays research and is not offered as a product.

### The machine (Orquestra)

- Runs unattended on a Mac: it downloads the public archive, reads it, reruns the blind tests and rebuilds the map on a schedule, with health checks for every stage.
- **OCR on the Mac** with Apple Vision, cached per document so nothing is read twice.
- **A local LLM** (qwen3:8b through Ollama) for text with no structure, behind code guards: its output is checked against the source, and an answer that fails the guards is dropped. Where a regex or a parser can do the job, no model is used.
- **Grounded answers:** "explain this result" builds a fact pack by code, lets the local model answer only from it, and rejects any number or citation that is not in the pack. Design and evaluation: [docs/grounded-answers.md](docs/grounded-answers.md).
- **Blind tests** before any claim, with spatial blocks so nearby wells can't leak into the score.
- **Uncertainty labels** on every number: measured, estimated or inferred. An inferred number is never shown as a measurement.
- **A deploy that updates itself:** after a merge, the Mac tests the new commit, pulls it and restarts only what changed.
- **An encrypted daily backup** off the machine, and **a phone panel** to watch it run.

---

## The problem

The ANP (Brazil's oil regulator) publishes records for **31,244 wells**. Decades of bottom-hole temperatures, depths and lithology were measured to find oil and were never reread for heat. The catch is the format:

- **RFP reports**: PDFs, many scanned from the 1970s–90s, with misaligned tables and stamps over numbers.
- **AGP sheets** ("Dados Gerais de Poços"): fixed-width text reports, one per well.
- **LAS 2.0 well logs**: ASCII log curves distributed next to the PDFs.
- **Production CSVs**: comma as the decimal separator, dot as the thousands separator, months missing.

The same well can show up in all of them, with different units, datums and depth references.

## Pipeline

```mermaid
flowchart LR
    subgraph Sources
      PDF[RFP PDFs<br/>scanned or text]
      AGP[AGP sheets<br/>fixed-width text]
      LAS[LAS 2.0 logs]
    end
    PDF --> X[extract<br/>Claude, structured output]
    AGP --> P1[agp_parser<br/>deterministic regex]
    LAS --> P2[las_parser<br/>lasio]
    X --> V{Pydantic schema<br/>WellExtraction}
    P1 --> V
    P2 --> V
    V -->|valid| R[(Well registry<br/>SQLAlchemy)]
    V -->|invalid field| N[null, never a guess]
    R --> C[BHT correction<br/>Horner / per-formation]
    C --> S[screening<br/>gradient, depth, heat]
    S --> O[API · CLI · exports<br/>GeoJSON, KML, PDF]
```

1. **Three readers, one contract.** The Claude extractor, the AGP parser and the LAS parser all return the same dict, validated by one Pydantic model (`WellExtraction`). Everything downstream is source-agnostic.
2. **The LLM only reads what has no structure.** AGP sheets are fixed-width text, so they're parsed with regex, no model involved. Claude is used for RFP PDFs, including scanned pages sent as documents, with a JSON schema for the output. Results are cached by hash of PDF + prompt version + model, so a re-run never pays twice.
3. **Validation, then nulls.** The schema rejects physically impossible values (BHT above 400 °C, depth beyond 15 km, latitude without longitude). A field the model wasn't sure about stays `null` and is listed in `campos_baixa_confianca`. Nothing is filled in to look complete.
4. **Deterministic post-processing.** After the model answers, fixed rules run the same way from the CLI and the API: sentinel values become null, the RFP "Temperatures" table is applied without trusting the model's summary, depths are converted from the rotary table to below ground.
5. **Correction and screening.** Bottom-hole temperatures read during drilling are cooler than the rock, because circulating mud cools the hole. They're corrected before any gradient is computed (see below).

A synthetic example of a validated record is in [`example_record.json`](example_record.json).

## Correcting bottom-hole temperature

Paths in order of reliability, each result tagged with the method used:

1. **Horner multi-shot.** Regress BHT against `log10((t_circ + Δt) / Δt)` over several readings at the **same depth**. The intercept (Δt → ∞) is the static formation temperature. Sanity check: the result can't be lower than the highest reading, since mud only cools.
2. **Horner single-shot.** One reading plus circulation and shut-in times, with a regional slope.
3. **Per-formation coefficients, learned.** Wells with a reliable Horner correction train ΔT vs depth per geological formation. The coefficients are then applied to wells in the same formation that lack circulation times. A geologist reviews them instead of supplying them. Two guardrails:
   - Eligibility is recomputed from the raw inputs, never from a stored label, so a stale label can't leak a parametric well into the regression.
   - Empirical-Bayes shrinkage pulls the slope of formations with few wells toward a universal prior, weighted by `n / (n + k)`.
4. **Additive fallback**, explicitly marked as the least reliable.

[`horner.py`](horner.py) is a small standalone version of path 1, written for this repo, with tests in [`test_horner.py`](test_horner.py) (`python -m pytest`).

## Traps found in the source data

Every one of these was confirmed on real wells and is now either a parser rule or a test:

| Trap | What the pipeline does |
|---|---|
| The AGP field labeled "GRADIENTE GEOTÉRMICO" is not a gradient: it's T/Z with no surface reference (e.g. 142.5/1217.5 = 0.117) | Ignored |
| Temperatures whose source reads "DADO NÃO EXISTENTE" or "GRADIENTE REGIONAL" were never measured | Blocklisted by source, not by value |
| AGP repeats one BHT across every logging group, so it looks like multi-shot data but isn't | Reported as a single reading; multi-shot only from LAS/DLIS |
| Readings from different depths don't form a Horner series | Series grouped by depth |
| Depths are measured from the rotary table, not the ground (3.6–8.7 m apart in the wells checked) | Converted with MR − BAP |
| Sentinels: `99:99` as a time, `99/99` as a date, `01/01/1900` | Treated as missing, including any time computed from them |
| Production CSVs: `3.568,041` means 3,568 m³ | Locale-aware parsing |

## Measured vs. modeled

Every number carries its origin. A temperature read in a well is **measured**. A temperature estimated as `T_surface + G_literature × depth` is **modeled**, and recomputing a gradient from it just returns the literature value. That's circular, so modeled numbers are used for depth screening only, never as thermal evidence.

That rule changed the conclusions. In the Recôncavo basin, five wells with logged BHT first gave a measured gradient of **24.7 °C/km** (95% CI 21–28), against a literature figure of about 38. The measured onshore gradients moved the focus away from heat and toward groundwater.

On 08/12/2026 the gradients were redone with the full archive: **4,236 wells** instead of 5–12 per basin, bootstrapped by well, with the surface temperature pinned to the nearest climate normal. Recôncavo now comes out at 25.8 °C/km (389 wells) and the main basins at about 26–29 °C/km. A free fit of the surface temperature gives 30–60 °C, well above the air, which shows the cold bias of uncorrected log temperatures at depth. Two more findings: the real Horner correction, where a record allows one, is small (about 1 °C/km at 1–2 km), and the old additive fallback over-corrects, so it is no longer used for any gradient.

## Interfaces

- **CLI** (Typer): `init`, `extract`, `process`, `pipeline`, `calibrate`, `screen`, `report`, `export`, `status --json`.
- **API** (FastAPI): JWT auth with roles (admin, geologist) and per-IP rate limiting. Endpoints for hotspots, stats, an interactive map, PDF extraction, pipeline runs, GeoJSON/KML export, and a geologist sign-off on each well.
- **Dashboard**: React 19.

## Stack and operations

Product: Python 3.12, FastAPI, SQLAlchemy, Pydantic, Typer, lasio, pypdf, Anthropic API · SQLite locally, Postgres on Google Cloud Run · React 19 · GitHub Actions running ruff, pytest and coverage · **637 pytest tests**.

Machine (Orquestra): Python, NumPy, scikit-learn (Gaussian processes, gradient boosting), Apple Vision OCR, Ollama with qwen3:8b, launchd services, a SwiftUI app and a phone panel.

---

**Em português:** a ResonAnza é uma plataforma de IA em geociência que transforma décadas de registros públicos da exploração de petróleo em mapas de água subterrânea perto dos campos de petróleo em terra; o Orquestra é a máquina que lê esses registros. Até 08/12/2026: 52.564 documentos das pastas de poço da ANP processados, cerca de 19.900 deles escaneados e lidos por OCR (17.695 poços), 20.521 arquivos de perfil e 156.075 poços do SIAGAS (138.990 com salinidade), em 24 bacias terrestres. Primeiro resultado: o mapa do aquífero Açu na Bacia Potiguar, a partir dos topos de 451 poços, com erro mediano de 24 m no topo em teste cego e intervalos calibrados. A Deep (salinidade lida nos perfis de petróleo) ainda não vence a profundidade sozinha e segue como pesquisa. Cada número indica se foi medido, estimado ou inferido. Fase de estudo, sem cliente pagante. O código é privado; este repositório explica a arquitetura.
