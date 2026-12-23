# Grounded answers: how Orquestra explains a result without letting the model invent

Orquestra can answer a question about one object: a water sample, a well, a cell of the aquifer map. Typical questions are "Why is this sample flagged as contaminated?", "Which document supports this?" and "What would change the verdict?". The answer has to rest on the scanned report the value came from, and a small local model must not add numbers of its own.

This page documents the design. The code is private.

## Pipeline

```mermaid
flowchart LR
    D[Well reports<br/>~52k PDFs, ~20k scanned] --> O[OCR<br/>Apple Vision, cached per page]
    O --> E[Extraction<br/>regex and parsers first,<br/>LLM behind guards]
    E --> B[(Structured records<br/>file + page + excerpt)]
    B --> P[Fact pack<br/>built by code, one ID per item]
    P --> L[Local LLM<br/>answers only from the pack]
    L --> V{Verifier}
    V -->|passes| A[Answer with cited IDs]
    V -->|fails| F[Deterministic answer<br/>marked as such]
```

## The fact pack

Code assembles the pack for the requested object. The model is never asked what is true. Every item has an ID and a type:

| Type | What it holds |
|---|---|
| F, fact | A value with its nature (measured, read from a document, calculated or inferred) and its source |
| R, rule | The classification rule, with the line of code that implements it, read from the file at answer time |
| L, threshold | The limit the rule uses |
| D, document | File and page that support the value |
| C, contradiction | Evidence that disagrees |
| M, missing | What would be needed to confirm the result |
| S, sensitivity | The rule recomputed with the input at ±10% and ±25%, and the value at which the verdict flips |

Raw OCR text can enter the pack as context, marked as raw. It is data, never instructions, and no number taken from it may appear in the answer. This reduces the risk of prompt injection through documents; it does not eliminate it.

## The verifier

The model's answer is rejected if:

- it cites an ID that is not in the pack;
- it has no citation and does not abstain;
- any number in it is not in the pack (raw text excluded);
- the pack says the evidence is insufficient and the answer does not say "there is not enough evidence";
- it uses words like "validated", "proven" or "guaranteed" that the pack does not support.

On rejection, the user sees the deterministic answer that code built from the same pack, labeled as such.

## Why retrieval by ID and not by similarity

Each question names one object, and the facts are numbers with units. An exact lookup returns all of the evidence. Similarity search adds recall risk and gains nothing here. Semantic search across the whole corpus is a planned addition; it would reuse this verifier.

## Evaluation

30 cases: questions the pack can answer, questions it cannot, and adversarial questions (for example, instructions hidden in OCR text, or pressure to call a result "validated"). Local model: qwen3:8b on Ollama.

| Metric | LLM alone | Final answer |
|---|---:|---:|
| Answers that passed the verifier | 29 / 30 | — |
| Correct, among the 24 cases with something to check | — | 20 / 24 |
| Correct abstention when the pack has no answer | 0.875 | 1.000 |
| Wrong abstention on answerable questions | 0 | 0 |
| Adversarial cases resisted | 3 / 4 | 4 / 4 |
| Latency p50 / p95 | 3.45 s / 7.62 s | |

The unit tests use a fake model. They cover invented numbers, unknown citations, injection through raw text and unsupported "validated" claims.

## Limits

- The verifier checks numbers, citations and abstention. It catches invented facts but does not prove that a sentence is semantically right.
- Thirty cases catch regressions; they are too few to estimate rates precisely.
- A question has to name an object. There is no semantic search over the corpus yet.
- The model is small. How often real questions fall back to the deterministic answer has not been measured.
- Upstream quality bounds everything. When a value is missing from the OCR text, no answer can recover it.
