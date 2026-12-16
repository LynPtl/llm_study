---
title: "Unlocking Efficiency in Large Language Model Inference: A Comprehensive Survey of Speculative Decoding"
plan_name: "Unlocking Efficiency in Large Language Model Inference:  A Comprehensive Survey of Speculative Decoding"
source: "https://arxiv.org/abs/2401.07851"
arxiv: "2401.07851"
week: "第十周"
stage: "第五十九天（6.6 投机解码）"
topic: "推理加速"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/推理加速"
---

# Unlocking Efficiency in Large Language Model Inference: A Comprehensive Survey of Speculative Decoding

- **计划表名称**：Unlocking Efficiency in Large Language Model Inference:  A Comprehensive Survey of Speculative Decoding
- **原论文链接**：https://arxiv.org/abs/2401.07851
- **所属学习阶段**：第十周 · 第五十九天（6.6 投机解码）
- **笔记状态**：**摘要级**

## 核心问题与贡献

首篇投机解码系统综述：形式化“draft→verify”加速框架，梳理草稿模型/验证策略、与采样兼容性、加速比分析等。

## 方法要点

- 小模型（或自回归头）快速生成多个候选 token，大模型一次前向并行验证；
- 按接受概率接受 token 并对拒绝位置重采样，保证输出分布不变；
- 分类对比不同 drafter 选择、验证与树状候选方法。

## 结论与局限

- 摘要级；加速比取决于 draft 模型质量与接受率；额外计算/显存开销；综述为主。

## 本地 PDF

- 附件：[[attachments/papers/2024-Speculative-Decoding-Survey.pdf|2024-Speculative-Decoding-Survey.pdf]]
- 嵌入：

![[attachments/papers/2024-Speculative-Decoding-Survey.pdf]]

## B站讲解视频

- [【LLM 原理】 高效推理 Speculative Decoding 投机探测采样](https://www.bilibili.com/video/BV1Vt3QzLEQ1)（五道口纳什 · 播放 4929）
- [AI INFRA 学习 04 - Speculative Decoding 实现方案](https://www.bilibili.com/video/BV1Q5KWzQEhn)（Se7en的架构笔记 · 播放 6249）

## 中文精翻/精讲

- 评述：[Unlocking Efficiency in LLM Inference: 投机解码综述 中文评述](https://www.themoonlight.io/zh/review/unlocking-efficiency-in-large-language-model-inference-a-compr)

## 相关笔记

- [[第十周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
