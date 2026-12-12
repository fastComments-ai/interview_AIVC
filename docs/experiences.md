---
layout: default
title: Experiences
nav_order: 6
---

# Experiences / 面试机经

Anonymized, recalled interview loops for AIVC-related roles. Use these to understand **format, depth, and pacing**, not to memorize answers.
{: .fs-5 .fw-300 }

> ⚠️ 所有内容均为候选人回忆，可能不完整或有偏差；不包含任何公司机密或可识别个人信息。

---

## Sample loop / 示例流程

A typical AIVC interview loop (varies by team):

| 轮次 | 形式 | 重点 |
| --- | --- | --- |
| 1. Screen | 30 min | 背景、动机、一个项目深挖 |
| 2. ML coding | 45–60 min | 实现/调试一个小模型或数据处理 |
| 3. ML depth | 60 min | 基础 + 场景设计（见题库） |
| 4. Domain | 60 min | 单细胞/扰动/空间，论文讨论 |
| 5. Research | 60 min | 设计实验、批判一篇论文 |
| 6. Behavioral | 30–45 min | 协作、模糊性、影响力 |

### 示例题（来自真实回忆，已匿名）

**Q: 给你一个 Perturb-seq 数据集，如何判断模型学到的是机制还是记忆？**

**EN:** Evaluate on held-out perturbations and genes, novel cell types, and cross-dataset transfer; ablate prior graphs; run counterfactual checks; test under new batches. Memorization shows strong in-distribution but collapses OOD.

**中文：** 在留出扰动与基因、新细胞类型、跨数据集上评估；消融先验图；做反事实检查；在新批次下测试。记忆表现为分布内强、分布外崩。

**Q: 为什么单细胞基础模型有时打不过简单基线？**

**EN:** Weak baselines, leakage, batch artifacts dominating signal, insufficient scale/diversity, and benchmark design. Always compare against tuned simple baselines with held-out batches.

**中文：** 基线弱、泄漏、批次伪影主导信号、规模/多样性不足以及基准设计。务必用留出批次与调好的简单基线比较。

---

## What interviewers look for / 考察点

- **Reasoning over recall** — 能说清权衡，而非背数字。
- **Causal awareness** — 区分相关与干预。
- **Evaluation rigor** — 防泄漏、强基线、校准。
- **Communication** — 能把复杂问题讲给非专家。
- **Scientific taste** — 知道什么问题值得做。

---

## Share your experience / 分享你的机经

提交 PR 到 `experiences/` 目录，使用以下模板（务必匿名）：

```markdown
## 岗位 / Role
（例如：AIVC Research Engineer，匿名公司）

## 流程 / Loop
- 轮次、时长、形式

## 题目 / Questions
- Q1 ...
- Q2 ...

## 感受 / Takeaways
- 难度、重点、建议
```

> 不要包含：公司机密、面试官姓名、可识别个人信息、未公开数据。
