---
title: "DeepSeek-V3 Technical Report"
plan_name: "DeepSeek V3"
source: "https://arxiv.org/pdf/2412.19437"
arxiv: "2412.19437"
week: "第十一周"
stage: "第六十五天（5.3 DeepSeek V3）"
topic: "前沿模型"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/前沿模型"
---

# DeepSeek-V3 Technical Report

- **计划表名称**：DeepSeek V3
- **原论文链接**：https://arxiv.org/pdf/2412.19437
- **所属学习阶段**：第十一周 · 第六十五天（5.3 DeepSeek V3）
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

671B 总参数 / 37B 激活的 MoE 大模型：MLA + DeepSeekMoE + 无辅助损失负载均衡 + 多 token 预测（MTP）；14.8T tokens 预训练，SFT+RL 后训练，以低训练成本达到开源前沿水平。

## 方法要点

- Multi-head Latent Attention（MLA）压缩 KV cache；
- DeepSeekMoE：细粒度专家 + 共享专家，无辅助损失负载均衡避免性能损失；
- MTP 训练目标；FP8 混合精度训练，DualPipe 并行；
- 后训练：SFT + RL（GRPO 等）。

## 结论与局限

- 摘要级要点；MoE 推理需专家并行/负载管理；FP8 训练对硬件和数值稳定性要求高。

## 本地 PDF

- 附件：[[attachments/papers/2024-DeepSeek-V3.pdf|2024-DeepSeek-V3.pdf]]
- 嵌入：

![[attachments/papers/2024-DeepSeek-V3.pdf]]

## B站讲解视频

- [【论文精读】 Deepseek v3 MoE & MLA](https://www.bilibili.com/video/BV1dU9vYvE8c)（酸果酿 · 播放 9414）
- [Deepseek系列论文解读1【Deepseek-V3】【Deepseek-R1】](https://www.bilibili.com/video/BV18iNBehEwq)（DeepFinder · 播放 1.7万）

## 中文精翻/精讲

- 中文翻译：[DeepSeek-V3 技术报告（中文翻译）（知乎）](https://zhuanlan.zhihu.com/p/23581264942)

## 相关笔记

- [[第十一周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
