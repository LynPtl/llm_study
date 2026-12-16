---
title: "LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale"
plan_name: "LLM.int8()"
source: "https://arxiv.org/pdf/2208.07339"
arxiv: "2208.07339"
week: "第四周"
stage: "第二十二天（2.3 模型压缩（2.3.1 量化 （ZeroQuant，LLM.int8()，Smooth Quant）））"
topic: "量化"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/量化"
---

# LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale

- **计划表名称**：LLM.int8()
- **原论文链接**：https://arxiv.org/pdf/2208.07339
- **所属学习阶段**：第四周 · 第二十二天（2.3 模型压缩（2.3.1 量化 （ZeroQuant，LLM.int8()，Smooth Quant）））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

理解 Transformer 中系统性出现的异常值特征（outlier features），提出混合精度分解的 INT8 矩阵乘法，175B 模型可立即无损转 8-bit，推理显存减半。

## 方法要点

- 识别激活中约 0.1% 极端大的异常维度，对其保留 FP16 计算；其余做 vector-wise INT8 量化；
- 两阶段量化：权重/激活按行/列缩放后再量化；
- 无需训练，直接转换并用于推理。

## 结论与局限

- 摘要级要点；混合精度 kernel 在部分硬件/小 batch 下速度收益有限；异常值处理增加实现复杂度。

## 本地 PDF

- 附件：[[attachments/papers/2022-LLM-int8.pdf|2022-LLM-int8.pdf]]
- 嵌入：

![[attachments/papers/2022-LLM-int8.pdf]]

## B站讲解视频

- [【16】 LLM.int8()：大模型量化论文解读【每天一个宝藏论文】](https://www.bilibili.com/video/BV1BeoNB9EQP)（海安雨 · 播放 1382）

## 中文精翻/精讲

- 精讲：[AI 十大论文精讲（九）：LLM.int8() 无损失量化革命（阿里云）](https://developer.aliyun.com/article/1691675)

## 相关笔记

- [[第四周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
