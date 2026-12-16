---
title: "Conan-embedding: General Text Embedding with More and Better Negative Samples"
plan_name: "CONAN"
source: "https://arxiv.org/pdf/2408.15710"
arxiv: "2408.15710"
week: "第一周"
stage: "第六天（1.7 Embedding）"
topic: "Embedding"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/Embedding"
---

# Conan-embedding: General Text Embedding with More and Better Negative Samples

- **计划表名称**：CONAN
- **原论文链接**：https://arxiv.org/pdf/2408.15710
- **所属学习阶段**：第一周 · 第六天（1.7 Embedding）
- **笔记状态**：**摘要级**

## 核心问题与贡献

面向 RAG 的通用文本 embedding 模型，核心是更充分地利用更多、更高质量的负样本提升对比学习效果；在中文/多语言 embedding 榜单表现领先。

## 方法要点

- 动态难负例挖掘：随训练进程持续引入当前模型更难区分的负例，而非只做一次性预处理；
- 利用更大规模、更多样的负例（跨样本/跨设备等方式）提升对比学习信号；
- 多阶段训练，结合大量标注与未标注数据（具体配比以原文为准）。

## 结论与局限

- 摘要级笔记，训练细节与消融待读原文；
- 依赖大 batch / 多卡负例通信，训练成本较高。

## 本地 PDF

- 附件：[[attachments/papers/2024-Conan-Embedding.pdf|2024-Conan-Embedding.pdf]]
- 嵌入：

![[attachments/papers/2024-Conan-Embedding.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [15分钟弄懂Token和Embedding -- 详解LLM与RAG的数据处理机制](https://www.bilibili.com/video/BV1oNv8BPE2m)（隔壁的程序员老王 · 播放 14.6万）
  - [大模型靠啥理解文字？通俗解释：词嵌入embedding](https://www.bilibili.com/video/BV1bfoQYCEHC)（通俗解释 · 播放 8.1万）

## 中文精翻/精讲

- 解读：[探索更强中文 Embedding 模型：Conan-Embedding](https://sechub.in/view/2948903)

## 相关笔记

- [[第一周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
