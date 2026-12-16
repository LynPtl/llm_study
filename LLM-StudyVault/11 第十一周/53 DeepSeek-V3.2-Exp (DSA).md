---
title: "DSA"
plan_name: "DSA"
source: "https://github.com/deepseek-ai/DeepSeek-V3.2-Exp/blob/main/DeepSeek_V3_2.pdf"
week: "第十一周"
stage: "第六十六天（5.4 DeepSeek 后续工作）"
topic: "前沿模型"
status: "摘要级（网络检索）"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# DSA

- **计划表名称**：DSA
- **原论文链接**：https://github.com/deepseek-ai/DeepSeek-V3.2-Exp/blob/main/DeepSeek_V3_2.pdf
- **所属学习阶段**：第十一周 · 第六十六天（5.4 DeepSeek 后续工作）
- **笔记状态**：**摘要级（网络检索）**

## 核心问题与贡献

提出 DeepSeek Sparse Attention（DSA）：轻量 lightning indexer 给历史 token 打分，每个 query 只选 top-k（如 2048）最相关 KV 做注意力，把长上下文注意力从 O(L²) 降到近线性；基于 V3.1-Terminus 继续训练得到 V3.2-Exp。

## 方法要点

- Lightning indexer：少量 head + ReLU，FP8 运行，计算 query-token 相关性；
- MLA 的 multi-query 变体实现，优化 GPU kernel；
- 两阶段继续训练：先 dense warm-up 学 indexer（KL 对齐 dense attention），再稀疏训练；
- 后训练：混合 RL（GRPO）。

## 结论与局限

- 摘要级（计划表链接为 DeepSeek_V3_2.pdf；经网络检索汇总）；实验模型不追求超过底座；top-k 固定、索引器误差可能影响精度。

## 本地 PDF

- 附件：[[attachments/papers/2025-DeepSeek-V3.2-Exp-DSA.pdf|2025-DeepSeek-V3.2-Exp-DSA.pdf]]
- 嵌入：

![[attachments/papers/2025-DeepSeek-V3.2-Exp-DSA.pdf]]

## B站讲解视频

- [Deepseek课程L20：DSA V3.2 的闪电索引器](https://www.bilibili.com/video/BV19iWR6zEQB)（garman2 · 播放 197）

## 中文精翻/精讲

- 解读：[DeepSeek-V3.2 论文解读：稀疏注意力、放大的 RL 与智能体任务合成](https://dmxsf.com/blog/deepseek-v32-pushing-the-frontier-of-open-large-language-models)

## 相关笔记

- [[第十一周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
