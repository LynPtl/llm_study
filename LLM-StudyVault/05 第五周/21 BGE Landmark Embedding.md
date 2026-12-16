---
title: "BGE Landmark Embedding: A Chunking-Free Embedding Method For Retrieval Augmented Long-Context Large Language Models"
plan_name: "BGE Landmark Embedding"
source: "https://arxiv.org/pdf/2402.11573"
arxiv: "2402.11573"
week: "第五周"
stage: "第三十一天（3.2 Chunking-free RAG）"
topic: "RAG"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/RAG"
---

# BGE Landmark Embedding: A Chunking-Free Embedding Method For Retrieval Augmented Long-Context Large Language Models

- **计划表名称**：BGE Landmark Embedding
- **原论文链接**：https://arxiv.org/pdf/2402.11573
- **所属学习阶段**：第五周 · 第三十一天（3.2 Chunking-free RAG）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

提出 Extensible Embedding（Landmark 式嵌入）解决长上下文 RAG 切块破坏语义、上下文扩展昂贵的问题：用可扩展 embedding 单元表示更大范围上下文，让 LLM 在小窗口下访问大范围信息。

## 方法要点

- Landmark embedding：把可扩展范围的上下文压缩成少量嵌入单元（而非单 token）；
- 系统优化架构与训练方法（多阶段训练 + 长上下文适配）；
- 在长上下文检索/RAG 任务上以更低成本提升质量。

## 结论与局限

- 摘要级要点；需要与现有 LLM 接口/训练配合；超长文档的压缩损失与泛化待读原文。

## 本地 PDF

- 附件：[[attachments/papers/2024-BGE-Landmark-Embedding.pdf|2024-BGE-Landmark-Embedding.pdf]]
- 嵌入：

![[attachments/papers/2024-BGE-Landmark-Embedding.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [【RAG】RAG知识库的成败，取决分块质量，工程师的实战Chunking指南！](https://www.bilibili.com/video/BV11bvAzXELm)（懂点AI的海文老师 · 播放 489）
  - [RAG Chunking 6种常用分块策略](https://www.bilibili.com/video/BV13aao68EAU)（AI罐装知识 · 播放 445）
  - [RAG 五种分块策略 | KAG | Agentic RAG | GraphRAG](https://www.bilibili.com/video/BV1b5TxzsEgT)（九析带你轻松完爆 · 播放 1.3万）

## 中文精翻/精讲

- 论文阅读：[【论文阅读】BGE Landmark Embedding：面向长上下文 RAG 的嵌入方法（CSDN）](https://blog.csdn.net/bylander/article/details/137992521)

## 相关笔记

- [[第五周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
