---
title: "Kimi K2"
plan_name: "Kimi K2"
source: "https://github.com/MoonshotAI/Kimi-K2/blob/main/tech_report.pdf"
week: "第十二周"
stage: "第七十二天（5.10 Kimi K2）"
topic: "前沿模型"
status: "摘要级（网络检索）"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# Kimi K2

- **计划表名称**：Kimi K2
- **原论文链接**：https://github.com/MoonshotAI/Kimi-K2/blob/main/tech_report.pdf
- **所属学习阶段**：第十二周 · 第七十二天（5.10 Kimi K2）
- **笔记状态**：**摘要级（网络检索）**

## 核心问题与贡献

Kimi K2 开源 MoE 模型：1T 总参数、32B 激活，面向 agentic intelligence；提出 MuonClip 优化器（Muon + QK-clip）实现万亿参数稳定训练（零 loss spike），用大规模合成 agentic 数据与 RL 对齐。

## 方法要点

- MoE：384 experts、61 层、128K 上下文；
- MuonClip 优化器解决 Muon 大规模训练注意力 logit 爆炸：QK-clip；
- 预训练 15.5T tokens + 合成 agent 轨迹数据；
- 后训练：工具使用/推理 RL（论文报告 agent 任务领先）。

## 结论与局限

- 摘要级（计划表链接为 tech_report.pdf，对应 arXiv:2507.20534，经网络检索汇总）；模型巨大、部署成本高；MuonClip 对框架改动大。

## 本地 PDF

- 附件：[[attachments/papers/2025-Kimi-K2.pdf|2025-Kimi-K2.pdf]]
- 嵌入：

![[attachments/papers/2025-Kimi-K2.pdf]]

## B站讲解视频

- [逐段讲解 Kimi K2 报告并对照 ChatGPT Agent、Qwen3-Coder 等：“系统工程的力量”](https://www.bilibili.com/video/BV1cc8kzmEBs)（张小珺商业访谈录 · 播放 3.5万）
- [算法视角深度解读 Kimi K2 和 K2 Thinking，从预训练优化到 Agentic 能力训练的完整流程（含 MuonClip）](https://www.bilibili.com/video/BV1yikRBvEwy)（袁朝发 · 播放 1.2万）
- [【173】. Kimi_K2：万亿 MoE 开源 Agent 模型，MuonClip 稳训练，论文精读](https://www.bilibili.com/video/BV1fwY165EtL)（海安雨 · 播放 760）

## 中文精翻/精讲

- 精读：[万字长文精读 Kimi K2 技术要点（火山引擎）](https://developer.volcengine.com/articles/7535310630309118015)

## 相关笔记

- [[第十二周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
