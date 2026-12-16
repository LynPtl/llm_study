---
title: "LoRA: Low-Rank Adaptation of Large Language Models"
plan_name: "LoRA"
source: "https://arxiv.org/pdf/2106.09685"
arxiv: "2106.09685"
week: "第二周"
stage: "第八天（2.1 模型微调（2.1.1，2.1.2，2.1.4））"
topic: "LoRA"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/LoRA"
---

# LoRA: Low-Rank Adaptation of Large Language Models

- **计划表名称**：LoRA
- **原论文链接**：https://arxiv.org/pdf/2106.09685
- **所属学习阶段**：第二周 · 第八天（2.1 模型微调（2.1.1，2.1.2，2.1.4））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

冻结预训练权重 W0，将任务适配增量 ΔW 参数化为低秩分解 BA（r≪min(d,k)），只训练 A、B；可训练参数减少 10,000×、训练显存减少 3×，部署时合并 W=W0+BA 实现零推理延迟，效果匹配或超过全量微调。

## 方法要点

- 前向：h = W0 x + (α/r) BA x；A 高斯初始化、B 零初始化；
- 主实验只适配 attention 的 Wq、Wv，冻结 MLP；
- 只训练低秩矩阵，大幅减少 Adam 优化器状态；切换任务只需替换 LoRA 权重。

## 结论与局限

- 合并权重后单个 batch 不能混不同任务的 A、B；
- 小 r 对分布差异大的任务（如换语言）可能不够；只适配 attention 是启发式选择。

## 本地 PDF

- 附件：[[attachments/papers/2021-LoRA.pdf|2021-LoRA.pdf]]
- 嵌入：

![[attachments/papers/2021-LoRA.pdf]]

## B站讲解视频

- [作者本人讲解 LoRA](https://www.bilibili.com/video/BV1sT4y1t7Cu)
- [LoRA 算法论文解读 & 开发人员如何微调大模型并暴露可调用接口](https://www.bilibili.com/video/BV1R6P7eVEtd)（堂吉诃德拉曼查的英豪 · 播放 29.6万）

## 中文精翻/精讲

- 精读：[LoRA: Low-Rank Adaptation 全文解读（知乎）](https://zhuanlan.zhihu.com/p/681019425)

## 相关笔记

- [[第二周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
