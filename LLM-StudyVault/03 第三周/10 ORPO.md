---
title: "ORPO: Monolithic Preference Optimization without Reference Model"
plan_name: "ORPO"
source: "https://arxiv.org/pdf/2403.07691"
arxiv: "2403.07691"
week: "第三周"
stage: "第十八天（2.2 强化学习（2.2.10 DPO））"
topic: "强化学习"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/强化学习"
---

# ORPO: Monolithic Preference Optimization without Reference Model

- **计划表名称**：ORPO
- **原论文链接**：https://arxiv.org/pdf/2403.07691
- **所属学习阶段**：第三周 · 第十八天（2.2 强化学习（2.2.10 DPO））
- **笔记状态**：**摘要级**

## 核心问题与贡献

研究 SFT 与偏好对齐的关系，提出 odds ratio 偏好优化，把 SFT 与偏好对齐合并为单阶段、无参考模型的训练目标。

## 方法要点

- 总损失 = SFT 损失 + λ × 偏好 odds-ratio 损失，对比 chosen/rejected 的似然比；
- 无需单独 reward model 和 reference model；
- 在多个模型上优于 DPO 等基线（以原文为准）。

## 结论与局限

- 摘要级；偏好信号较弱时仍依赖高质量 SFT 数据；具体收敛性需读原文。

## 本地 PDF

- 附件：[[attachments/papers/2024-ORPO.pdf|2024-ORPO.pdf]]
- 嵌入：

![[attachments/papers/2024-ORPO.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [【DPO】直接偏好优化 详细原理推导+快速上手实战](https://www.bilibili.com/video/BV1m8FnzpEXm)（东川路第一可爱猫猫虫 · 播放 1.3万）
  - [DPO直接偏好优化算法 （动画讲解）](https://www.bilibili.com/video/BV14z1WYeEo3)（数源创域 · 播放 9392）
  - [【DPO（直接偏好优化）详解 by Umar Jamil】](https://www.bilibili.com/video/BV14v4segEdh)（常青藤中英字幕课程 · 播放 3610）

## 中文精翻/精讲

- 解读：[ORPO: Monolithic Preference Optimization without Reference Model（知乎）](https://zhuanlan.zhihu.com/p/689581248)

## 相关笔记

- [[第三周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
