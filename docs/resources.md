---
layout: default
title: Resources
nav_order: 3
---

# Resources / 资源

Curated papers, datasets, benchmarks, and tools for AIVC preparation. Links point to public sources; verify versions before citing.
{: .fs-5 .fw-300 }

> 使用建议：先读"综述/视角"建立框架，再按主题钻研方法论文，最后用数据集与基准动手复现。

---

## 1. Reviews & perspectives / 综述与视角

| 资源 | 说明 |
| --- | --- |
| **The AI Virtual Cell** (virtual-cell perspective papers, 2024–2026) | AIVC 的愿景、任务定义与挑战 |
| **Foundation models for single-cell biology** (reviews) | 单细胞基础模型的综述与分类 |
| **Deep learning for single-cell analysis** (reviews) | 单细胞深度学习方法总览 |
| **AI for Science** (Nature/Science perspectives) | AI4Science 的整体范式 |

> 综述能帮你建立"问题地图"；面试中能说出领域的主要挑战，比背细节更加分。

---

## 2. Foundation models / 基础模型

| 模型 | 链接 | 说明 |
| --- | --- | --- |
| **scGPT** | github.com/bowang-lab/scGPT | 单细胞多组学生成式 Transformer |
| **Geneformer** | huggingface.co/ctheodoris/Geneformer | 基于基因网络的迁移学习 |
| **scFoundation** | github.com/biomap-research/scFoundation | 大规模单细胞基础模型 |
| **scBERT** | github.com/TencentAILabHealthcare/scBERT | 基因表达 BERT 式预训练 |
| **GeneCompass** | github.com/xCompassDB/GeneCompass | 融合先验知识的基因基础模型 |
| **CellPLM** | github.com/OmicsML/CellPLM | 细胞级预训练语言模型 |
| **UCE** | github.com/snap-stanford/UCE | 通用细胞嵌入，跨物种 |
| **scPRINT** | github.com/cantinilab/scPRINT | 基于基因网络的大规模预训练 |
| **Cell2Sentence** | github.com/vandijklab/cell2sentence | 把细胞转成"句子"用 LLM |
| **scMulan** | (paper/code) | 多任务单细胞基础模型 |

---

## 3. Perturbation & causal / 扰动与因果

| 方法 | 链接 | 说明 |
| --- | --- | --- |
| **GEARS** | github.com/snap-stanford/GEARS | 基因图先验预测扰动响应 |
| **scGen** | github.com/theislab/scgen | 潜空间扰动与跨条件预测 |
| **CPA** | github.com/facebookresearch/CPA | 组合扰动自编码器 |
| **chemCPA** | github.com/theislab/chemCPA | 化学扰动 + 组合 |
| **Perturb-seq** (Replogle et al.) | (paper/data) | CRISPR + scRNA-seq 筛选 |
| **scPerturb** | scperturb.org | 统一化的扰动数据集 |

---

## 4. Integration & batch correction / 整合与批次校正

| 方法 | 链接 | 说明 |
| --- | --- | --- |
| **Harmony** | github.com/immunogenomics/harmony | 快速嵌入整合 |
| **scVI / scANVI** | scvi-tools.org | 概率 VAE 整合与标签迁移 |
| **totalVI** | scvi-tools.org | 多模态（RNA+蛋白）整合 |
| **Seurat CCA/RPCA** | satijalab.org/seurat | 经典跨数据集整合 |
| **scArches** | scarches.readthedocs.io | 参考映射与增量整合 |
| **BBKNN** | github.com/Teichlab/bbknn | 图批次校正 |
| **scIB** | scib.readthedocs.io | 整合基准与指标 |

---

## 5. Spatial & multimodal / 空间与多模态

| 方法 | 链接 | 说明 |
| --- | --- | --- |
| **cell2location** | github.com/BayraktarLab/cell2location | 空间反卷积 |
| **RCTD (spacexr)** | github.com/dmcable/spacexr | 稳健细胞类型分解 |
| **Tangram** | github.com/broadinstitute/Tangram | 空间与单细胞对齐 |
| **SpaGCN** | github.com/jianhuupenn/SpaGCN | 空间域识别 |
| **GraphST** | github.com/JinmiaoChenLab/GraphST | 图神经网络空间聚类 |
| **Squidpy** | squidpy.readthedocs.io | 空间分析工具箱 |
| **SpatialDE** | github.com/Teichlab/SpatialDE | 空间可变基因 |
| **GLUE** | github.com/gao-lab/GLUE | 多组学图变分整合 |
| **MOFA+** | biofam.github.io/MOFA2 | 多组学因子分析 |
| **MultiVI** | scvi-tools.org | 多模态变分整合 |

