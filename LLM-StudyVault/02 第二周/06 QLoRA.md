---
title: "QLoRA: Efficient Finetuning of Quantized LLMs"
plan_name: "QLoRA"
source: "https://arxiv.org/pdf/2305.14314"
arxiv: "2305.14314"
week: "第二周"
stage: "第九天（2.1 模型微调（2.1.3，2.1.5 - 2.1.9））"
topic: "LoRA"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/LoRA"
---

# QLoRA: Efficient Finetuning of Quantized LLMs

- **计划表名称**：QLoRA
- **原论文链接**：https://arxiv.org/pdf/2305.14314
- **所属学习阶段**：第二周 · 第九天（2.1 模型微调（2.1.3，2.1.5 - 2.1.9））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

在 4-bit 量化的冻结底座上微调 LoRA 适配器，把 65B 模型微调显存压到单张 48GB GPU，同时保持 16-bit 全量微调水平；提出 Guanaco 模型族。

## 方法要点

- 4-bit NormalFloat（NF4）量化 + 双重量化（double quantization）降低存储；
- Paged Optimizers 处理显存峰值；
- 梯度反向传播穿过冻结的 4-bit 量化权重进入 LoRA 适配器；Guanaco 65B 单卡 24 小时训练。

## 结论与局限

- 摘要级；4-bit 底座训练/推理依赖特定 kernel；量化误差在极端任务上的影响需评估。

## 本地 PDF

- 附件：[[attachments/papers/2023-QLoRA.pdf|2023-QLoRA.pdf]]
- 嵌入：

![[attachments/papers/2023-QLoRA.pdf]]

## B站讲解视频

- [【12】LoRA、QLoRA 讲解](https://www.bilibili.com/video/BV1euPkerEtL)（LLM张老师 · 播放 4.1万）
- [QLoRA：训练更大的GPT【论文粗读·5】](https://www.bilibili.com/video/BV1AX4y1a7jY)（小杨不努力0v0 · 播放 1.2万）
- [QLoRA_02_算法原理_深入解析](https://www.bilibili.com/video/BV1fw4m1v7xu)（唐国梁Tommy · 播放 4217）

## 中文精翻/精讲

- 精读：[论文精读：QLoRA: Efficient Finetuning of Quantized LLMs（知乎）](https://zhuanlan.zhihu.com/p/673765062)

## 相关笔记

- [[第二周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
