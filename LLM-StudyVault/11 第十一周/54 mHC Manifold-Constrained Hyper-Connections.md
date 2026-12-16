---
title: "mHC: Manifold-Constrained Hyper-Connections"
plan_name: "mHC"
source: "https://arxiv.org/pdf/2512.24880"
arxiv: "2512.24880"
week: "第十一周"
stage: "第六十七天（5.4.3  DeepSeek mHC 5.4.4 Engram）"
topic: "前沿模型"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# mHC: Manifold-Constrained Hyper-Connections

- **计划表名称**：mHC
- **原论文链接**：https://arxiv.org/pdf/2512.24880
- **所属学习阶段**：第十一周 · 第六十七天（5.4.3  DeepSeek mHC 5.4.4 Engram）
- **笔记状态**：**摘要级**

## 核心问题与贡献

Hyper-Connections（HC）扩展残差流宽度与连接模式带来性能增益，但破坏恒等映射，导致训练不稳与扩展受限；提出流形约束超连接 mHC，把 HC 残差空间投影到特定流形以恢复恒等映射，并做基础设施优化。

## 方法要点

- 在 HC 的残差连接空间上施加流形约束（保证恒等映射性质）；
- 分析其梯度/稳定性与可扩展性；
- 优化内存访问开销，支持大规模训练。

## 结论与局限

- 摘要级（2025-12 新论文）；具体约束形式与工程细节需读原文。

## 本地 PDF

- 附件：[[attachments/papers/2025-mHC.pdf|2025-mHC.pdf]]
- 嵌入：

![[attachments/papers/2025-mHC.pdf]]

## B站讲解视频

- [【闪客】深入解读 DeepSeek mHC！但是用大白话哟~](https://www.bilibili.com/video/BV1jMi4BbESc)（飞天闪客 · 播放 12.9万）
- [4分钟速通DeepSeek新论文mhc是什么？残差网络又是什么？](https://www.bilibili.com/video/BV1jgifB7EAp)（小白debug · 播放 12.0万）
- [解读DeepSeek梁文锋最新论文 一个视频看懂！从传统残差连接到字节跳动HC到mHC](https://www.bilibili.com/video/BV19MiFBCEDr)（东川路第一可爱猫猫虫 · 播放 2.7万）

## 中文精翻/精讲

- 解读：[DeepSeek mHC：流形约束超连接（知乎）](https://zhuanlan.zhihu.com/p/1991498361908511057)

## 相关笔记

- [[第十一周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
