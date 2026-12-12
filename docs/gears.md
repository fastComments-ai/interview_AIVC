---
layout: default
title: GEARS
parent: Model Deep Dives
nav_order: 3
---

# GEARS 精读

**One-liner:** A perturbation-response model that uses a **gene–gene graph from prior knowledge** plus perturbation embeddings to predict transcriptional outcomes for unseen single and combinatorial perturbations.
{: .fs-6 .fw-300 }

**一句话：** 利用**先验知识构建的基因–基因图**与扰动嵌入，预测未见单扰动与组合扰动的转录响应。

---

## 1. Problem setup / 问题设定

**EN:** Given a perturbation (e.g., CRISPR knockout) and a cell context, predict the post-perturbation expression profile. GEARS focuses on generalizing to perturbations and combinations not seen in training — an extrapolation problem.

**中文：** 给定扰动（如 CRISPR 敲除）与细胞上下文，预测扰动后的表达谱。GEARS 关注泛化到训练中未见的扰动与组合——即外推问题。

---

## 2. Method / 方法

1. **Prior graph / 先验图:** build a gene–gene graph from GO/pathway databases; edges encode functional relatedness. / 从 GO/通路数据库构建基因–基因图，边表示功能相关。
2. **Perturbation embedding / 扰动嵌入:** represent each perturbation (gene) via graph embeddings, so related genes share information. / 用图嵌入表示扰动基因，使相关基因共享信息。
3. **Graph propagation / 图传播:** predict effects on unperturbed genes by propagating through the graph, conditioned on the perturbation embedding and cell state. / 以扰动嵌入与细胞状态为条件，通过图传播预测未扰动基因的效应。
4. **Combinations / 组合:** compose perturbation embeddings to generalize to unseen multi-gene perturbations. / 组合扰动嵌入以泛化到未见多基因扰动。

---

## 3. Evaluation protocol / 评估协议

**EN:** Critical splits: **seen vs unseen perturbations** and **seen vs unseen genes**. A fair evaluation holds out both, matches controls, and reports MSE/correlation plus DE overlap. Leakage (same perturbation/gene in train and test) inflates scores.

**中文：** 关键划分：**已见/未见扰动**与**已见/未见基因**。公平评估需同时留出两者、匹配对照，并报告 MSE/相关性及差异表达重叠。泄漏（同一扰动/基因出现在训练与测试）会虚高分数。

| Split | 含义 |
| --- | --- |
| seen perturbation | 训练中出现过的扰动 |
| unseen perturbation | 新扰动（需外推） |
| unseen gene | 未参与训练的基因 |

---

## 4. Strengths & limitations / 优点与局限

**EN:**
- **+** Explicitly targets generalization via prior structure; handles combinations; interpretable graph.
- **−** Depends on incomplete/biased prior graphs; static (no time); single-cell-type; effect sizes can be smoothed; benchmark leakage risk.

**中文：**
- **+** 通过先验结构显式追求泛化；支持组合；图可解释。
- **−** 依赖不完整/有偏的先验图；静态（无时间）；单一细胞类型；效应量可能被平滑；存在基准泄漏风险。

---

## 5. Likely interview questions / 可能被问到

### Q. Why use a gene graph rather than a pure MLP? / 为何用基因图而非纯 MLP？

**EN:** The graph injects biological structure so related genes share statistical strength, enabling prediction for genes/perturbations with little data. A pure MLP treats genes independently and cannot extrapolate as well — but a bad graph can hurt more than help.

**中文：** 图注入生物结构，使相关基因共享统计强度，从而在数据少时预测基因/扰动。纯 MLP 把基因视为独立，外推较差——但错误的图可能弊大于利。

### Q. How would you detect whether GEARS memorized vs generalized? / 如何判断 GEARS 是记忆还是泛化？

**EN:** Evaluate on truly unseen perturbations and genes, use novel cell types/datasets, ablate the graph, and check performance by effect size. Memorization shows high in-distribution and collapse on unseen splits.

**中文：** 在真正未见的扰动与基因上评估，使用新细胞类型/数据集，消融图，并按效应量分层看表现。记忆表现为分布内高、未见划分上崩。

### Q. What would you improve? / 你会如何改进？

**EN:** Add time/dose, model combinatorial interactions explicitly (epistasis), calibrate uncertainty, and validate top predictions in wet lab. Replace static priors with learned/updated graphs and test cross-dataset transfer.

**中文：** 加入时间/剂量，显式建模组合交互（上位性），校准不确定性，并在湿实验验证高置信预测。用可学习/可更新的图替代静态先验，并测试跨数据集迁移。
