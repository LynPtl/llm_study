---
title: "Proximal Policy Optimization Algorithms"
plan_name: "PPO"
source: "https://arxiv.org/pdf/1707.06347"
arxiv: "1707.06347"
week: "第三周"
stage: "第十六天（2.2 强化学习（2.2.9 传统的PPO，RLHF的定义，NLP 场景下的强化学习））"
topic: "强化学习"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/强化学习"
---

# Proximal Policy Optimization Algorithms

- **计划表名称**：PPO
- **原论文链接**：https://arxiv.org/pdf/1707.06347
- **所属学习阶段**：第三周 · 第十六天（2.2 强化学习（2.2.9 传统的PPO，RLHF的定义，NLP 场景下的强化学习））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

提出近端策略优化（PPO）：用裁剪的替代目标限制每次策略更新幅度，兼具 TRPO 的稳定性与更简单的实现、更好的样本效率。

## 方法要点

- 目标：L_CLIP = E[min(r_t(θ)Â_t, clip(r_t(θ),1-ε,1+ε)Â_t)]，其中 r_t=π_θ/π_old；
- 同一批数据可做多轮 minibatch 更新；
- 使用 GAE 估计优势、价值函数裁剪等（论文对比多种变体）。

## 结论与局限

- 仍是 on-policy 算法，样本效率低于 off-policy 方法；
- 在 LLM RLHF 中作为优化器使用时，对 reward model、KL 惩罚和超参敏感。

## 本地 PDF

- 附件：[[attachments/papers/2017-PPO.pdf|2017-PPO.pdf]]
- 嵌入：

![[attachments/papers/2017-PPO.pdf]]

## B站讲解视频

- [动画讲解如何用 PPO 训练大模型](https://www.bilibili.com/video/BV1hqykY9E7E)
- [强化学习论文精读 第0讲·开篇｜PPO 论文：Proximal Policy Optimization——把 TRPO 的好处留下来，把它的麻烦全扔掉](https://www.bilibili.com/video/BV1ftJ86PEee)（hallo128 · 播放 1.4万）

## 中文精翻/精讲

- 解读：[【论文解读】PPO：近端策略优化算法（知乎）](https://zhuanlan.zhihu.com/p/9914683156)

## 相关笔记

- [[第三周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
