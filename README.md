# RAG Release Regression Benchmark

Early master's thesis workspace for studying release regression testing and gate calibration in OCR-noisy document RAG systems.

## Working topic

**Gate Calibration Under OCR Noise: False Accept and False Reject Analysis for Document RAG Release Testing**

## Research focus

This project is not intended to be another generic RAG pipeline.

The main goal is to study how automated release gates behave when a document RAG system is affected by realistic regressions:

- OCR noise;
- changed chunk size;
- changed embedding model;
- stale or corrupted index;
- removed or modified documents;
- prompt regression;
- latency or cost degradation.

The key research question:

> Which RAG release regressions escape standard readiness gates under OCR-noisy document conditions, and how can these gates be calibrated to reduce false accepts?

## Planned outputs

- fault-injection benchmark for document RAG systems;
- clean and OCR-noisy document scenarios;
- retrieval, answer, citation, latency, and reliability metrics;
- release gate policies;
- false accept / false reject analysis;
- thesis report and possible preprint.

## Repository status

Early research scaffold.

No final claims, datasets, or experimental results are included yet.
