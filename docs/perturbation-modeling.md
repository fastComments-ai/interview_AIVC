---
layout: default
title: Perturbation Modeling
parent: Question Bank
nav_order: 3
---

# Perturbation Modeling / 扰动建模

The core predictive task of many AIVC systems: given a perturbation, predict the cellular response.
{: .fs-5 .fw-300 }

> 速记建议：★ 为高频题；重点理解"因果 vs 预测"的区别。

---

## Warm-up / 热身

### ★ Q1. What is Perturb-seq? / 什么是 Perturb-seq？

**Answer (EN):** Perturb-seq couples pooled CRISPR perturbations with single-cell RNA-seq readout. Each cell receives a guide RNA, and its transcriptome plus guide identity are captured, so one experiment measures many perturbations at single-cell resolution. It reveals gene function and regulatory programs, but is costly and noisy, requiring careful guide assignment and controls.

**答案（中文）：** Perturb-seq 将混合 CRISPR 扰动与单细胞 RNA 测序读出结合。每个细胞导入向导 RNA，同时捕获其转录组与 guide 身份，一次实验可在单细胞分辨率测量多种扰动。它能揭示基因功能与调控程序，但昂贵且有噪声，需要细致的 guide 分配与对照。

### Q2. What is a perturbation response, formally? / 形式化地，什么是扰动响应？

**Answer (EN):** The change in a cell's expression or state distribution relative to matched controls after a perturbation, often summarized as an effect vector or a shift in latent space. Effects depend on cell type, dose, time, and genetic background, so a response is a function of context, not a single number.

**答案（中文）：** 扰动后细胞表达或状态分布相对匹配对照的变化，常表示为效应向量或潜空间位移。效应依赖细胞类型、剂量、时间和遗传背景，因此响应是上下文的函数，而非单一数值。

### ★ Q3. Why is perturbation prediction hard? / 为什么扰动预测很难？

**Answer (EN):** High-dimensional outputs, sparse and expensive interventions, combinatorial explosion of multi-gene perturbations, distribution shift across cell types and screens, and confounders. There are few replicates, and unseen perturbations/genes must be extrapolated — a fundamentally causal extrapolation problem.

**答案（中文）：** 输出维度高、干预稀疏且昂贵、多基因扰动组合爆炸、跨细胞类型与筛选的分布偏移，以及混杂因素。重复少，且必须外推到未见扰动/基因——本质是因果外推问题。

---

## Core / 核心

### ★ Q4. How does GEARS-style prediction work? / GEARS 类方法如何工作？

**Answer (EN):** It builds a gene–gene graph from prior knowledge (e.g., GO/pathway), embeds perturbations using the graph so related genes share information, and predicts response for unseen perturbations/combinations by propagating through the graph. Evaluation uses seen vs unseen perturbation and gene splits. Its strength is generalization via prior structure; its risk is reliance on incomplete or biased prior graphs.

**答案（中文）：** 它从先验知识（如 GO/通路）构建基因–基因图，用图嵌入扰动使相关基因共享信息，并通过图传播预测未见扰动/组合。评估用已见与未见扰动、基因划分。优点是借助先验结构泛化，风险是依赖不完整或有偏的先验图。

### ★ Q5. How do you evaluate a perturbation model fairly? / 如何公平评估扰动模型？

**Answer (EN):** Hold out perturbations *and* genes, match controls properly, stratify by effect size, and report multiple metrics (MSE, correlation, DE overlap, top-k recovery). Avoid leakage: the same perturbation or gene must not appear in training and test. Compare against simple baselines (mean shift, linear) — many deep models fail to beat them.

**答案（中文）：** 同时留出扰动*与*基因，正确匹配对照，按效应大小分层，并报告多种指标（MSE、相关性、差异表达重叠、top-k 召回）。避免泄漏：同一扰动或基因不能同时出现在训练与测试。与简单基线（均值位移、线性）比较——许多深度模型打不过它们。

### Q6. Causal vs correlational perturbation effects. / 扰动的因果与相关效应。

**Answer (EN):** Correlation captures co-variation; causality requires intervention or identification assumptions. CRISPR knockout approximates a do-operation, so under no-off-target and proper-control assumptions it supports causal claims about necessity. Distinguishing necessity from sufficiency needs rescue/add-back experiments.

**答案（中文）：** 相关只反映共变；因果需要干预或可识别假设。CRISPR 敲除近似 do 操作，在无脱靶且对照充分的假设下，可支持关于必要性的因果结论。区分必要性与充分性需要回补/拯救实验。

### Q7. Modeling combinatorial perturbations. / 建模组合扰动。

**Answer (EN):** Model interactions as additive plus epistatic terms in a latent space, use composition to generalize to unseen combinations, and exploit gene-graph priors. Data efficiency is the main challenge; seen/unseen combination splits reveal whether the model learned interactions or memorized.

**答案（中文）：** 在潜空间把交互建模为可加项加上位性项，用组合方式泛化到未见组合，并利用基因图先验。主要挑战是数据效率；已见/未见组合划分能揭示模型学到的是交互还是记忆。

### Q8. Handle batch and donor confounding in screens. / 处理筛选中的批次与供体混杂。

**Answer (EN):** Use paired controls, blocking by batch, mixed-effects models, pseudobulk per donor, and matching. Causal adjustment (e.g., including batch as covariate) reduces confounding, but over-adjustment can remove signal. Always report which controls were used.

**答案（中文）：** 使用配对对照、按批次区组、混合效应模型、按供体 pseudobulk 以及匹配。因果调整（如把批次作为协变量）可减少混杂，但过度调整会消除信号。始终报告所用对照。

---

## Deep / 深入

