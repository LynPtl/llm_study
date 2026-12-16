---
title: "Language Agent Tree Search Unifies Reasoning Acting and Planning in Language Models"
plan_name: "LATS"
source: "https://arxiv.org/pdf/2310.04406"
arxiv: "2310.04406"
week: "第八周"
stage: "第四十三天（4.3 Planning（4.3.3 反思））"
topic: "Agent"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/Agent"
---

# Language Agent Tree Search Unifies Reasoning Acting and Planning in Language Models

- **计划表名称**：LATS
- **原论文链接**：https://arxiv.org/pdf/2310.04406
- **所属学习阶段**：第八周 · 第四十三天（4.3 Planning（4.3.3 反思））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

首个统一 reasoning、acting、planning 的通用框架：将蒙特卡洛树搜索（MCTS）与 LLM agent 结合，配合 LM 价值函数与自我反思，利用外部环境反馈进行探索和决策。

## 方法要点

- 树节点为状态/动作序列；LLM 生成候选动作；
- LM 自评价值估计 + 环境反馈，做 MCTS 选择/扩展/回溯；
- 失败路径生成反思用于后续搜索；在编程、问答、Web 导航上表现强。

## 结论与局限

- 摘要级要点；大量 LLM/环境调用，计算成本高；价值函数估计噪声会影响搜索。

## 本地 PDF

- 附件：[[attachments/papers/2023-LATS.pdf|2023-LATS.pdf]]
- 嵌入：

![[attachments/papers/2023-LATS.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [【Agent 设计模式】Reflexion：语言化反思+记忆，不改参数从失败中迭代改进](https://www.bilibili.com/video/BV1SMKs6vEwe)（古希腊掌管代码的神 · 播放 353）
  - [精读 Agent 相关论文—Reflexion: Language Agents with Verbal Reinforcement Learning(上)](https://www.bilibili.com/video/BV1si421Y7ph)（zidea2015 · 播放 1013）

## 中文精翻/精讲

- 译文：[LATS（语言代理树搜索）中文译文（宝玉的分享）](https://baoyu.io/translations/ai-paper/language-agent-tree-search-unifies-reasoning-acting-and-)

## 相关笔记

- [[第八周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
