---
title: "mGTE: Generalized Long-Context Text Representation and Reranking Models for Multilingual Text Retrieval"
plan_name: "mGTE"
source: "https://arxiv.org/pdf/2407.19669"
arxiv: "2407.19669"
week: "第六周"
stage: "第三十五天（3.4 Rerank（3.4.4 ReRank模型盘点））"
topic: "Embedding"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/Embedding"
---

# mGTE: Generalized Long-Context Text Representation and Reranking Models for Multilingual Text Retrieval

- **计划表名称**：mGTE
- **原论文链接**：https://arxiv.org/pdf/2407.19669
- **所属学习阶段**：第六周 · 第三十五天（3.4 Rerank（3.4.4 ReRank模型盘点））
- **笔记状态**：**摘要级**

## 核心问题与贡献

从多语言检索场景出发，从零构建长上下文（8192 token）多语言文本表示模型与 reranker：RoPE + unpadding 的 base 编码器，对比学习得到 hybrid TRM 与 cross-encoder reranker。

## 方法要点

- base encoder 用 RoPE 与 unpadding，原生 8192 预训练；
- 混合文本表示（dense+sparse）与 cross-encoder reranker 联合训练；
- 同规模优于 XLM-R，与更大 BGE-M3 持平或更好。

## 结论与局限

- 摘要级；长文本训练成本；reranker 推理延迟随候选长度增加。

## 本地 PDF

- 附件：[[attachments/papers/2024-mGTE.pdf|2024-mGTE.pdf]]
- 嵌入：

![[attachments/papers/2024-mGTE.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [transformers二次开发——bge-reranker模型微调流程](https://www.bilibili.com/video/BV1sQ4y137Ft)（良睦路程序员 · 播放 8944）
  - [qwen3-embedidng、qwen3-reranker模型解读 使用ray进行部署](https://www.bilibili.com/video/BV18FThzuE4b)（良睦路程序员 · 播放 1.3万）

## 中文精翻/精讲

- 精讲：[mGTE 精讲：多语言长文本如何高效检索与重排（知乎）](https://zhuanlan.zhihu.com/p/2096949429660136901)

## 相关笔记

- [[第六周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
