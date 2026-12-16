---
title: "ReAct: Synergizing Reasoning and Acting in Language Models"
plan_name: "React"
source: "https://arxiv.org/pdf/2210.03629"
arxiv: "2210.03629"
week: "第七周"
stage: "第四十天（4.3 Planning（4.3.1 基础方法））"
topic: "Agent"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/Agent"
---

# ReAct: Synergizing Reasoning and Acting in Language Models

- **计划表名称**：React
- **原论文链接**：https://arxiv.org/pdf/2210.03629
- **所属学习阶段**：第七周 · 第四十天（4.3 Planning（4.3.1 基础方法））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

提出交替生成“推理轨迹（Thought）”与“动作（Action）”的 ReAct 框架：推理帮助规划/追踪/纠错，动作与外部知识库/环境交互获取新信息；在问答/事实验证/交互决策任务上优于单独推理或单独 acting。

## 方法要点

- 少样本 prompt 示范 Thought→Action→Observation 循环；
- 模型可调用搜索/API 等工具，并用 observation 更新推理；
- 与 CoT、imitation learning 结合提升可控性。

## 结论与局限

- 摘要级要点；多步交互增加调用成本/延迟；容易陷入错误动作循环，需要工具设计与提示约束。

## 本地 PDF

- 附件：[[attachments/papers/2022-ReAct.pdf|2022-ReAct.pdf]]
- 嵌入：

![[attachments/papers/2022-ReAct.pdf]]

## B站讲解视频

- [ReAct代理论文与langchain源码解读](https://www.bilibili.com/video/BV1TC411H7Uz)（背包2004 · 播放 5028）
- [论文分享｜ICLR-23｜REACT: 语言模型结合推理和行动，动态构建prompt](https://www.bilibili.com/video/BV14h4y1p7ih)（揣摩研习社 · 播放 3948）

## 中文精翻/精讲

- 解读：[论文解读 | ReAct——LLM 推理范式 推理+动作](https://www.geyuyao.com/post/react)

## 相关笔记

- [[第七周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
