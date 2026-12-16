---
title: "ENGRAM: Effective, Lightweight Memory Orchestration for Conversational Agents"
plan_name: "Engram"
source: "https://arxiv.org/pdf/2511.12960"
arxiv: "2511.12960"
week: "第十一周"
stage: "第六十七天（5.4.3  DeepSeek mHC 5.4.4 Engram）"
topic: "前沿模型"
status: "待核实（链接与主题不符）"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# ENGRAM: Effective, Lightweight Memory Orchestration for Conversational Agents

- **计划表名称**：Engram
- **原论文链接**：https://arxiv.org/pdf/2511.12960
- **所属学习阶段**：第十一周 · 第六十七天（5.4.3  DeepSeek mHC 5.4.4 Engram）
- **说明**：清单链接 arXiv:2511.12960 对应 ENGRAM 会话记忆论文；计划主题 DeepSeek Engram 对应 arXiv:2601.07372，两份 PDF 均已下载。
- **笔记状态**：**待核实（链接与主题不符）**

## 核心问题与贡献

计划表第 67 天主题 5.4.4 指向 DeepSeek 的 Engram（Conditional Memory via Scalable Lookup，条件记忆/可扩展查表，arXiv:2601.07372）；但清单给出的链接 arXiv:2511.12960 实际是另一篇同名论文《ENGRAM: Effective, Lightweight Memory Orchestration for Conversational Agents》（面向会话 agent 的轻量记忆系统）。

## 方法要点

- 若读 DeepSeek Engram（2601.07372）：用 N-gram 查找引入条件记忆模块，把静态模式存储与动态计算分离，可将大参数表 offload 到主机内存；
- 若读清单链接（2511.12960）：用单一 router/retriever 管理 episodic/semantic/procedural 三类记忆记录。
- 建议按学习计划主题替换为 arXiv:2601.07372（待 owner/计划维护者确认）。

## 结论与局限

- 按清单链接读取时，内容并非 DeepSeek Engram；本笔记已标注该不一致，需确认后再精读。

## 本地 PDF

- 附件：[[attachments/papers/2025-Engram-Memory-Orchestration.pdf|2025-Engram-Memory-Orchestration.pdf]]
- 嵌入：

![[attachments/papers/2025-Engram-Memory-Orchestration.pdf]]

- 附件：[[attachments/papers/2026-DeepSeek-Engram-Conditional-Memory.pdf|2026-DeepSeek-Engram-Conditional-Memory.pdf]]
- 嵌入：

![[attachments/papers/2026-DeepSeek-Engram-Conditional-Memory.pdf]]

## B站讲解视频

- [给大模型增加记忆模块——浅谈DeepSeek最新提出的Engram创新架构](https://www.bilibili.com/video/BV1rpr4B2ERs)（作者武辰 · 播放 1.6万）
- [DeepSeek Engram 论文串讲：从 Memory Network 到 N-gram Embedding](https://www.bilibili.com/video/BV1x3zWB6EU6)（EZ-Encoder · 播放 6692）

## 中文精翻/精讲

- 解读：[Engram: DeepSeek 最新工作解读（技术栈）](https://jishuzhan.net/article/2012115170022703106)

## 相关笔记

- [[第十一周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
