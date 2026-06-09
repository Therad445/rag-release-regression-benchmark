# Research Plan

## Problem

RAG systems can silently degrade after seemingly harmless release changes: chunking, indexing, retrieval, prompts, embeddings, or document quality may change without causing a service-level crash.

For OCR-noisy document collections, this risk is higher because evaluation metrics and LLM judges may themselves become less reliable.

## Research question

Which release regressions in OCR-noisy document RAG systems are missed by standard evaluation gates, and how can gate thresholds be calibrated to reduce false accepts and false rejects?

## Hypothesis

Release gates calibrated on clean documents will show higher false accept rates under OCR-noisy conditions. Multi-metric and OCR-aware calibrated gates should reduce these errors compared with single-metric gates.

## Initial regression types

1. OCR noise increase.
2. Chunk size or overlap change.
3. Embedding model change.
4. Stale index.
5. Missing or modified documents.
6. Prompt regression.
7. Latency degradation.

## Initial gate types

1. Retrieval-only gate.
2. Answer-quality gate.
3. Citation-correctness gate.
4. Latency/cost gate.
5. Combined multi-metric gate.
6. Calibrated OCR-aware gate.

## Primary metrics

- false accept rate;
- false reject rate;
- recall@k;
- MRR;
- citation correctness;
- answer correctness;
- faithfulness / groundedness;
- p50 and p95 latency;
- cost per query.
