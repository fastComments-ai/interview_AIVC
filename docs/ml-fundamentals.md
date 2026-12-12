---
layout: default
title: ML Fundamentals
parent: Question Bank
nav_order: 1
---

# ML Fundamentals / 机器学习基础

Core machine-learning questions that recur across AIVC and AI-for-Science interviews. Each question has a full answer in **English** and **中文** for recitation.
{: .fs-5 .fw-300 }

> 速记建议：先看问题自答，再对照中英文答案。打 ★ 的为高频题。

---

## Warm-up / 热身

### ★ Q1. Explain the attention mechanism. / 解释注意力机制。

**Answer (EN):** Attention computes a weighted sum of values, where weights come from similarity between a query and each key. In scaled dot-product attention we compute `softmax(QKᵀ / √d) V`. The `√d` scaling keeps logits from growing with dimension, stabilizing gradients. Multi-head attention runs several attention operations in parallel in different subspaces, then concatenates, so the model can attend to multiple relationships at once. Cost is `O(n²)` in sequence length.

**答案（中文）：** 注意力是对 value 的加权求和，权重来自 query 与每个 key 的相似度。缩放点积注意力计算 `softmax(QKᵀ / √d) V`；除以 `√d` 防止点积随维度增大而过大，稳定梯度。多头注意力在多个子空间并行做注意力再拼接，使模型能同时关注多种关系。计算复杂度随序列长度呈 `O(n²)`。

### ★ Q2. Bias–variance trade-off. / 偏差–方差权衡。

**Answer (EN):** Bias is error from overly simple assumptions; variance is error from sensitivity to training data. High bias → underfitting; high variance → overfitting. Increasing capacity lowers bias but raises variance. We manage it with regularization, more data, cross-validation, and ensembling. In biology data (small n, large p) variance dominates, so regularization and held-out validation matter.

**答案（中文）：** 偏差来自模型假设过简，方差来自对训练数据过于敏感。高偏差导致欠拟合，高方差导致过拟合。增大容量会降偏差但升方差。可用正则化、更多数据、交叉验证和集成来控制。生物数据通常样本少、维度高，方差占主导，因此正则化和留出验证尤其重要。

### Q3. Supervised, unsupervised, self-supervised, contrastive. / 监督、无监督、自监督与对比学习。

**Answer (EN):** Supervised learning uses labels; unsupervised finds structure without labels (clustering, PCA); self-supervised creates a pretext task from the data itself (masked modeling, next-token prediction); contrastive learning is a self-supervised approach that pulls positive pairs together and pushes negatives apart using InfoNCE. Omics data is mostly unlabeled, so SSL and contrastive methods are attractive.

**答案（中文）：** 监督学习使用标签；无监督在无标签下发现结构（聚类、PCA）；自监督从数据本身构造预训练任务（掩码建模、下一词预测）；对比学习是自监督的一种，用 InfoNCE 拉近正样本对、推远负样本。组学数据大多无标签，因此自监督与对比方法更有吸引力。

### Q4. What is regularization? / 什么是正则化？

**Answer (EN):** Regularization adds a penalty or constraint to reduce overfitting: L1 (sparsity), L2 (weight decay), dropout, early stopping, data augmentation, and architectural constraints. In high-dimensional biology, L1/elastic-net are common for feature selection across genes.

**答案（中文）：** 正则化通过惩罚项或约束减少过拟合：L1（稀疏）、L2（权重衰减）、dropout、早停、数据增强、结构约束。在高维生物数据中，L1/弹性网常用于基因特征选择。

---

## Core / 核心

### ★ Q5. Compare masked language modeling and autoregressive modeling. / 比较掩码语言模型与自回归模型。

**Answer (EN):** Masked modeling (BERT-style) predicts masked tokens using bidirectional context and yields strong representations but is not a natural generator. Autoregressive modeling (GPT-style) predicts the next token from left context, supports generation and likelihoods, but only uses one direction. For gene/cell data, work uses both: masked gene modeling for embeddings, autoregressive for generation; masking ratio and tokenization strongly affect results.

**答案（中文）：** 掩码建模（BERT 式）用双向上下文预测被掩码的 token，表征强但不擅长生成；自回归（GPT 式）用左侧上下文预测下一个 token，可生成并可算似然，但只利用单向信息。基因/细胞数据两者都有使用：掩码基因建模做表征，自回归做生成；掩码比例与分词方式对效果影响很大。

### ★ Q6. How do diffusion models work? / 扩散模型如何工作？

**Answer (EN):** A forward process gradually adds noise to data; a reverse process learns to denoise step by step, trained via score matching or a noise-prediction objective. Sampling starts from noise and iterates the learned reverse steps. They are popular for molecules/cells because they model complex distributions, support conditioning (e.g., desired properties), and offer stable training versus GANs, at the cost of slow sampling.

