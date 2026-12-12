---
layout: default
title: Glossary
nav_order: 10
---

# Glossary / 术语表

English ↔ 中文 quick reference for AIVC interviews. Definitions are intentionally short — follow the links in the [Question Bank](question-bank.html) for depth.
{: .fs-5 .fw-300 }

> 面试技巧：先用一句话定义，再补一个例子或权衡，最后说明它在 AIVC 中的位置。

---

## Core concepts / 核心概念

| Term | 中文 | 一句话解释 |
| --- | --- | --- |
| **AIVC** | AI 虚拟细胞 | Using AI models to simulate, predict, and perturb cellular states in silico. / 用 AI 在计算机中模拟、预测与扰动细胞状态。 |
| **Virtual cell** | 虚拟细胞 | A computational model that predicts how a cell responds to perturbations. / 预测细胞如何响应扰动的计算模型。 |
| **Perturbation** | 扰动 | An intervention (genetic, chemical, environmental) that changes cell state. / 改变细胞状态的干预（遗传、化学、环境）。 |
| **Counterfactual** | 反事实 | "What would the cell look like under a perturbation that didn't happen?" / "若发生未实际发生的扰动，细胞会怎样？" |
| **Digital twin** | 数字孪生 | A model mirroring a real system for simulation and hypothesis testing. / 镜像真实系统以做模拟与假设检验的模型。 |
| **In silico** | 计算机模拟 | Experimentation inside a model rather than in wet lab. / 在模型中而非湿实验中做实验。 |

---

## Data & assays / 数据与检测

| Term | 中文 | 一句话解释 |
| --- | --- | --- |
| **scRNA-seq** | 单细胞转录组测序 | Measures gene expression per cell. / 测量每个细胞的基因表达。 |
| **Perturb-seq** | 扰动测序 | Pooled CRISPR + scRNA-seq linking guide to transcriptome. / 混合 CRISPR + 单细胞测序，关联 guide 与转录组。 |
| **CRISPR** | 基因编辑 | Programmable gene knockout/activation/repression. / 可编程的基因敲除/激活/抑制。 |
| **sgRNA / guide** | 单向导 RNA | RNA directing Cas to a target gene. / 引导 Cas 到目标基因的 RNA。 |
| **UMI** | 唯一分子标识 | Barcode counting original mRNA molecules, reducing PCR bias. / 标记原始 mRNA 分子，减少 PCR 偏差。 |
| **CITE-seq** | 蛋白+转录组 | Simultaneous RNA and surface-protein measurement via ADT. / 通过 ADT 同时测 RNA 与表面蛋白。 |
| **ADT** | 抗体衍生标签 | Antibody-conjugated barcode for protein quantification. / 抗体偶联条码，用于蛋白定量。 |
| **ATAC-seq** | 染色质可及性测序 | Measures open chromatin regions. / 测量开放染色质区域。 |
| **Multiome** | 多组学 | Joint RNA + ATAC (or more) from the same cell. / 同一细胞同时测 RNA + ATAC 等。 |
| **Spatial transcriptomics** | 空间转录组 | Expression with spatial coordinates. / 带空间坐标的表达测量。 |
| **Visium** | Visium | Spot-based spatial platform (multi-cell spots). / 基于 spot 的空间平台（多细胞 spot）。 |
| **MERFISH** | MERFISH | Single-cell/subcellular spatial imaging with a gene panel. / 单细胞/亚细胞分辨率、基因面板式空间成像。 |
| **Xenium** | Xenium | High-plex in situ spatial platform. / 高多重原位空间平台。 |
| **scPerturb** | 扰动数据整合 | Harmonized perturbation datasets and metrics. / 统一的扰动数据集与指标。 |

---

## Preprocessing & single-cell / 预处理与单细胞

| Term | 中文 | 一句话解释 |
| --- | --- | --- |
| **QC** | 质控 | Filter low-quality cells/genes (mito, doublets). / 过滤低质量细胞/基因（线粒体、双细胞）。 |
| **Doublet** | 双细胞 | Two cells captured in one droplet. / 一个液滴捕获了两个细胞。 |
| **Normalization** | 归一化 | Remove depth differences (CPM, scran). / 消除测序深度差异（CPM、scran）。 |
| **HVG** | 高变基因 | Genes with high variance, used as features. / 方差高的基因，用作特征。 |
| **Pseudobulk** | 伪批量 | Aggregate counts per sample for donor-level tests. / 按样本聚合计数做供体级检验。 |
| **Batch effect** | 批次效应 | Technical variation across donors/protocols. / 跨供体/流程的技术变异。 |
| **Integration** | 整合 | Align datasets while preserving biology (Harmony, scVI). / 对齐数据集并保留生物学（Harmony、scVI）。 |
| **Imputation** | 插补 | Estimate missing/dropout expression. / 估计缺失/丢失的表达。 |
| **Dropout** | 丢失 | A gene detected as zero due to sampling. / 因采样导致的零表达。 |
| **Zero-inflation** | 零膨胀 | Excess zeros modeled as a mixture. / 用混合模型刻画过多零值。 |
| **Pseudotime** | 伪时间 | Inferred progression order along a trajectory. / 沿轨迹推断的进展顺序。 |
| **RNA velocity** | RNA 速率 | Spliced/unspliced ratio indicates state direction. / 剪接/未剪接比例指示状态方向。 |
| **Trajectory** | 轨迹 | Continuous path of cell-state transitions. / 细胞状态转变的连续路径。 |

