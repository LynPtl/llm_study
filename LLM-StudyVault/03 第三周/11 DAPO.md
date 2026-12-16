---
title: "DAPO: An Open-Source LLM Reinforcement Learning System at Scale"
plan_name: "DAPO"
source: "https://arxiv.org/pdf/2503.14476"
arxiv: "2503.14476"
week: "第三周"
stage: "第十九天（2.2强化学习（2.2.11  GRPO改进）、2.2.12 SAPO）"
topic: "强化学习"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/强化学习"
---

# DAPO: An Open-Source LLM Reinforcement Learning System at Scale

- **计划表名称**：DAPO
- **原论文链接**：https://arxiv.org/pdf/2503.14476
- **所属学习阶段**：第三周 · 第十九天（2.2强化学习（2.2.11  GRPO改进）、2.2.12 SAPO）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

开源大规模 LLM RL 系统，提出 Decoupled Clip and Dynamic sAmpling Policy Optimization，用 Qwen2.5-32B base 在 AIME 2024 达 50 分；公开 o1/R1 式训练的关键技巧。

## 方法要点

- 四项关键技术：Clip-Higher（解耦上下裁剪、提升熵）、Dynamic Sampling（过滤全对/全错样本）、Token-level Policy Gradient Loss、Overlong Reward Shaping；
- 基于 GRPO 改进并去除 KL 惩罚等工程细节；
- 完全开源训练系统与细节。

## 结论与局限

- 摘要级要点；面向数学/推理任务；计算规模大，技巧组合的通用性需在其他任务验证。

## 本地 PDF

- 附件：[[attachments/papers/2025-DAPO.pdf|2025-DAPO.pdf]]
- 嵌入：

![[attachments/papers/2025-DAPO.pdf]]

## B站讲解视频

- [字节跳动DAPO论文解读：DAPO: an Open-Source LLM Reinforcement Learning System at Scale](https://www.bilibili.com/video/BV1icVJzhEz9)（李小羊学AI · 播放 3737）
- [【DAPO】10分钟看懂DAPO算法  4个RL小trick](https://www.bilibili.com/video/BV1sP99BZE2i)（东川路第一可爱猫猫虫 · 播放 6766）

## 中文精翻/精讲

- 总结：[论文总结：DAPO: An Open-Source LLM Reinforcement Learning System（知乎）](https://zhuanlan.zhihu.com/p/1886955155527815959)

## 相关笔记

- [[第三周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
