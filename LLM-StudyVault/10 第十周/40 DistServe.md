---
title: "DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving"
plan_name: "DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving"
source: "https://www.usenix.org/system/files/osdi24_slides-zhong-yinmin.pdf"
week: "第十周"
stage: "第五十七天（6.5.1 Distserve（PD分离））"
topic: "推理加速"
status: "摘要级（网络检索）"
tags:
  - "#type/paper-note"
  - "#topic/推理加速"
---

# DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving

- **计划表名称**：DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving
- **原论文链接**：https://www.usenix.org/system/files/osdi24_slides-zhong-yinmin.pdf
- **所属学习阶段**：第十周 · 第五十七天（6.5.1 Distserve（PD分离））
- **本地 PDF 来源**：计划表链接为 OSDI slides；本地附件为同论文 arXiv:2401.09670 正式论文 PDF。
- **笔记状态**：**摘要级（网络检索）**

## 核心问题与贡献

提出 PD 分离（prefill/decoding 解耦）的 LLM 服务系统：把 prefill 与 decode 放到不同 GPU 资源池、分别优化并行策略，以 goodput（满足 TTFT/TPOT SLO 的请求率）最大化为目标；提出 placement/资源分配算法。

## 方法要点

- 观察：prefill 与 decode 混部互相干扰，且资源分配/并行策略耦合；
- 解耦两阶段，分别优化并行与资源；
- 基于 TTFT/TPOT SLO 的模拟器搜索最优切分与部署（OSDI'24，arXiv:2401.09670 同论文）。

## 结论与局限

- 摘要级（计划表链接为 OSDI slides）；需要跨池 KV cache 传输与调度；对 SLO 变量敏感，实现复杂。

## 本地 PDF

- 附件：[[attachments/papers/2024-DistServe.pdf|2024-DistServe.pdf]]
- 嵌入：

![[attachments/papers/2024-DistServe.pdf]]

## B站讲解视频

- [【RG 24 Fall】 DistServe: Disaggregating Prefill and Decoding for Goodput-optim...](https://www.bilibili.com/video/BV1MGrrY3EM8)（USTC-NHPCC · 播放 1425）

## 中文精翻/精讲

- 解读：[DistServe：Prefill/Decode 分离的 Goodput 优化服务（论文解读）](https://zenmind.me/specials/gpu-llm/papers/01-distserve)

## 相关笔记

- [[第十周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
