---
layout: default
title: Resources
nav_order: 3
---

# Resources / 资源

Curated papers, datasets, benchmarks, and tools for AIVC preparation. All entries link to public sources; verify versions before citing.
{: .fs-5 .fw-300 }

> 使用建议：先读"综述/视角"建立框架，再按主题钻研方法论文，最后用数据集与基准动手复现。

---

## 1. Reviews & perspectives / 综述与视角

| 资源 | 说明 |
| --- | --- |
| [The AI Virtual Cell — perspective papers (2024–2026)](https://www.google.com/search?q=AI+virtual+cell+perspective) | AIVC 的愿景、任务定义与挑战 |
| [Foundation models for single-cell biology (review)](https://www.google.com/search?q=foundation+models+single-cell+review) | 单细胞基础模型的综述与分类 |
| [Deep learning for single-cell analysis (review)](https://www.google.com/search?q=deep+learning+single-cell+analysis+review) | 单细胞深度学习方法总览 |
| [AI for Science perspectives](https://www.nature.com/subjects/machine-learning) | AI4Science 的整体范式 |

---

## 2. Foundation models / 基础模型

| 模型 | 链接 | 说明 |
| --- | --- | --- |
| **scGPT** | [GitHub](https://github.com/bowang-lab/scGPT) | 单细胞多组学生成式 Transformer |
| **Geneformer** | [HuggingFace](https://huggingface.co/ctheodoris/Geneformer) | 基于基因网络的迁移学习 |
| **scFoundation** | [GitHub](https://github.com/biomap-research/scFoundation) | 大规模单细胞基础模型 |
| **scBERT** | [GitHub](https://github.com/TencentAILabHealthcare/scBERT) | 基因表达 BERT 式预训练 |
| **GeneCompass** | [GitHub](https://github.com/xCompassDB/GeneCompass) | 融合先验知识的基因基础模型 |
| **CellPLM** | [GitHub](https://github.com/OmicsML/CellPLM) | 细胞级预训练语言模型 |
| **UCE** | [GitHub](https://github.com/snap-stanford/UCE) | 通用细胞嵌入，跨物种 |
| **scPRINT** | [GitHub](https://github.com/cantinilab/scPRINT) | 基于基因网络的大规模预训练 |
| **Cell2Sentence** | [GitHub](https://github.com/vandijklab/cell2sentence) | 把细胞转成"句子"用 LLM |

---

## 3. Perturbation & causal / 扰动与因果

| 方法 | 链接 | 说明 |
| --- | --- | --- |
| **GEARS** | [GitHub](https://github.com/snap-stanford/GEARS) | 基因图先验预测扰动响应 |
| **scGen** | [GitHub](https://github.com/theislab/scgen) | 潜空间扰动与跨条件预测 |
| **CPA** | [GitHub](https://github.com/facebookresearch/CPA) | 组合扰动自编码器 |
| **chemCPA** | [GitHub](https://github.com/theislab/chemCPA) | 化学扰动 + 组合 |
| **scPerturb** | [scperturb.org](https://scperturb.org) | 统一化的扰动数据集 |
| **Perturb-seq (Replogle)** | [Nature 2022](https://www.nature.com/articles/s41586-022-05250-7) | 全基因组 CRISPR + scRNA-seq |

---

## 4. Integration & batch correction / 整合与批次校正

| 方法 | 链接 | 说明 |
| --- | --- | --- |
| **Harmony** | [GitHub](https://github.com/immunogenomics/harmony) | 快速嵌入整合 |
| **scVI / scANVI** | [scvi-tools](https://scvi-tools.org) | 概率 VAE 整合与标签迁移 |
| **totalVI** | [scvi-tools](https://scvi-tools.org) | 多模态（RNA+蛋白）整合 |
| **Seurat** | [satijalab.org](https://satijalab.org/seurat) | 经典跨数据集整合 |
| **scArches** | [Docs](https://scarches.readthedocs.io) | 参考映射与增量整合 |
| **BBKNN** | [GitHub](https://github.com/Teichlab/bbknn) | 图批次校正 |
| **scIB** | [Docs](https://scib.readthedocs.io) | 整合基准与指标 |

---

## 5. Spatial & multimodal / 空间与多模态

| 方法 | 链接 | 说明 |
| --- | --- | --- |
| **cell2location** | [GitHub](https://github.com/BayraktarLab/cell2location) | 空间反卷积 |
| **RCTD (spacexr)** | [GitHub](https://github.com/dmcable/spacexr) | 稳健细胞类型分解 |
| **Tangram** | [GitHub](https://github.com/broadinstitute/Tangram) | 空间与单细胞对齐 |
| **SpaGCN** | [GitHub](https://github.com/jianhuupenn/SpaGCN) | 空间域识别 |
| **GraphST** | [GitHub](https://github.com/JinmiaoChenLab/GraphST) | 图神经网络空间聚类 |
| **Squidpy** | [Docs](https://squidpy.readthedocs.io) | 空间分析工具箱 |
| **SpatialDE** | [GitHub](https://github.com/Teichlab/SpatialDE) | 空间可变基因 |
| **GLUE** | [GitHub](https://github.com/gao-lab/GLUE) | 多组学图变分整合 |
| **MOFA+** | [Docs](https://biofam.github.io/MOFA2) | 多组学因子分析 |
| **MultiVI** | [scvi-tools](https://scvi-tools.org) | 多模态变分整合 |

---

## 6. Trajectory & dynamics / 轨迹与动态

| 方法 | 链接 | 说明 |
| --- | --- | --- |
| **Monocle3** | [Docs](https://cole-trapnell-lab.github.io/monocle3) | 轨迹推断 |
| **Slingshot** | [Bioconductor](https://bioconductor.org/packages/slingshot) | 谱系轨迹 |
| **PAGA** | [Scanpy Docs](https://scanpy.readthedocs.io) | 图抽象轨迹 |
| **scVelo** | [Docs](https://scvelo.readthedocs.io) | RNA 速率 |
| **CellRank** | [Docs](https://cellrank.readthedocs.io) | 命运与状态转移 |
| **Dynamo** | [GitHub](https://github.com/dynamo-vision/dynamo-release) | 动力学建模 |

---

## 7. Annotation / 注释

| 方法 | 链接 | 说明 |
| --- | --- | --- |
| **SingleR** | [Bioconductor](https://bioconductor.org/packages/SingleR) | 参考相关注释 |
| **CellTypist** | [celltypist.org](https://www.celltypist.org) | 自动免疫细胞注释 |
| **scType** | [GitHub](https://github.com/IanevskiAleksandr/sc-type) | 标记基因打分 |
| **Azimuth** | [satijalab.org](https://satijalab.org/azimuth) | 参考映射注释 |

---

## 8. Datasets / 数据集

| 数据集 | 链接 | 说明 |
| --- | --- | --- |
| **Human Cell Atlas** | [humancellatlas.org](https://www.humancellatlas.org) | 人类细胞参考图谱 |
| **CELLxGENE** | [cellxgene.cziscience.com](https://cellxgene.cziscience.com) | 策展单细胞数据集 |
| **Tabula Sapiens** | [Portal](https://tabula-sapiens-portal.ds.czbiohub.org) | 多器官参考图谱 |
| **GTEx** | [gtexportal.org](https://gtexportal.org) | 组织表达与 eQTL |
| **ARCHS4** | [maayanlab.cloud/archs4](https://maayanlab.cloud/archs4) | 大规模统一 RNA-seq |
| **Open Problems datasets** | [openproblems.bio](https://openproblems.bio) | 基准任务数据 |
| **scPerturb datasets** | [scperturb.org](https://scperturb.org) | 统一扰动数据 |

---

## 9. Benchmarks / 基准

| 基准 | 链接 | 说明 |
| --- | --- | --- |
| **Open Problems in Single-Cell Analysis** | [openproblems.bio](https://openproblems.bio) | 整合、注释、标签投影 |
| **scIB** | [Docs](https://scib.readthedocs.io) | 整合方法系统基准 |
| **scPerturb** | [scperturb.org](https://scperturb.org) | 扰动预测统一评估 |
| **CellBench** | [Bioconductor](https://bioconductor.org/packages/CellBench) | 单细胞流程基准 |

---

## 10. Tools & infrastructure / 工具与基础设施

| 工具 | 链接 | 说明 |
| --- | --- | --- |
| **Scanpy** | [Docs](https://scanpy.readthedocs.io) | Python 单细胞分析生态 |
| **Seurat** | [satijalab.org](https://satijalab.org/seurat) | R 单细胞分析生态 |
| **scvi-tools** | [scvi-tools.org](https://scvi-tools.org) | 概率模型与整合 |
| **AnnData** | [Docs](https://anndata.readthedocs.io) | 数据容器 |
| **MuData** | [Docs](https://mudata.readthedocs.io) | 多模态数据容器 |
| **Squidpy** | [Docs](https://squidpy.readthedocs.io) | 空间分析 |
| **STARsolo** | [GitHub](https://github.com/alexdobin/STAR) | 原始数据处理 |
| **Snakemake** | [Docs](https://snakemake.readthedocs.io) | 流程编排 |
| **Nextflow** | [nextflow.io](https://www.nextflow.io) | 流程编排 |
| **scverse** | [scverse.org](https://scverse.org) | 开源单细胞生态 |

---

## 11. Venues, preprints & communities / 会议、预印本与社区

- **ML venues:** [NeurIPS](https://neurips.cc), [ICML](https://icml.cc), [ICLR](https://iclr.cc), [KDD](https://kdd.org)
- **Bio venues:** [Nature Methods](https://www.nature.com/nmeth), [Nature Biotechnology](https://www.nature.com/nbt), [Cell Systems](https://www.cell.com/cell-systems), [Genome Biology](https://genomebiology.biomedcentral.com)
- **Preprints:** [bioRxiv](https://www.biorxiv.org), [arXiv q-bio](https://arxiv.org/archive/q-bio)
- **Communities:** [Human Cell Atlas](https://www.humancellatlas.org), [CZI](https://chanzuckerberg.com), [scverse](https://scverse.org), [Bioconductor](https://bioconductor.org)

---

## 12. Suggested reading path / 推荐阅读路径

1. **AIVC / virtual-cell** perspective papers — 建立框架
2. **scGPT + Geneformer** — 对比主张与批评
3. **GEARS + Perturb-seq** — 理解预测任务
4. **Harmony / scVI** — 打好流水线基础
5. **Benchmark / critique papers** — 认识评估陷阱
6. 动手复现一个小任务（注释或整合），再读进阶方法

## 13. Courses & tutorials / 课程与教程

| 资源 | 链接 | 说明 |
| --- | --- | --- |
| **Single-cell Best Practices** | [sc-best-practices.org](https://www.sc-best-practices.org) | 单细胞分析权威教程 |
| **scverse Learn** | [scverse.org/learn](https://scverse.org/learn) | scverse 官方教程与课程 |
| **Scanpy tutorials** | [Docs](https://scanpy.readthedocs.io/en/stable/tutorials/index.html) | 从 QC 到整合的实操 |
| **Seurat tutorials** | [satijalab.org](https://satijalab.org/seurat/articles/get_started.html) | R 生态入门 |
| **Dive into Deep Learning** | [d2l.ai](https://d2l.ai) | 深度学习基础（含代码） |
| **MIT 6.S191** | [introtodeeplearning.com](https://introtodeeplearning.com) | 深度学习入门课 |
| **fast.ai** | [fast.ai](https://www.fast.ai) | 实用深度学习 |
| **Open Problems notebooks** | [openproblems.bio](https://openproblems.bio) | 基准任务的参考实现 |

## 14. More perturbation datasets / 更多扰动数据集

| 数据集 | 链接 | 说明 |
| --- | --- | --- |
| **Replogle 2022** | [Nature](https://www.nature.com/articles/s41586-022-05250-7) | 全基因组 Perturb-seq |
| **Norman 2019** | [Science](https://www.science.org/doi/10.1126/science.aax4438) | 组合扰动 |
| **Adamson 2016** | [Cell](https://www.cell.com/cell/fulltext/S0092-8674(16)31326-3) | 扰动响应图谱 |
| **Datlinger 2017** | [Nature Methods](https://www.nature.com/articles/nmeth.4154) | CRISPR 池化筛选 |
| **scPerturb** | [scperturb.org](https://scperturb.org) | 统一处理与评估 |

> ⚠️ 链接与结论会变化；引用前务必核对原始来源。发现失效链接请提交 PR。
