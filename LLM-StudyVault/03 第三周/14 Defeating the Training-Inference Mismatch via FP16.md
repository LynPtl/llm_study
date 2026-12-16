---
title: "Defeating the Training-Inference Mismatch via FP16"
plan_name: "BF16 比 FP 16更优？"
source: "https://arxiv.org/pdf/2510.26788"
arxiv: "2510.26788"
week: "第三周"
stage: "第二十天（2.2.13 训推不一致）"
topic: "强化学习"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/强化学习"
---

# Defeating the Training-Inference Mismatch via FP16

- **计划表名称**：BF16 比 FP 16更优？
- **原论文链接**：https://arxiv.org/pdf/2510.26788
- **所属学习阶段**：第三周 · 第二十天（2.2.13 训推不一致）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

发现 LLM RL 微调中训练/推理策略不一致的根因在于 BF16 的舍入误差，而非算法问题；改用 FP16 即可消除 mismatch，提升训练稳定性。

## 方法要点

- 分析 BF16/FP16 数值精度导致的 logprob 差异；
- 仅需几行代码把训练/推理精度切到 FP16；
- 与多种 RL 算法/框架兼容，无需修改模型结构。

## 结论与局限

- 摘要级要点；FP16 动态范围小，需注意溢出/缩放；大规模训练稳定性仍需结合框架验证。

## 本地 PDF

- 附件：[[attachments/papers/2025-FP16-vs-BF16-Train-Inference-Mismatch.pdf|2025-FP16-vs-BF16-Train-Inference-Mismatch.pdf]]
- 嵌入：

![[attachments/papers/2025-FP16-vs-BF16-Train-Inference-Mismatch.pdf]]

## B站讲解视频

- [大模型里的浮点数（3）为什么大模型常用的是BF16格式？和FP16有什么区别？](https://www.bilibili.com/video/BV1h2n46EEZk)（作者武辰 · 播放 1761）

## 中文精翻/精讲

- 评述：[Defeating the Training-Inference Mismatch via FP16 论文评述（中文）](https://www.themoonlight.io/zh/review/defeating-the-training-inference-mismatch-via-fp16)

## 相关笔记

- [[第三周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
