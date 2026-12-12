---
layout: default
title: Multimodal & Spatial
parent: Question Bank
nav_order: 4
---

# Multimodal & Spatial / 多模态与空间

A virtual cell must fuse many data types; these questions test multimodal and spatial reasoning.
{: .fs-5 .fw-300 }

---

## Warm-up / 热身

### ★ Q1. Name the major single-cell modalities. / 列举主要单细胞模态。

**Answer (EN):** Transcriptomics (scRNA-seq), proteomics (CITE-seq/ADT), epigenomics (scATAC-seq), multiome (RNA+ATAC), spatial transcriptomics, imaging, and perturbation screens. Each has different resolution, noise, and sparsity, which matters for fusion.

**答案（中文）：** 转录组（scRNA-seq）、蛋白组（CITE-seq/ADT）、表观组（scATAC-seq）、多组学（RNA+ATAC）、空间转录组、成像以及扰动筛选。各模态的分辨率、噪声与稀疏性不同，融合时需考虑。

### Q2. What is spatial transcriptomics? Give examples. / 什么是空间转录组？举例。

**Answer (EN):** It measures gene expression while retaining spatial position. Sequencing-based methods (Visium) use spots with multiple cells; imaging-based methods (MERFISH, seqFISH, Xenium) reach single-cell or subcellular resolution but cover fewer genes. Trade-off: resolution vs panel size vs throughput.

**答案（中文）：** 它在保留空间位置的同时测量基因表达。测序类（Visium）spot 含多细胞；成像类（MERFISH、seqFISH、Xenium）可达单细胞或亚细胞分辨率，但覆盖基因较少。权衡：分辨率 vs 基因面板大小 vs 通量。

### Q3. What is multimodal alignment? / 什么是多模态对齐？

**Answer (EN):** Learning a shared latent space where the same cell measured in different modalities maps to nearby points, enabling cross-modal retrieval and label transfer. Requires either paired data or assumptions (shared genes/anchors) for unpaired alignment.

**答案（中文）：** 学习共享潜空间，使同一细胞在不同模态下映射到相近位置，支持跨模态检索与标签迁移。配对数据可直接监督；非配对需要共享基因/锚点等假设。

---

## Core / 核心

### ★ Q4. Fuse imaging and transcriptomics. / 融合成像与转录组。

**Answer (EN):** Options: joint embedding (contrastive alignment), feature concatenation with modality-specific encoders, or late fusion for downstream tasks. For same-cell data, supervised alignment is possible; otherwise rely on spatial matching or shared markers. Handle missing modalities with modality dropout.

**答案（中文）：** 方案：联合嵌入（对比对齐）、模态专用编码器加特征拼接、或下游任务晚融合。同一细胞数据可监督对齐；否则依赖空间匹配或共享标记。用模态 dropout 处理缺失模态。

### ★ Q5. Deconvolve spatial spots. / 空间 spot 反卷积。

**Answer (EN):** Use a single-cell reference and regression-based methods (cell2location, RCTD) to estimate cell-type proportions per spot, often with spatial smoothness priors. Quality depends on reference completeness; matched tissue/condition references are best.

**答案（中文）：** 用单细胞参考与回归方法（cell2location、RCTD）估计每个 spot 的细胞类型比例，常加空间平滑先验。效果依赖参考的完整性；匹配组织/条件的参考最佳。

### Q6. Graph structure for spatial data. / 空间数据的图结构。

**Answer (EN):** Build spatial kNN graphs (physical neighbors), expression-similarity graphs, or multi-scale/multi-view graphs; use GNNs for message passing. Watch for oversmoothing and for mixing biological signal with spatial autocorrelation.

**答案（中文）：** 构建空间 kNN 图（物理邻接）、表达相似图，或多尺度/多视图图；用 GNN 做消息传递。注意过平滑，以及把生物信号与空间自相关混淆。

### Q7. Missing modalities at inference. / 推理时缺失模态。

**Answer (EN):** Train with modality dropout, use cross-modal imputation, maintain separate encoders plus an alignment loss, and degrade gracefully to available modalities. Report performance per modality combination.

**答案（中文）：** 训练时做模态 dropout，用跨模态插补，保持独立编码器加对齐损失，并在可用模态上优雅降级。按模态组合分别报告性能。

---

## Deep / 深入

### Q8. Learn a transferable embedding without paired data. / 无配对数据学习可迁移嵌入。

**Answer (EN):** Adversarial alignment, cycle-consistency, shared gene anchors, or optimal transport across modalities. Positive mining is the crux: false positives from batch or cell-type imbalance can teach the wrong alignment. Evaluate with cross-modal retrieval and label transfer.

