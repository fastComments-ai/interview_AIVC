---
layout: default
title: Home
nav_order: 1
permalink: /
---

# AIVC 面试面经 · AI Virtual Cell Interview Notes
{: .fs-9 }

A community knowledge base for **Artificial Intelligence Virtual Cell (AIVC)** interviews — question banks, recalled experiences (面经), and study notes.
{: .fs-6 .fw-300 }

[Get started](#what-is-aivc){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[View on GitHub](https://github.com/fastComments-ai/interview_AIVC){: .btn .fs-5 .mb-4 .mb-md-0 }

---

## What is AIVC? {#what-is-aivc}

**AI Virtual Cell (AIVC)** refers to foundation-model-style systems that learn a computable, predictive representation of cell biology. By integrating multi-omics, imaging, perturbation, and spatial data, an AIVC aims to **simulate how cells respond** to genetic, chemical, and environmental changes — a "digital twin" of the cell.

It sits at the intersection of:

| Field | Core ideas |
| --- | --- |
| **Machine learning** | pretraining, transformers, diffusion, multimodal learning, graph neural networks |
| **Computational biology** | single-cell genomics, transcriptomics, proteomics, spatial omics, perturbation screens |
| **Systems biology** | gene regulatory networks, pathway modeling, cell-state dynamics |
| **AI for Science** | foundation models for biology, virtual cell / digital twin simulation |

## How to use this site / 使用指南

- **Question Bank / 题库** — **120 questions** across 7 topics, each with a full answer in **English + 中文** and a quick-recall card.
- **Model Deep Dives / 模型精读** — paper-level notes on scGPT, Geneformer, and GEARS.
- **Flashcards / 自测闪卡** — 40+ collapsible cards for active recall.
- **Paper List / 论文清单** — 30+ landmark papers, one-paragraph summaries in EN + 中文.
- **Glossary / 术语表** — 60+ bilingual terms with one-line definitions.
- **Mock Interviews / 模拟面试** — timed sets (20/45/60/90 min) with a self-grading rubric.
- **Resources / 资源** — 80+ papers, datasets, benchmarks, and tools with links.
- **Experiences / 面经** — anonymized, recalled interview loops.
- **Contributing / 贡献** — how to add or correct content.

> 题库每题含中英双语完整答案，适合背诵；先自答，再看答案，最后用速记卡收束要点。

## Repository layout

```
interview_AIVC/
├── README.md        # repo landing page
├── _config.yml      # Jekyll / just-the-docs config
├── index.md         # this homepage
├── docs/            # documentation pages (this website)
├── questions/       # raw question banks
├── experiences/     # recalled interview experiences
├── notes/           # concept explainers
└── resources/       # papers, datasets, benchmarks
```

> ⚠️ Interview questions here are **recalled from memory** and may be incomplete or paraphrased. Shared for study only; no affiliation with any employer or institution.

[Browse the Question Bank](docs/question-bank.html){: .btn .btn-outline }
