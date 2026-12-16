---
title: "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"
plan_name: "DeepSeek R1"
source: "https://arxiv.org/pdf/2501.12948"
arxiv: "2501.12948"
week: "第十一周"
stage: "第六十四天（5.2 DeepSeek R1）"
topic: "前沿模型"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning

- **计划表名称**：DeepSeek R1
- **原论文链接**：https://arxiv.org/pdf/2501.12948
- **所属学习阶段**：第十一周 · 第六十四天（5.2 DeepSeek R1）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

展示纯 RL（无需人类标注推理轨迹）即可激励 LLM 推理能力：DeepSeek-R1-Zero 由 GRPO 直接从 base 模型训练，涌现自我反思/验证/长链推理；R1 加入冷启动 SFT 和多阶段 RL，在数学/代码/推理任务上接近 OpenAI o1，并开源蒸馏模型。

## 方法要点

- R1-Zero：纯 RL + 规则奖励（答案正确性/格式），用 GRPO；
- R1：冷启动 SFT → 推理向 RL → 拒绝采样 SFT → 全场景 RL；
- 蒸馏：把 R1 能力蒸馏到小模型（0.5B–70B）。

## 结论与局限

- 摘要级要点；纯 RL 存在可读性/语言混杂问题；对基础模型能力有要求；规则奖励不可直接泛化到开放任务。

## 本地 PDF

- 附件：[[attachments/papers/2025-DeepSeek-R1.pdf|2025-DeepSeek-R1.pdf]]
- 嵌入：

![[attachments/papers/2025-DeepSeek-R1.pdf]]

## B站讲解视频

- [读R1的训练过程《DeepSeek-R1》论文导读](https://www.bilibili.com/video/BV1EmF9e6EdG)（LLM张老师 · 播放 7.6万）
- [【精译⚡DeepSeek-R1论文详解】UmarJamil](https://www.bilibili.com/video/BV1giFNe9E4k)（常青藤中英字幕课程 · 播放 1.7万）

## 中文精翻/精讲

- 全文翻译：[DeepSeek-R1 论文中文翻译（arthurchiao）](https://arthurchiao.art/blog/deepseek-r1-paper-zh)

## 相关笔记

- [[第十一周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
