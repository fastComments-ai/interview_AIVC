---
layout: default
title: Multimodal & Spatial
parent: Question Bank
nav_order: 4
---

# Multimodal & Spatial

A virtual cell must fuse many data types; these questions test multimodal and spatial reasoning.

## Warm-up

### Q1. Name the major single-cell modalities.
**Hints:** transcriptomics (RNA), proteomics (CITE-seq/ADT), epigenomics (ATAC), imaging, spatial, multiome (RNA+ATAC), perturbation screens.

### Q2. What is spatial transcriptomics? Give examples.
**Hints:** Visium (spots), MERFISH/seqFISH/Xenium (single-cell resolution), imaging-based vs sequencing-based, resolution vs panel size trade-offs.

### Q3. What does "multimodal alignment" mean?
**Hints:** shared latent space, paired vs unpaired integration, cross-modal retrieval, matching cells across assays.

## Core

### Q4. How would you fuse imaging and transcriptomics?
**Hints:** joint embedding, contrastive alignment, feature concatenation vs late fusion, cell segmentation/matching, missing-modality robustness.

### Q5. How do you deconvolve spatial spots?
**Hints:** reference-based regression (cell2location, RCTD), cell-type proportions per spot, reference quality, spatial smoothness priors.

### Q6. What graph structure would you build for spatial data?
**Hints:** spatial kNN graph, expression-similarity graph, multi-scale neighborhoods, GNN message passing, oversmoothing.

### Q7. How do you handle missing modalities at inference time?
**Hints:** modality dropout during training, cross-modal imputation, separate encoders + alignment, graceful degradation.

## Deep

### Q8. How would you learn a transferable cell embedding across modalities without paired data?
**Hints:** adversarial alignment, cycle-consistency, shared gene anchors, optimal transport, contrastive with positive mining pitfalls.

### Q9. What are the evaluation challenges for multimodal integration?
**Hints:** no ground-truth matching, label transfer accuracy, cross-modal retrieval, biological conservation vs batch removal.

### Q10. How would spatial context change the predicted perturbation response?
**Hints:** niche effects, cell–cell communication, microenvironment, spatially varying response, need for spatially resolved screens.
