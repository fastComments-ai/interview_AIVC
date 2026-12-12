---
layout: default
title: Model Deep Dives
nav_order: 3
has_children: true
permalink: /docs/model-deep-dives
---

# Model Deep Dives / 模型精读

Paper-level summaries of the models that come up most in AIVC interviews. Each page covers **architecture → pretraining → evaluation → strengths/limits → likely interview questions**, in English and 中文.
{: .fs-5 .fw-300 }

## Models

| Model | 类型 | Why it matters |
| --- | --- | --- |
| [scGPT](scgpt.html) | 生成式单细胞 Transformer | 多组学基础模型的代表 |
| [Geneformer](geneformer.html) | 基因网络迁移学习 | 排序式分词与大规模语料 |
| [GEARS](gears.html) | 扰动响应预测 | 基因图先验做外推 |

## Comparison matrix / 对比矩阵

| | **scGPT** | **Geneformer** | **GEARS** |
| --- | --- | --- | --- |
| **Year / 年份** | 2024 | 2023 | 2024 |
| **Type / 类型** | 生成式基础模型 | 迁移学习基础模型 | 扰动响应预测模型 |
| **Data / 数据** | 数千万单细胞（多组学） | ~30M 单细胞转录组 | 扰动筛选数据 + 先验基因图 |
| **Tokenization / 分词** | 基因 token + 表达分箱 | 表达排序（rank-value） | 基因图嵌入 + 扰动嵌入 |
| **Objective / 目标** | 掩码表达建模 | 掩码基因预测 | 图传播回归扰动响应 |
| **Strength / 优势** | 多任务、多组学统一 | 跨流程稳健、可解释排序 | 显式外推到未见扰动/组合 |
| **Limit / 局限** | 分箱丢幅度、提升有限 | 丢效应量、零样本弱 | 依赖先验图、静态 |
| **Best for / 适合** | 注释、整合、多组学 | 跨平台注释、模拟扰动 | 组合扰动、机制假设 |

> 一句话选择：**注释/整合**看 scGPT，**跨平台稳健**看 Geneformer，**扰动外推**看 GEARS。三者都需强基线、去泄漏与外部验证。