---

## ML & models / 机器学习与模型

| Term | 中文 | 一句话解释 |
| --- | --- | --- |
| **Transformer** | Transformer | Attention-based architecture over token sequences. / 基于注意力的 token 序列架构。 |
| **Attention** | 注意力 | Weighted aggregation via query–key similarity. / 通过 query–key 相似度加权聚合。 |
| **Tokenization** | 分词 | Mapping genes/values to discrete tokens. / 把基因/数值映射为离散 token。 |
| **Masked modeling** | 掩码建模 | Predict masked tokens from context (BERT-style). / 从上下文预测被遮 token（BERT 式）。 |
| **Foundation model** | 基础模型 | Large pretrained model transferable to many tasks. / 可迁移到多任务的大规模预训练模型。 |
| **Zero-shot** | 零样本 | Apply without task-specific training. / 不做任务训练直接应用。 |
| **Fine-tuning** | 微调 | Adapt pretrained weights to a task. / 将预训练权重适配到任务。 |
| **Linear probe** | 线性探针 | Train only a linear head to evaluate representations. / 只训练线性头以评估表征。 |
| **LoRA** | 低秩适配 | Low-rank weight updates for cheap fine-tuning. / 低秩权重更新，低成本微调。 |
| **Contrastive learning** | 对比学习 | Pull positives together, push negatives apart. / 拉近正样本、推远负样本。 |
| **InfoNCE** | InfoNCE | Contrastive softmax objective; MI lower bound. / 对比 softmax 目标；互信息下界。 |
| **VAE** | 变分自编码器 | Latent-variable generative model. / 潜变量生成模型。 |
| **Diffusion model** | 扩散模型 | Learn to denoise; generate by iterative sampling. / 学去噪；迭代采样生成。 |
| **GNN** | 图神经网络 | Neural network over graph structure. / 在图结构上的神经网络。 |
| **Calibration** | 校准 | Predicted probability matches observed frequency. / 预测概率匹配真实频率。 |
| **OOD** | 分布外 | Data unlike training distribution. / 与训练分布不同的数据。 |
| **Leakage** | 泄漏 | Test information contaminates training/eval. / 测试信息污染训练/评估。 |
| **Ablation** | 消融 | Remove a component to test its contribution. / 移除组件以检验其贡献。 |

---

## Evaluation & causal / 评估与因果

| Term | 中文 | 一句话解释 |
| --- | --- | --- |
| **MSE** | 均方误差 | Average squared prediction error. / 预测误差平方的平均。 |
| **Pearson / Spearman** | 皮尔逊/斯皮尔曼相关 | Linear / rank correlation. / 线性/秩相关。 |
| **AUC** | 曲线下面积 | Ranking quality for classification. / 分类的排序质量。 |
| **ECE** | 期望校准误差 | Average calibration gap. / 平均校准偏差。 |
| **Benchmark** | 基准 | Standard task + data + metric for comparison. / 对比用的标准任务+数据+指标。 |
| **Held-out split** | 留出划分 | Data never used in training/tuning. / 从未用于训练/调参的数据。 |
| **Causal inference** | 因果推断 | Estimating effects of interventions. / 估计干预效应。 |
| **Confounder** | 混杂因素 | Variable affecting both treatment and outcome. / 同时影响处理与结果的变量。 |
| **Do-calculus** | do 演算 | Formal rules for interventional distributions. / 干预分布的形式化规则。 |
| **Counterfactual prediction** | 反事实预测 | Predict outcome under an alternative intervention. / 预测替代干预下的结果。 |
| **Epistasis** | 上位性 | Non-additive interaction between genes. / 基因间非加性交互。 |
| **Dose–response** | 剂量–响应 | How effect changes with dose. / 效应随剂量如何变化。 |
| **Necessity vs sufficiency** | 必要性与充分性 | Knockout tests necessity; rescue/overexpression tests sufficiency. / 敲除检验必要性；回补/过表达检验充分性。 |
