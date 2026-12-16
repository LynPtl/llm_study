---
title: "Jina Embeddings 2: 8192-Token General-Purpose Text Embeddings for Long Documents"
plan_name: "JINA EMBEDDINGS2"
source: "https://arxiv.org/pdf/2310.19923"
arxiv: "2310.19923"
week: "第六周"
stage: "第三十五天（3.4 Rerank（3.4.4 ReRank模型盘点））"
topic: "Embedding"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/Embedding"
---

# Jina Embeddings 2: 8192-Token General-Purpose Text Embeddings for Long Documents

- **计划表名称**：JINA EMBEDDINGS2
- **原论文链接**：https://arxiv.org/pdf/2310.19923
- **所属学习阶段**：第六周 · 第三十五天（3.4 Rerank（3.4.4 ReRank模型盘点））
- **笔记状态**：**摘要级**

## 核心问题与贡献

基于 ALiBi 的 8192 token 长文档通用 embedding 模型，解决 BERT 系模型 512 token 截断、分段 embedding 导致向量多/检索慢的问题。

## 方法要点

- 采用 ALiBi 位置偏置支持 8192 上下文；
- 在长文档对上做对比学习；
- 单向量表示整篇文档，减少向量数量与检索成本。

## 结论与局限

- 摘要级；长上下文训练数据构建关键；超过 8192 仍需截断/分段。

## 本地 PDF

- 附件：[[attachments/papers/2023-Jina-Embeddings-2.pdf|2023-Jina-Embeddings-2.pdf]]
- 嵌入：

![[attachments/papers/2023-Jina-Embeddings-2.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [transformers二次开发——bge-reranker模型微调流程](https://www.bilibili.com/video/BV1sQ4y137Ft)（良睦路程序员 · 播放 8944）
  - [qwen3-embedidng、qwen3-reranker模型解读 使用ray进行部署](https://www.bilibili.com/video/BV18FThzuE4b)（良睦路程序员 · 播放 1.3万）

## 中文精翻/精讲

- 官方中文资料：[Jina Embeddings v2 中文模型介绍（Jina 官方）](https://jina.ai/zh-CN/models/jina-embeddings-v2-base-zh)

## 相关笔记

- [[第六周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
