---
title: "AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration"
plan_name: "AWQ"
source: "https://arxiv.org/pdf/2306.00978"
arxiv: "2306.00978"
week: "第四周"
stage: "第二十三天（2.3 模型压缩（2.3.1 量化 （GPTQ，AWQ），2.3.2，2.3.3））"
topic: "量化"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/量化"
---

# AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration

- **计划表名称**：AWQ
- **原论文链接**：https://arxiv.org/pdf/2306.00978
- **所属学习阶段**：第四周 · 第二十三天（2.3 模型压缩（2.3.1 量化 （GPTQ，AWQ），2.3.2，2.3.3））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

激活感知的权重量化（weight-only）：发现只需保护约 1% 显著权重即可大幅降低量化误差，且显著性应由激活分布而非权重本身判断；用按通道缩放保护显著权重，避免混合精度。

## 方法要点

- 基于激活幅度识别显著通道，用 per-channel scale 放大显著权重、等效吸收到前层；
- 仅做权重低比特（如 W4A16）量化，硬件友好；
- 配套 TinyChat 推理加速（论文报告 3× 以上）。

## 结论与局限

- 摘要级要点；仍是 weight-only，激活未量化；极端校准分布可能影响显著性选择。

## 本地 PDF

- 附件：[[attachments/papers/2023-AWQ.pdf|2023-AWQ.pdf]]
- 嵌入：

![[attachments/papers/2023-AWQ.pdf]]

## B站讲解视频

- [【13】GPTQ、AWQ、GGUF等模型量化概念讲解](https://www.bilibili.com/video/BV1euPkerEun)（LLM张老师 · 播放 2.8万）
- [【14】 AWQ：大语言模型量化论文解读 【每天一个宝藏论文】](https://www.bilibili.com/video/BV1RuoFBvEm8)（海安雨 · 播放 2064）

## 中文精翻/精讲

- 精读：[【长文】【论文精读】 AWQ: Activation-aware Weight Quantization（知乎）](https://zhuanlan.zhihu.com/p/707526050)

## 相关笔记

- [[第四周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
