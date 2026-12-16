---
title: "Tree of Thoughts: Deliberate Problem Solving with Large Language Models"
plan_name: "TOT"
source: "https://arxiv.org/pdf/2305.10601"
arxiv: "2305.10601"
week: "第七周"
stage: "第四十天（4.3 Planning（4.3.1 基础方法））"
topic: "Agent"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/Agent"
---

# Tree of Thoughts: Deliberate Problem Solving with Large Language Models

- **计划表名称**：TOT
- **原论文链接**：https://arxiv.org/pdf/2305.10601
- **所属学习阶段**：第七周 · 第四十天（4.3 Planning（4.3.1 基础方法））
- **笔记状态**：**摘要级**

## 核心问题与贡献

把 CoT 扩展为树搜索：将推理拆成多个连贯的“思维”单元，允许生成多分支、自我评估与回溯，解决需要探索/前瞻的决策问题。

## 方法要点

- 每步生成多个候选 thought；
- 用 LLM 自我评估/投票给候选打分；
- BFS/DFS + 剪枝搜索，选择最优路径；在 24 点、创意写作等任务显著提升。

## 结论与局限

- 摘要级；多次 LLM 调用导致成本高；状态评估由 LLM 完成，可能不可靠；搜索空间大。

## 本地 PDF

- 附件：[[attachments/papers/2023-Tree-of-Thoughts.pdf|2023-Tree-of-Thoughts.pdf]]
- 嵌入：

![[attachments/papers/2023-Tree-of-Thoughts.pdf]]

## B站讲解视频

- [【论文讲解】Tree of Thoughts：如何使用大语言模型有意识地解决问题（附论文链接和代码）](https://www.bilibili.com/video/BV1td4y1f7YC)（AInsight · 播放 6131）
- [10分钟理解Tree of Thoughts思维树](https://www.bilibili.com/video/BV1Gz4y1p7Du)（ranchlai · 播放 1.1万）

## 中文精翻/精讲

- 解读：[《Tree of Thoughts》论文解读（CSDN）](https://blog.csdn.net/qq_41731861/article/details/132775636)

## 相关笔记

- [[第七周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
