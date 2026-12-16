---
title: "GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers"
plan_name: "GPTQ"
source: "https://arxiv.org/pdf/2210.17323"
arxiv: "2210.17323"
week: "第四周"
stage: "第二十三天（2.3 模型压缩（2.3.1 量化 （GPTQ，AWQ），2.3.2，2.3.3））"
topic: "量化"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/量化"
---

# GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers

- **计划表名称**：GPTQ
- **原论文链接**：https://arxiv.org/pdf/2210.17323
- **所属学习阶段**：第四周 · 第二十三天（2.3 模型压缩（2.3.1 量化 （GPTQ，AWQ），2.3.2，2.3.3））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

一次性后训练权重量化方法，基于近似二阶信息（Hessian）逐列量化并补偿误差，可将 175B 模型压到 3–4 bit 且保持高精度；支持大批量生成加速。

## 方法要点

- 逐层量化：用校准数据求 Hessian 逆近似（OBQ 的近似）；
- 按列量化，把误差按 Hessian 约束补偿到未量化列；
- 支持 3/4-bit、group size，显著降低显存并加速解码。

## 结论与局限

- 摘要级要点；需要校准集与逐层重建；权重量化不直接降低计算 FLOPs（需配套 kernel）。

## 本地 PDF

- 附件：[[attachments/papers/2022-GPTQ.pdf|2022-GPTQ.pdf]]
- 嵌入：

![[attachments/papers/2022-GPTQ.pdf]]

## B站讲解视频

- [GPTQ&OBC：量化你的GPT【论文粗读·4】](https://www.bilibili.com/video/BV1TX4y1U74K)（小杨不努力0v0 · 播放 9183）
- [【29】 GPTQ：大模型量化论文解读【每天一个宝藏论文】](https://www.bilibili.com/video/BV1Y3d2BoELh)（海安雨 · 播放 1211）

## 中文精翻/精讲

- 解读：[【论文解读】GPTQ：用于 GPT 的精确后量化方法（知乎）](https://zhuanlan.zhihu.com/p/9270075965)

## 相关笔记

- [[第四周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
