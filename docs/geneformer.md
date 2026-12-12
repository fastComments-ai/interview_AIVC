---
layout: default
title: Geneformer
parent: Model Deep Dives
nav_order: 2
---

# Geneformer 精读

**One-liner:** A BERT-style transformer pretrained on ~30M single-cell transcriptomes using **rank-value gene ordering**, learning a context-aware gene/cell representation for transfer learning and in-silico perturbation.
{: .fs-6 .fw-300 }

**一句话：** 基于约 3000 万单细胞转录组、用**基因表达排序（rank-value）**编码的 BERT 式 Transformer，学习上下文感知的基因/细胞表征，用于迁移学习与计算机模拟扰动。

---

## 1. Motivation / 动机

**EN:** Gene expression is high-dimensional and sparse; raw values vary by protocol. By ranking genes within each cell and treating the top genes as a "sentence", Geneformer learns relative (not absolute) expression context, which is more portable across datasets.

**中文：** 基因表达高维稀疏且随流程变化。把每个细胞内的基因按表达排序、将高表达基因当作"句子"，Geneformer 学到相对（而非绝对）表达上下文，更易跨数据集迁移。

---

## 2. Tokenization: rank-value encoding / 排序值编码

**EN:** For each cell, genes are sorted by expression and encoded by rank (e.g., top-k genes), so the model sees *which genes are highly expressed together* rather than exact counts. This improves cross-protocol robustness but discards magnitude.

**中文：** 每个细胞按表达排序，用排名编码（如 top-k 基因），模型看到的是*哪些基因共同高表达*而非精确计数。跨流程更稳健，但丢失幅度信息。

---

## 3. Architecture & pretraining / 架构与预训练

- **Backbone:** BERT-style transformer encoder, self-attention over gene tokens. / BERT 式编码器，对基因 token 自注意力。
- **Corpus:** Genecorpus-30M (~30M human single-cell transcriptomes). / 约 3000 万人类单细胞转录组。
- **Objective:** masked gene prediction (mask ~15% of tokens, predict from context). / 掩码基因预测（遮约 15% token，用上下文预测）。
- **Output:** contextual gene embeddings and cell embeddings. / 上下文基因嵌入与细胞嵌入。

---

## 4. Transfer learning & applications / 迁移学习与应用

| Application | 做法 |
| --- | --- |
| Cell-type annotation | fine-tune classifier on cell embeddings |
| Chromatin dynamics | fine-tune on chromatin data |
| Network/dosage sensitivity | in-silico gene deletion/overexpression by rank shift |
| Gene–gene attention | interpret attention maps |

**In-silico perturbation / 计算机模拟扰动:** shift a gene's rank in the input to simulate knockout/overexpression, then observe embedding changes. / 调整输入中某基因的排名以模拟敲除/过表达，观察嵌入变化。

> ⚠️ In-silico perturbation is a **hypothesis generator**, not causal evidence; validate in wet lab.

---

## 5. Evaluation & critique / 评估与批评

**EN:**
- Rank encoding loses effect-size information — problematic for dose/perturbation magnitude.
- Pretraining corpus biases (tissue, assay) propagate.
- Zero-shot performance can be weak; fine-tuning is often required.
- Benchmark leakage and weak baselines affect reported gains.

**中文：**
- 排序编码丢失效应量信息——对剂量/扰动幅度不利。
- 预训练语料偏差（组织、平台）会传播。
- 零样本表现可能较弱，常需微调。
- 基准泄漏与弱基线影响报告的提升。

---

## 6. Likely interview questions / 可能被问到

### Q. Rank encoding vs value encoding — trade-offs? / 排序编码与数值编码的权衡？

**EN:** Rank encoding is protocol-robust and captures relative ordering, but loses magnitude and is sensitive to ties/noise. Value encoding keeps magnitude but is more dataset-specific. Choice depends on task: relative state comparison vs quantitative effect.

**中文：** 排序编码跨流程稳健、捕捉相对顺序，但丢失幅度且对并列/噪声敏感。数值编码保留幅度但更依赖数据集。选择取决于任务：相对状态比较还是定量效应。

### Q. How does Geneformer do in-silico perturbation? / Geneformer 如何做模拟扰动？

**EN:** It shifts the rank of a target gene in the input token sequence, then measures changes in cell embeddings/attention. This approximates knockout/overexpression but is correlational and must be validated experimentally.

**中文：** 在输入 token 序列中调整目标基因的排名，再测量细胞嵌入/注意力的变化。这近似敲除/过表达，但仍是相关性，需实验验证。

### Q. When would you choose Geneformer over scGPT? / 何时选 Geneformer 而非 scGPT？

**EN:** When cross-protocol robustness and relative expression context matter more than absolute magnitude (e.g., annotation across assays), and when the 30M corpus is relevant. For quantitative perturbation effect sizes, prefer value-aware models.

**中文：** 当跨流程稳健性与相对表达上下文比绝对幅度更重要（如跨平台注释），且 30M 语料相关时。对定量扰动效应量，优先数值感知模型。
