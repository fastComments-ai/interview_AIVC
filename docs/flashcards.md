---
layout: default
title: Flashcards
nav_order: 8
---

# Flashcards / 自测闪卡

Click a card to reveal the answer. Try to answer **before** opening it, then say the answer out loud in both languages.
{: .fs-5 .fw-300 }

> 用法：先自己回答，再点开对照；中文复述一遍，确认理解而非翻译。覆盖式复习效果最好。

---

## ML Fundamentals / 机器学习基础

<details>
<summary><strong>ML-1. Explain the attention mechanism.</strong> / 解释注意力机制。</summary>
<p><strong>EN:</strong> Weighted sum of values, weights = softmax of scaled query–key similarity: softmax(QKᵀ/√d)V. The √d scaling stabilizes gradients; multi-head attention runs parallel subspaces.<br><strong>中文：</strong> 对 value 加权求和，权重为缩放后的 query–key 相似度 softmax：softmax(QKᵀ/√d)V。除以 √d 稳定梯度；多头注意力在多个子空间并行。</p>
</details>

<details>
<summary><strong>ML-2. Bias–variance trade-off?</strong> / 偏差–方差权衡？</summary>
<p><strong>EN:</strong> Bias = error from oversimplified assumptions (underfit); variance = sensitivity to data (overfit). More capacity lowers bias, raises variance; control with regularization, more data, CV, ensembles.<br><strong>中文：</strong> 偏差来自假设过简（欠拟合）；方差来自对数据敏感（过拟合）。增大容量降偏差升方差；用正则、更多数据、交叉验证、集成控制。</p>
</details>

<details>
<summary><strong>ML-3. What is InfoNCE?</strong> / 什么是 InfoNCE？</summary>
<p><strong>EN:</strong> Contrastive objective treating positive vs many negatives as classification with temperature-scaled softmax; maximizes a mutual-information lower bound. Negatives/augmentations define the learned invariances.<br><strong>中文：</strong> 对比目标，把正样本对众多负样本当作温度缩放 softmax 分类；最大化互信息下界。负样本与增强决定学到的不变性。</p>
</details>

<details>
<summary><strong>ML-4. Diffusion models?</strong> / 扩散模型？</summary>
<p><strong>EN:</strong> Forward process adds noise; reverse learns to denoise via score matching/noise prediction; sample from noise iteratively. Stable training and conditioning, but slow sampling.<br><strong>中文：</strong> 前向加噪；反向通过分数匹配/噪声预测学去噪；从噪声迭代采样。训练稳定且可条件生成，但采样慢。</p>
</details>

<details>
<summary><strong>ML-5. Why is calibration important?</strong> / 为何校准重要？</summary>
<p><strong>EN:</strong> Calibration means predicted probability matches observed frequency. Essential for uncertainty-aware decisions in biology. Fix with temperature scaling/isotonic; measure with ECE/Brier/reliability diagrams.<br><strong>中文：</strong> 校准指预测概率匹配真实频率，对生物中的不确定性决策至关重要。用温度缩放/等渗回归修正；用 ECE/Brier/可靠性图衡量。</p>
</details>

<details>
<summary><strong>ML-6. Cross-validation pitfall in omics?</strong> / 组学交叉验证陷阱？</summary>
<p><strong>EN:</strong> Random splits leak cells from the same donor/batch. Use group-aware CV (leave-one-donor/batch-out) and fit preprocessing only on training folds.<br><strong>中文：</strong> 随机划分会让同供体/批次的细胞泄漏。应使用分组交叉验证（留一供体/批次），预处理只在训练折拟合。</p>
</details>

---

## Single-cell & Omics / 单细胞与组学

<details>
<summary><strong>SC-1. Standard scRNA-seq pipeline?</strong> / 标准 scRNA-seq 流程？</summary>
<p><strong>EN:</strong> QC (mito/ribo, doublets) → normalize → log → HVGs → scale → PCA → kNN graph → UMAP → cluster (Leiden) → marker annotation.<br><strong>中文：</strong> 质控（线粒体/核糖体、双细胞）→ 归一化 → log → 高变基因 → 标准化 → PCA → kNN 图 → UMAP → 聚类（Leiden）→ 标记注释。</p>
</details>