**答案（中文）：** 前向过程逐步给数据加噪；反向过程学习逐步去噪，通过分数匹配或噪声预测目标训练。采样从噪声出发迭代反向步骤。它在分子/细胞生成中流行，因为能建模复杂分布、支持条件生成（如目标性质），且比 GAN 训练更稳定，代价是采样慢。

### Q7. Evaluation when labels are scarce. / 标签稀缺时如何评估。

**Answer (EN):** Use held-out splits by donor/batch rather than random splits to avoid leakage; evaluate with a linear probe or few-shot fine-tuning; report AUPRC, calibration, and effect sizes, not just accuracy. For imbalanced biology tasks, accuracy misleads. Always compare against strong simple baselines.

**答案（中文）：** 按供体/批次留出划分而非随机划分以免泄漏；用线性探针或少样本微调评估；报告 AUPRC、校准和效应量，而非只看准确率。生物任务类别不平衡，准确率会误导。务必与强而简单的基线比较。

### Q8. Detect and handle distribution shift. / 检测与处理分布偏移。

**Answer (EN):** Identify covariate or label shift; use domain adaptation, importance weighting, and OOD detection; validate on held-out batches/assays; and monitor drift in deployment with statistical tests on inputs and predictions. For biological models, assay, donor, and protocol shifts are the main risks.

**答案（中文）：** 区分协变量偏移与标签偏移；使用域适应、重要性加权、OOD 检测；在留出批次/检测平台上验证；部署时用输入与预测的统计检验监控漂移。生物模型的主要风险来自检测平台、供体和实验流程的变化。

### Q9. Class imbalance strategies. / 类别不平衡策略。

**Answer (EN):** Use resampling, class weights, focal loss, threshold tuning, and metrics robust to imbalance (AUPRC, F1, MCC). For rare cell types, stratified splits and per-class reporting are essential; avoid optimizing raw accuracy.

**答案（中文）：** 采用重采样、类别权重、focal loss、阈值调优，以及抗不平衡的指标（AUPRC、F1、MCC）。对稀有细胞类型，分层划分与按类报告至关重要；不要只优化原始准确率。

### Q10. What is calibration and why does it matter? / 什么是校准，为什么重要？

**Answer (EN):** Calibration means predicted probabilities match observed frequencies (e.g., among 80%-confidence predictions, ~80% are correct). It matters for decision-making and uncertainty in biology. Fix with temperature scaling or isotonic regression; measure with reliability diagrams, ECE, and Brier score.

**答案（中文）：** 校准指预测概率与真实频率一致（如置信度 80% 的预测中约 80% 正确）。它对生物决策与不确定性至关重要。可用温度缩放或等渗回归修正；用可靠性图、ECE 和 Brier 分数衡量。

---

## Deep / 深入

### ★ Q11. What breaks when you scale on biological data? / 生物数据上规模扩展会遇到什么？

**Answer (EN):** Data heterogeneity, tokenization mismatch, limited high-quality labels, long-tail expression, and batch artifacts get amplified. Compute may not be the bottleneck — data quality and diversity are. Benchmarks can saturate or be gamed by leakage, so scaling gains may not transfer to real perturbation prediction.

**答案（中文）：** 数据异质性、分词不匹配、高质量标签有限、表达长尾以及批次伪影都会被放大。算力未必是瓶颈，数据质量与多样性才是。基准可能饱和或被泄漏"刷分"，规模收益未必迁移到真实扰动预测。

### Q12. Why can strong benchmark scores fail in practice? / 为什么基准高分在实战中会失效？

**Answer (EN):** Shortcut learning, batch confounding, non-causal features, benchmark protocol overfitting, poor calibration, and evaluation leakage. A model may learn the dataset's artifacts rather than biology. Robustness checks include held-out batches, novel cell types, and external datasets.

**答案（中文）：** 捷径学习、批次混杂、非因果特征、过拟合基准协议、校准差以及评估泄漏。模型可能学到数据集伪影而非生物学。稳健性检验包括留出批次、新细胞类型和外部数据集。

### Q13. Causal vs correlational signals. / 因果与相关信号。

**Answer (EN):** Correlation reflects co-variation; causation requires intervention or identification assumptions. CRISPR knockouts act as do-operations, enabling causal claims under assumptions (no off-target, proper controls). Tools: graphical models, do-calculus, instrumental variables, difference-in-differences. Prediction of perturbation response is a causal task, not merely regression.

**答案（中文）：** 相关只是共变；因果需要干预或可识别性假设。CRISPR 敲除相当于 do 操作，在无脱靶、对照充分等假设下支持因果结论。工具包括图模型、do 演算、工具变量、双重差分。扰动响应预测本质是因果任务，而不只是回归。

### ★ Q14. Cross-validation pitfalls in omics. / 组学中的交叉验证陷阱。

