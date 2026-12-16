---
title: "ZeroQuant: Efficient and Affordable Post-Training Quantization for Large-Scale Transformers"
plan_name: "ZeroQuant"
source: "https://arxiv.org/pdf/2206.01861"
arxiv: "2206.01861"
week: "第四周"
stage: "第二十二天（2.3 模型压缩（2.3.1 量化 （ZeroQuant，LLM.int8()，Smooth Quant）））"
topic: "量化"
status: "摘要级"
tags:
  - "#type/paper-note"
  - "#topic/量化"
---

# ZeroQuant: Efficient and Affordable Post-Training Quantization for Large-Scale Transformers

- **计划表名称**：ZeroQuant
- **原论文链接**：https://arxiv.org/pdf/2206.01861
- **所属学习阶段**：第四周 · 第二十二天（2.3 模型压缩（2.3.1 量化 （ZeroQuant，LLM.int8()，Smooth Quant）））
- **笔记状态**：**摘要级**

## 核心问题与贡献

端到端训练后量化（PTQ）方案，压缩大规模 Transformer 推理：细粒度 weight+activation 量化 + 逐层知识蒸馏 LKD + 高效推理后端。

## 方法要点

- 权重按 group 量化、激活按 token 量化（W8A8）；
- 无需原始训练数据的逐层蒸馏校准；
- 自定义 kernel 去除量化/反量化开销。

## 结论与局限

- 摘要级；8-bit 精度依赖校准数据与任务；工业级适用性需在具体模型验证。

## 本地 PDF

- 附件：[[attachments/papers/2022-ZeroQuant.pdf|2022-ZeroQuant.pdf]]
- 嵌入：

![[attachments/papers/2022-ZeroQuant.pdf]]

## B站讲解视频

- 暂无专门讲解；可看当天「主题视频」（来自《学习计划-资源拆解.md》）：
  - [NF4 量化讲解](https://www.bilibili.com/video/BV15y411a7so)

## 中文精翻/精讲

- 解读：[大模型量化技术原理-ZeroQuant 系列（掘金）](https://juejin.cn/post/7338284106797432873)

## 相关笔记

- [[第四周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
