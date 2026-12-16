---
title: "Kimi K2.5: Visual Agentic Intelligence"
plan_name: "Kimi K2.5"
source: "https://arxiv.org/abs/2602.02276"
arxiv: "2602.02276"
week: "第十二周"
stage: "第七十三天（5.11 Kimi K2.5）"
topic: "前沿模型"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# Kimi K2.5: Visual Agentic Intelligence

- **计划表名称**：Kimi K2.5
- **原论文链接**：https://arxiv.org/abs/2602.02276
- **所属学习阶段**：第十二周 · 第七十三天（5.11 Kimi K2.5）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

Kimi K2.5 开源多模态 agentic 模型，强调文本与视觉联合优化（联合文本-视觉预训练、zero-vision SFT、联合多模态 RL），并提出 Agent Swarm：自主把复杂任务拆成异构子问题并并发执行。

## 方法要点

- 多模态联合预训练 + 零视觉 SFT（zero-vision SFT）；
- 联合文本-视觉强化学习；
- Agent Swarm：并行 agent 编排框架，动态任务分解与并发执行；
- 评测覆盖 coding、vision、reasoning、agentic 任务。

## 结论与局限

- 摘要级要点（2026-02 新论文）；Agent Swarm 并发的编排开销与失败模式待读原文。

## 本地 PDF

- 附件：[[attachments/papers/2026-Kimi-K2.5.pdf|2026-Kimi-K2.5.pdf]]
- 嵌入：

![[attachments/papers/2026-Kimi-K2.5.pdf]]

## B站讲解视频

- [【LLM Architect】 08 Dive into K2.5，Kimi K2.5 论文串讲与导读，原生多模态，Agent Swarm，国产之光](https://www.bilibili.com/video/BV1nvcuz5Ewj)（五道口纳什 · 播放 2.5万）
- [Kimi K2.5: Visual Agentic Intelligence【论文精读】](https://www.bilibili.com/video/BV1NoZCBjEZY)（Lau博士的云组会 · 播放 15.9万）
- [KIMI K2.5论文精读](https://www.bilibili.com/video/BV1jjgX6BENt)（姚育平 · 播放 140）

## 中文精翻/精讲

- 解读：[Kimi K2.5 技术报告已发布/解读（知乎）](https://zhuanlan.zhihu.com/p/2000940066411939028)

## 相关笔记

- [[第十二周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
