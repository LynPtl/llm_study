---
title: "Qwen3 Technical Report"
plan_name: "Qwen 3"
source: "https://arxiv.org/pdf/2505.09388"
arxiv: "2505.09388"
week: "第十二周"
stage: "第七十一天（5.7 Qwen 3）"
topic: "前沿模型"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# Qwen3 Technical Report

- **计划表名称**：Qwen 3
- **原论文链接**：https://arxiv.org/pdf/2505.09388
- **所属学习阶段**：第十二周 · 第七十一天（5.7 Qwen 3）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

Qwen3 系列（0.6B–235B，dense + MoE）：核心创新是把 thinking mode（复杂多步推理）与 non-thinking mode（快速响应）统一到同一模型，可按 query/对话动态切换，无需在两个模型间切换。

## 方法要点

- 统一模型支持思考/非思考模式切换，控制思考预算；
- 预训练：大规模多语言/推理增强数据；
- 后训练：四阶段流程，强到弱蒸馏融合；
- MoE 模型通过 thinking mode 强化推理，支持 Agent/代码。

## 结论与局限

- 摘要级要点；thinking mode 增加推理成本/延迟；具体切换策略与预算控制以原报告为准。

## 本地 PDF

- 附件：[[attachments/papers/2025-Qwen3.pdf|2025-Qwen3.pdf]]
- 嵌入：

![[attachments/papers/2025-Qwen3.pdf]]

## B站讲解视频

- [【彻底解密Qwen3】逐行拆解qwen3底层架构！技术综述、源码狂飙，快慢思考、训练数据！ 通义大模型 大模型微调  通义千问大模型 ai大模型qwen](https://www.bilibili.com/video/BV1VHGcz3ET1)（卢菁博士 · 播放 1.5万）
- [Qwen3技术报告解读](https://www.bilibili.com/video/BV1VsJGzWE87)（李小羊学AI · 播放 1.0万）

## 中文精翻/精讲

- 中文版：[Qwen3 Technical Report 中文版（知乎）](https://zhuanlan.zhihu.com/p/1905937035509883544)

## 相关笔记

- [[第十二周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