### ★ Q9. Test whether the model learned mechanism vs memorization. / 检验模型学到机制还是记忆。

**Answer (EN):** Evaluate on novel cell types, cross-dataset transfer, and genes/perturbations absent from training; ablate the prior graph; run counterfactual checks; and test whether predictions remain valid under new batches. Memorization shows as strong in-distribution but collapse out-of-distribution.

**答案（中文）：** 在未见细胞类型、跨数据集迁移、训练中不存在的基因/扰动上评估；消融先验图；做反事实检查；检验预测在新批次下是否仍成立。记忆表现为分布内强、分布外崩。

### Q10. What must a true "virtual cell" predict that current models cannot? / 真正"虚拟细胞"需要预测什么？

**Answer (EN):** Time-resolved dynamics, spatial context, multi-perturbation and dose responses, cross-species generalization, calibrated uncertainty, and mechanistic interpretability. Current models are largely static, single-perturbation, and correlational.

**答案（中文）：** 时间分辨的动态、空间上下文、多扰动与剂量响应、跨物种泛化、校准的不确定性以及机制可解释性。当前模型大多是静态、单扰动且相关的。

### Q11. Design an experiment to validate a perturbation model in the lab. / 设计实验在湿实验中验证扰动模型。

**Answer (EN):** Select high-confidence predictions spanning effect sizes, include positive/negative controls, run at the predicted cell type and dose, and pre-register the evaluation metric. Use replicate donors to assess reproducibility, and test both seen and unseen perturbations to distinguish interpolation from extrapolation.

**答案（中文）：** 选择覆盖不同效应量的高置信预测，包含阳性/阴性对照，在预测的细胞类型与剂量下进行，并预先注册评估指标。用重复供体评估可重复性，同时测试已见与未见扰动以区分内插与外推。

### Q12. Handle uncertainty in perturbation prediction. / 处理扰动预测中的不确定性。

**Answer (EN):** Use probabilistic outputs (ensembles, Bayesian/VAE/quantile models), report predictive intervals, and separate aleatoric from epistemic uncertainty. Calibrate on held-out perturbations. Downstream decisions should weigh uncertainty, especially for unseen perturbations where epistemic uncertainty is high.

**答案（中文）：** 使用概率输出（集成、贝叶斯/VAE/分位数模型），报告预测区间，区分偶然不确定性与认知不确定性。在留出扰动上校准。下游决策应权衡不确定性，尤其对认知不确定性高的未见扰动。

---

### Q13. Model dose–response. / 建模剂量–响应。

**Answer (EN):** Responses are often nonlinear in dose (saturation, toxicity); use parametric curves (Hill/logistic), monotonic constraints, or learned dose embeddings. Evaluate at multiple doses and extrapolate cautiously. Dose is a causal variable, so confounding with time/batch must be controlled.

**答案（中文）：** 响应常随剂量非线性（饱和、毒性）；可用参数曲线（Hill/逻辑）、单调约束或学习的剂量嵌入。在多个剂量评估并谨慎外推。剂量是因果变量，需控制与时间/批次的混杂。

### Q14. Time-course perturbation modeling. / 时间序列扰动建模。

**Answer (EN):** Model dynamics with ODEs, state-space models, or temporal transformers; account for asynchronous sampling and alignment. Predicting early→late transitions tests mechanism. Data are sparse; strong smoothing/dynamics priors help but can hide biology.

**答案（中文）：** 用 ODE、状态空间模型或时间 Transformer 建模动态；处理异步采样与对齐。预测早期→晚期转变可检验机制。数据稀疏；强平滑/动力学先验有帮助但可能掩盖生物学。

### Q15. Cross-species generalization. / 跨物种泛化。

**Answer (EN):** Align genes via orthologs, use shared embeddings, and evaluate on held-out species. Biological differences (cell types, pathways) can dominate, so report species-specific failure modes. Transfer is plausible for core programs, weak for species-specific ones.

**答案（中文）：** 用同源基因对齐、共享嵌入，并在留出物种上评估。生物学差异（细胞类型、通路）可能占主导，应报告物种特有的失效模式。核心程序迁移可行，物种特异程序较弱。

### Q16. Off-target effects and controls in CRISPR screens. / CRISPR 筛选中的脱靶与对照。

**Answer (EN):** Use non-targeting guides and safe-harbor controls, multiple guides per gene, and evaluate guide-level concordance. Off-targets inflate false positives; computational off-target scoring and validation (e.g., rescue) are needed.

**答案（中文）：** 使用非靶向 guide 与安全港对照、每基因多个 guide，并评估 guide 间一致性。脱靶会增加假阳性；需计算脱靶打分并做验证（如回补）。

### ★ Q17. Benchmark leakage specific to perturbation. / 扰动基准中的泄漏。

**Answer (EN):** The same perturbation, gene, or cell line appearing in train/test leaks. Also leakage via shared controls or preprocessing fit on all data. Use perturbation- and gene-disjoint splits, fit preprocessing on train only, and report split construction.

**答案（中文）：** 同一扰动、基因或细胞系同时出现在训练/测试即泄漏。共享对照或在全量数据上拟合预处理也会泄漏。使用扰动与基因不相交的划分，预处理只在训练集拟合，并报告划分方式。

## Quick recall / 速记卡

| 概念 | 一句话 |
| --- | --- |
| Perturb-seq | CRISPR + scRNA-seq 读出 |
| GEARS | 基因图先验做外推 |
| 公平评估 | 留出扰动*与*基因，防泄漏 |
| 因果 | 干预≈do，非相关 |
| 组合扰动 | 可加 + 上位性 |
| 虚拟细胞 | 动态、空间、校准、机制 |
