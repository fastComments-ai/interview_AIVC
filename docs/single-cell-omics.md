---
layout: default
title: Single-cell & Omics
parent: Question Bank
nav_order: 2
---

# Single-cell & Omics / 单细胞与组学

Questions on the data generating process and standard pipelines — the foundation for any AIVC model. Full answers in **English** and **中文**.
{: .fs-5 .fw-300 }

> 速记建议：★ 为高频题；先自答再看答案。

---

## Warm-up / 热身

### ★ Q1. Walk through a standard scRNA-seq pipeline. / 描述标准 scRNA-seq 分析流程。

**Answer (EN):** QC (filter low-quality cells, high mitochondrial/ribosomal fraction, doublets) → normalization → log transform → highly variable gene selection → scaling → PCA → kNN graph → UMAP for visualization → clustering (Leiden/Louvain) → marker-gene-based annotation. Each step is a modeling choice; preprocessing must be fit on training folds only to avoid leakage.

**答案（中文）：** 质控（过滤低质量细胞、高线粒体/核糖体比例、双细胞）→ 归一化 → log 变换 → 高变基因选择 → 标准化 → PCA → kNN 图 → UMAP 可视化 → 聚类（Leiden/Louvain）→ 基于标记基因注释。每步都是建模选择；预处理只在训练折上拟合以避免泄漏。

### ★ Q2. Why normalize, and what are CPM/TPM and log-normalization? / 为什么要归一化？CPM/TPM 与 log 归一化是什么？

**Answer (EN):** Sequencing depth varies per cell, so raw counts are not comparable. CPM scales by total counts per million; TPM additionally accounts for gene length (bulk RNA); log1p stabilizes variance and compresses the dynamic range. Normalization removes technical depth effects but can introduce composition bias, so methods like scran/scanpy use pooling or size-factor estimation.

**答案（中文）：** 每个细胞的测序深度不同，原始计数不可比。CPM 按每百万总计数缩放；TPM 还考虑基因长度（bulk RNA）；log1p 稳定方差并压缩动态范围。归一化消除技术深度效应，但可能引入组成偏差，因此 scran/scanpy 等方法用池化或尺寸因子估计。

### Q3. What are batch effects? / 什么是批次效应？

**Answer (EN):** Technical variation introduced by differences in donor, protocol, chemistry, sequencer, or time. They can dominate biological signal in embeddings. Detect by visualizing by batch, or with metrics like kBET/iLISI; correct with Harmony, scVI, or CCA — but over-correction can erase real biology.

**答案（中文）：** 由供体、实验流程、化学试剂、测序仪或时间差异引入的技术变异。在嵌入中可能压过生物信号。可通过按批次可视化或 kBET/iLISI 等指标检测；用 Harmony、scVI 或 CCA 校正——但过度校正会抹掉真实生物学。

### Q4. What is a doublet, and how to detect it? / 什么是双细胞？如何检测？

**Answer (EN):** A doublet is a droplet containing two cells, producing artificial mixed expression. Detect with tools like Scrublet, DoubletFinder, or scds, which simulate doublets and score cells. Removing doublets is important before clustering because they form spurious intermediate states.

**答案（中文）：** 双细胞是一个液滴中含两个细胞，产生人为混合表达。可用 Scrublet、DoubletFinder、scds 等工具，通过模拟双细胞给细胞打分来检测。聚类前去除双细胞很重要，否则会形成虚假的中间状态。

---

## Core / 核心

### ★ Q5. Compare Harmony, scVI, and Seurat CCA. / 比较 Harmony、scVI 与 Seurat CCA。

**Answer (EN):** Harmony iteratively clusters and corrects in a low-dimensional embedding — fast and scalable. scVI is a probabilistic VAE modeling counts with batch covariates — flexible, supports uncertainty and integration. Seurat CCA finds shared correlation structures across datasets — strong for cross-dataset integration but can be slower and may over-correct. Choice depends on scale, downstream task, and label preservation.

**答案（中文）：** Harmony 在低维嵌入中迭代聚类并校正，快速可扩展。scVI 是建模计数的概率 VAE，含批次协变量，灵活且能给出不确定性。Seurat CCA 寻找跨数据集共享相关结构，跨数据集整合强，但较慢且可能过度校正。选择取决于规模、下游任务与标签保持。

### ★ Q6. Discuss the zero-inflation debate. / 讨论零膨胀之争。

**Answer (EN):** scRNA-seq zeros mix true biological zeros (gene off) and technical dropout (low capture). Early methods assumed zero-inflation and imputed; critics showed many zeros are biological and imputation can create false structure. Modern practice favors count-based models (negative binomial), light or no imputation, and caution with downstream claims.

