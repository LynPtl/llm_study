---
title: "DeepSeek V4"
plan_name: "DeepSeek V4"
source: "https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/blob/main/DeepSeek_V4.pdf"
week: "第十二周"
stage: "第七十五天（5.13 DeepSeek V4）"
topic: "前沿模型"
status: "摘要级（网络检索）"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# DeepSeek V4

- **计划表名称**：DeepSeek V4
- **原论文链接**：https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro/blob/main/DeepSeek_V4.pdf
- **所属学习阶段**：第十二周 · 第七十五天（5.13 DeepSeek V4）
- **其他链接**：arXiv:2606.19348（DeepSeek-V4 正式技术报告；计划表 HuggingFace 链接当前不可达，本地 PDF 取自 arXiv）。
- **笔记状态**：**摘要级（网络检索）**

## 核心问题与贡献

DeepSeek-V4 技术报告（2026-04）：V4-Pro 1.6T 总参数/49B 激活，V4-Flash 284B/13B，支持 1M token 上下文；架构用 Hybrid Attention（Compressed Sparse Attention CSA + Heavily Compressed Attention HCA）替换 MLA，引入 mHC 稳定信号传播 + Hash-MoE Bootstrap 训练稳定；强调长上下文 agent 效率（相对 V3.2 单 token FLOPs 约 27%、KV cache 约 10%）。

## 方法要点

- Hybrid Attention（CSA + HCA）；
- mHC（Manifold-Constrained Hyper-Connections）；
- Hash-MoE Bootstrap 稳定训练；
- 1M 上下文 + 高效推理聚焦 agent 场景。

## 结论与局限

- 摘要级（网络检索；清单中的 HuggingFace 链接当前 404/不可达，未直接读取原 PDF，请以官方报告为准核实细节）；报告自述部分维度落后闭源前沿模型。

## 本地 PDF

- 附件：[[attachments/papers/2026-DeepSeek-V4.pdf|2026-DeepSeek-V4.pdf]]
- 嵌入：

![[attachments/papers/2026-DeepSeek-V4.pdf]]

## B站讲解视频

- [DeepSeek V4 技术报告解读01：mHC 原理详解](https://www.bilibili.com/video/BV1iiGE6yEPa)（李小羊学AI · 播放 4244）

## 中文精翻/精讲

- 中文翻译：[DeepSeek-V4 中文翻译（博客园）](https://www.cnblogs.com/getmoon/p/20392181)

## 相关笔记

- [[第十二周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
