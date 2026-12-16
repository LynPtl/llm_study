---
title: "Attention Is All You Need"
plan_name: "Attention经典 Attention Is All You Need"
source: "https://arxiv.org/pdf/1706.03762"
arxiv: "1706.03762"
week: "第一周"
stage: "第一天（1.1 自注意力）"
topic: "Transformer"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/Transformer"
---

# Attention Is All You Need

- **计划表名称**：Attention经典 Attention Is All You Need
- **原论文链接**：https://arxiv.org/pdf/1706.03762
- **所属学习阶段**：第一周 · 第一天（1.1 自注意力）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

提出完全基于自注意力（self-attention）的 Transformer 架构，用多头注意力替代循环/卷积结构，解决序列建模中长距离依赖难捕获、无法并行的问题；在 WMT 2014 英德/英法翻译上刷新 SOTA（28.4 / 41.8 BLEU）。

## 方法要点

- Encoder-Decoder 各堆叠 6 层：Multi-Head Self-Attention + Position-wise FFN，每个子层配残差连接和 LayerNorm；
- Scaled Dot-Product Attention：Attention(Q,K,V)=softmax(QK^T/√d_k)V，多头并行后拼接；
- 正弦位置编码注入顺序信息；解码端用 masked self-attention 防信息泄漏；
- 训练用 label smoothing、warmup 学习率；base 65M / big 213M 参数。

## 结论与局限

- 自注意力复杂度 O(n²)，长上下文计算/显存成本高（后续 FlashAttention、稀疏注意力等方向）；
- 位置编码外推能力有限；依赖大规模平行语料与算力。

## 本地 PDF

- 附件：[[attachments/papers/2017-Attention-Is-All-You-Need.pdf|2017-Attention-Is-All-You-Need.pdf]]
- 嵌入：

![[attachments/papers/2017-Attention-Is-All-You-Need.pdf]]

## B站讲解视频

- [《Attention is all you need》论文解读及Transformer架构详细介绍](https://www.bilibili.com/video/BV1xoJwzDESD)（堂吉诃德拉曼查的英豪 · 播放 67.8万）
- [20分钟读懂AI神级论文《Attention Is All You Need》](https://www.bilibili.com/video/BV1dyW9zsEk1)（李自然说 · 播放 54.2万）

## 中文精翻/精讲

- 精读+翻译：[《Attention Is All You Need》论文超详细解读（翻译＋精读）](https://blog.csdn.net/2503_94115885/article/details/162397449)

## 相关笔记

- [[第一周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
