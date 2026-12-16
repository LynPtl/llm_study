---
title: "Reflexion: Language Agents with Verbal Reinforcement Learning"
plan_name: "Reflexion"
source: "https://arxiv.org/pdf/2303.11366"
arxiv: "2303.11366"
week: "第八周"
stage: "第四十三天（4.3 Planning（4.3.3 反思））"
topic: "Agent"
status: "精读"
tags:
  - "#type/paper-note"
  - "#topic/Agent"
---

# Reflexion: Language Agents with Verbal Reinforcement Learning

- **计划表名称**：Reflexion
- **原论文链接**：https://arxiv.org/pdf/2303.11366
- **所属学习阶段**：第八周 · 第四十三天（4.3 Planning（4.3.3 反思））
- **笔记状态**：**精读**（计划表重点关注）

## 核心问题与贡献

提出用语言反馈强化语言 agent：agent 在失败后口头反思（verbal reflection）并写入 episodic memory，在后续试验中利用该反馈改进决策，无需更新权重。

## 方法要点

- 执行任务 → 获得环境反馈 → 生成反思文本 → 存入记忆 → 下次尝试作为上下文；
- 可结合 actor / evaluator / self-reflection 角色；
- 在 HumanEval、HotPotQA、ALFWorld 等任务显著提升。

## 结论与局限

- 摘要级要点；依赖可靠的任务反馈/评估器；不改变模型参数，跨任务迁移有限。

## 本地 PDF

- 附件：[[attachments/papers/2023-Reflexion.pdf|2023-Reflexion.pdf]]
- 嵌入：

![[attachments/papers/2023-Reflexion.pdf]]

## B站讲解视频

- [精读 Agent 相关论文—Reflexion: Language Agents with Verbal Reinforcement Learning(上)](https://www.bilibili.com/video/BV1si421Y7ph)（zidea2015 · 播放 1013）
- [【103】. Reflexion：Agent经典论文精读【每天一个宝藏论文】](https://www.bilibili.com/video/BV1cJTb6BE3S)（海安雨 · 播放 672）

## 中文精翻/精讲

- 解读：[Reflexion: Language Agents with Verbal Reinforcement Learning（知乎）](https://zhuanlan.zhihu.com/p/2072334735695673175)

## 相关笔记

- [[第八周 阅读地图]]
- [[00 大模型自学计划阅读地图]]