---

## 6. Trajectory & dynamics / 轨迹与动态

| 方法 | 链接 | 说明 |
| --- | --- | --- |
| **Monocle3** | cole-trapnell-lab.github.io/monocle3 | 轨迹推断 |
| **Slingshot** | Bioconductor | 谱系轨迹 |
| **PAGA** | scanpy | 图抽象轨迹 |
| **scVelo** | scvelo.readthedocs.io | RNA 速率 |
| **CellRank** | cellrank.readthedocs.io | 命运与状态转移 |
| **Dynamo** | github.com/dynamo-vision/dynamo-release | 动力学建模 |

---

## 7. Annotation / 注释

| 方法 | 链接 | 说明 |
| --- | --- | --- |
| **SingleR** | Bioconductor | 参考相关注释 |
| **CellTypist** | celltypist.org | 自动免疫细胞注释 |
| **scType** | github.com/IanevskiAleksandr/sc-type | 标记基因打分 |
| **Azimuth** | satijalab.org/azimuth | 参考映射注释 |

---

## 8. Datasets / 数据集

| 数据集 | 链接 | 说明 |
| --- | --- | --- |
| **Human Cell Atlas** | humancellatlas.org | 人类细胞参考图谱 |
| **CELLxGENE** | cellxgene.cziscience.com | 策展单细胞数据集 |
| **Tabula Sapiens / Muris** | tabula-sapiens-portal.ds.czbiohub.org | 多器官参考图谱 |
| **GTEx** | gtexportal.org | 组织表达与 eQTL |
| **ARCHS4** | maayanlab.cloud/archs4 | 大规模统一 RNA-seq |
| **Replogle Perturb-seq** | (paper/data) | 全基因组扰动筛选 |
| **Norman / Adamson / Datlinger** | scPerturb | 经典扰动数据集 |
| **Open Problems datasets** | openproblems.bio | 基准任务数据 |

---

## 9. Benchmarks / 基准

| 基准 | 说明 |
| --- | --- |
| **Open Problems in Single-Cell Analysis** | 整合、注释、标签投影等任务 |
| **scIB** | 整合方法的系统基准 |
| **scPerturb** | 扰动预测的统一评估 |
| **CellBench** | 单细胞流程基准 |
| **Perturbation leaderboards** | seen/unseen 划分评估 |

---

## 10. Tools & infrastructure / 工具与基础设施

| 工具 | 说明 |
| --- | --- |
| **Scanpy** | Python 单细胞分析生态 |
| **Seurat** | R 单细胞分析生态 |
| **scvi-tools** | 概率模型与整合 |
| **AnnData / MuData** | 数据容器 |
| **Squidpy** | 空间分析 |
| **CellRanger / STARsolo** | 原始数据处理 |
| **Snakemake / Nextflow** | 流程编排 |
| **scverse** | 开源单细胞生态 |

---

## 11. Venues & communities / 会议与社区

- **ML venues:** NeurIPS, ICML, ICLR, AAAI, KDD
- **Bio/comp-bio venues:** Nature Methods, Nature Biotechnology, Cell Systems, Genome Biology, RECOMB, ISMB
- **Preprints:** bioRxiv, arXiv (q-bio, cs.LG)
- **Communities:** Human Cell Atlas, CZI (Chan Zuckerberg Initiative), scverse, Bioconductor

---

## 12. Suggested reading path / 推荐阅读路径

1. **AIVC / virtual-cell** perspective papers (2024–2026) — 建立框架
2. **scGPT + Geneformer** — 对比主张与批评
3. **GEARS + Perturb-seq** — 理解预测任务
4. **Harmony / scVI** — 打好流水线基础
5. **Benchmark / critique papers** — 认识评估陷阱
6. 动手复现一个小任务（注释或整合），再读进阶方法

> ⚠️ 链接与结论会变化；引用前务必核对原始来源。发现失效链接请提交 PR。
