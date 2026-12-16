---
title: "Qwen2.5 Technical Report"
plan_name: "Qwen2.5"
source: "https://arxiv.org/pdf/2412.15115"
arxiv: "2412.15115"
week: "第十一周"
stage: "第六十八天（5.5 Qwen 2.5）"
topic: "前沿模型"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# Qwen2.5 Technical Report

- **计划表名称**：Qwen2.5
- **原论文链接**：https://arxiv.org/pdf/2412.15115
- **所属学习阶段**：第十一周 · 第六十八天（5.5 Qwen 2.5）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

Qwen2.5 系列模型（0.5B–72B，dense 与 MoE）：预训练数据从 7T 扩展到 18T tokens，SFT 超 100 万样本 + 多阶段 RL；提升常识/专家知识/推理与长文本生成、结构化数据分析、编程能力。

## 方法要点

- 预训练：18T 高质量 tokens（数学/代码等专项增强）；
- 后训练：大规模 SFT + 多阶段 RL（偏好/推理）；
- 长上下文（128K 输入/8K 输出）与结构化输出；
- 系列含 Qwen2.5-Coder、Qwen2.5-Math、Qwen2.5-VL 等衍生模型。

## 结论与局限

- 摘要级要点；具体数据配比未完全公开；性能对比以原报告为准。

## 本地 PDF

- 附件：[[attachments/papers/2024-Qwen2.5.pdf|2024-Qwen2.5.pdf]]
- 嵌入：

![[attachments/papers/2024-Qwen2.5.pdf]]

## B站讲解视频

- [【经典大模型论文导读】Qwen技术演进：从Qwen2.5到Qwen3.5](https://www.bilibili.com/video/BV1H5H46PEaD)（AVCLab · 播放 1.2万）

## 中文精翻/精讲

- 中文翻译：[Qwen2.5 Technical Report 中文翻译与对照阅读（幻觉翻译）](https://hjfy.top/arxiv/2412.15115)

## 相关笔记

- [[第十一周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
