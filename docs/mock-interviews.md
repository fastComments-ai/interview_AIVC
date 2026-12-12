---
layout: default
title: Mock Interviews
nav_order: 5
---

# Mock Interviews / 模拟面试

Timed practice sets built from the [Question Bank](question-bank.html). Cover the answer, then self-grade with the rubric.
{: .fs-5 .fw-300 }

> 用法：先计时作答（可写要点），再对照答案自评。**说出口**比默读更接近真实面试。

---

## Set A — Warm-up (20 min) / 热身

| # | Question | Topic |
| --- | --- | --- |
| 1 | Explain the attention mechanism | ML |
| 2 | Why normalize scRNA-seq counts? | Single-cell |
| 3 | What is Perturb-seq? | Perturbation |
| 4 | Name the major modalities | Multimodal |
| 5 | What makes a foundation model? | Foundation |
| 6 | What does distributed training require? | Systems |

**Target:** 2–3 min per question, crisp definitions, one trade-off each.

---

## Set B — Core technical (45 min) / 核心技术

| # | Question | Topic |
| --- | --- | --- |
| 1 | Compare Harmony, scVI, Seurat CCA | Single-cell |
| 2 | Evaluate a perturbation model fairly | Perturbation |
| 3 | Fuse imaging and transcriptomics | Multimodal |
| 4 | Compare scGPT and Geneformer | Foundation |
| 5 | Serve embeddings for millions of cells | Systems |
| 6 | Calibration and why it matters | ML |

**Target:** 5–7 min each. State assumptions, then method, then failure modes.

---

## Set C — Research depth (60 min) / 研究深度

| # | Question | Topic |
| --- | --- | --- |
| 1 | Critique an AIVC paper | Research |
| 2 | Design an experiment to test mechanism vs memorization | Perturbation |
| 3 | Build a transferable representation across assays | Single-cell |
| 4 | Pretrain for unseen perturbations | Foundation |
| 5 | Detect technical artifact as biology | Single-cell |
| 6 | Present a negative result | Research |

**Target:** 8–10 min each. Show scientific taste and falsifiability.

---

## Set D — Full loop simulation (90 min) / 全流程模拟

1. **Intro (5 min)** — 2-minute self-intro + why AIVC.
2. **ML depth (20 min)** — Set A questions 1, 5 + Set B 6.
3. **Domain (25 min)** — Set B 1, 2, 3.
4. **Research (25 min)** — Set C 1, 2.
5. **Behavioral (15 min)** — STAR stories + ambiguity.

---

## Self-grading rubric / 自评标准

| 维度 | 1 分 | 3 分 | 5 分 |
| --- | --- | --- | --- |
| 正确性 | 概念错误 | 基本正确 | 准确且边界清晰 |
| 权衡 | 只说结论 | 提到一两点 | 系统比较取舍 |
| 因果 | 混淆相关 | 有意识区分 | 明确干预与假设 |
| 表达 | 术语堆砌 | 能讲清 | 类比+结构清晰 |
| 深度 | 停在表面 | 触及失效模式 | 提出开放问题 |

> 总分 ≥ 22/25 视为强通过；重点补 1–2 分项。

---

## Weak-spot drill / 弱项强化

1. 记录每次答不好的题号。
2. 24 小时后**不看答案**重答。
3. 一周后再测一次，形成间隔复习。
4. 把反复出错的题写进个人速记卡。
