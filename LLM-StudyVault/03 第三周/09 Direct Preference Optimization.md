---
title: "Direct Preference Optimization: Your Language Model is Secretly a Reward Model"
plan_name: "DPO"
source: "https://arxiv.org/pdf/2305.18290"
arxiv: "2305.18290"
week: "第三周"
stage: "第十八天（2.2 强化学习（2.2.10 DPO））"
topic: "强化学习"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/强化学习"
---

# Direct Preference Optimization: Your Language Model is Secretly a Reward Model

- **计划表名称**：DPO
- **原论文链接**：https://arxiv.org/pdf/2305.18290
- **所属学习阶段**：第三周 · 第十八天（2.2 强化学习（2.2.10 DPO））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

证明带 KL 约束的 RLHF 最优策略与奖励函数存在闭式关系，从而把偏好优化转化为直接分类损失，无需显式训练奖励模型和在线 RL；流程简单稳定。

## 方法要点

- 偏好对损失 L_DPO = -log σ(β[log(π_θ(y_w|x)/π_ref(y_w|x)) - log(π_θ(y_l|x)/π_ref(y_l|x))])；
- 隐含奖励 r̂(x,y)=β log(π_θ(y|x)/π_ref(y|x))；
- 无 reward model、无 RL rollout，训练稳定。

## 结论与局限

- 摘要级要点；离线偏好数据分布偏移、依赖参考策略 π_ref；复杂推理任务上后续研究指出可能不如在线 RL。

## 本地 PDF

- 附件：[[attachments/papers/2023-DPO.pdf|2023-DPO.pdf]]
- 嵌入：

![[attachments/papers/2023-DPO.pdf]]

## B站讲解视频

- [DPO (Direct Preference Optimization) 算法讲解](https://www.bilibili.com/video/BV1GF4m1L7Nt)（RethinkFun · 播放 6.2万）
- [【DPO】直接偏好优化 详细原理推导+快速上手实战](https://www.bilibili.com/video/BV1m8FnzpEXm)（东川路第一可爱猫猫虫 · 播放 1.3万）

## 中文精翻/精讲

- 详解：[DPO (2023) 直接偏好优化论文详解](https://www.paozippq.com/papers/dpo-2023)

## 相关笔记

- [[第三周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
