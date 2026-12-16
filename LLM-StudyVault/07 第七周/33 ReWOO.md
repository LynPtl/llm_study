---
title: "ReWOO: Decoupling Reasoning from Observations for Efficient Augmented Language Models"
plan_name: "ReWOO"
source: "https://arxiv.org/pdf/2305.18323"
arxiv: "2305.18323"
week: "第七周"
stage: "第四十一天（4.3 Planning（4.3.2 规划））"
topic: "Agent"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/Agent"
---

# ReWOO: Decoupling Reasoning from Observations for Efficient Augmented Language Models

- **计划表名称**：ReWOO
- **原论文链接**：https://arxiv.org/pdf/2305.18323
- **所属学习阶段**：第七周 · 第四十一天（4.3 Planning（4.3.2 规划））
- **笔记状态**：**摘要级**

## 核心问题与贡献

提出 Reasoning WithOut Observation 范式，把推理与工具观察解耦：LLM 先一次性生成完整“计划 + 证据占位符”，再并行执行工具并回填 observations，减少重复调用与冗余提示。

## 方法要点

- Planner：生成带 E1/E2 证据占位符的推理计划；
- Worker：并行调用工具获取证据；
- Solver：结合证据生成最终答案；支持证据复用/缓存。

## 结论与局限

- 摘要级；一次性计划难以适应工具返回的意外信息（动态纠错弱）；计划错误会传播。

## 本地 PDF

- 附件：[[attachments/papers/2023-ReWOO.pdf|2023-ReWOO.pdf]]
- 嵌入：

![[attachments/papers/2023-ReWOO.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [两分钟搞懂 Plan and Solve：Agent 为什么要先做计划？](https://www.bilibili.com/video/BV1Ak5u6iEsV)（Fangfei的AI探索之地 · 播放 54）
  - [【Agent 范式】Plan-and-Execute vs ReAct：先规划再执行，长任务为什么要先拆](https://www.bilibili.com/video/BV1NqKW6oEEQ)（古希腊掌管代码的神 · 播放 688）
  - [智能体怎么规划！Plan-and-Solve 和 ReAct 有啥区别？](https://www.bilibili.com/video/BV1RYyuz2EYr)（图灵星球TuringPlanet · 播放 423）

## 中文精翻/精讲

- 翻译：[论文翻译 | ReWOO: 高效增强语言模型的解耦推理（CSDN）](https://blog.csdn.net/m0_49651195/article/details/142680639)

## 相关笔记

- [[第七周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