**答案（中文）：** scRNA-seq 的零混合了真实生物学零（基因关闭）与技术丢失（捕获低）。早期方法假设零膨胀并做插补；批评者指出许多零是生物学的，插补会制造虚假结构。现代实践倾向基于计数的模型（负二项）、少插补或不插补，并对下游结论保持谨慎。

### Q7. Choosing the number of clusters. / 如何选择聚类数。

**Answer (EN):** Tune the Leiden resolution, examine silhouette/ARI, check stability across seeds and subsamples, and validate with marker genes and biological plausibility. There is no single "true" number; over-splitting and merging both have costs.

**答案（中文）：** 调整 Leiden 分辨率，考察轮廓系数/ARI，检查跨随机种子与子采样的稳定性，并用标记基因和生物学合理性验证。不存在唯一"正确"的簇数；过度分裂与过度合并都有代价。

### Q8. What is pseudobulk and when to use it? / 什么是 pseudobulk，何时使用？

**Answer (EN):** Pseudobulk aggregates counts per sample/donor, giving one profile per replicate. It avoids pseudo-replication (treating cells as independent) and enables proper differential expression with donor-level replication. Use it when samples have multiple donors/conditions; keep single-cell resolution for cell-type-specific questions.

**答案（中文）：** Pseudobulk 按样本/供体聚合计数，每个重复得到一个表达谱。它避免伪重复（把细胞当独立样本），支持以供体为重复的差异表达。多样本/多条件时使用；细胞类型特异问题则保留单细胞分辨率。

### Q9. Highly variable gene selection — why and how? / 高变基因选择——为何与如何？

**Answer (EN):** HVGs focus downstream analysis on informative genes and reduce noise/dimension. Methods include variance-stabilizing transforms, mean–variance binning, and dispersion-based selection (Seurat/Scanpy). Selecting too few loses signal; too many reintroduces noise; choice should be validated downstream.

**答案（中文）：** 高变基因让下游分析聚焦信息量大的基因并降噪降维。方法包括方差稳定变换、均值–方差分箱、基于离散度的选择（Seurat/Scanpy）。选太少丢信号，选太多引入噪声；应通过下游结果验证。

### Q10. Marker-based annotation vs automatic annotation. / 标记基因注释与自动注释。

**Answer (EN):** Marker-based annotation uses known gene sets and manual inspection — interpretable but subjective and laborious. Automatic methods (SingleR, scType, CellTypist, foundation-model embeddings) scale and standardize but depend on reference quality and can mislabel rare types. Best practice: combine both and validate key populations.

**答案（中文）：** 标记基因注释用已知基因集与人工检查，可解释但主观且耗时。自动方法（SingleR、scType、CellTypist、基础模型嵌入）可扩展且标准化，但依赖参考质量，可能错标稀有类型。最佳实践是两者结合并验证关键群体。

---

## Deep / 深入

### ★ Q11. Build a representation that transfers across tissues and assays. / 构建可跨组织与检测平台迁移的表征。

**Answer (EN):** Use a shared gene vocabulary, batch-invariant training objectives (adversarial or contrastive across batches), multi-task pretraining, and evaluate on held-out tissues/assays. Avoid letting batch-correction erase biology; measure both integration and label transfer. Foundation-model pretraining on large atlases helps but must be validated externally.

**答案（中文）：** 使用共享基因词表、批不变训练目标（跨批次对抗或对比）、多任务预训练，并在留出组织/平台上评估。避免批次校正抹掉生物学；同时衡量整合与标签迁移。在大型图谱上做基础模型预训练有帮助，但需外部验证。

### Q12. Pitfalls of UMAP distances. / UMAP 距离的陷阱。

**Answer (EN):** UMAP preserves local neighborhoods, not global distances; inter-cluster distances and cluster sizes are not meaningful. It is stochastic and sensitive to hyperparameters. Use UMAP for visualization only, and quantify structure with clustering metrics or held-out validation.

**答案（中文）：** UMAP 保留局部邻域，不保留全局距离；簇间距离与簇大小无意义。它具随机性且对超参数敏感。UMAP 仅用于可视化，结构量化应使用聚类指标或留出验证。

### Q13. Reconcile spatial and dissociated data. / 如何对齐空间数据与解离数据。

**Answer (EN):** Spatial data loses dissociation but keeps context; dissociated data has single-cell resolution but no position. Reconcile via deconvolution (cell2location, RCTD) to map reference cell types onto spots, or by joint embedding and label transfer. Resolution (spot vs single-cell) and platform differences must be handled.

**答案（中文）：** 空间数据保留位置但丢失解离信息；解离数据有单细胞分辨率但无位置。可用反卷积（cell2location、RCTD）把参考细胞类型映射到 spot，或用联合嵌入与标签迁移对齐。需处理分辨率（spot 与单细胞）及平台差异。

