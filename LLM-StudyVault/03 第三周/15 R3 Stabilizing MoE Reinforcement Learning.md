---
title: "Stabilizing MoE Reinforcement Learning by Aligning Training and Inference Routers"
plan_name: "R3"
source: "https://arxiv.org/pdf/2510.11370"
arxiv: "2510.11370"
week: "第三周"
stage: "第二十天（2.2.13 训推不一致）"
topic: "强化学习"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/强化学习"
---

# Stabilizing MoE Reinforcement Learning by Aligning Training and Inference Routers

- **计划表名称**：R3
- **原论文链接**：https://arxiv.org/pdf/2510.11370
- **所属学习阶段**：第三周 · 第二十天（2.2.13 训推不一致）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

分析 MoE RL 训练崩溃的原因：训练与推理路由不一致（且同条件下前向路由也不稳定）；提出 Rollout Routing Replay (R3)，记录推理引擎的专家路由并在训练时回放。

## 方法要点

- 记录 rollout 阶段每个 token 的 expert 选择/路由分布；
- 训练前向强制回放该路由，使训练与推理一致；
- 显著减少训练-推理差异与崩溃，MoE RL 更稳定。

## 结论与局限

- 摘要级要点；需改动框架保存/回放路由，带来显存/通信开销；与推测解码等推理优化的交互待评估。

## 本地 PDF

- 附件：[[attachments/papers/2025-R3-MoE-RL-Router.pdf|2025-R3-MoE-RL-Router.pdf]]
- 嵌入：

![[attachments/papers/2025-R3-MoE-RL-Router.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [为什么MoE模型会出现训练推理不一致的问题？](https://www.bilibili.com/video/BV1j2Jf6yEMW)（作者武辰 · 播放 7263）

## 中文精翻/精讲

- 评述：[R3（Stabilizing MoE Reinforcement Learning by Aligning Training and Inference Routers）论文评述](https://www.themoonlight.io/zh/review/stabilizing-moe-reinforcement-learning-by-aligning-traini)

## 相关笔记

- [[第三周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
