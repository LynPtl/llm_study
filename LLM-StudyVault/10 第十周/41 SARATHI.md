---
title: "SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills"
plan_name: "SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills"
source: "https://arxiv.org/pdf/2308.16369"
arxiv: "2308.16369"
week: "第十周"
stage: "第五十八天（6.5.2 Sarathi（Chunked-prefill + Piggybacking Decodes））"
topic: "推理加速"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/推理加速"
---

# SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills

- **计划表名称**：SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills
- **原论文链接**：https://arxiv.org/pdf/2308.16369
- **所属学习阶段**：第十周 · 第五十八天（6.5.2 Sarathi（Chunked-prefill + Piggybacking Decodes））
- **笔记状态**：**摘要级**

## 核心问题与贡献

针对 prefill/decode 两阶段特性差异：提出 chunked prefills（把长 prefill 切块）与 decode-maximal batching（一块 prefill + 多个 decode 拼 batch），提升 decode 阶段计算利用率并减少流水线气泡。

## 方法要点

- 将 prefill 拆成等大 chunk，均匀化各微批处理时间；
- 混合 batching：每个 batch 由一个 prefill chunk + 多个 decode 请求构成，使 decode 接近 compute-bound；
- 配合流水线并行减少 bubbles。

## 结论与局限

- 摘要级；需要调度器改造；与后续 vLLM continuous batching / PD 分离等方案存在权衡。

## 本地 PDF

- 附件：[[attachments/papers/2023-SARATHI.pdf|2023-SARATHI.pdf]]
- 嵌入：

![[attachments/papers/2023-SARATHI.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [217. Chunked Prefill为什么要给长Prefill分块？【每天一个宝藏问题】](https://www.bilibili.com/video/BV12Xhw6YE5X)（海安雨 · 播放 1536）
  - [Chunked Prefill：大模型回答为什么会突然卡一下？｜AI Infra 图解10](https://www.bilibili.com/video/BV1y6p76EEMk)（图解AI_Infra · 播放 1386）

## 中文精翻/精讲

- 中文摘要：[SARATHI: Chunked Prefill 中文摘要解读](https://wentao.site/zh-cn/chunked_prefill_sarathi_summary)

## 相关笔记

- [[第十周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
