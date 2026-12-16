---
title: "Chain of Draft: Thinking Faster by Writing Less"
plan_name: "Chain of Draft: Thinking Faster by Writing Less"
source: "https://arxiv.org/pdf/2502.18600"
arxiv: "2502.18600"
week: "第十周"
stage: "第六十天（6.7 推理链压缩）"
topic: "推理加速"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/推理加速"
---

# Chain of Draft: Thinking Faster by Writing Less

- **计划表名称**：Chain of Draft: Thinking Faster by Writing Less
- **原论文链接**：https://arxiv.org/pdf/2502.18600
- **所属学习阶段**：第十周 · 第六十天（6.7 推理链压缩）
- **笔记状态**：**摘要级**

## 核心问题与贡献

提出 Chain of Draft（CoD）提示：模仿人类草稿式思考，用极简中间步骤（每步只保留关键信息）替代冗长 CoT；在准确率持平/更好的同时 token 可降至 CoT 的 7.6%。

## 方法要点

- few-shot prompt 示范“极简草稿”式推理（如每步不超过 5 词）；
- 零额外训练/模型改动；
- 在数学、常识、推理任务上与 CoT 对比。

## 结论与局限

- 摘要级；极简步骤可能丢失计算细节，需按任务设置字数上限；依赖模型遵循约束。

## 本地 PDF

- 附件：[[attachments/papers/2025-Chain-of-Draft.pdf|2025-Chain-of-Draft.pdf]]
- 嵌入：

![[attachments/papers/2025-Chain-of-Draft.pdf]]

## B站讲解视频

- [Chain of Draft: 通过简化中间推理过程提升大语言模型效率](https://www.bilibili.com/video/BV1Uz9RYVEEt)（机器不想学习ML · 播放 492）

## 中文精翻/精讲

- 解读：[【AI论文】Chain of Draft（草案链）：少写多思（CSDN）](https://blog.csdn.net/m0_66899341/article/details/145996290)

## 相关笔记

- [[第十周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
