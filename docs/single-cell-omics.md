---
layout: default
title: Single-cell & Omics
parent: Question Bank
nav_order: 2
---

# Single-cell & Omics

Questions on the data generating process and standard pipelines — the foundation for any AIVC model.

## Warm-up

### Q1. Walk through a standard scRNA-seq analysis pipeline.
**Hints:** QC (mito/ribo %, doublets), normalization, log transform, HVG selection, scaling, PCA, neighbors graph, UMAP, clustering (Leiden), marker-gene annotation.

### Q2. Why normalize counts, and what are CPM/TPM and log-normalization?
**Hints:** library-size differences, composition bias, log1p stabilization, why raw counts break distance metrics.

### Q3. What are batch effects and how do you detect them?
**Hints:** technical variation across donors/sites/chemistry, visualization by batch, kBET/iLISI metrics, over-correction risks.

## Core

### Q4. Compare Harmony, scVI, and Seurat CCA for integration.
**Hints:** linear/embedding correction vs probabilistic deep model, scalability, label preservation, when each over/under-corrects.

### Q5. Discuss the "zero-inflation" debate in scRNA-seq.
**Hints:** dropout vs true zeros, negative binomial vs zero-inflated models, imputation risks and artifacts, why many pipelines avoid heavy imputation.

### Q6. How do you choose the number of clusters?
**Hints:** resolution parameter in Leiden, silhouette/ARI, biological markers, stability across seeds, avoiding over-splitting.

### Q7. What is pseudobulk, and when should you use it?
**Hints:** aggregation per sample for DE, avoiding pseudo-replication, donor-level replication, trade-off with single-cell resolution.

## Deep

### Q8. How would you build a cell representation that transfers across tissues and assays?
**Hints:** shared gene vocabulary, batch-invariant objectives, contrastive across modalities, foundation-model pretraining, held-out tissue evaluation.

### Q9. What are the pitfalls of using UMAP distances for downstream analysis?
**Hints:** UMAP preserves local not global structure, distances not meaningful, stochasticity, use for visualization only.

### Q10. How do spatial and dissociated single-cell data differ, and how do you reconcile them?
**Hints:** spatial context loss, deconvolution, mapping to reference, resolution trade-offs, spot vs single-cell resolution.
