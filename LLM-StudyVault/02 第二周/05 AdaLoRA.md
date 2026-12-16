---
title: "AdaLoRA: Adaptive Budget Allocation for Parameter-Efficient Fine-Tuning"
plan_name: "ADALORA"
source: "https://arxiv.org/pdf/2303.10512"
arxiv: "2303.10512"
week: "第二周"
stage: "第八天（2.1 模型微调（2.1.1，2.1.2，2.1.4））"
topic: "LoRA"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/LoRA"
---

# AdaLoRA: Adaptive Budget Allocation for Parameter-Efficient Fine-Tuning

- **计划表名称**：ADALORA
- **原论文链接**：https://arxiv.org/pdf/2303.10512
- **所属学习阶段**：第二周 · 第八天（2.1 模型微调（2.1.1，2.1.2，2.1.4））
- **笔记状态**：**摘要级**

## 核心问题与贡献

指出 LoRA 等低秩微调方法把参数预算均匀分到所有矩阵，忽略不同权重/秩的重要性；提出按重要性自适应分配秩预算的 AdaLoRA。

## 方法要点

- 把增量参数化为近似 SVD 形式 ΔW = P Λ Q，对奇异值做重要性评分；
- 根据敏感度剪枝不重要奇异值，并把预算动态转移给重要矩阵/层；
- 保持总可训练参数预算不变，提升效果。

## 结论与局限

- 摘要级；引入重要性估计和剪枝带来额外训练开销与调参复杂度。

## 本地 PDF

- 附件：[[attachments/papers/2023-AdaLoRA.pdf|2023-AdaLoRA.pdf]]
- 嵌入：

![[attachments/papers/2023-AdaLoRA.pdf]]

## B站讲解视频

- [AdaLoRA：更强大的LoRA升级版【论文粗读·2】](https://www.bilibili.com/video/BV1km4y117At)（小杨不努力0v0 · 播放 8624）

## 中文精翻/精讲

- 解读：[大模型参数高效微调技术原理综述（LoRA、AdaLoRA、QLoRA）](https://juejin.cn/post/7243451555931111461)

## 相关笔记

- [[第二周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
