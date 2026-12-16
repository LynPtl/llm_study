---
title: "DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models"
plan_name: "DSA"
source: "https://arxiv.org/pdf/2512.02556"
arxiv: "2512.02556"
week: "第十二周"
stage: "第七十五天（5.13 DeepSeek V4）"
topic: "前沿模型"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# DeepSeek-V3.2: Pushing the Frontier of Open Large Language Models

- **计划表名称**：DSA
- **原论文链接**：https://arxiv.org/pdf/2512.02556
- **所属学习阶段**：第十二周 · 第七十五天（5.13 DeepSeek V4）
- **笔记状态**：**摘要级**

## 核心问题与贡献

DeepSeek-V3.2：用 DeepSeek Sparse Attention（DSA）大幅降低长上下文注意力复杂度并保持性能；同时构建可扩展 RL 框架、放大后训练算力，使模型与 GPT-5 可比，高算力版 V3.2-Speciale 超过 GPT-5，推理接近 Gemini-3.0-Pro。

## 方法要点

- DSA：轻量索引器选 top-k KV，近线性长上下文注意力；
- 可扩展 RL 协议 + 后训练计算扩展；
- V3.2-Speciale 高算力变体。

## 结论与局限

- 摘要级；指标以自评为主，第三方复现待观察；长上下文稀疏检索的精度/覆盖依赖索引器。

## 本地 PDF

- 附件：[[attachments/papers/2025-DeepSeek-V3.2.pdf|2025-DeepSeek-V3.2.pdf]]
- 嵌入：

![[attachments/papers/2025-DeepSeek-V3.2.pdf]]

## B站讲解视频

- [【DSA】【深度解读】10分钟看懂最新发布的DeepSeek稀疏注意力新技术 从Sparse Attention讲起](https://www.bilibili.com/video/BV1iynyzXEKx)（东川路第一可爱猫猫虫 · 播放 1.9万）
- [DeepSeek便宜的背后原因——DSA技术详解](https://www.bilibili.com/video/BV1G5SuBBEqH)（AI巴别塔 · 播放 3234）

## 中文精翻/精讲

- 精读：[DeepSeek-V4.1-Flash 精读·下：DSA、投机解码与代码细节（知乎）](https://zhuanlan.zhihu.com/p/2086747340636013707)

## 相关笔记

- [[第十二周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
