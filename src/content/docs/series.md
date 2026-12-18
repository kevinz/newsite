---
title: 系列总览
description: DevOps Gold 的持续系列：以「环境供给」为主线，讨论 Agent 的行动环境、记忆与上下文、可观测性与证据，以及模型层工程。
---

DevOps Gold 的文章按系列组织。主线只有一条：**Agent 本体正在趋同，差异化在环境供给**。四个系列分别回答环境供给的四个问题——Agent 在哪里行动、它记得什么、它的行为如何被观测与审计、以及它依赖的模型层如何工程化。

写法是个人发现式的：每篇记录一次认知更新——我原来怎么想、撞到了什么、做了什么实验、现在怎么看、还没想清什么。主张文与学习笔记用类型标签区分（原创 / 行业译介 / 评论 / 授权翻译），数字与结论以实际跑过的实验为准，预测被证伪也会照实写。

## Agentic Platform Kernel

Agent 的行动环境怎么供给：Project 所有权、Golden Path、确定性 Gate、持久执行与 Evidence。代码与决策记录在 GitHub：[kevinz/agentic-platform-kernel](https://github.com/kevinz/agentic-platform-kernel)。

- [Agent 本体趋同，差异化在环境供给：一个以环境为中心的 Agentic Platform Kernel](/blog/agentic-platform-kernel-environment-supply/)（2026-12-18）
- 计划中：授权三分——RBAC 管控制面、Admission 管引用、Cedar 管数据面
- 计划中：Hybrid Golden Path——概率步与确定性 Gate 如何闭环

## Agent 记忆系统

Agent 的上下文怎么供给：记忆的写入、压缩、检索与遗忘，以及这些机制在真实噪声下的失效方式。以可复现实验为主，结论先行、数据跟上。

- 计划中：Observer 压缩为什么会丢掉否定句——一次预测被证伪的实验记录
- 计划中：写入路径结构化——主流 Agent 记忆框架的共同模式

## 可观测性 2.0

反馈与证据怎么供给：宽事件、列式存储与 BubbleUp 如何改变故障定位的方式，以及为什么可观测性是 Agent 环境供给的一部分，而不只是人的仪表盘。

- 计划中：列式存储为什么适合宽事件——一个可交互的解释
- 计划中：从指标告警到宽事件探索

## AI Infra 学习笔记

模型层怎么工程化：推理工程、后训练与本地部署的动手记录。这一系列是学习输出，标注为学习笔记，不冒充生产经验。

- 计划中：本地模型服务的吞吐与延迟调优记录
- 计划中：后训练实验的最小闭环
