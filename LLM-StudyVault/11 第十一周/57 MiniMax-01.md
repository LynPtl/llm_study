---
title: "MiniMax-01: Scaling Foundation Models with Lightning Attention"
plan_name: "MiniMax-01"
source: "https://arxiv.org/pdf/2501.08313"
arxiv: "2501.08313"
week: "第十一周"
stage: "第六十九天（5.6 MiniMax-01）"
topic: "前沿模型"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# MiniMax-01: Scaling Foundation Models with Lightning Attention

- **计划表名称**：MiniMax-01
- **原论文链接**：https://arxiv.org/pdf/2501.08313
- **所属学习阶段**：第十一周 · 第六十九天（5.6 MiniMax-01）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

MiniMax-01 系列（Text-01 / VL-01）：核心是 lightning attention 的线性注意力高效扩展，与 MoE 结合达到 456B 总参数 / 45.9B 激活（32 experts）；优化并行与计算-通信重叠，支持百万级 token 上下文。

## 方法要点

- Lightning Attention（线性注意力，训练/推理 I/O 感知优化）；
- 混合架构：多数层 lightning + 少量 softmax attention；
- MoE + 高效并行/通信 overlap；
- 百万 token 上下文训练与推理。

## 结论与局限

- 摘要级要点；线性注意力在精确检索/长程依赖上需混合 softmax 补足；超长上下文评测与显存开销大。

## 本地 PDF

- 附件：[[attachments/papers/2025-MiniMax-01.pdf|2025-MiniMax-01.pdf]]
- 嵌入：

![[attachments/papers/2025-MiniMax-01.pdf]]

## B站讲解视频

- [逐篇讲解 DeepSeek、Kimi、MiniMax 注意力机制新论文——“硬件上的暴力美学”](https://www.bilibili.com/video/BV1ZmAQekEMc)（张小珺商业访谈录 · 播放 3.7万）
- [【Minimax】Minimax-M1 论文解读，支持超长上下文输入！](https://www.bilibili.com/video/BV1xK39zMEyS)（李小羊学AI · 播放 2439；同系列后续模型）

## 中文精翻/精讲

- 解读：[深度解读 MiniMax-01：闪电注意力 + 超长上下文（知乎）](https://zhuanlan.zhihu.com/p/19232154479)

## 相关笔记

- [[第十一周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
