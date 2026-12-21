---
title: 系列总览
description: DevOps Gold 的持续系列与企业级 AI 雷达：以「环境供给」为主线，讨论 Agent 的行动环境、记忆与上下文、可观测性与证据，以及模型层工程。
---

DevOps Gold 讲**企业级 Agent 系统架构**——让 Agent 在企业里可信地工作。文章按系列组织，主线只有一条：**Agent 本体正在趋同，差异化在环境供给**。SRE 只是第一个住民，各种工作角色的 Agent 都适用同一套模型，系列会随之扩展。四个系列分别回答环境供给的四个问题——Agent 在哪里行动、它记得什么、它的行为如何被观测与审计、以及它依赖的模型层如何工程化。

这个站讲的是新路线，不是旧路线的维护手册：Agent 行业本身还新，路线没有定型，所以每篇先讲 why 和 what——为什么旧做法不够了、新路线长什么样——how 只讲到能验证判断的程度。新的实验、新的信息会持续进到对应系列里，索引随之更新。

写法是个人发现式的：每篇记录一次认知更新——我原来怎么想、撞到了什么、做了什么实验、现在怎么看、还没想清什么。主张文与学习笔记用类型标签区分（原创 / 行业译介 / 评论 / 授权翻译），数字与结论以实际跑过的实验为准，预测被证伪也会照实写。

## Agentic Platform Kernel

Agent 的行动环境怎么供给：Project 所有权、Golden Path、确定性 Gate、持久执行与 Evidence。代码与决策记录在 GitHub：[kevinz/env-kernel](https://github.com/kevinz/env-kernel)。

- [Agent 本体趋同，差异化在环境供给](/blog/agentic-platform-kernel-environment-supply/)（2026-12-18）
- 计划中：Project 是什么——应用系统 × 环境，和四种所有权形态
- 计划中：授权三分——RBAC 管控制面、Admission 管引用、Cedar 管数据面
- 计划中：Hybrid Golden Path——概率步与确定性 Gate 如何闭环
- 计划中：持久执行与 Evidence——崩了怎么办，审计为什么不是日志
- 计划中：五幕演示复盘——实证过程和还没证明什么

## Agent 记忆系统

Agent 的上下文怎么供给：记忆的写入、压缩、检索与遗忘，以及这些机制在真实噪声下的失效方式。以可复现实验为主，结论先行、数据跟上。

- [Agent 记忆不是魔法，它是一个存储引擎](/blog/agent-memory-is-a-storage-engine/)（2026-12-18）
- 计划中：我预测错了一次——三组实验如何把问题从模型层推到系统层
- 计划中：记忆是一种资源——owner、边界与生命周期

## 可观测性 2.0

反馈与证据怎么供给：宽事件、列式存储与 BubbleUp 如何改变故障定位的方式，以及为什么可观测性是 Agent 环境供给的一部分，而不只是人的仪表盘。

- 计划中：列式存储为什么适合宽事件——一个可交互的解释
- 计划中：从指标告警到宽事件探索

## AI Infra 学习笔记

模型层怎么工程化：推理工程、后训练与本地部署的动手记录。这一系列是学习输出，标注为学习笔记，不冒充生产经验。

- 计划中：本地模型服务的吞吐与延迟调优记录
- 计划中：后训练实验的最小闭环

## 企业级 AI 雷达

追踪企业级 Agent 架构的外部信号：译介值得看的原文，只加一句话点评。判断标准不变——先建身份、Gate 与证据这条问责链，其余都是扩展。

- [雷达 001：Agent 基础设施是机房，不是配件](/blog/radar-001-agent-infrastructure/)（2026-12-21，Weave Intelligence 全文翻译）
- [雷达 002：什么是 Agentic Platform？](/blog/radar-002-what-is-agentic-platform/)（2026-12-21，Weave Intelligence 全文翻译）
- [雷达 003：Agent harness 设计是一项平台工程工作](/blog/radar-003-agent-harness-design/)（2026-12-21，Weave Intelligence 全文翻译）
- [雷达 004：什么是 AI 软件工厂？](/blog/radar-004-ai-software-factory/)（2026-12-21，Weave Intelligence 全文翻译）
