---
title: "TokenSkip: Controllable Chain-of-Thought Compression in LLMs"
plan_name: "TokenSkip: Controllable Chain-of-Thought Compression in LLMs"
source: "https://arxiv.org/pdf/2502.12067"
arxiv: "2502.12067"
week: "第十周"
stage: "第六十天（6.7 推理链压缩）"
topic: "推理加速"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/推理加速"
---

# TokenSkip: Controllable Chain-of-Thought Compression in LLMs

- **计划表名称**：TokenSkip: Controllable Chain-of-Thought Compression in LLMs
- **原论文链接**：https://arxiv.org/pdf/2502.12067
- **所属学习阶段**：第十周 · 第六十天（6.7 推理链压缩）
- **笔记状态**：**摘要级**

## 核心问题与贡献

发现 CoT token 对推理贡献不同，提出可控 CoT 压缩：让模型跳过重要性低的 token，在可调压缩比例下保持推理质量。

## 方法要点

- 基于 token 重要性排序；
- 训练模型按比例跳过不重要 token（可控压缩比）；
- 在多个推理数据集上实现显著 token 降低，质量损失可控。

## 结论与局限

- 摘要级；需要额外训练/微调；重要性估计与任务/模型相关；极端压缩率下性能下降。

## 本地 PDF

- 附件：[[attachments/papers/2025-TokenSkip.pdf|2025-TokenSkip.pdf]]
- 嵌入：

![[attachments/papers/2025-TokenSkip.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [Chain of Draft: 通过简化中间推理过程提升大语言模型效率](https://www.bilibili.com/video/BV1Uz9RYVEEt)（机器不想学习ML · 播放 492）
  - [别再盲目堆GPU了！推理加速才是正途，推理加速全技术栈解读](https://www.bilibili.com/video/BV19eTMz2E87)（AI工程师Jason郭 · 播放 12.4万）

## 中文精翻/精讲

- 论文笔记：[论文笔记 - TokenSkip: Controllable CoT Compression（知乎）](https://zhuanlan.zhihu.com/p/31112862775)

## 相关笔记

- [[第十周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
