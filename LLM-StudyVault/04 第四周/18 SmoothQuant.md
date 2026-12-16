---
title: "SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models"
plan_name: "SmoothQuant"
source: "https://arxiv.org/pdf/2211.10438"
arxiv: "2211.10438"
week: "第四周"
stage: "第二十二天（2.3 模型压缩（2.3.1 量化 （ZeroQuant，LLM.int8()，Smooth Quant）））"
topic: "量化"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/量化"
---

# SmoothQuant: Accurate and Efficient Post-Training Quantization for Large Language Models

- **计划表名称**：SmoothQuant
- **原论文链接**：https://arxiv.org/pdf/2211.10438
- **所属学习阶段**：第四周 · 第二十二天（2.3 模型压缩（2.3.1 量化 （ZeroQuant，LLM.int8()，Smooth Quant）））
- **笔记状态**：**摘要级**

## 核心问题与贡献

训练免费、通用 PTQ 方案，实现 LLM 的 W8A8 量化：观察到权重易量化而激活难量化（异常值），通过等价变换把量化难度从激活迁移到权重。

## 方法要点

- 离线引入平滑因子 s：Y=(X diag(s)^{-1})(diag(s)W)，数学等价变换；
- 把激活离群值缩小、权重相应放大后再量化；
- 支持大模型 W8A8、加速推理。

## 结论与局限

- 摘要级；超参 s 需按层/channel 搜索；INT8 在小 batch/特定算力下加速可能有限。

## 本地 PDF

- 附件：[[attachments/papers/2022-SmoothQuant.pdf|2022-SmoothQuant.pdf]]
- 嵌入：

![[attachments/papers/2022-SmoothQuant.pdf]]

## B站讲解视频

- [【18】 SmoothQuant：大模型量化论文解读【每天一个宝藏论文】](https://www.bilibili.com/video/BV1CkoPBbEyB)（海安雨 · 播放 887）
- [【模型压缩论文阅读】SmoothQuant: 用于大语言模型的准确高效的后训练量化方法](https://www.bilibili.com/video/BV12VUKBmE3Q)（星夜的雪 · 播放 618）

## 中文精翻/精讲

- 精读：[论文精读 - SmoothQuant 量化算法（知乎）](https://zhuanlan.zhihu.com/p/687030985)

## 相关笔记

- [[第四周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
