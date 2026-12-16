---
title: "LLM+P: Empowering Large Language Models with Optimal Planning Proficiency"
plan_name: "LLM+P"
source: "https://export.arxiv.org/pdf/2304.11477v2"
arxiv: "2304.11477v2"
week: "第七周"
stage: "第四十天（4.3 Planning（4.3.1 基础方法））"
topic: "Agent"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/Agent"
---

# LLM+P: Empowering Large Language Models with Optimal Planning Proficiency

- **计划表名称**：LLM+P
- **原论文链接**：https://export.arxiv.org/pdf/2304.11477v2
- **所属学习阶段**：第七周 · 第四十天（4.3 Planning（4.3.1 基础方法））
- **笔记状态**：**摘要级**

## 核心问题与贡献

把经典规划器与 LLM 结合：LLM 把自然语言问题转换为 PDDL 形式，外部经典规划器求最优/可行计划，再由 LLM 转回自然语言；解决 LLM 长程规划不可靠。

## 方法要点

- LLM 充当自然语言 ↔ PDDL 翻译器；
- 调用 classical planner 搜索计划；
- 在多个规划 benchmark 上优于纯 LLM 方案。

## 结论与局限

- 摘要级；依赖问题能形式化为 PDDL，开放环境/不可形式化任务不适用；翻译错误影响结果。

## 本地 PDF

- 附件：[[attachments/papers/2023-LLM+P.pdf|2023-LLM+P.pdf]]
- 嵌入：

![[attachments/papers/2023-LLM+P.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [【浙江大学-大模型原理与技术】3-2 思维链（CoT, ToT, GPT-o1）](https://www.bilibili.com/video/BV1TecTeoErX)（毛玉仁老师 · 播放 6.3万）

## 中文精翻/精讲

- 解读：[LLM+P：赋予大语言模型最佳机器人规划能力（CSDN）](https://blog.csdn.net/python12222_/article/details/141559402)

## 相关笔记

- [[第七周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