**Answer (EN):** Random splits leak information across cells from the same donor/batch, inflating performance. Use group-aware CV (leave-one-donor-out, leave-one-batch-out), avoid preprocessing leakage (fit normalization/scaling only on training folds), and keep test sets untouched until final evaluation.

**答案（中文）：** 随机划分会让同一供体/批次的细胞信息泄漏，虚高表现。应使用分组交叉验证（留一供体、留一批次），避免预处理泄漏（归一化/标准化只在训练折上拟合），并保持测试集到最终评估前不动。

---

### Q15. Transformers vs CNNs for omics data. / Transformer 与 CNN 在组学中的取舍。

**Answer (EN):** Transformers model long-range interactions via attention and scale with data but are compute-hungry and need tokenization. CNNs encode local motifs and are efficient for sequence/imaging but have limited receptive field. For gene expression, attention can capture co-expression across genes; for imaging, CNNs or vision transformers are standard. Often a hybrid or a simple linear model wins on small data.

**答案（中文）：** Transformer 用注意力建模长程交互、随数据扩展但计算昂贵且需分词；CNN 编码局部模式、对序列/成像高效但感受野有限。基因表达中注意力可捕捉跨基因共表达；成像中常用 CNN 或视觉 Transformer。小数据上混合模型或简单线性模型常更优。

### ★ Q16. Explain the InfoNCE / contrastive objective. / 解释 InfoNCE 对比目标。

**Answer (EN):** InfoNCE treats contrastive learning as classification: for an anchor, the positive pair should have high similarity relative to many negatives, optimized with a softmax cross-entropy over similarity scores (temperature-scaled). It maximizes a lower bound on mutual information. Quality of negatives and augmentation defines what invariances are learned.

**答案（中文）：** InfoNCE 把对比学习视为分类：对锚点，正样本相对众多负样本应有更高相似度，用温度缩放的相似度做 softmax 交叉熵优化。它最大化互信息的下界。负样本与增强方式决定了学到的不变性。

### Q17. Handling missing data in omics. / 组学中的缺失值处理。

**Answer (EN):** Distinguish missing-at-random from informative missingness (e.g., dropout, assay limits). Options: drop features/cells, model-based imputation (kNN, MICE, autoencoders), or mask-aware losses. Imputation can bias downstream tests; prefer methods that propagate uncertainty and validate on held-out data.

**答案（中文）：** 区分随机缺失与有信息缺失（如 dropout、检测下限）。可选：删除特征/细胞、基于模型的插补（kNN、MICE、自编码器），或掩码感知损失。插补会使下游检验有偏；优先能传播不确定性的方法，并在留出数据上验证。

### Q18. Multi-task learning trade-offs. / 多任务学习的权衡。

**Answer (EN):** Sharing representations improves data efficiency and regularization when tasks are related, but unrelated or imbalanced tasks cause negative transfer. Use task weighting, gradient surgery, or separate heads; validate each task and watch for one task dominating.

**答案（中文）：** 任务相关时共享表征可提升数据效率与正则；任务无关或不平衡会导致负迁移。可用任务加权、梯度手术或独立头；逐任务验证并防止某一任务主导。

### Q19. Batch norm vs layer norm. / BatchNorm 与 LayerNorm。

**Answer (EN):** BatchNorm normalizes across the batch per feature, helping optimization but depending on batch statistics and struggling with small/variable batches. LayerNorm normalizes per sample across features, suited to sequences and transformers, and works with any batch size. For single-cell batch sizes and distribution shift, LayerNorm is often safer.

**答案（中文）：** BatchNorm 按特征在批次维归一化，利于优化但依赖批次统计，小/变动批次下不稳。LayerNorm 按样本在特征维归一化，适合序列与 Transformer，任意批次可用。单细胞批次与分布偏移下，LayerNorm 通常更稳。

### Q20. Active learning and data selection. / 主动学习与数据选择。

**Answer (EN):** Select the most informative samples (uncertainty, diversity, or expected error reduction) to label, reducing cost. In biology, labeling is expensive and batches are structured, so combine uncertainty with diversity and batch-aware sampling; validate that selection doesn't amplify bias.

**答案（中文）：** 选择信息量最大的样本（不确定性、多样性或期望误差下降）进行标注以降低成本。生物中标注昂贵且批次有结构，应结合不确定性与多样性并做批次感知采样；验证选择不会放大偏差。

## Quick recall / 速记卡

| 概念 | 一句话 |
| --- | --- |
| Attention | `softmax(QKᵀ/√d)V`，多头并行 |
| Bias–variance | 简单→高偏差，复杂→高方差 |
| Diffusion | 加噪→学去噪→从噪声采样 |
| SSL | 自造任务，无需标签 |
| Calibration | 概率=频率 |
| Leakage | 同供体/批次不能跨划分 |
