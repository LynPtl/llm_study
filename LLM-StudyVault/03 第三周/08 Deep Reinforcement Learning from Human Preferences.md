---
title: "Deep reinforcement learning from human preferences"
plan_name: "RLHF"
source: "https://arxiv.org/pdf/1706.03741"
arxiv: "1706.03741"
week: "第三周"
stage: "第十六天（2.2 强化学习（2.2.9 传统的PPO，RLHF的定义，NLP 场景下的强化学习））"
topic: "强化学习"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/强化学习"
---

# Deep reinforcement learning from human preferences

- **计划表名称**：RLHF
- **原论文链接**：https://arxiv.org/pdf/1706.03741
- **所属学习阶段**：第三周 · 第十六天（2.2 强化学习（2.2.9 传统的PPO，RLHF的定义，NLP 场景下的强化学习））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

提出用人类对轨迹片段的成对偏好训练奖励模型，再用 RL 优化策略；无需显式奖励函数即可解决 Atari/机器人控制等任务，人类反馈只需覆盖不到 1% 的交互。

## 方法要点

- 收集轨迹片段对 (σ1,σ2) 的人类偏好；
- 训练奖励模型 r_hat 拟合 Bradley-Terry 偏好损失；
- 用 RL 最大化 r_hat 并约束偏离预训练（后续被引入 LLM 形成 RLHF）。

## 结论与局限

- 摘要级要点；偏好标注成本高、奖励模型过优化（reward hacking）是核心风险；原论文实验非语言模型。

## 本地 PDF

- 附件：[[attachments/papers/2017-Deep-RL-from-Human-Preferences.pdf|2017-Deep-RL-from-Human-Preferences.pdf]]
- 嵌入：

![[attachments/papers/2017-Deep-RL-from-Human-Preferences.pdf]]

## B站讲解视频

- [【RLHF】 从 PPO rlhf 到 DPO，公式推导与原理分析](https://www.bilibili.com/video/BV1pM4m1U75K)（五道口纳什 · 播放 2.5万）
- [20分钟带你快速弄懂SFT、RLHF、DPO ！从定义到适用边界全流程解析~大模型|LLM](https://www.bilibili.com/video/BV1HYBWBaEE3)（AI敲代码的阿Q · 播放 2.6万）

## 中文精翻/精讲

- 翻译：[论文阅读翻译：Deep Reinforcement Learning from Human Preferences](https://juejin.cn/post/7413006128440999999)

## 相关笔记

- [[第三周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