<details>
<summary><strong>SC-2. Why normalize counts?</strong> / 为何归一化计数？</summary>
<p><strong>EN:</strong> Depth differs per cell, so raw counts aren't comparable. CPM scales by library size; log1p stabilizes variance. Watch composition bias; scran uses pooling.<br><strong>中文：</strong> 每细胞深度不同，原始计数不可比。CPM 按文库大小缩放；log1p 稳定方差。注意组成偏差；scran 用池化估计。</p>
</details>

<details>
<summary><strong>SC-3. What are batch effects?</strong> / 什么是批次效应？</summary>
<p><strong>EN:</strong> Technical variation from donor/protocol/chemistry/sequencer that can dominate biology. Detect via batch visualization or kBET/iLISI; correct with Harmony/scVI/CCA but avoid over-correction.<br><strong>中文：</strong> 来自供体/流程/化学/测序仪的技术变异，可能压过生物学。用批次可视化或 kBET/iLISI 检测；用 Harmony/scVI/CCA 校正，但避免过度校正。</p>
</details>

<details>
<summary><strong>SC-4. Zero-inflation debate?</strong> / 零膨胀之争？</summary>
<p><strong>EN:</strong> Zeros mix true biological zeros and dropout. Early imputation assumed zero-inflation; critics showed it can create false structure. Prefer count-based models and light/no imputation.<br><strong>中文：</strong> 零混合真实生物学零与丢失。早期插补假设零膨胀；批评者指出会制造虚假结构。优先基于计数的模型、少插补或不插补。</p>
</details>

<details>
<summary><strong>SC-5. What is pseudobulk?</strong> / 什么是 pseudobulk？</summary>
<p><strong>EN:</strong> Aggregate counts per sample/donor to avoid pseudo-replication and enable donor-level DE. Use for multi-donor condition comparisons; keep single-cell for cell-type questions.<br><strong>中文：</strong> 按样本/供体聚合计数，避免伪重复并支持供体级差异表达。用于多供体条件比较；细胞类型问题保留单细胞分辨率。</p>
</details>

<details>
<summary><strong>SC-6. UMAP distance pitfall?</strong> / UMAP 距离陷阱？</summary>
<p><strong>EN:</strong> UMAP preserves local neighbors, not global distances; cluster sizes/distances aren't meaningful and it's stochastic. Use for visualization only.<br><strong>中文：</strong> UMAP 保留局部邻居而非全局距离；簇大小/距离无意义且具随机性。仅用于可视化。</p>
</details>

---

## Perturbation Modeling / 扰动建模

<details>
<summary><strong>PT-1. What is Perturb-seq?</strong> / 什么是 Perturb-seq？</summary>
<p><strong>EN:</strong> Pooled CRISPR perturbations + scRNA-seq readout; each cell's guide and transcriptome captured, measuring many perturbations at single-cell resolution.<br><strong>中文：</strong> 混合 CRISPR 扰动 + 单细胞 RNA 测序读出；同时捕获每个细胞的 guide 与转录组，在单细胞分辨率测量多种扰动。</p>
</details>

<details>
<summary><strong>PT-2. Why is perturbation prediction hard?</strong> / 为何扰动预测难？</summary>
<p><strong>EN:</strong> High-dimensional outputs, sparse/expensive interventions, combinatorial explosion, distribution shift, confounders, few replicates — and unseen perturbations require causal extrapolation.<br><strong>中文：</strong> 高维输出、干预稀疏昂贵、组合爆炸、分布偏移、混杂、重复少——且未见扰动需要因果外推。</p>
</details>

<details>
<summary><strong>PT-3. How does GEARS work?</strong> / GEARS 如何工作？</summary>
<p><strong>EN:</strong> Builds a gene–gene graph from prior knowledge, embeds perturbations via the graph, propagates to predict responses and unseen combinations. Relies on prior quality.<br><strong>中文：</strong> 从先验知识构建基因–基因图，用图嵌入扰动，通过传播预测响应与未见组合。依赖先验质量。</p>
</details>