### Q14. How would you detect a technical artifact masquerading as biology? / 如何识别伪装成生物学的技术伪影。

**Answer (EN):** Check correlation with technical covariates (batch, depth, mitochondrial fraction, cell-cycle score), test reproducibility across datasets, and use negative controls/permutation. If a "novel" population disappears after batch correction or appears only in one batch, suspect artifact.

**答案（中文）：** 检查与技术协变量（批次、深度、线粒体比例、细胞周期评分）的相关性，检验跨数据集可重复性，并使用阴性对照/置换检验。若"新"群体在批次校正后消失或只出现在一个批次，应怀疑伪影。

---

### Q15. Cell-cycle effects — why regress them out? / 为何要回归掉细胞周期效应。

**Answer (EN):** Cycling cells have distinct expression programs that can dominate clustering and obscure cell-type signal. Score cell cycle (e.g., Seurat/scanpy), then regress or stratify. Over-regression can remove real biology, so decide based on the question.

**答案（中文）：** 增殖期细胞有独特表达程序，可能主导聚类并掩盖细胞类型信号。先用 Seurat/scanpy 给细胞周期打分，再回归或分层。过度回归会抹掉真实生物学，应按问题决定。

### Q16. Ambient RNA contamination and correction. / 环境 RNA 污染与校正。

**Answer (EN):** Free-floating mRNA from lysed cells gets captured, creating false expression (e.g., hemoglobin in immune cells). Tools like SoupX or CellBender estimate and remove the ambient profile. Correction matters for rare cell types and low-quality samples; validate that markers are not over-removed.

**答案（中文）：** 裂解细胞释放的游离 mRNA 被捕获，造成假表达（如免疫细胞中的血红蛋白）。SoupX、CellBender 等工具估计并去除环境谱。对稀有细胞类型与低质量样本尤其重要；需验证标记基因未被过度去除。

### Q17. Normalize CITE-seq ADT (protein) counts. / CITE-seq 蛋白计数如何归一化。

**Answer (EN):** ADT counts are sparse and skewed; common approaches are CLR (centered log-ratio), DSB, or per-cell normalization. Unlike RNA, protein background is high, so background subtraction by isotype controls matters. Joint RNA–protein models (totalVI) handle both.

**答案（中文）：** ADT 计数稀疏且偏斜；常用 CLR（中心对数比）、DSB 或按细胞归一化。蛋白背景高，需用同型对照做背景扣除。联合 RNA–蛋白模型（totalVI）可同时处理。

### Q18. Assumptions behind trajectory inference. / 轨迹推断的假设。

**Answer (EN):** Trajectory methods assume a continuous process, sufficient sampling along it, and that expression reflects progression. They are sensitive to root choice, noise, and branching. Validate with RNA velocity, lineage tracing, or sorted time points; a trajectory is a hypothesis, not proof.

**答案（中文）：** 轨迹方法假设过程连续、沿轨迹采样充分、表达反映进展。它们对根节点、噪声与分支敏感。用 RNA 速率、谱系追踪或分选时间点验证；轨迹是假设而非证明。

### Q19. Differential abundance vs differential expression. / 差异丰度与差异表达。

**Answer (EN):** Differential expression compares gene levels within cells of a type; differential abundance compares cell-type proportions across conditions. Composition changes can create apparent DE, so use composition-aware methods (e.g., Milo, propeller) and pseudobulk where appropriate.

**答案（中文）：** 差异表达比较同一类型细胞内的基因水平；差异丰度比较不同条件下的细胞类型比例。组成变化会造成表面上的差异表达，应用组成感知方法（Milo、propeller）并酌情使用 pseudobulk。

### Q20. Scaling to millions of cells. / 扩展到百万级细胞。

**Answer (EN):** Use backed/out-of-core AnnData (H5AD/Zarr), sparse matrices, approximate neighbors, GPU-accelerated methods, and chunked processing. Avoid densifying; for integration and clustering, subsample or use scalable algorithms. Memory, not just compute, is the limit.

**答案（中文）：** 使用外存/backed AnnData（H5AD/Zarr）、稀疏矩阵、近似邻居、GPU 加速与分块处理。避免稠密化；整合与聚类可子采样或用可扩展算法。限制往往在内存而非算力。

## Quick recall / 速记卡

| 概念 | 一句话 |
| --- | --- |
| 归一化 | 消除测序深度差异 |
| 批次效应 | 技术差异压过生物信号 |
| 双细胞 | 一个液滴两细胞，制造混合表达 |
| 零膨胀 | 真实零 + 技术丢失，慎插补 |
| Pseudobulk | 按样本聚合，避免伪重复 |
| UMAP | 只看局部，距离无意义 |
