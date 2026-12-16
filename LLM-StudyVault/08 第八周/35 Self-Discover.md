---
title: "Self-Discover: Large Language Models Self-Compose Reasoning Structures"
plan_name: "SELF-DISCOVER"
source: "https://arxiv.org/pdf/2402.03620"
arxiv: "2402.03620"
week: "第八周"
stage: "第四十三天（4.3 Planning（4.3.3 反思））"
topic: "Agent"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/Agent"
---

# Self-Discover: Large Language Models Self-Compose Reasoning Structures

- **计划表名称**：SELF-DISCOVER
- **原论文链接**：https://arxiv.org/pdf/2402.03620
- **所属学习阶段**：第八周 · 第四十三天（4.3 Planning（4.3.3 反思））
- **笔记状态**：**摘要级**

## 核心问题与贡献

让 LLM 自我发现任务内在的推理结构：从推理模块库中选择/组合多个原子推理模块（如 critical thinking、step-by-step），形成显式推理结构再解码。

## 方法要点

- 四阶段：选择推理模块 → 适配描述 → 实现为推理结构 → 按结构执行；
- 针对具体任务自动生成结构，无需人工设计 prompt；
- GPT-4/PaLM 2 在 BigBench-Hard、MATH 等最高提升 32%，且比 self-consistency 省推理 token。

## 结论与局限

- 摘要级；依赖强模型自我规划能力；结构质量对结果影响大；模块库覆盖范围有限。

## 本地 PDF

- 附件：[[attachments/papers/2024-Self-Discover.pdf|2024-Self-Discover.pdf]]
- 嵌入：

![[attachments/papers/2024-Self-Discover.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [【Agent 设计模式】Reflexion：语言化反思+记忆，不改参数从失败中迭代改进](https://www.bilibili.com/video/BV1SMKs6vEwe)（古希腊掌管代码的神 · 播放 353）
  - [精读 Agent 相关论文—Reflexion: Language Agents with Verbal Reinforcement Learning(上)](https://www.bilibili.com/video/BV1si421Y7ph)（zidea2015 · 播放 1013）

## 中文精翻/精讲

- 解读：[谷歌 SELF-DISCOVER：大模型自我组成推理结构（领研网）](https://www.linkresearcher.com/theses/66c855b6-b966-4444-9655-161c743f7605)

## 相关笔记

- [[第八周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
