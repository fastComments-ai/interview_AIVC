---
layout: default
title: Systems & Engineering
parent: Question Bank
nav_order: 6
---

# Systems & Engineering / 系统与工程

ML systems and data-engineering questions for teams training and serving AIVC models.
{: .fs-5 .fw-300 }

---

## Warm-up / 热身

### ★ Q1. Sketch an end-to-end data pipeline for single-cell data. / 设计端到端单细胞数据流水线。

**Answer (EN):** Ingestion (FASTQ → CellRanger/STARsolo) → QC/normalization → storage in columnar formats (H5AD/Zarr) with a metadata schema → feature store / embedding store → versioned datasets → downstream training. Track lineage so every model traces to exact data and code.

**答案（中文）：** 摄取（FASTQ → CellRanger/STARsolo）→ 质控/归一化 → 以列式格式（H5AD/Zarr）存储并定义元数据模式 → 特征/嵌入存储 → 版本化数据集 → 下游训练。追踪数据血缘，使每个模型都能追溯到精确的数据与代码。

### Q2. Why version data and code together? / 为何数据与代码一起版本化？

**Answer (EN):** Reproducibility and auditability. Biological data drifts (new batches, annotations), and code changes alter preprocessing. Immutable snapshots plus experiment tracking let you reproduce any result and debug regressions.

**答案（中文）：** 可复现性与可审计性。生物数据会漂移（新批次、注释变化），代码改变会影响预处理。不可变快照加实验追踪能复现任意结果并排查回归。

### Q3. What does distributed training require? / 分布式训练需要什么？

**Answer (EN):** Data/model/tensor/pipeline parallelism, efficient all-reduce/communication, gradient accumulation, mixed precision, robust checkpointing, and fault tolerance. Communication and data loading often bottleneck before compute.

**答案（中文）：** 数据/模型/张量/流水线并行、高效 all-reduce/通信、梯度累积、混合精度、稳健检查点与容错。通信与数据加载往往先于算力成为瓶颈。

---

## Core / 核心

### ★ Q4. Serve embeddings for millions of cells. / 为百万级细胞提供嵌入服务。

**Answer (EN):** Batched GPU inference, autoscaling, embedding cache, and an approximate nearest-neighbor index (e.g., FAISS/HNSW) or vector DB for retrieval. Separate preprocessing from inference to reuse work; version embeddings per model.

**答案（中文）：** 批处理 GPU 推理、自动扩缩容、嵌入缓存，以及近似最近邻索引（如 FAISS/HNSW）或向量库用于检索。把预处理与推理分离以复用；按模型对嵌入做版本管理。

### ★ Q5. Monitor a deployed biological model. / 监控已部署的生物模型。

**Answer (EN):** Track input drift (batch/assay/donor), prediction calibration, OOD scores, and downstream outcomes; alert on distribution shift. Maintain a feedback loop and a shadow/canary deployment to catch regressions.

**答案（中文）：** 追踪输入漂移（批次/检测平台/供体）、预测校准、OOD 分数与下游结果；对分布偏移告警。保持反馈回路与影子/金丝雀部署以捕捉回归。

### Q6. Ensure reproducibility across experiments. / 保证实验可复现。

**Answer (EN):** Config management, fixed seeds, pinned environments/containers, data manifests, CI for pipelines, and an artifact registry. Log hyperparameters, data versions, and metrics for every run.

**答案（中文）：** 配置管理、固定随机种子、锁定环境/容器、数据清单、流水线 CI 以及产物注册表。为每次运行记录超参数、数据版本与指标。

### Q7. Handle a 100× data increase. / 应对 100 倍数据增长。

**Answer (EN):** Use cloud/columnar formats, sharding, streaming ingestion, parallel preprocessing, incremental builds, and cost controls. Reconsider indexing and caching strategy; sample strategically for training where full data is unnecessary.

**答案（中文）：** 使用云端/列式格式、分片、流式摄取、并行预处理、增量构建与成本控制。重新考虑索引与缓存策略；在无需全量训练时有策略地采样。

---

## Deep / 深入

### Q8. Monolith vs modular pipeline. / 单体与模块化流水线。

**Answer (EN):** Monoliths are simpler to start but couple failure domains and scaling. Modular pipelines allow independent scaling, isolation, and team ownership, at the cost of interface contracts and orchestration complexity. Choose by team size and change rate.

**答案（中文）：** 单体起步简单但耦合故障域与扩缩容。模块化流水线可独立扩展、隔离故障并便于团队分工，代价是接口契约与编排复杂度。按团队规模与变更频率选择。

### ★ Q9. Debug a model that degrades only in production. / 排查只在生产环境退化的模型。

**Answer (EN):** Check data skew and preprocessing mismatch, label drift, infra/version mismatch, and silent input-schema changes. Use shadow deployment, canary, input replay, and compare distributions. Most "model" bugs are data or pipeline bugs.

**答案（中文）：** 检查数据倾斜与预处理不一致、标签漂移、基础设施/版本不匹配以及输入模式的静默变更。用影子部署、金丝雀、输入回放并比较分布。多数"模型"问题其实是数据或流水线问题。

### Q10. Good MLOps for a research-heavy biology team. / 研究型生物团队的良好 MLOps。

**Answer (EN):** Fast iteration with experiment tracking, automated evaluation, reproducible environments, and lightweight governance; separate research sandbox from production; make data access and labeling efficient. Balance speed with auditability.

**答案（中文）：** 快速迭代并配合实验追踪、自动评估、可复现环境与轻量治理；把研究沙箱与生产分离；让数据访问与标注高效。在速度与可审计之间平衡。

---

## Quick recall / 速记卡

| 概念 | 一句话 |
| --- | --- |
| 血缘 | 模型可追溯到数据+代码 |
| 分布式 | 通信常先于算力成瓶颈 |
| 服务 | 批量推理 + ANN 索引 |
| 监控 | 输入漂移 + 校准 + OOD |
| 生产退化 | 多是数据/流水线问题 |
