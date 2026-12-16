---
title: "D-CPT Law: Domain-specific Continual Pre-Training Scaling Law for Large Language Models"
plan_name: "继续预训练中领域数据的scaling law"
source: "https://arxiv.org/pdf/2406.01375"
arxiv: "2406.01375"
week: "第十周"
stage: "第六十二天（7.3 预训练流程 7.4 预训练评估 7.5 继续预训练）"
topic: "预训练"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/预训练"
---

# D-CPT Law: Domain-specific Continual Pre-Training Scaling Law for Large Language Models

- **计划表名称**：继续预训练中领域数据的scaling law
- **原论文链接**：https://arxiv.org/pdf/2406.01375
- **所属学习阶段**：第十周 · 第六十二天（7.3 预训练流程 7.4 预训练评估 7.5 继续预训练）
- **笔记状态**：**摘要级**

## 核心问题与贡献

提出领域继续预训练（D-CPT）的 Scaling Law：预测不同“通用数据 : 领域数据”混合比例下的验证损失与下游表现，避免昂贵的网格搜索，并可跨模型规模外推。

## 方法要点

- 构建 D-CPT Law：拟合 loss 与混合比/训练 token/模型规模关系；
- 以少量实验拟合常数，预测最优混合比和目标性能；
- 跨领域/模型规模验证泛化。

## 结论与局限

- 摘要级；law 拟合依赖所选领域/基座模型，外推到完全不同分布需重新验证。

## 本地 PDF

- 附件：[[attachments/papers/2024-D-CPT-Law.pdf|2024-D-CPT-Law.pdf]]
- 嵌入：

![[attachments/papers/2024-D-CPT-Law.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [【垂域实操】继续预训练的数据配比与遗忘防御：D-CPT Law 与三招工程手段](https://www.bilibili.com/video/BV1T38t6eEtb)（古希腊掌管代码的神 · 播放 807）

## 中文精翻/精讲

- 翻译：[【论文翻译】D-CPT Law: 领域数据继续预训练 Scaling Law](https://onlyar.site/2024/07/16/NLP-D-CPT-Law-translation)

## 相关笔记

- [[第十周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