<details>
<summary><strong>PT-4. Fair evaluation of perturbation models?</strong> / 如何公平评估扰动模型？</summary>
<p><strong>EN:</strong> Hold out perturbations AND genes, match controls, stratify by effect size, report MSE/correlation/DE overlap, and compare tuned simple baselines. Prevent leakage.<br><strong>中文：</strong> 同时留出扰动*与*基因，匹配对照，按效应量分层，报告 MSE/相关性/差异表达重叠，并与调好的简单基线比较。防止泄漏。</p>
</details>

<details>
<summary><strong>PT-5. Causal vs correlational?</strong> / 因果与相关？</summary>
<p><strong>EN:</strong> Correlation = co-variation; causation needs intervention/identification. CRISPR knockout approximates a do-operation under no-off-target and control assumptions; necessity vs sufficiency needs rescue.<br><strong>中文：</strong> 相关是共变；因果需要干预/可识别。CRISPR 敲除在无脱靶与对照假设下近似 do 操作；必要性与充分性需回补实验。</p>
</details>

<details>
<summary><strong>PT-6. Mechanism vs memorization test?</strong> / 机制还是记忆的检验？</summary>
<p><strong>EN:</strong> Evaluate on unseen perturbations/genes, novel cell types, cross-dataset transfer; ablate prior graph; counterfactual checks. Memorization = strong in-distribution, collapse OOD.<br><strong>中文：</strong> 在未见扰动/基因、新细胞类型、跨数据集上评估；消融先验图；反事实检查。记忆 = 分布内强、分布外崩。</p>
</details>

---

## Multimodal & Spatial / 多模态与空间

<details>
<summary><strong>MM-1. Major modalities?</strong> / 主要模态？</summary>
<p><strong>EN:</strong> Transcriptomics, proteomics (CITE-seq/ADT), epigenomics (ATAC), multiome, spatial transcriptomics, imaging, perturbation screens — differing in resolution/noise/sparsity.<br><strong>中文：</strong> 转录组、蛋白组（CITE-seq/ADT）、表观组（ATAC）、多组学、空间转录组、成像、扰动筛选——分辨率/噪声/稀疏性不同。</p>
</details>

<details>
<summary><strong>MM-2. Visium vs MERFISH?</strong> / Visium 与 MERFISH 区别？</summary>
<p><strong>EN:</strong> Visium spots contain multiple cells (sequencing-based); MERFISH/seqFISH/Xenium reach single-cell/subcellular resolution with smaller gene panels. Resolution vs panel size trade-off.<br><strong>中文：</strong> Visium spot 含多细胞（测序类）；MERFISH/seqFISH/Xenium 达单细胞/亚细胞分辨率但基因面板较小。分辨率与面板大小的权衡。</p>
</details>

<details>
<summary><strong>MM-3. Spatial deconvolution?</strong> / 空间反卷积？</summary>
<p><strong>EN:</strong> Use a single-cell reference and regression (cell2location/RCTD) to estimate cell-type proportions per spot, often with smoothness priors. Depends on reference quality.<br><strong>中文：</strong> 用单细胞参考与回归（cell2location/RCTD）估计每个 spot 的细胞类型比例，常加平滑先验。依赖参考质量。</p>
</details>

<details>
<summary><strong>MM-4. Handle missing modalities?</strong> / 处理缺失模态？</summary>
<p><strong>EN:</strong> Modality dropout during training, cross-modal imputation, separate encoders + alignment loss, graceful degradation; report per-combination performance.<br><strong>中文：</strong> 训练时模态 dropout、跨模态插补、独立编码器 + 对齐损失、优雅降级；按模态组合报告性能。</p>
</details>

<details>
<summary><strong>MM-5. Deconvolution vs mapping?</strong> / 反卷积与映射区别？</summary>
<p><strong>EN:</strong> Deconvolution estimates cell-type proportions per spot (robust for mixed spots); mapping assigns reference cells to locations (higher resolution but assumption-sensitive).<br><strong>中文：</strong> 反卷积估计每个 spot 的细胞类型比例（混合 spot 更稳健）；映射把参考细胞分配到位置（分辨率更高但依赖假设）。</p>
</details>

