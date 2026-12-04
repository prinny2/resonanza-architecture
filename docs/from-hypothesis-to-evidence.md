# From hypothesis to evidence

> **Architecture concept · 04 December 2026 · draft for review**
>
> The original geothermal investigation motivated the data work. This diagram describes the **current Orquestra system**, not the system as it existed when the first LinkedIn post was published.

## Scientific narrative

```mermaid
flowchart LR
 H[Geothermal hypothesis] --> E[Collect public evidence]
 E --> V[Physical and spatial validation]
 V --> D{What does evidence show?}
 D -->|Supports| T[Continue testing]
 D -->|Contradicts| R[Revise or reject hypothesis]
 D -->|Inconclusive| E
 R --> O[New research directions]
 T --> O
```

## Orquestra: current architecture

```mermaid
flowchart TB
 subgraph S[Six source families]
  ANP[ANP oil and gas wells]
  REATE[REATE well folders and logs]
  SIAGAS[SIAGAS groundwater wells]
  ANEEL[ANEEL energy facilities]
  ZONES[Potiguar production zones]
  MARKET[Sourced market research]
 end
 subgraph P[Orquestra acquisition and provenance]
  ACQ[Scheduled acquisition / retries]
  OCR[PDF text / macOS Vision OCR / log readers]
  QA[Normalization / quality checks / source trace]
  DB[(SQLite / generated evidence records)]
  ACQ --> OCR --> QA --> DB
 end
 ANP --> ACQ
 REATE --> ACQ
 SIAGAS --> ACQ
 ANEEL --> ACQ
 ZONES --> ACQ
 MARKET --> ACQ
 subgraph A[Deterministic analytical paths]
  INT[Intelligence: proximity and status screening]
  DEEP[Deep: petrophysical models and blind tests]
  ENERGY[Energy: spatial and infrastructure connections]
 end
 DB --> INT
 DB --> DEEP
 DB --> ENERGY
 INT --> MAP[Prioritized inspections / maps]
 DEEP --> RES[Research results / validation status]
 ENERGY --> REP[Opportunity analysis / reports]
 LLM[LLM assistance: requests, market commentary, diary] -.-> REP
```

**Boundary:** LLM-generated commentary is not the source of Orquestra's numerical calculations. The separate [legacy architecture README](../README.md) documents a different extraction workflow in which Claude extracts fields from unstructured RFP PDFs into a Pydantic schema. Do not merge these two pathways into a false single claim.

## Evidence strip (snapshot: 2026-12-03)

| Source metric | Reported count | Interpretation |
|---|---:|---|
| REATE PDFs | 51,291 | Across 24 basins |
| ANP wells | 31,348 | 24,059 onshore |
| SIAGAS groundwater wells with estimated TDS | 138,990 | Estimate derived from conductivity |
| Inspection-priority wells | 363 | Screening levels 1–3, **not confirmed contamination** |
| Deep expanded blind-validation pairs | 13 | Across 11 wells; still under validation |

**Scientific limits:** Geographic proximity is not proof of contamination or hydraulic connectivity. Deep is research under validation. The source report contains an unresolved mismatch between 11 wells with pairs and a criterion stating that at least 10 wells are still missing; reconcile before using that criterion publicly.

## Visual system

Use the existing ResonAnza dashboard palette: navy `#0f172a`, slate `#141e33`, sky `#38bdf8`, amber `#fbbf24`, indigo `#818cf8`. Lead with the scientific hypothesis/revision timeline, then make the engineering diagram dominant. This is an architecture draft, not a deployment diagram or a claim of operational guarantees.

## Portfolio bridge

**Headline:** *The hypothesis changed. The engineering became more valuable.*

A research hypothesis led to a reusable public-data ingestion and analysis system. The value is not proving a preferred conclusion, but maintaining traceable evidence, explicit uncertainty, and reproducible decisions. Link from the first LinkedIn post to this architecture, and from this architecture to the full case study.
