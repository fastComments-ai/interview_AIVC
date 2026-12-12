---
layout: default
title: Foundation Models for Biology
parent: Question Bank
nav_order: 5
---

# Foundation Models for Biology

Questions on large pretrained models (scGPT, Geneformer, scFoundation, and successors) and the science of building them.

## Warm-up

### Q1. What makes a model a "foundation model"?
**Hints:** large-scale pretraining, broad data, transfer via fine-tuning/prompting, general-purpose representations, scaling behavior.

### Q2. How are cells or genes tokenized?
**Hints:** gene vocabulary / rank-based tokens, expression binning, cell as sentence of genes, continuous vs discrete tokens, vocabulary size trade-offs.

### Q3. What pretraining objectives are used for single-cell data?
**Hints:** masked gene modeling, masked cell modeling, contrastive, autoregressive, denoising, multi-task, cell-type/annotation prediction.

## Core

### Q4. Compare scGPT and Geneformer.
**Hints:** transformer over gene tokens, pretraining corpus size, masking strategy, embedding of genes/cells, strengths/limitations, evaluation critiques.

### Q5. How would you evaluate a cell foundation model?
**Hints:** linear probe vs fine-tune, downstream tasks (annotation, perturbation, integration), held-out datasets, benchmark leakage, ablations vs simple baselines.

### Q6. Why do critics say single-cell foundation models underperform simple baselines?
**Hints:** weak baselines, data leakage, batch artifacts, insufficient scale/diversity, task mismatch, benchmark design.

### Q7. How do scaling laws apply to biological foundation models?
**Hints:** data vs parameters, diminishing returns, data quality ceiling, compute budget, tokenization affecting effective scale.

## Deep

### Q8. How would you pretrain a model that generalizes to unseen perturbations?
**Hints:** causal/perturbation-aware objectives, intervention augmentation, multi-task with screens, invariance to batch, mechanism priors.

### Q9. What role should prior biological knowledge (pathways, GRNs) play?
**Hints:** graph priors, regularization, inductive bias vs data-driven, risk of outdated knowledge, ablation to justify.

### Q10. How would you productionize a cell foundation model?
**Hints:** embedding service, versioning, drift monitoring, latency/cost, fine-tuning pipelines, governance and reproducibility.
