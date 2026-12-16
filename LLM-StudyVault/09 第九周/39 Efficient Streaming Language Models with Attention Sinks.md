---
title: "Efficient Streaming Language Models with Attention Sinks"
plan_name: "StreamLLM"
source: "https://arxiv.org/pdf/2309.17453"
arxiv: "2309.17453"
week: "第九周"
stage: "第五十四天（6.2 KV cache，6.4 推理评估）"
topic: "推理加速"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/推理加速"
---

# Efficient Streaming Language Models with Attention Sinks

- **计划表名称**：StreamLLM
- **原论文链接**：https://arxiv.org/pdf/2309.17453
- **所属学习阶段**：第九周 · 第五十四天（6.2 KV cache，6.4 推理评估）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

发现 attention sink 现象：保留最初几个 token 的 KV 就能让 window attention 在超出训练长度后仍保持性能；据此提出 StreamingLLM，可处理超长流式输入（论文演示 4M token）。

## 方法要点

- 注意力总会把大量权重分配给初始 token（即使语义无关）→ sink；
- StreamingLLM：缓存 [sink tokens] + 最近窗口内 KV，滑动窗口丢弃中间 KV；
- 无需微调，兼容预训练 LLM；相比 window attention 大幅恢复困惑度。

## 结论与局限

- 摘要级要点；丢弃中间 token 的精确检索能力有限（适合流式对话而非全历史精确回忆）；位置编码外推需特殊处理。

## 本地 PDF

- 附件：[[attachments/papers/2023-StreamingLLM-Attention-Sinks.pdf|2023-StreamingLLM-Attention-Sinks.pdf]]
- 嵌入：

![[attachments/papers/2023-StreamingLLM-Attention-Sinks.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [【8】KV Cache 原理讲解](https://www.bilibili.com/video/BV17CPkeEEzk)（LLM张老师 · 播放 10.7万）
  - [到底什么是KV Cache，为啥不是QKV Cache，一个动画彻底搞懂！](https://www.bilibili.com/video/BV1fcaN6fENi)（轩辕的编程宇宙 · 播放 8.4万）
  - [什么是缓存命中？8分钟说清楚KVCache与Prompt Cache](https://www.bilibili.com/video/BV1keLp6GERQ)（费曼学徒冬瓜 · 播放 10.4万）

## 中文精翻/精讲

- 论文笔记：[StreamingLLM（无需微调扩展无限长输入）论文笔记（知乎）](https://zhuanlan.zhihu.com/p/661059116)

## 相关笔记

- [[第九周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
