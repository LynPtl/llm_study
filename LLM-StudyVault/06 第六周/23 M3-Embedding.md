---
title: "M3-Embedding: Multi-Linguality, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation"
plan_name: "M3-Embedding"
source: "https://arxiv.org/pdf/2402.03216"
arxiv: "2402.03216"
week: "第六周"
stage: "第三十五天（3.4 Rerank（3.4.4 ReRank模型盘点））"
topic: "Embedding"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/Embedding"
---

# M3-Embedding: Multi-Linguality, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation

- **计划表名称**：M3-Embedding
- **原论文链接**：https://arxiv.org/pdf/2402.03216
- **所属学习阶段**：第六周 · 第三十五天（3.4 Rerank（3.4.4 ReRank模型盘点））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

通用文本 embedding 模型，支持 100+ 语言、dense/sparse/multi-vector 三种检索功能、最长 8192 token 的多粒度输入；提出自知识蒸馏训练。

## 方法要点

- 多阶段：预训练 → 对比学习 → 自知识蒸馏（融合多检索功能分数）；
- 指令 + 多语言训练数据；
- 统一 dense、sparse、multi-vector 输出。

## 结论与局限

- 摘要级要点；多向量检索存储/计算成本高；长文档仍受 8192 限制。

## 本地 PDF

- 附件：[[attachments/papers/2024-M3-Embedding.pdf|2024-M3-Embedding.pdf]]
- 嵌入：

![[attachments/papers/2024-M3-Embedding.pdf]]

## B站讲解视频

- [BGE-M3：更好的文本检索模型](https://www.bilibili.com/video/BV1UF4m1c7k9)（AppChainAI · 播放 1.1万）

## 中文精翻/精讲

- 精读：[【精读】BGE M3-Embedding（知乎）](https://zhuanlan.zhihu.com/p/1393866720)

## 相关笔记

- [[第六周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
