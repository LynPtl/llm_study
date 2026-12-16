---
title: "Learning Deep Transformer Models for Machine Translation"
plan_name: "重点关注prenorm和postnorm的梯度计算"
source: "https://arxiv.org/pdf/1906.01787"
arxiv: "1906.01787"
week: "第一周"
stage: "第五天（1.6 Normalzation，1.2.4 pre-norm和post-norm的区别？）"
topic: "Transformer"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/Transformer"
---

# Learning Deep Transformer Models for Machine Translation

- **计划表名称**：重点关注prenorm和postnorm的梯度计算
- **原论文链接**：https://arxiv.org/pdf/1906.01787
- **所属学习阶段**：第一周 · 第五天（1.6 Normalzation，1.2.4 pre-norm和post-norm的区别？）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

研究如何训练更深的 Transformer：指出 Post-Norm 在深层网络中梯度传播困难，提出 Pre-Norm（LayerNorm 移到子层输入前）和层间组合机制 DLCL，使 30 层模型可稳定训练，并在多个 WMT 任务上超过 Transformer-Big。

## 方法要点

- Pre-Norm：x + sublayer(LayerNorm(x))，保持恒等/残差路径，改善梯度回传；
- DLCL（Dynamic Linear Combination of Layers）：每层输入为之前所有层输出的动态加权组合；
- 对比 pre/post-norm 在不同深度下的收敛与翻译质量，并分析梯度范数。

## 结论与局限

- 主要在机器翻译上验证；后续工作发现 Pre-Norm 在部分设置下最终效果略逊 Post-Norm，需配合学习率/warmup；
- DLCL 增加存储与实现复杂度。

## 本地 PDF

- 附件：[[attachments/papers/2019-Learning-Deep-Transformer.pdf|2019-Learning-Deep-Transformer.pdf]]
- 嵌入：

![[attachments/papers/2019-Learning-Deep-Transformer.pdf]]

## B站讲解视频

- [【大模型面试】 什么是pre-norm, post-norm? 为什么现在大模型都用pre-norm架构? post-norm有什么问题? 新的架构?](https://www.bilibili.com/video/BV1QbYhzzEZr)（EZ-Encoder · 播放 1.2万）

## 中文精翻/精讲

- 解读：[On Layer Normalization in the Transformer Architecture 解读（PreNorm/PostNorm）](https://www.winter-prosper.com/digest/prenorm-layer-normalization)

## 相关笔记

- [[第一周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
