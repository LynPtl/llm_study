---
title: "Soft Adaptive Policy Optimization"
plan_name: "SAPO"
source: "https://arxiv.org/pdf/2511.20347"
arxiv: "2511.20347"
week: "第三周"
stage: "第十九天（2.2强化学习（2.2.11  GRPO改进）、2.2.12 SAPO）"
topic: "强化学习"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/强化学习"
---

# Soft Adaptive Policy Optimization

- **计划表名称**：SAPO
- **原论文链接**：https://arxiv.org/pdf/2511.20347
- **所属学习阶段**：第三周 · 第十九天（2.2强化学习（2.2.11  GRPO改进）、2.2.12 SAPO）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

针对 token 级重要性比率高方差（MoE 尤甚）以及 GSPO/GRPO 硬裁剪难以兼顾稳定与学习信号的问题，提出软自适应策略优化 SAPO：用平滑、温度控制的门替代硬裁剪。

## 方法要点

- 平滑门函数 f(ρ) 自适应衰减 off-policy 更新并保留有用梯度；
- 温度参数控制门形状；
- 在 MoE/推理任务上比 GSPO 更稳定、性能更好（以原文为准）。

## 结论与局限

- 摘要级要点（2025-11 新论文）；温度/超参选择与理论收敛性待读原文。

## 本地 PDF

- 附件：[[attachments/papers/2025-SAPO.pdf|2025-SAPO.pdf]]
- 嵌入：

![[attachments/papers/2025-SAPO.pdf]]

## B站讲解视频

- [【Agentic RL】【20】 SAPO机制详解，大概率是Qwen3.5所用后训练算法（公式有点多，但很容易看懂）](https://www.bilibili.com/video/BV1zyAzziEXD)（偷星九月333 · 播放 7783）
- [【青稞Talk102期】从 TRPO 到 SAPO：大模型 RL 算法演进](https://www.bilibili.com/video/BV1na6mBME2P)（青稞社区 · 播放 2653）

## 中文精翻/精讲

- 解读：[LLM RL 2025 论文（三十一）SAPO（知乎）](https://zhuanlan.zhihu.com/p/1977764431028053118)

## 相关笔记

- [[第三周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
