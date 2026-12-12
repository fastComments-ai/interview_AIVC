---
layout: default
title: Foundation Models for Biology
parent: Question Bank
nav_order: 5
---

# Foundation Models for Biology / 生物基础模型

Questions on large pretrained models (scGPT, Geneformer, scFoundation, and successors) and the science of building them.
{: .fs-5 .fw-300 }

---

## Warm-up / 热身

### ★ Q1. What makes a model a "foundation model"? / 什么使它成为"基础模型"？

**Answer (EN):** Large-scale pretraining on broad data, transfer to many downstream tasks via fine-tuning or prompting, and general-purpose representations. Key properties: scale, breadth, and adaptability — not just size.

**答案（中文）：** 在广泛数据上大规模预训练，可通过微调或提示迁移到众多下游任务，并具备通用表征。关键属性是规模、广度与适应性——不只是参数多。

### ★ Q2. How are cells or genes tokenized? / 细胞或基因如何分词？

**Answer (EN):** Genes become a vocabulary indexed by gene ID or rank; expression can be binned into discrete tokens or kept continuous. A cell is a sequence/set of gene tokens. Tokenization choices (vocabulary size, binning, rank vs value) strongly affect what the model can learn and generalize to.

**答案（中文）：** 基因按基因 ID 或排序构成词表；表达可离散分箱或保持连续。细胞是基因 token 的序列/集合。分词选择（词表大小、分箱、排序 vs 数值）显著影响模型能学到什么以及泛化能力。

### ★ Q3. Pretraining objectives for single-cell data. / 单细胞数据的预训练目标。

**Answer (EN):** Masked gene/cell modeling, contrastive learning, autoregressive prediction, denoising, and multi-task objectives (annotation, perturbation). Each biases the representation: masked modeling for embeddings, autoregressive for generation.

**答案（中文）：** 掩码基因/细胞建模、对比学习、自回归预测、去噪以及多任务目标（注释、扰动）。各目标塑造不同表征：掩码建模偏表征，自回归偏生成。

---

## Core / 核心

### ★ Q4. Compare scGPT and Geneformer. / 比较 scGPT 与 Geneformer。

**Answer (EN):** Both are transformers over gene tokens pretrained on large cell corpora. scGPT emphasizes generative/multi-omic pretraining with masked modeling; Geneformer uses rank-based gene ordering and a large corpus for transfer learning. Differences include tokenization, corpus, and objectives. Critiques note weak baselines and leakage in evaluations.

**答案（中文）：** 两者都是在大规模细胞语料上预训练的基因 token Transformer。scGPT 强调掩码建模的生成式/多组学预训练；Geneformer 用基于排序的基因序列与大规模语料做迁移学习。差异在分词、语料与目标。批评指出评估基线弱且存在泄漏。

### Q5. Evaluate a cell foundation model. / 评估细胞基础模型。

**Answer (EN):** Use linear probe and fine-tuning on downstream tasks (annotation, integration, perturbation), held-out datasets/batches, and strong simple baselines. Check for leakage and report ablations. A model should beat baselines *and* transfer out-of-distribution.

**答案（中文）：** 在下游任务（注释、整合、扰动）上用线性探针与微调，采用留出数据集/批次，并与强而简单的基线比较。检查泄漏并报告消融。模型应既胜过基线，又能分布外迁移。

### ★ Q6. Why do critics say single-cell foundation models underperform simple baselines? / 为何批评者称单细胞基础模型不如简单基线？

**Answer (EN):** Weak/untuned baselines, data leakage, batch artifacts dominating signal, insufficient scale/diversity, task mismatch, and benchmark design. Reported gains may not survive rigorous held-out evaluation. This motivates careful benchmarking.

**答案（中文）：** 基线弱或未调优、数据泄漏、批次伪影主导信号、规模/多样性不足、任务不匹配以及基准设计问题。报告的提升可能在严格留出评估下消失。这促使我们谨慎做基准测试。

### Q7. Scaling laws for biological foundation models. / 生物基础模型的缩放规律。

**Answer (EN):** Gains depend on both parameters and data; biological data has a quality/diversity ceiling, so more compute yields diminishing returns. Tokenization changes effective scale. Unlike language, data may not be the bottleneck but *labeled/interventional* data is scarce.

**答案（中文）：** 收益取决于参数与数据；生物数据存在质量/多样性上限，因此增加算力收益递减。分词改变有效规模。与语言不同，瓶颈可能不是数据量，而是*有标签/干预*数据稀缺。

### Q8. Role of prior biological knowledge (pathways, GRNs). / 先验生物知识（通路、GRN）的作用。

**Answer (EN):** Priors act as inductive bias or regularization (graph structure, pathway constraints), improving data efficiency and interpretability. Risks: outdated or incomplete knowledge, and difficulty attributing gains. Always ablate to justify the prior.

**答案（中文）：** 先验作为归纳偏置或正则（图结构、通路约束），提升数据效率与可解释性。风险：知识过时或不完整，且难以归因收益。务必消融以证明先验的必要性。

---

## Deep / 深入

### ★ Q9. Pretrain a model that generalizes to unseen perturbations. / 预训练可泛化到未见扰动的模型。

