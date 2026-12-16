---
title: "Grounding Language Model with Chunking-Free In-Context Retrieval"
plan_name: "Chunking-Free In-Context Retrieval"
source: "https://arxiv.org/pdf/2402.09760"
arxiv: "2402.09760"
week: "第五周"
stage: "第三十一天（3.2 Chunking-free RAG）"
topic: "RAG"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/RAG"
---

# Grounding Language Model with Chunking-Free In-Context Retrieval

- **计划表名称**：Chunking-Free In-Context Retrieval
- **原论文链接**：https://arxiv.org/pdf/2402.09760
- **所属学习阶段**：第五周 · 第三十一天（3.2 Chunking-free RAG）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

提出免切块的原位检索（CFIC）：不切分文档，利用文档编码的隐藏状态直接检索证据片段，缓解传统 RAG 切块破坏语义、噪声大的问题。

## 方法要点

- 对整篇文档编码，检索时用 query 定位文档内证据位置；
- 把精确证据文本直接放入上下文供 LLM 引用；
- 配合过滤/去噪机制提升证据准确性。

## 结论与局限

- 摘要级要点；依赖编码器处理长文档能力；检索延迟/存储与文档更新成本需评估。

## 本地 PDF

- 附件：[[attachments/papers/2024-Chunking-Free-In-Context-Retrieval.pdf|2024-Chunking-Free-In-Context-Retrieval.pdf]]
- 嵌入：

![[attachments/papers/2024-Chunking-Free-In-Context-Retrieval.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [【RAG】RAG知识库的成败，取决分块质量，工程师的实战Chunking指南！](https://www.bilibili.com/video/BV11bvAzXELm)（懂点AI的海文老师 · 播放 489）
  - [RAG Chunking 6种常用分块策略](https://www.bilibili.com/video/BV13aao68EAU)（AI罐装知识 · 播放 445）
  - [RAG 五种分块策略 | KAG | Agentic RAG | GraphRAG](https://www.bilibili.com/video/BV1b5TxzsEgT)（九析带你轻松完爆 · 播放 1.3万）

## 中文精翻/精讲

- 解读：[Chunking-free RAG / Chunking-Free In-Context Retrieval（CSDN）](https://blog.csdn.net/2402_83131238/article/details/148715618)

## 相关笔记

- [[第五周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
