---
title: "Agent 记忆不是魔法，它是一个存储引擎"
description: 把 Agent 记忆当向量库，是把索引当数据库。跑完三组实验后我的判断变了：记忆是存储引擎问题——admission、coverage、provenance、版本链、verifier。
excerpt: "把 Agent 记忆当向量库，是把索引当数据库。跑完三组实验后我的判断变了：记忆是存储引擎问题——admission、coverage、provenance、版本链、verifier。"
date: 2026-12-18
authors:
  - benz
tags:
  - 原创
  - Agent 记忆系统
  - Agent 可操作平台
draft: false
---

> Ben Zeng，平台工程 / AI Infra 架构师。这是「Agent 记忆系统」系列的第一篇，只讲一个判断；实验细节在后续篇章展开，系列索引见[系列总览](/series/#agent-记忆系统)。

![Agent 记忆是存储引擎：原始对话 WAL 经 Observer 压实为观察日志（物化视图），加载进上下文窗口；语义压缩有损不可逆是类比断裂点](/images/agent-memory-storage-engine-hero.svg)

:::note[判断]
记忆系统的可靠性不在模型层，在系统层。Agent 记忆不是魔法，它是一个存储引擎。
:::

## 十个探针，只活下来一两个

没深入之前，我把 Agent 记忆想成一个向量库：把对话切块、嵌入、存起来，需要时检索最相关的几段，塞回上下文。很多产品就是这么做的，我也觉得这就是记忆。

后来我跑了一个实验。构造一段长对话，里面埋了十个关键事实：预算上限、一条「不得周五发布」的禁令、部署机房、集群 ID、被推翻的旧决定，其余全是重复的日常噪声。然后让一个 7B 小模型扮演 Observer（观察者），把对话压缩成观察日志——这是 Mastra 的 Observational Memory 路线，写路径先结构化，读的时候直接加载，不做检索。

跑之前我先写下预测：7B 世界知识少，不等于不会；注意力够用，数字和否定都能保住，只要指令不允许它丢，它就不会丢。

结果十个探针**只活下来一两个**。否定和禁令全丢，集群 ID 丢了，397 天的保留期丢了。日志里满满几十条，全是日常噪声的逐条枚举。更糟的是，日志里没有的东西，答题的模型没有说不知道，它编了一个：周五可以发布。

我预测错了。错的那一步很具体：我以为问题在容量，实际上问题在**准入**。模型分不清信号和噪声，压缩本身就是允许丢，真正的问题是谁决定丢什么。

## 错不在容量，在准入

这个决定，在存储系统里我见过。它叫 cache admission（缓存准入）。顺着这条线往下看，整个记忆系统变成了我熟悉的东西：

原始对话是 WAL（预写日志），只追加、不修改，是真相源。观察日志是 materialized view（物化视图），预先算好，读时直接加载。向量库是 index，不是存储引擎——把索引当数据库，是向量记忆路线的原罪。上下文窗口是 working set（工作集），贵、快、有限。Observer 做的是 log compaction（日志压实）：写路径多花算力，换读路径便宜。Reflector（反思器）是 major GC（全量垃圾回收）。遗忘是语义版的 cache eviction（缓存淘汰）。

三个核心难题也都有经典翻译。何时记，是 admission。何时改，是 coherence（一致性）加 MVCC（多版本并发控制）：新事实 supersede（取代）旧事实，带有效期，旧版本不删除，这样既能答「现在住哪」，也能答「去年住哪」。怎么防腐烂，是 GC 加 compaction。

业界几条新路线，表面看各不相同，底下是同一个模式。Mastra 用单一线性观察日志，无检索，稳定前缀吃 prompt cache。Agent Zero 用三份并行视图加 agentic search。EverMemOS 把记忆切成带有效期的结构化单元，再混合检索。表示和读路径分三档，但共性一致：工作从读路径搬到写路径，时序是一等公民。（这几家的公开分数口径不一、不可横比，我只引用机制，不引用排名。）

## 类比的断裂点，才是要害

类比也有断裂的地方，而且断裂点正是要害。经典压实是无损的，有校验和；语义压缩有损且不可逆，什么相关取决于未来的问题，真相会漂移。所以记忆系统必须补三件套：provenance（溯源指针），每条事实能指回原始记录；原始日志保留，视图可以重算；eval（评测）和 verifier（验证器），写错了要能被发现。

## 模型没问题，管线在静默丢数据

后面我又补了两组实验。换大模型直调抽取，十个探针全保住，否定单列、旧值标 superseded（已被取代）——admission 失败可以被模型加规则消除。但把同一个大模型接回 Mastra 管线，批量灌入只观察到后半段，分块喂入只观察到前半段，事实静默消失。模型没问题，管线丢了数据。

这组对照把我的判断又往前推了一步：记忆系统的可靠性不在模型层，在系统层。物化视图必须有覆盖不变量——哪段原始记录已压实、哪段还在原始区、哪段被清理掉，必须可查。没有 **coverage 检查**，记忆就是在**静默丢数据**，只是丢得比向量库体面一点。

所以我现在的检查单是五件：admission policy（准入策略）、coverage invariant（覆盖不变量）、provenance 指针、superseded 版本链、verifier。五件齐了，记忆是一种资源，有 owner、有边界、有生命周期；缺了，它只是一个 prompt 技巧。

## 还没想清的

还没想清的是成本曲线。写路径用大模型，质量有了，账单也来了。能不能用大模型当老师，把 admission 的判断蒸馏进本地小模型？这是我下一步要跑的实验。

## 参考

- Mastra Observational Memory：[研究页](https://mastra.ai/research/observational-memory)、[文档](https://mastra.ai/docs/memory/observational-memory)、[开源实现](https://github.com/mastra-ai/mastra)（packages/memory）
- Agent Zero Memory: Provenance-Aware Long-Term Memory for LLM Agents，Wu & Zhu，[arXiv:2608.29606](https://arxiv.org/abs/2608.29606)
- EverMemOS: A Self-Organizing Memory Operating System for Structured Long-Horizon Reasoning，Hu et al.，[arXiv:2601.02163](https://arxiv.org/abs/2601.02163)，[开源](https://github.com/EverMind-AI/EverMemOS)
- LongMemEval 基准：[arXiv:2410.10813](https://arxiv.org/abs/2410.10813)
- 上述业界分数均为厂商/论文自报、口径不一，本文只引用机制；实验数字为本文实测，过程见系列第二篇。
