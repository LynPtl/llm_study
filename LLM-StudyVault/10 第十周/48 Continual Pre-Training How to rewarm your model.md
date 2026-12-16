---
title: "Continual Pre-Training of Large Language Models: How to (re)warm your model?"
plan_name: "继续预训练rewarm"
source: "https://arxiv.org/pdf/2308.04014"
arxiv: "2308.04014"
week: "第十周"
stage: "第六十二天（7.3 预训练流程 7.4 预训练评估 7.5 继续预训练）"
topic: "预训练"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/预训练"
---

# Continual Pre-Training of Large Language Models: How to (re)warm your model?

- **计划表名称**：继续预训练rewarm
- **原论文链接**：https://arxiv.org/pdf/2308.04014
- **所属学习阶段**：第十周 · 第六十二天（7.3 预训练流程 7.4 预训练评估 7.5 继续预训练）
- **笔记状态**：**摘要级**

## 核心问题与贡献

研究继续预训练（CPT）中的 warmup 策略：假设新数据分布下需要重新提高学习率；系统研究 warmup 阶段对计算效率/最终性能的影响，讨论分布偏移与遗忘。

## 方法要点

- 在预训练模型上继续训练新数据集，比较不同 warmup 长度/学习率；
- 提出/验证 re-warmup 与学习率调度策略；
- 在多个领域数据和模型规模上实验。

## 结论与局限

- 摘要级；结论依赖模型规模与数据分布；仍需监控旧能力遗忘。

## 本地 PDF

- 附件：[[attachments/papers/2023-Continual-Pretraining-Rewarm.pdf|2023-Continual-Pretraining-Rewarm.pdf]]
- 嵌入：

![[attachments/papers/2023-Continual-Pretraining-Rewarm.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [【垂域实操】继续预训练的数据配比与遗忘防御：D-CPT Law 与三招工程手段](https://www.bilibili.com/video/BV1T38t6eEtb)（古希腊掌管代码的神 · 播放 807）

## 中文精翻/精讲

- 翻译：[Continual Pre-Training of LLMs: How to (re)warm your model 翻译（CSDN）](https://blog.csdn.net/qq_28385535/article/details/146109693)

## 相关笔记

- [[第十周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
