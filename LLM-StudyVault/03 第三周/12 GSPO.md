---
title: "Group Sequence Policy Optimization"
plan_name: "GSPO"
source: "https://arxiv.org/pdf/2507.18071"
arxiv: "2507.18071"
week: "第三周"
stage: "第十九天（2.2强化学习（2.2.11  GRPO改进）、2.2.12 SAPO）"
topic: "强化学习"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/强化学习"
---

# Group Sequence Policy Optimization

- **计划表名称**：GSPO
- **原论文链接**：https://arxiv.org/pdf/2507.18071
- **所属学习阶段**：第三周 · 第十九天（2.2强化学习（2.2.11  GRPO改进）、2.2.12 SAPO）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

指出 GRPO 等 token 级重要性比率在 MoE 模型上方差大、易不稳，提出序列级重要性比率与序列级裁剪的 GSPO；提升训练效率、稳定 MoE RL，并用于 Qwen3。

## 方法要点

- 重要性比率定义为序列似然比 s_i(θ) = (π_θ(y_i|x)/π_old(y_i|x))^(1/|y_i|)；
- 在序列级做 clip 与奖励加权；
- 避免 token 级高方差比率，简化 RL 基础设施。

## 结论与局限

- 摘要级要点；序列级比率可能掩盖 token 级差异；具体超参需读原文。

## 本地 PDF

- 附件：[[attachments/papers/2025-GSPO.pdf|2025-GSPO.pdf]]
- 嵌入：

![[attachments/papers/2025-GSPO.pdf]]

## B站讲解视频

- [【GSPO】15分钟看懂GSPO算法](https://www.bilibili.com/video/BV1KL9tBsEYU)（东川路第一可爱猫猫虫 · 播放 9829）
- [【Qwen】GSPO论文解读：Group Sequence Policy Optimization](https://www.bilibili.com/video/BV14VhLzmEjg)（李小羊学AI · 播放 4256）

## 中文精翻/精讲

- 翻译+解读：[《Group Sequence Policy Optimization》翻译与解读（CSDN）](https://blog.csdn.net/qq_41185868/article/details/150536965)

## 相关笔记

- [[第三周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
