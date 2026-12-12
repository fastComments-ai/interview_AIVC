---
layout: default
title: ML Fundamentals
parent: Question Bank
nav_order: 1
---

# ML Fundamentals

Core machine-learning questions that recur across AIVC and AI-for-Science interviews.

## Warm-up

### Q1. Explain the attention mechanism.
**Hints:** query/key/value projections, scaled dot-product attention, softmax over keys, why scaling by `1/sqrt(d)`, multi-head as parallel subspaces, complexity `O(n²)` in sequence length.

### Q2. Self-supervised vs supervised vs contrastive learning.
**Hints:** label source, pretext tasks (masked modeling, next-token), positive/negative pairs, InfoNCE, why SSL suits unlabeled omics data.

### Q3. What is the bias–variance trade-off?
**Hints:** under/overfitting, model capacity, regularization, cross-validation, how it shows up in biology data (small n, high p).

## Core

### Q4. Compare masked language modeling and autoregressive modeling for biological sequences.
**Hints:** bidirectional context vs causal; BERT-style vs GPT-style; masking ratio; suitability for genes vs proteins; generation vs representation.

### Q5. How do diffusion models work, and why are they used for molecular/cellular generation?
**Hints:** forward noising, reverse denoising, score matching, sampling steps, controllability/conditioning, comparison with VAEs/GANs.

### Q6. Design an evaluation protocol when labels are scarce.
**Hints:** held-out splits by donor/batch (not random), downstream linear probe, few-shot, leakage from batch effects, metrics beyond accuracy (AUPRC, calibration).

### Q7. How would you detect and handle distribution shift?
**Hints:** covariate/label shift, domain adaptation, importance weighting, OOD detection, batch-held-out validation, monitoring drift in deployment.

## Deep

### Q8. What breaks when you scale a model on biological data?
**Hints:** data heterogeneity, tokenization mismatch, compute vs data limits, long-tail gene expression, memorization of batch artifacts, benchmark saturation.

### Q9. Why can a model with strong benchmark scores fail in practice?
**Hints:** shortcut learning, batch confounding, non-causal features, overfitting to benchmark protocols, poor calibration, evaluation leakage.

### Q10. How do you reason about causal vs correlational signals in high-dimensional omics?
**Hints:** confounding, interventions (CRISPR), instrumental variables, graphical models, do-calculus, why prediction ≠ perturbation response.
