---
title: "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"
plan_name: "COT"
source: "https://arxiv.org/pdf/2201.11903"
arxiv: "2201.11903"
week: "第七周"
stage: "第四十天（4.3 Planning（4.3.1 基础方法））"
topic: "Agent"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/Agent"
---

# Chain-of-Thought Prompting Elicits Reasoning in Large Language Models

- **计划表名称**：COT
- **原论文链接**：https://arxiv.org/pdf/2201.11903
- **所属学习阶段**：第七周 · 第四十天（4.3 Planning（4.3.1 基础方法））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

提出少样本思维链 prompting：在示例中给出中间推理步骤，引导大模型生成推理链，显著提升算术、常识、符号推理能力；540B 模型 + 8 个 CoT 示例在 GSM8K 达到当时 SOTA。

## 方法要点

- prompt 中包含 (问题, 推理链, 答案) 的少样本示例；
- 模型解码时先生成推理步骤再给答案；
- 推理能力随模型规模出现“涌现”。

## 结论与局限

- 摘要级要点；效果依赖模型规模；CoT 增加 token 消耗/延迟，且可能产生看似合理但错误的推理链。

## 本地 PDF

- 附件：[[attachments/papers/2022-Chain-of-Thought.pdf|2022-Chain-of-Thought.pdf]]
- 嵌入：

![[attachments/papers/2022-Chain-of-Thought.pdf]]

## B站讲解视频

- [Chain of Thought论文、代码和资源【论文精读·43】](https://www.bilibili.com/video/BV1t8411e7Ug)（跟李沐学AI · 播放 11.0万）
- [【浙江大学-大模型原理与技术】3-2 思维链（CoT, ToT, GPT-o1）](https://www.bilibili.com/video/BV1TecTeoErX)（毛玉仁老师 · 播放 6.3万）

## 中文精翻/精讲

- 精读笔记：[【LLM/CoT】 Chain-of-Thought Prompting 论文阅读总结与思考（知乎）](https://zhuanlan.zhihu.com/p/662395070)

## 相关笔记

- [[第七周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