**Answer (EN):** Use perturbation-aware objectives, multi-task learning across screens, augmentation with interventions, invariance to batch, and mechanism priors (gene graphs). Evaluate on unseen perturbations/genes and novel cell types. Purely observational pretraining tends to learn correlations, not interventions.

**答案（中文）：** 使用扰动感知目标、跨筛选多任务学习、干预增强、批次不变性以及机制先验（基因图）。在未见扰动/基因与新细胞类型上评估。纯观察性预训练倾向学到相关而非干预。

### Q10. Interpretability of cell foundation models. / 细胞基础模型的可解释性。

**Answer (EN):** Use attention analysis, probing classifiers, saliency/attribution, and gene-set enrichment on learned embeddings. Interpretability is essential for trust in biology; beware that attention ≠ explanation and validate with perturbations.

**答案（中文）：** 用注意力分析、探针分类器、显著性/归因，以及对嵌入做基因集富集。可解释性对生物学的信任至关重要；注意注意力≠解释，并用扰动实验验证。

### Q11. Productionize a cell foundation model. / 将细胞基础模型产品化。

**Answer (EN):** Offer an embedding service with versioning, monitor drift, manage latency/cost via batching and caching, maintain fine-tuning pipelines, and ensure reproducibility/governance. Plan for model updates that change embeddings.

**答案（中文）：** 提供带版本管理的嵌入服务，监控漂移，通过批处理与缓存管理延迟/成本，维护微调流水线，并确保可复现与治理。为会改变嵌入的模型更新做好规划。

### Q12. What would make an AIVC "scientific" rather than just predictive? / 什么使 AIVC 具有"科学性"而非仅预测性？

**Answer (EN):** Testable mechanistic claims, causal interventions, calibrated uncertainty, out-of-distribution generalization, and falsifiable predictions validated in wet lab. A scientific model explains *why*, not only *what*.

**答案（中文）：** 可检验的机制主张、因果干预、校准的不确定性、分布外泛化，以及在湿实验中验证的可证伪预测。科学模型解释*为什么*，而不仅是*是什么*。

---

### Q13. Zero-shot vs fine-tuning. / 零样本与微调。

**Answer (EN):** Zero-shot uses embeddings/prompts without task labels; fine-tuning adapts weights (full or LoRA) and usually wins when labels exist but risks overfitting small data. Prefer linear probes for evaluation fairness, and LoRA for cheap adaptation.

**答案（中文）：** 零样本用嵌入/提示、不需任务标签；微调（全量或 LoRA）在有标签时通常更好，但小数据易过拟合。评估公平性优先用线性探针；低成本适配用 LoRA。

### Q14. Data contamination and memorization. / 数据污染与记忆。

**Answer (EN):** Foundation models may memorize training cells/genes, inflating benchmark scores. Detect via nearest-neighbor leakage, canary examples, and held-out datasets collected after training. Report contamination checks; prefer temporally/externally held-out data.

**答案（中文）：** 基础模型可能记住训练细胞/基因，虚高基准分数。用最近邻泄漏、金丝雀样本与训练后收集的留出数据检测。报告污染检查；优先时间/外部留出数据。

### Q15. Evaluate gene embeddings. / 评估基因嵌入。

**Answer (EN):** Test on gene-gene relationship tasks (co-expression, pathway membership), perturbation prediction, and cross-species orthologs. Compare to expression-based baselines. Good cell embeddings don't guarantee good gene embeddings.

**答案（中文）：** 在基因–基因关系任务（共表达、通路归属）、扰动预测与跨物种同源基因上测试。与基于表达的基线比较。好的细胞嵌入不代表好的基因嵌入。

### Q16. Compute-efficient adaptation (LoRA, adapters). / 计算高效的适配（LoRA、adapter）。

**Answer (EN):** LoRA learns low-rank weight updates; adapters insert small trainable modules; both cut memory and enable many task variants from one base model. Evaluate whether they match full fine-tuning on your task.

**答案（中文）：** LoRA 学习低秩权重更新；adapter 插入小型可训练模块；两者都降低显存并支持一个基座多任务变体。评估其在你任务上是否接近全量微调。

### Q17. Privacy, consent, and ethics. / 隐私、知情同意与伦理。

**Answer (EN):** Human-derived omics data needs consent, de-identification, and access controls; models can leak training data. Follow governance (IRB, GDPR/HIPAA), document data provenance, and test membership inference. Ethics is not optional in biomedical foundation models.

**答案（中文）：** 人类来源组学数据需知情同意、去标识化与访问控制；模型可能泄漏训练数据。遵循治理（IRB、GDPR/HIPAA），记录数据来源，并做成员推断测试。生物医学基础模型中伦理不可省略。

## Quick recall / 速记卡

| 概念 | 一句话 |
| --- | --- |
| 分词 | 基因词表 + 表达分箱/连续 |
| 预训练 | 掩码/对比/自回归/去噪 |
| scGPT vs Geneformer | 目标与语料不同 |
| 批评 | 基线弱、泄漏、伪影 |
| 缩放 | 数据质量设上限 |
| 科学性 | 因果 + 可证伪 + 校准 |
