---
title: "Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads"
plan_name: "MEDUSA: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads"
source: "https://arxiv.org/pdf/2401.10774"
arxiv: "2401.10774"
week: "第十周"
stage: "第五十九天（6.6 投机解码）"
topic: "推理加速"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/推理加速"
---

# Medusa: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads

- **计划表名称**：MEDUSA: Simple LLM Inference Acceleration Framework with Multiple Decoding Heads
- **原论文链接**：https://arxiv.org/pdf/2401.10774
- **所属学习阶段**：第十周 · 第五十九天（6.6 投机解码）
- **笔记状态**：**摘要级**

## 核心问题与贡献

在 LLM 上增加多个预测未来 token 的解码头（Medusa heads），无需独立 draft 模型即可并行生成候选；用 tree-based attention 一次验证多条候选路径。

## 方法要点

- 在最后一层隐状态上并行加多个 head 预测后续 token；
- 典型接受 + 树状验证；
- 支持 Medusa-1（冻结底座）与 Medusa-2（联合微调）；配合 self-distillation。

## 结论与局限

- 摘要级；需要训练 heads；树状验证实现复杂；加速受接受率限制。

## 本地 PDF

- 附件：[[attachments/papers/2024-Medusa.pdf|2024-Medusa.pdf]]
- 嵌入：

![[attachments/papers/2024-Medusa.pdf]]

## B站讲解视频

- [【推理加速】Medusa 多解码头讲透：一次预测 k 个 token，无需草稿模型的内嵌方案](https://www.bilibili.com/video/BV1j4826KEUb)（古希腊掌管代码的神 · 播放 581）
- [【99】. Medusa：投机解码和树形注意力论文精读【每天一个宝藏论文】](https://www.bilibili.com/video/BV1NsKQ6zENp)（海安雨 · 播放 538）

## 中文精翻/精讲

- 解读：[探秘Transformer系列之（31）—— Medusa（博客园）](https://www.cnblogs.com/rossiXYZ/p/18845475)

## 相关笔记

- [[第十周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
