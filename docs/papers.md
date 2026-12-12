---
layout: default
title: Paper List
nav_order: 9
---

# AIVC Paper List / 论文清单

Landmark papers behind the question bank, with a one-paragraph summary in English and 中文. Read the summary first; open the link only when you need details.
{: .fs-5 .fw-300 }

> 读法：先用一段话抓住"问题—方法—结论—局限"，再决定是否精读。面试引用论文时，讲清**它解决了什么**比背数字更重要。

---

## 1. Foundation models & cell embeddings / 基础模型与细胞嵌入

### scGPT — *Nature Methods*, 2024
[doi:10.1038/s41592-024-02201-0](https://doi.org/10.1038/s41592-024-02201-0)

**EN:** Pretrains a generative transformer on tens of millions of single-cell profiles using gene tokens and masked expression modeling. The same backbone is fine-tuned for annotation, integration, multi-omics, perturbation prediction, and gene-network inference. Its main contribution is showing that a single pretrained model can be adapted across many single-cell tasks; critiques focus on modest gains over tuned baselines, binning-induced loss of magnitude, and benchmark leakage.

**中文：** 在数千万单细胞图谱上用基因 token 与掩码表达建模预训练生成式 Transformer，同一骨干可微调用于注释、整合、多组学、扰动预测与基因网络推断。主要贡献是证明单一预训练模型可跨多任务适配；批评集中在相对调优基线的提升有限、分箱丢失幅度信息以及基准泄漏。

### Geneformer — *Nature*, 2023
[doi:10.1038/s41586-023-06139-9](https://doi.org/10.1038/s41586-023-06139-9)

**EN:** A BERT-style transformer pretrained on ~30M single-cell transcriptomes using rank-value encoding: genes are ordered by expression within each cell, so the model learns relative co-expression context rather than absolute counts. It transfers to cell-type annotation, chromatin dynamics, and in-silico perturbation by shifting a gene's rank. Rank encoding improves cross-protocol robustness but discards effect-size information.

**中文：** 基于约 3000 万单细胞转录组、采用排序值编码的 BERT 式 Transformer：细胞内基因按表达排序，模型学习相对共表达上下文而非绝对计数。可迁移到细胞注释、染色质动态，并通过调整基因排名做计算机模拟扰动。排序编码提升跨流程稳健性，但丢失效应量信息。

### scFoundation — *Nature Methods*, 2024
[doi:10.1038/s41592-024-02305-7](https://doi.org/10.1038/s41592-024-02305-7)

**EN:** A large-scale single-cell foundation model pretrained with a read-level (rather than cell-level) objective on massive transcriptomic data, designed to capture gene–gene interactions and support downstream tasks such as perturbation response and drug response prediction. It emphasizes scale and a biologically motivated pretraining signal.

**中文：** 大规模单细胞基础模型，采用读数级（而非细胞级）目标在海量转录组数据上预训练，旨在捕捉基因–基因交互并支持扰动响应、药物响应等下游任务。强调规模与具有生物学动机的预训练信号。

### scBERT — *Nature Machine Intelligence*, 2022
[doi:10.1038/s42256-022-00534-z](https://doi.org/10.1038/s42256-022-00534-z)

**EN:** One of the earliest BERT-style models for scRNA-seq, pretrained with masked gene expression prediction and fine-tuned for cell-type annotation. It established the "gene sentence" analogy and highlighted the value of pretraining for label-efficient annotation, while later work questioned how much is learned beyond marker genes.

**中文：** 最早的 scRNA-seq BERT 式模型之一，用掩码基因表达预测预训练并微调做细胞注释。确立了"基因句子"类比，展示预训练对少标签注释的价值；后续工作则质疑其是否学到标记基因之外的信号。

### UCE — *bioRxiv*, 2023
[doi:10.1101/2023.05.11.540209](https://doi.org/10.1101/2023.05.11.540209)

**EN:** Universal Cell Embeddings trains a transformer on tens of millions of cells across species and tissues, producing embeddings that transfer zero-shot to cell-type annotation, perturbation, and cross-species tasks without fine-tuning. It argues that broad, diverse pretraining yields general-purpose cell representations.

**中文：** Universal Cell Embeddings 在跨物种、跨组织数千万细胞上训练 Transformer，生成可零样本迁移到细胞注释、扰动与跨物种任务的嵌入，无需微调。主张广泛多样的预训练可产生通用细胞表征。

### CellPLM — *ICLR*, 2024
[openreview](https://openreview.net/forum?id=1uwsb6FfZK)

**EN:** A cell-level pretrained language model that treats a cell as a unit and incorporates spatial context, targeting spatially resolved transcriptomics. It bridges cell-level and spatial modeling, improving performance on spatial clustering and annotation tasks.

**中文：** 细胞级预训练语言模型，把细胞作为单元并引入空间上下文，面向空间转录组。它连接细胞级与空间建模，提升空间聚类与注释任务表现。

---

## 2. Perturbation & causal modeling / 扰动与因果建模

### Perturb-seq — *Cell*, 2016
[doi:10.1016/j.cell.2016.11.039](https://doi.org/10.1016/j.cell.2016.11.039)

**EN:** Introduces pooled CRISPR screens read out by single-cell RNA-seq, linking each cell's guide RNA to its transcriptome. This enabled systematic, high-dimensional measurement of genetic perturbation effects and became the data foundation for perturbation-response models.

**中文：** 提出用单细胞 RNA 测序读出的混合 CRISPR 筛选，把每个细胞的 guide RNA 与其转录组关联。实现了对遗传扰动效应的高维系统测量，成为扰动响应模型的数据基础。

### Replogle et al. — *Cell*, 2022
[doi:10.1016/j.cell.2022.05.013](https://doi.org/10.1016/j.cell.2022.05.013)

**EN:** Genome-scale Perturb-seq mapping genotype–phenotype landscapes across cell lines, revealing core essential programs and context-dependent responses. Its scale and consistency make it a standard benchmark for perturbation prediction and cross-cell-line generalization.

**中文：** 全基因组 Perturb-seq 绘制跨细胞系的基因型–表型图谱，揭示核心必需程序与情境依赖响应。其规模与一致性使其成为扰动预测与跨细胞系泛化的标准基准。

### Norman et al. — *Science*, 2019
[doi:10.1126/science.aax4438](https://doi.org/10.1126/science.aax4438)

**EN:** Measures single and combinatorial CRISPR perturbations with scRNA-seq, showing that combination effects are often not additive and can reveal genetic interactions. It is a key dataset for testing whether models generalize to unseen perturbation combinations.

**中文：** 用 scRNA-seq 测量单扰动与组合 CRISPR 扰动，发现组合效应常非加性并可揭示遗传交互。是检验模型能否泛化到未见扰动组合的关键数据集。

### Adamson et al. — *Cell*, 2016
[doi:10.1016/j.cell.2016.11.048](https://doi.org/10.1016/j.cell.2016.11.048)

**EN:** A pooled CRISPR perturbation atlas with single-cell readout, probing stress-response and unfolded-protein-response genes. It demonstrated rich, heterogeneous transcriptional responses to the same perturbation and the need for distribution-aware modeling.

**中文：** 混合 CRISPR 扰动图谱结合单细胞读出，探查应激反应与未折叠蛋白反应基因。展示了同一扰动的丰富异质转录响应，以及分布感知建模的必要性。

### GEARS — *Nature Biotechnology*, 2024
[doi:10.1038/s41587-023-01905-6](https://doi.org/10.1038/s41587-023-01905-6)

**EN:** Predicts perturbation responses by combining a prior gene–gene graph with perturbation embeddings and graph propagation, explicitly targeting unseen perturbations and combinations. Its strength is biological prior injection; its limits are dependence on graph quality, static modeling, and benchmark leakage risk.

**中文：** 结合先验基因–基因图、扰动嵌入与图传播预测扰动响应，显式面向未见扰动与组合。优势是注入生物先验；局限是依赖图质量、静态建模与基准泄漏风险。

### CPA — *Molecular Systems Biology*, 2023
[doi:10.15252/msb.202211517](https://doi.org/10.15252/msb.202211517)

**EN:** A compositional perturbation autoencoder that disentangles basal cell state, perturbation effect, and covariates (e.g., dose, time), enabling prediction of unseen perturbation combinations and dose–response. It is valued for interpretable latent structure rather than raw benchmark wins.

**中文：** 组合扰动自编码器，分离基础细胞状态、扰动效应与协变量（如剂量、时间），可预测未见扰动组合与剂量响应。其价值在于可解释的潜在结构，而非单纯基准分数。

### scGen — *Nature Methods*, 2019
[doi:10.1038/s41592-019-0494-8](https://doi.org/10.1038/s41592-019-0494-8)

**EN:** Uses a VAE plus latent-space vector arithmetic to predict perturbation responses and cross-species/cross-cell-type effects. It popularized the idea that perturbation effects can be represented as directions in a learned latent space.

**中文：** 用 VAE 加潜在空间向量运算预测扰动响应及跨物种/跨细胞类型效应。普及了"扰动效应可表示为学习潜在空间中的方向"这一思想。

### scPerturb — *Nature Methods*, 2024
[doi:10.1038/s41592-023-02144-y](https://doi.org/10.1038/s41592-023-02144-y)

**EN:** Harmonizes perturbation single-cell datasets into a common format and provides consistent evaluation metrics, addressing the fragmentation that made cross-paper comparison difficult. It is a practical starting point for fair perturbation benchmarking.

**中文：** 将扰动单细胞数据集统一为通用格式并提供一致的评估指标，解决跨论文比较困难的数据碎片化问题。是公平扰动基准测试的实用起点。

---

## 3. Single-cell methods / 单细胞方法

### Seurat — *Nature Biotechnology*, 2015
[doi:10.1038/nbt.3192](https://doi.org/10.1038/nbt.3192)

**EN:** Introduced spatial and temporal single-cell analysis with a scalable framework for clustering and marker discovery. Seurat became the dominant R ecosystem and established many conventions still used today (HVGs, PCA, graph clustering).

**中文：** 提出可扩展的单细胞聚类与标记发现框架，并用于空间与时间分析。Seurat 成为主流 R 生态，确立了高变基因、PCA、图聚类等沿用至今的惯例。

### Scanpy — *Genome Biology*, 2018
[doi:10.1186/s13059-017-1382-0](https://doi.org/10.1186/s13059-017-1382-0)

**EN:** The Python counterpart to Seurat, built on AnnData and designed for scalability to millions of cells. It standardized the Python single-cell workflow and became the base of the scverse ecosystem.

**中文：** Seurat 的 Python 对应物，基于 AnnData，面向百万级细胞的可扩展性。它标准化了 Python 单细胞流程，并成为 scverse 生态的基础。

### Harmony — *Nature Methods*, 2019
[doi:10.1038/s41592-019-0619-0](https://doi.org/10.1038/s41592-019-0619-0)

**EN:** Integrates datasets by iteratively clustering in a low-dimensional space and correcting cluster-specific batch effects, scaling better than CCA-based methods. It is fast and widely used, but can over-correct and erase real biological variation if applied aggressively.

**中文：** 在低维空间迭代聚类并校正簇特异批次效应，比基于 CCA 的方法扩展性更好。快速且广泛使用，但过度校正可能抹去真实生物变异。

### scVI — *Nature Methods*, 2018
[doi:10.1038/s41592-018-0229-2](https://doi.org/10.1038/s41592-018-0229-2)

**EN:** A conditional VAE for scRNA-seq that models counts with a negative binomial likelihood and integrates batches in the latent space. It provides a probabilistic framework for integration, imputation, and downstream DE.

**中文：** 面向 scRNA-seq 的条件 VAE，用负二项似然建模计数并在潜在空间整合批次。为整合、插补与下游差异表达提供概率框架。

### scANVI — *Molecular Systems Biology*, 2021
[doi:10.15252/msb.20209620](https://doi.org/10.15252/msb.20209620)

**EN:** Extends scVI with label information, enabling semi-supervised annotation and integration that leverages partially labeled data. It is useful when only some clusters have known identities.

**中文：** 在 scVI 上引入标签信息，实现半监督注释与整合，利用部分标注数据。适用于仅部分簇有已知身份的场景。

### Leiden — *Scientific Reports*, 2019
[doi:10.1038/s41598-019-41695-z](https://doi.org/10.1038/s41598-019-41695-z)

**EN:** A community-detection algorithm that improves on Louvain by guaranteeing well-connected communities, now the default clustering method in Scanpy/Seurat. Resolution is a key tuning parameter controlling cluster granularity.

**中文：** 社区发现算法，保证社区连通性从而改进 Louvain，现为 Scanpy/Seurat 默认聚类方法。分辨率是控制簇粒度的关键调参项。

### RNA velocity — *Nature*, 2018
[doi:10.1038/s41586-018-0414-6](https://doi.org/10.1038/s41586-018-0414-6)

**EN:** Uses spliced/unspliced mRNA ratios to infer direction of cellular state transitions, adding dynamics to static snapshots. It assumes a kinetic model and is sensitive to intron retention and noise.

**中文：** 用剪接/未剪接 mRNA 比例推断细胞状态转变方向，为静态快照加入动态。依赖动力学模型，对内含子保留与噪声敏感。

### CellRank — *Nature Methods*, 2022
[doi:10.1038/s41592-021-01346-6](https://doi.org/10.1038/s41592-021-01346-6)

**EN:** Combines RNA velocity with Markov chains to estimate fate probabilities and initial/terminal states. It makes trajectory inference more quantitative and uncertainty-aware.

**中文：** 结合 RNA 速率与马尔可夫链估计命运概率及起止状态，使轨迹推断更定量、更能表达不确定性。

### Single-cell best practices — *Nature Reviews Genetics*, 2023
[doi:10.1038/s41576-023-00586-w](https://doi.org/10.1038/s41576-023-00586-w)

**EN:** A community guide to scRNA-seq analysis covering QC, normalization, integration, clustering, annotation, and differential expression, with emphasis on pitfalls. It is the best single reference for "what should the default pipeline be?"

**中文：** 单细胞分析社区指南，覆盖质控、归一化、整合、聚类、注释与差异表达，并强调陷阱。是回答"默认流程应该是什么"的最佳单一参考。

---

## 4. Spatial & multimodal / 空间与多模态

### cell2location — *Nature Biotechnology*, 2022
[doi:10.1038/s41587-021-01139-4](https://doi.org/10.1038/s41587-021-01139-4)

**EN:** A Bayesian model that deconvolves spatial transcriptomics spots into cell-type abundances using a single-cell reference, with uncertainty estimates. It handles cell-type mixtures and is widely used for Visium.

**中文：** 贝叶斯模型，用单细胞参考把空间转录组 spot 反卷积为细胞类型丰度，并给出不确定性估计。可处理细胞类型混合，广泛用于 Visium。

### RCTD — *Nature Biotechnology*, 2022
[doi:10.1038/s41587-021-00830-w](https://doi.org/10.1038/s41587-021-00830-w)

**EN:** Robust decomposition of spatial spots using a reference, with doublet detection and platform-effect modeling. It is fast and accurate for cell-type proportion estimation.

**中文：** 用参考对空间 spot 做稳健分解，含双细胞检测与平台效应建模。细胞类型比例估计快速且准确。

### SpaGCN — *Nature Methods*, 2021
[doi:10.1038/s41592-021-01255-8](https://doi.org/10.1038/s41592-021-01255-8)

**EN:** A graph convolutional model that combines gene expression, spatial location, and histology to detect spatial domains. It shows the value of integrating image features with expression.

**中文：** 图卷积模型，结合基因表达、空间位置与组织学检测空间域。展示了整合图像特征与表达的价值。

### Squidpy — *Nature Methods*, 2022
[doi:10.1038/s41592-021-01358-2](https://doi.org/10.1038/s41592-021-01358-2)

**EN:** A toolkit for spatial omics analysis: neighborhood enrichment, spatial statistics, and image–expression integration. It provides the standard building blocks for spatial analysis in Python.

**中文：** 空间组学分析工具包：邻域富集、空间统计与图像–表达整合。提供 Python 空间分析的标准组件。

### totalVI — *Nature Methods*, 2021
[doi:10.1038/s41592-020-01050-x](https://doi.org/10.1038/s41592-020-01050-x)

**EN:** A joint probabilistic model for CITE-seq RNA and protein counts, handling background and missing modalities. It enables denoising, integration, and joint clustering of RNA + ADT.

**中文：** 面向 CITE-seq RNA 与蛋白计数的联合概率模型，处理背景与缺失模态。支持去噪、整合与 RNA+ADT 联合聚类。

### WNN — *Cell*, 2021
[doi:10.1016/j.cell.2021.04.048](https://doi.org/10.1016/j.cell.2021.04.048)

**EN:** Weighted nearest neighbors build a joint graph across modalities (RNA, ADT, ATAC), weighting each modality per cell. It is a simple, effective alternative to deep generative joint models.

**中文：** 加权最近邻跨模态（RNA、ADT、ATAC）构建联合图，按细胞为每个模态加权。是深度生成联合模型的简单有效替代。

### MOFA+ — *Genome Biology*, 2020
[doi:10.1186/s13059-020-02015-1](https://doi.org/10.1186/s13059-020-02015-1)

**EN:** A factor-analysis framework for multi-omics that learns shared and modality-specific latent factors with group-wise sparsity. It is interpretable and scales to large cohorts.

**中文：** 多组学因子分析框架，学习共享与模态特异潜在因子并做组稀疏。可解释且可扩展到大队列。

---

## 5. Benchmarks & critique / 基准与批评

### scIB — *Nature Methods*, 2022
[doi:10.1038/s41592-021-01336-8](https://doi.org/10.1038/s41592-021-01336-8)

**EN:** A benchmarking framework for single-cell integration covering 16 methods and multiple metrics (batch removal vs biological conservation). It exposed that no method wins everywhere and that evaluation choices matter as much as methods.

**中文：** 单细胞整合基准框架，覆盖 16 种方法与多指标（去批次 vs 生物保守）。揭示没有方法处处最优，评估选择与方法本身同样重要。

### Open Problems in Single-Cell Analysis — 2021
[openproblems.bio](https://openproblems.bio)

**EN:** A community platform with standardized tasks, datasets, and leaderboards for problems like integration, denoising, and label projection. It aims to make single-cell method comparison reproducible and fair.

**中文：** 社区平台，为整合、去噪、标签投影等问题提供标准化任务、数据集与排行榜。目标是使单细胞方法比较可复现且公平。

### Assessing zero-shot foundation models — *bioRxiv*, 2023
[doi:10.1101/2023.09.25.559342](https://doi.org/10.1101/2023.09.25.559342)

**EN:** Systematically evaluates zero-shot cell embeddings from single-cell foundation models against simple baselines across multiple tasks. It finds that zero-shot embeddings often fail to outperform task-specific or simple baselines, urging careful benchmarking and skepticism about claimed generality.

**中文：** 系统评估单细胞基础模型的零样本细胞嵌入在多项任务上相对简单基线的表现。发现零样本嵌入常无法超越任务专用或简单基线，呼吁谨慎基准与对"通用性"的怀疑。
