---
title: "Native Sparse Attention: Hardware-Aligned and Natively Trainable Sparse Attention"
plan_name: "NSA"
source: "https://arxiv.org/pdf/2502.11089"
arxiv: "2502.11089"
week: "第十一周"
stage: "第六十六天（5.4 DeepSeek 后续工作）"
topic: "前沿模型"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# Native Sparse Attention: Hardware-Aligned and Natively Trainable Sparse Attention

- **计划表名称**：NSA
- **原论文链接**：https://arxiv.org/pdf/2502.11089
- **所属学习阶段**：第十一周 · 第六十六天（5.4 DeepSeek 后续工作）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

提出原生可训练的稀疏注意力 NSA：动态分层稀疏（粗粒度 token 压缩 + 细粒度 token 选择）+ 硬件对齐优化，在长上下文下显著降低计算，同时保持/超过全注意力的效果。

## 方法要点

- 三路径：compressed attention（块级压缩）+ selected attention（top-n 选择）+ sliding window；
- 门控融合三路输出；
- 硬件对齐的 kernel 设计，端到端可训练（支持预训练/后训练）。

## 结论与局限

- 摘要级要点；稀疏索引与 kernel 实现复杂；长上下文外的通用任务收益需评估。

## 本地 PDF

- 附件：[[attachments/papers/2025-NSA.pdf|2025-NSA.pdf]]
- 嵌入：

![[attachments/papers/2025-NSA.pdf]]

## B站讲解视频

- [【稀疏注意力NSA】【DeepSeek】【论文精读】从NativeSparseAttention出发，到任何地方](https://www.bilibili.com/video/BV14k4UzAEMu)（东川路第一可爱猫猫虫 · 播放 1.1万）
- [全网首发！ DeepSeekNSA:Native Sparse Attention 最通俗讲解](https://www.bilibili.com/video/BV1YXAsesEAJ)（懂点AI的H先生 · 播放 1.3万）

## 中文精翻/精讲

- 精读：[DeepSeek 最新论文精读：Native Sparse Attention（CSDN）](https://blog.csdn.net/zzzyyy8/article/details/145737742)

## 相关笔记

- [[第十一周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
