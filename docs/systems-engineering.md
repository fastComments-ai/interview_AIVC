---
layout: default
title: Systems & Engineering
parent: Question Bank
nav_order: 6
---

# Systems & Engineering

ML systems and data-engineering questions for teams training and serving AIVC models.

## Warm-up

### Q1. Sketch an end-to-end data pipeline for single-cell data.
**Hints:** ingestion (FASTQ/CellRanger), QC, normalization, storage (H5AD/Zarr), metadata schema, lineage/versioning, feature store.

### Q2. Why version data and code together?
**Hints:** reproducibility, model reproducibility, dataset drift, experiment tracking, immutable snapshots.

### Q3. What does distributed training require?
**Hints:** data/model/tensor parallelism, all-reduce, gradient accumulation, mixed precision, checkpointing, communication bottlenecks.

## Core

### Q4. How would you serve embeddings for millions of cells?
**Hints:** batched inference, GPU/CPU autoscaling, caching, approximate nearest-neighbor index, vector DB, cold-start vs throughput.

### Q5. How do you monitor a deployed biological model?
**Hints:** input drift (batch/assay), prediction calibration, OOD detection, feedback loops, alerting on distribution shift.

### Q6. How do you ensure reproducibility across experiments?
**Hints:** config management, seeds, environment pinning, data manifests, CI for pipelines, artifact registry.

### Q7. How would you handle a 100× increase in data volume?
**Hints:** columnar/cloud formats, sharding, streaming, preprocessing parallelism, cost controls, incremental builds.

## Deep

### Q8. Discuss trade-offs between a monolith and a modular pipeline.
**Hints:** coupling, independent scaling, failure isolation, interface contracts, team ownership, latency.

### Q9. How do you debug a model that degrades in production only?
**Hints:** data skew, preprocessing mismatch, label drift, infra/version mismatch, shadow deployment, canary, replay.

### Q10. What does good MLOps look like for a research-heavy biology team?
**Hints:** fast iteration, experiment tracking, automated eval, reproducible environments, governance, bridging research and prod.