**答案（中文）：** 对抗对齐、循环一致性、共享基因锚点，或跨模态最优传输。正样本挖掘是关键：批次或细胞类型不平衡导致的假正例会教出错误对齐。用跨模态检索与标签迁移评估。

### Q9. Evaluation challenges for multimodal integration. / 多模态整合的评估挑战。

**Answer (EN):** No ground-truth cell matching, so evaluate via label transfer accuracy, cross-modal retrieval, and biological conservation vs batch removal. Report both integration and biology metrics; over-correction looks "clean" but destroys signal.

**答案（中文）：** 缺乏真实细胞配对，故用标签迁移准确率、跨模态检索、生物保守性 vs 批次去除来评估。同时报告整合与生物学指标；过度校正看似"干净"却破坏信号。

### Q10. How does spatial context change predicted perturbation response? / 空间上下文如何改变扰动响应预测？

**Answer (EN):** Niche and cell–cell communication modulate responses, so the same perturbation can yield different outcomes by location. Models need spatially resolved screens, neighborhood features, and communication terms; current bulk/dissociated models ignore this.

**答案（中文）：** 微环境与细胞间通讯会调节响应，同一扰动在不同位置可能结果不同。模型需要空间分辨的筛选、邻域特征与通讯项；当前的 bulk/解离模型忽略了这一点。

---

### Q11. Integrate CITE-seq RNA and ADT. / 整合 CITE-seq 的 RNA 与 ADT。

**Answer (EN):** Normalize each modality separately (log-normalize RNA, CLR/DSB for ADT), then joint-embed (totalVI, WNN, MOFA+) or use late fusion. Protein is less sparse but noisier; over-weighting one modality can dominate clusters. Validate with known markers.

**答案（中文）：** 分别归一化（RNA 用 log 归一化，ADT 用 CLR/DSB），再做联合嵌入（totalVI、WNN、MOFA+）或晚融合。蛋白稀疏性低但噪声大；过度加权某一模态会主导聚类。用已知标记验证。

### Q12. Spatial domain detection. / 空间域识别。

**Answer (EN):** Identify contiguous regions with distinct expression using graph-based clustering (SpaGCN, GraphST, BayesSpace) or hidden Markov models. Smoothness priors help; validate domains against histology and marker genes. Over-smoothing merges real boundaries.

**答案（中文）：** 用图聚类（SpaGCN、GraphST、BayesSpace）或隐马尔可夫模型识别表达不同的连续区域。平滑先验有帮助；用组织学与标记基因验证。过度平滑会合并真实边界。

### Q13. Image feature extraction for multimodal models. / 多模态中的图像特征提取。

**Answer (EN):** Use pretrained vision models (ResNet, ViT, pathology-specific encoders) or handcrafted morphology features; align image patches to cells/spots via registration. Batch effects in imaging (staining, scanner) are as important as in omics.

**答案（中文）：** 用预训练视觉模型（ResNet、ViT、病理专用编码器）或手工形态特征；通过配准把图像 patch 对齐到细胞/spot。成像批次效应（染色、扫描仪）与组学同样重要。

### Q14. Evaluate cross-modal alignment. / 评估跨模态对齐。

**Answer (EN):** Use cross-modal retrieval (same-cell nearest neighbor), label transfer accuracy, and biological conservation. No ground truth for unpaired data, so combine multiple metrics and sanity checks (known marker correspondence).

**答案（中文）：** 用跨模态检索（同细胞最近邻）、标签迁移准确率与生物保守性。非配对数据无真值，应结合多指标与合理性检查（已知标记对应）。

### Q15. Deconvolution vs cell mapping. / 反卷积与细胞映射的区别。

**Answer (EN):** Deconvolution estimates proportions of cell types per spot (composition). Mapping assigns individual reference cells to spatial locations (imputation). Deconvolution is more robust for mixed spots; mapping gives higher resolution but is sensitive to reference and assumptions.

**答案（中文）：** 反卷积估计每个 spot 的细胞类型比例（组成）。映射把单个参考细胞分配到空间位置（插补）。混合 spot 上反卷积更稳健；映射分辨率更高但依赖参考与假设。

## Quick recall / 速记卡

| 概念 | 一句话 |
| --- | --- |
| Visium vs MERFISH | spot 多细胞 vs 单细胞分辨率 |
| 反卷积 | 参考 + 回归估计 spot 比例 |
| 对齐 | 共享潜空间，跨模态检索 |
| 缺失模态 | dropout + 优雅降级 |
| 空间上下文 | 微环境改变响应 |
