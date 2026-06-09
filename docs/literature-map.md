
# Literature Map

This document tracks the main related work, overlap risks, and the current research gap for the thesis project.

## Working thesis direction

**Gate Calibration Under OCR Noise: False Accept and False Reject Analysis for Document RAG Release Testing**

The project should not be framed as a generic RAGOps platform.
The core research question is:

> Which RAG release regressions escape standard readiness gates under OCR-noisy document conditions, and how can these gates be calibrated to reduce false accepts and false rejects?

## Main overlap risks

### 1. RAG evaluation frameworks

Existing tools and papers already cover many standard RAG evaluation metrics:

* RAGAS;
* TruLens;
* DeepEval;
* Arize Phoenix;
* LangSmith;
* RAGChecker / RAGBench-style evaluation;
* hallucination and faithfulness benchmarks.

These tools typically evaluate retrieval quality, faithfulness, answer relevance, context precision, context recall, and sometimes tracing or CI-style checks.

**Implication:** computing standard RAG metrics is not novel by itself.

### 2. LLM / RAG readiness gates

The most important overlap is the recent direction around readiness harnesses for LLM/RAG systems.

Existing work already connects:

* automated evaluation;
* observability;
* OpenTelemetry-style traces;
* CI gates;
* latency and cost constraints;
* release readiness decisions.

**Implication:** a generic “evaluation + observability + CI gate” framework would be too close to existing work.

### 3. OCR noise in RAG

Recent benchmarks already study how OCR noise affects RAG pipelines.

They show that OCR errors can degrade retrieval, grounding, and answer generation.

**Implication:** “OCR noise hurts RAG” is not enough as a research contribution.

### 4. Observability and OpenTelemetry for GenAI

OpenTelemetry GenAI semantic conventions and multiple observability platforms already standardize parts of tracing for LLM calls, agents, vector databases, token usage, and latency.

**Implication:** instrumentation alone is engineering, not research.

## Real research gap

The current gap is narrower:

> How reliable are release gates when evaluation metrics themselves become noisy or biased under OCR-noisy document conditions?

More specifically:

* standard gates may be calibrated on clean documents;
* OCR-noisy documents may change metric distributions;
* LLM-as-judge metrics may become less stable;
* some regressions may pass the gate even when the release is harmful;
* some valid releases may be blocked unnecessarily.

The project should therefore focus on:

* fault injection;
* gate coverage;
* threshold calibration;
* false accept rate;
* false reject rate;
* regression-type analysis.

## Proposed contribution

The intended contribution is not a new RAG pipeline.

The intended contribution is:

1. A fault-injection benchmark for OCR-noisy document RAG systems.
2. A taxonomy of RAG release regressions.
3. A comparison of release gate policies.
4. False accept / false reject analysis under clean and noisy conditions.
5. Evidence showing which regressions escape standard gates.
6. A simple calibration strategy for OCR-noisy settings.

## Initial regression taxonomy

1. OCR noise increase.
2. Chunk size or overlap change.
3. Embedding model change.
4. Stale index.
5. Missing or modified documents.
6. Prompt regression.
7. Citation corruption.
8. Latency or cost degradation.

## Initial gate policies

1. Retrieval-only gate.
2. Answer-quality gate.
3. Citation-correctness gate.
4. Latency/cost gate.
5. Combined multi-metric gate.
6. OCR-aware calibrated gate.

## Main evaluation metrics

### Retrieval

* recall@k;
* precision@k;
* MRR;
* nDCG@k.

### Answer quality

* exact match or F1 for factoid QA;
* semantic similarity for longer answers;
* LLM-judged correctness with caution.

### Grounding and citation

* faithfulness;
* citation precision;
* citation recall;
* cited span support.

### Operations

* p50 latency;
* p95 latency;
* timeout rate;
* token cost per query.

### Gate quality

* false accept rate;
* false reject rate;
* gate accuracy by regression type;
* threshold stability under OCR noise.

## Key thesis claim to test

A possible hypothesis:

> Release gates calibrated on clean document RAG workloads show higher false accept rates under OCR-noisy document conditions. OCR-aware calibration and multi-metric gates reduce this risk compared with single-metric gates.

This hypothesis must be tested empirically.
If it is not supported, the thesis should report that honestly and analyze why.

## Reviewer risks

The project may be criticized if it becomes:

* only a wrapper around RAGAS / TruLens / Phoenix;
* only a dashboard or observability demo;
* only a generic RAGOps framework;
* only a small engineering integration without a benchmark;
* dependent only on LLM-as-judge metrics;
* based on unrealistic synthetic noise.

## Current positioning

Weak framing:

> We build an end-to-end RAGOps framework with observability and CI gates.

Strong framing:

> We study which RAG release regressions escape standard readiness gates under OCR-noisy document conditions, and evaluate calibration strategies using false accept / false reject analysis.

## Next step

The next practical step is to build a minimal benchmark with:

* a small clean document set;
* OCR-noisy variants;
* 50-100 QA pairs;
* 3-4 regression types;
* 2-3 baseline gates;
* false accept / false reject reporting.