---

## Foundation Models / 生物基础模型

<details>
<summary><strong>FM-1. What makes a foundation model?</strong> / 什么使它成为基础模型？</summary>
<p><strong>EN:</strong> Large-scale pretraining on broad data + transfer to many tasks via fine-tuning/prompting + general-purpose representations. Properties: scale, breadth, adaptability.<br><strong>中文：</strong> 广泛数据上大规模预训练 + 通过微调/提示迁移到多任务 + 通用表征。属性：规模、广度、适应性。</p>
</details>

<details>
<summary><strong>FM-2. How are genes tokenized?</strong> / 基因如何分词？</summary>
<p><strong>EN:</strong> Gene vocabulary by ID/rank; expression binned to discrete tokens or kept continuous; a cell is a sequence/set of gene tokens. Tokenization strongly affects learning.<br><strong>中文：</strong> 按 ID/排名构成基因词表；表达分箱为离散 token 或保持连续；细胞是基因 token 的序列/集合。分词显著影响学习。</p>
</details>

<details>
<summary><strong>FM-3. scGPT vs Geneformer?</strong> / scGPT 与 Geneformer 区别？</summary>
<p><strong>EN:</strong> Both transformers over gene tokens. scGPT uses masked generative/multi-omic pretraining; Geneformer uses rank-value ordering on ~30M cells for transfer. Differ in tokenization, corpus, objectives.<br><strong>中文：</strong> 都是基因 token Transformer。scGPT 用掩码生成式/多组学预训练；Geneformer 用约 3000 万细胞的排序值编码做迁移。分词、语料、目标不同。</p>
</details>

<details>
<summary><strong>FM-4. Why might foundation models underperform baselines?</strong> / 为何基础模型可能不如基线？</summary>
<p><strong>EN:</strong> Weak baselines, leakage, batch artifacts, limited scale/diversity, task mismatch, benchmark design. Reported gains may not survive held-out evaluation.<br><strong>中文：</strong> 基线弱、泄漏、批次伪影、规模/多样性不足、任务不匹配、基准设计。报告提升可能在留出评估下消失。</p>
</details>

<details>
<summary><strong>FM-5. Pretrain for unseen perturbations?</strong> / 预训练以泛化到未见扰动？</summary>
<p><strong>EN:</strong> Perturbation-aware objectives, multi-task across screens, intervention augmentation, batch invariance, mechanism priors; evaluate on unseen perturbations/genes.<br><strong>中文：</strong> 扰动感知目标、跨筛选多任务、干预增强、批次不变性、机制先验；在未见扰动/基因上评估。</p>
</details>

<details>
<summary><strong>FM-6. Zero-shot vs fine-tuning?</strong> / 零样本与微调？</summary>
<p><strong>EN:</strong> Zero-shot uses embeddings/prompts without labels; fine-tuning (full or LoRA) adapts weights and usually wins with labels but risks small-data overfit. Use linear probes for fair evaluation.<br><strong>中文：</strong> 零样本用嵌入/提示无标签；微调（全量或 LoRA）调整权重，有标签时通常更好但小数据易过拟合。评估公平性用线性探针。</p>
</details>

---

## Systems & Engineering / 系统与工程

<details>
<summary><strong>SY-1. End-to-end pipeline?</strong> / 端到端流水线？</summary>
<p><strong>EN:</strong> Ingestion (FASTQ→CellRanger) → QC/normalize → H5AD/Zarr storage + metadata schema → feature/embedding store → versioned data → training. Track lineage.<br><strong>中文：</strong> 摄取（FASTQ→CellRanger）→ 质控/归一化 → H5AD/Zarr 存储 + 元数据模式 → 特征/嵌入存储 → 版本化数据 → 训练。追踪血缘。</p>
</details>

