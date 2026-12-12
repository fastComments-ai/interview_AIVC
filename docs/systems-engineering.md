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

### Q11. Choosing a vector database / ANN index. / 选择向量库或 ANN 索引。

**Answer (EN):** Trade recall vs latency vs memory: HNSW is fast/high-recall but memory-heavy; IVF-PQ compresses at some recall cost; exact search only for small sets. Consider updates, filtering by metadata, and GPU support. Benchmark on your data.

**答案（中文）：** 权衡召回、延迟与内存：HNSW 快且召回高但占内存；IVF-PQ 压缩但损失召回；小规模可用精确检索。考虑更新、元数据过滤与 GPU 支持。在你的数据上基准测试。

### Q12. Cost optimization for training/serving. / 训练与服务的成本优化。

**Answer (EN):** Spot/preemptible instances with checkpointing, mixed precision, gradient accumulation, distillation, quantization, and caching. Profile first — data loading and idle GPUs often dominate cost. Track cost per experiment.

**答案（中文）：** 抢占式实例加检查点、混合精度、梯度累积、蒸馏、量化与缓存。先做性能剖析——数据加载与空闲 GPU 常主导成本。按实验追踪成本。

### Q13. Experiment tracking and model registry. / 实验追踪与模型注册。

**Answer (EN):** Log params, metrics, artifacts, and data versions (MLflow/W&B); register models with lineage and approval gates. A registry makes rollback and audit possible, which matters in regulated biology.

**答案（中文）：** 记录参数、指标、产物与数据版本（MLflow/W&B）；模型注册含血缘与审批门。注册表支持回滚与审计，在受监管的生物领域很重要。

### Q14. CI/CD for models. / 模型的 CI/CD。

**Answer (EN):** Unit-test preprocessing, validate schemas, run smoke training, evaluate on a fixed golden set, and gate deployment on metric thresholds. Canary/shadow before full rollout; automate rollback.

**答案（中文）：** 对预处理做单元测试、校验模式、跑冒烟训练、在固定黄金集评估，并按指标阈值门控部署。全量前做金丝雀/影子；自动化回滚。

### Q15. Data governance for biomedical data. / 生物医学数据治理。

**Answer (EN):** Enforce access control, consent tracking, de-identification, retention policies, and audit logs. Separate raw from derived data and document transformations. Governance failures are both legal and scientific risks.

**答案（中文）：** 实施访问控制、同意追踪、去标识化、保留策略与审计日志。分离原始与衍生数据并记录变换。治理失败既是法律风险也是科学风险。

## Quick recall / 速记卡

| 概念 | 一句话 |
| --- | --- |
| 血缘 | 模型可追溯到数据+代码 |
| 分布式 | 通信常先于算力成瓶颈 |
| 服务 | 批量推理 + ANN 索引 |
| 监控 | 输入漂移 + 校准 + OOD |
| 生产退化 | 多是数据/流水线问题 |
