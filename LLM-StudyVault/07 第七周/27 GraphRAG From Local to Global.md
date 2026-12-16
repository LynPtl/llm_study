---
title: "From Local to Global: A Graph RAG Approach to Query-Focused Summarization"
plan_name: "GraphRAG 全局搜索"
source: "https://arxiv.org/pdf/2404.16130"
arxiv: "2404.16130"
week: "第七周"
stage: "第三十七天（3.6 GraphRAG）"
topic: "RAG"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/RAG"
---

# From Local to Global: A Graph RAG Approach to Query-Focused Summarization

- **计划表名称**：GraphRAG 全局搜索
- **原论文链接**：https://arxiv.org/pdf/2404.16130
- **所属学习阶段**：第七周 · 第三十七天（3.6 GraphRAG）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

解决 RAG 难以回答“整个语料库的主题/全局问题”：先用 LLM 抽取实体-关系构建知识图谱并对社区做摘要（community summaries），查询时再 map-reduce 汇总全局答案。

## 方法要点

- 索引：分块 → 实体/关系/claim 抽取 → 图聚类（Leiden）→ 社区摘要；
- 查询：全局搜索按社区摘要并行生成局部答案再 reduce；
- 提出查询聚焦摘要（QFS）评测方法。

## 结论与局限

- 摘要级要点；建图/摘要索引成本高、更新慢；抽取质量依赖 LLM；评测多为对比/主观问题。

## 本地 PDF

- 附件：[[attachments/papers/2024-GraphRAG.pdf|2024-GraphRAG.pdf]]
- 嵌入：

![[attachments/papers/2024-GraphRAG.pdf]]

## B站讲解视频

- [个人非常推荐的GraphRag相关的论文（附代码），不像Microsoft官方的graphRag那么复杂，这篇论文更偏向于阐述LLM和KG的结合范式的研究。](https://www.bilibili.com/video/BV1LSHdeYEbR)（Bin_Nong · 播放 1.1万）

## 中文精翻/精讲

- 解读笔记：[《GraphRAG》论文解读笔记（知乎）](https://zhuanlan.zhihu.com/p/1977726005163622939)

## 相关笔记

- [[第七周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