<details>
<summary><strong>SY-2. Distributed training requirements?</strong> / 分布式训练要求？</summary>
<p><strong>EN:</strong> Data/model/tensor/pipeline parallelism, efficient communication, gradient accumulation, mixed precision, checkpointing, fault tolerance. Communication often bottlenecks first.<br><strong>中文：</strong> 数据/模型/张量/流水线并行、高效通信、梯度累积、混合精度、检查点、容错。通信常先成瓶颈。</p>
</details>

<details>
<summary><strong>SY-3. Serve millions of cell embeddings?</strong> / 服务百万级细胞嵌入？</summary>
<p><strong>EN:</strong> Batched GPU inference, autoscaling, cache, ANN index (FAISS/HNSW) or vector DB; version embeddings per model.<br><strong>中文：</strong> 批处理 GPU 推理、自动扩缩容、缓存、ANN 索引（FAISS/HNSW）或向量库；按模型版本化嵌入。</p>
</details>

<details>
<summary><strong>SY-4. Monitor a deployed model?</strong> / 监控已部署模型？</summary>
<p><strong>EN:</strong> Track input drift (batch/assay), calibration, OOD scores, outcomes; alert on shift; shadow/canary deployment.<br><strong>中文：</strong> 追踪输入漂移（批次/平台）、校准、OOD 分数与结果；对偏移告警；影子/金丝雀部署。</p>
</details>

<details>
<summary><strong>SY-5. Production-only degradation?</strong> / 只在生产环境退化？</summary>
<p><strong>EN:</strong> Usually data/pipeline bugs: skew, preprocessing mismatch, label drift, version mismatch, schema changes. Use replay, shadow, distribution comparison.<br><strong>中文：</strong> 多为数据/流水线问题：倾斜、预处理不一致、标签漂移、版本不匹配、模式变更。用回放、影子、分布比较。</p>
</details>

---

## Research & Behavioral / 研究与行为

<details>
<summary><strong>RB-1. Critique a paper?</strong> / 如何批判论文？</summary>
<p><strong>EN:</strong> Problem → method → claims → evidence; then check baselines, ablations, leakage, reproducibility, falsifiability. Say what you'd do differently.<br><strong>中文：</strong> 问题 → 方法 → 主张 → 证据；再查基线、消融、泄漏、可复现、可证伪。说明你会如何改进。</p>
</details>

<details>
<summary><strong>RB-2. Design a cell-response experiment?</strong> / 设计细胞响应实验？</summary>
<p><strong>EN:</strong> Hypothesis + falsification, controls (matched/negative/positive), replication (donors/batches), power, confounders, effect-size metric, pre-registration; interventions for causal claims.<br><strong>中文：</strong> 假设 + 证伪、对照（匹配/阴/阳）、重复（供体/批次）、功效、混杂、效应量指标、预注册；因果主张需干预。</p>
</details>

<details>
<summary><strong>RB-3. STAR story structure?</strong> / STAR 结构？</summary>
<p><strong>EN:</strong> Situation, Task, Action, Result — emphasize diagnosis, trade-offs, and learning, not just heroics.<br><strong>中文：</strong> 情境、任务、行动、结果——强调诊断、权衡与收获，而非蛮干。</p>
</details>

<details>
<summary><strong>RB-4. Present a negative result?</strong> / 汇报阴性结果？</summary>
<p><strong>EN:</strong> Be honest: what was tested, ruled out, whether design was sound, next steps; frame as knowledge gained.<br><strong>中文：</strong> 诚实：测试了什么、排除了什么、设计是否可靠、下一步；表述为获得的知识。</p>
</details>

<details>
<summary><strong>RB-5. Explain AIVC to a non-expert?</strong> / 向非专家解释 AIVC？</summary>
<p><strong>EN:</strong> Analogy: a "digital twin/flight simulator" for the cell; explain the problem, why it matters (drug discovery/disease), and limits (uncertainty/incomplete data). No jargon.<br><strong>中文：</strong> 类比：细胞的"数字孪生/飞行模拟器"；解释问题、意义（药物研发/疾病）与局限（不确定性/数据不完整）。不用术语。</p>
</details>
