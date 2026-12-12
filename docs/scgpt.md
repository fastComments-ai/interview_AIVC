---
layout: default
title: scGPT
parent: Model Deep Dives
nav_order: 1
---

# scGPT 精读

**One-liner:** A generative transformer pretrained on tens of millions of single-cell profiles, using gene tokens and masked modeling to produce transferable cell and gene representations for annotation, integration, multi-omics, and perturbation tasks.
{: .fs-6 .fw-300 }

**一句话：** 在数千万单细胞图谱上预训练的生成式 Transformer，用基因 token 与掩码建模学习可迁移的细胞/基因表征，用于注释、整合、多组学与扰动任务。

---

## 1. Motivation / 动机

**EN:** Single-cell data is large but heterogeneous and mostly unlabeled. A foundation model could amortize learning across datasets, cell types, and assays, reducing the need for task-specific training. scGPT bets that a transformer over gene tokens can capture co-expression and regulatory structure.

**中文：** 单细胞数据量大但异质、多数无标签。基础模型可跨数据集、细胞类型与检测平台分摊学习，减少任务专用训练。scGPT 假设基因 token 上的 Transformer 能捕捉共表达与调控结构。

---

## 2. Architecture / 架构

- **Tokenization:** each cell is a sequence of gene tokens; expression values are binned/discretized into tokens (plus special tokens). / 每个细胞是基因 token 序列，表达值分箱为离散 token（另有特殊 token）。
- **Backbone:** transformer encoder with multi-head self-attention over gene tokens. / Transformer 编码器，对基因 token 做多头自注意力。
- **Objective:** masked gene expression modeling — mask a subset of gene tokens and predict them from context. / 掩码基因表达建模：遮住部分基因 token，用上下文预测。
- **Multi-omics:** modality-aware tokens allow RNA + ATAC (and others) in one model. / 模态感知 token 让 RNA 与 ATAC 等进入同一模型。

**Why binning?** / 为何分箱： transforms continuous counts into a classification-like target, stabilizing training and allowing a shared vocabulary — at the cost of losing magnitude resolution. / 把连续计数变成类分类目标，稳定训练并共享词表，代价是损失幅度分辨率。

---

## 3. Pretraining / 预训练

**EN:** Pretrained on a large corpus of human single-cell transcriptomes (tens of millions of cells) with masking. The model learns gene–gene context and cell-level representations without labels.

**中文：** 在数千万级人类单细胞转录组语料上做掩码预训练，无标签地学习基因–基因上下文与细胞级表征。

---

## 4. Downstream tasks / 下游任务

| Task | 做法 |
| --- | --- |
| Cell-type annotation | fine-tune / linear probe on cell embeddings |
| Integration | use learned embeddings + batch handling |
| Multi-omic integration | joint RNA+ATAC tokens |
| Perturbation prediction | fine-tune on perturbation datasets |
| Gene network inference | attention / embedding similarity |

---

## 5. Evaluation & critique / 评估与批评

**EN:**
- Reported gains are often modest versus tuned simple baselines.
- Benchmark leakage and batch artifacts can inflate results.
- Binning may discard quantitative signal important for perturbation effect size.
- Zero-shot transfer across tissues/assays remains fragile.

**中文：**
- 相对调好的简单基线，提升常有限。
- 基准泄漏与批次伪影会虚高结果。
- 分箱可能丢失对扰动效应量重要的定量信号。
- 跨组织/检测平台的零样本迁移仍脆弱。

> 面试要点：能说出"为什么基础模型可能打不过基线"比背指标更有价值。

---

## 6. Likely interview questions / 可能被问到

### Q. Why discretize expression instead of regression? / 为什么离散化而非回归？

**EN:** Discretization gives a stable classification objective and a shared token space across datasets, but loses resolution. Regression/continuous heads preserve magnitude but are harder to pretrain across heterogeneous protocols.

**中文：** 离散化提供稳定分类目标与跨数据集共享 token 空间，但损失分辨率。连续回归头保留幅度，但跨异质流程预训练更难。

### Q. How would you test whether scGPT learned biology vs batch? / 如何检验学到生物学而非批次？

**EN:** Held-out batches/donors, novel cell types, external datasets, ablation of pretraining, and checking whether embeddings recover known markers and perturbations. If gains vanish after batch correction or on external data, suspect artifact.

**中文：** 留出批次/供体、新细胞类型、外部数据集、预训练消融，并检查嵌入是否恢复已知标记与扰动。若批次校正后或外部数据上收益消失，应怀疑伪影。

### Q. Where would you use scGPT in production? / 生产环境如何使用？

**EN:** As an embedding generator for retrieval/annotation and as an initialization for fine-tuning, with versioning and drift monitoring — not as an unvalidated oracle. Always pair with task-specific baselines.

**中文：** 作为检索/注释的嵌入生成器与微调初始化，并做版本管理与漂移监控——而非未经验证的"神谕"。始终配合任务专用基线。
