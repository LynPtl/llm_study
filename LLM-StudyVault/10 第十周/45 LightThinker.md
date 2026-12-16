---
title: "LightThinker: Thinking Step-by-Step Compression"
plan_name: "LightThinker: Thinking Step-by-Step Compression"
source: "https://arxiv.org/pdf/2502.15589v1"
arxiv: "2502.15589v1"
week: "第十周"
stage: "第六十天（6.7 推理链压缩）"
topic: "推理加速"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/推理加速"
---

# LightThinker: Thinking Step-by-Step Compression

- **计划表名称**：LightThinker: Thinking Step-by-Step Compression
- **原论文链接**：https://arxiv.org/pdf/2502.15589v1
- **所属学习阶段**：第十周 · 第六十天（6.7 推理链压缩）
- **笔记状态**：**摘要级**

## 核心问题与贡献

提出在推理过程中动态压缩中间思考步：将冗长 thought 压缩为紧凑 gist token 并丢弃原始推理链，显著减少上下文 token 与 KV cache。

## 方法要点

- 构造训练数据教模型“何时/如何压缩”；
- 把隐状态映射为 condensed gist tokens，删除原 thought token；
- 配套注意力 mask 与训练目标；论文报告压缩 50%+ token 仍保持效果。

## 结论与局限

- 摘要级；需微调模型；压缩可能丢失细节，对长链精确任务有风险。

## 本地 PDF

- 附件：[[attachments/papers/2025-LightThinker.pdf|2025-LightThinker.pdf]]
- 嵌入：

![[attachments/papers/2025-LightThinker.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [Chain of Draft: 通过简化中间推理过程提升大语言模型效率](https://www.bilibili.com/video/BV1Uz9RYVEEt)（机器不想学习ML · 播放 492）
  - [别再盲目堆GPU了！推理加速才是正途，推理加速全技术栈解读](https://www.bilibili.com/video/BV19eTMz2E87)（AI工程师Jason郭 · 播放 12.4万）

## 中文精翻/精讲

- 解读：[LightThinker: CoT 压缩新思路（知乎）](https://zhuanlan.zhihu.com/p/27403368628)

## 相关笔记

- [[第十周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
