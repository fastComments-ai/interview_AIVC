---
layout: default
title: Perturbation Modeling
parent: Question Bank
nav_order: 3
---

# Perturbation Modeling

The core predictive task of many AIVC systems: given a perturbation, predict the cellular response.

## Warm-up

### Q1. What is Perturb-seq?
**Hints:** pooled CRISPR screens + scRNA-seq readout, guide assignment, per-cell perturbation label, combinatorial screens, power and cost.

### Q2. What is a perturbation response, formally?
**Hints:** change in expression/state distribution vs control, effect size, cell-type and context dependence, dose and time.

### Q3. Why is perturbation prediction hard?
**Hints:** high-dimensional outputs, sparse interventions, combinatorial explosion, distribution shift, confounders, few replicates.

## Core

### Q4. How does GEARS-style prediction work?
**Hints:** graph over genes from prior knowledge, perturbation embeddings, predicting unseen combinations via gene-graph propagation, evaluation on seen/unseen splits.

### Q5. How do you evaluate a perturbation-response model fairly?
**Hints:** held-out perturbations *and* held-out genes, control matching, effect-size stratification, metrics (MSE, correlation, DE overlap), avoiding leakage.

### Q6. When is a perturbation effect causal vs correlational?
**Hints:** intervention breaks confounding, CRISPR knockout as do-operation, off-target effects, necessity vs sufficiency.

### Q7. How would you model combinatorial perturbations?
**Hints:** additive vs epistatic interactions, latent composition, seen/unseen combination generalization, data efficiency.

## Deep

### Q8. Design an experiment to test whether your model learned mechanism vs memorized signatures.
**Hints:** novel cell types, cross-dataset transfer, gene knockouts not in training, counterfactual checks, ablation of prior graph.

### Q9. How do you handle batch and donor confounding in perturbation screens?
**Hints:** paired controls, blocking, mixed-effects, pseudobulk, matching, causal adjustment.

### Q10. What would a "virtual cell" need to predict that current models cannot?
**Hints:** dynamic/time-resolved responses, spatial context, multi-perturbation, cross-species, calibrated uncertainty, mechanistic interpretability.
