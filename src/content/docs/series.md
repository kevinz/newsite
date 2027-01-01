---
title: 系列总览
description: DevOps Gold 的持续系列与企业级 AI 雷达：以「环境供给」为主线，讨论 Agent 的行动环境、记忆与上下文、可观测性与证据，以及模型层工程。
---

DevOps Gold 讲**企业级 Agent 系统架构**——让 Agent 在企业里可信地工作。文章按系列组织，主线只有一条：**Agent 本身正在趋同，差异化在环境供给**。SRE 只是第一个住民，各种工作角色的 Agent 都适用同一套模型，系列会随之扩展。五个系列分别回答环境供给的五个问题——Agent 在哪里行动、它记得什么、业务层定义有争议时谁说了算、它的行为如何被观测与审计、以及它依赖的模型层如何工程化。

这个站讲的是新路线，不是旧路线的维护手册：Agent 行业本身还新，路线没有定型，所以每篇先讲 why 和 what——为什么旧做法不够了、新路线长什么样——how 只讲到能验证判断的程度。新的实验、新的信息会持续进到对应系列里，索引随之更新。

写法是个人发现式的：每篇记录一次认知更新——我原来怎么想、撞到了什么、做了什么实验、现在怎么看、还没想清什么。主张文与学习笔记用类型标签区分（原创 / 行业译介 / 评论 / 授权翻译），数字与结论以实际跑过的实验为准，预测被证伪也会照实写。

## Agentic Platform Kernel

Agent 的行动环境怎么供给：Project 所有权、Golden Path、确定性 Gate、持久执行与 Evidence。代码与决策记录在 GitHub：[kevinz/env-kernel](https://github.com/kevinz/env-kernel)。

### 五根柱子——这个系列的地图

Agent 本身正在趋同，差异化在环境供给。这个系列把「环境」拆成五根柱子：它住在哪、手里拿什么、谁能说不、人怎么点头、事后拿什么交代。每柱一篇代表作，配一个可点开看的真实演示——不是示意图，是 CI 里真跑的集群证据。演示入口：[agenv.pages.dev](https://agenv.pages.dev/)。

1. **环境**——先划地，再谈能干什么。Agent 住在一个有 owner、有边界的 Project 里，边界之外它看不见也碰不着。代表作：[Agent 本身趋同，差异化在环境供给](/blog/agentic-platform-kernel-environment-supply/)。演示看环抱图：Agent 被环境实体环绕的全景。
2. **句柄**——不发钥匙，发一次性通行证。Agent 拿到的不是密钥，是对某个动作的受限引用，过期作废、可撤销。代表作：[别给 Agent 发长期工牌](/blog/agentic-platform-kernel-agent-credential/)。演示看撤销后旧通行证被拒（403）。
3. **Gate**——说不的不是另一个 AI，是确定性规则。策略在执行前判、指标在执行后判，判定不靠模型心情。代表作：[Gate 有两种形态，缺一不可](/blog/agentic-platform-kernel-hybrid-gate/)。演示看策略收紧后危险动作被拦、正常动作照常。
4. **审批**——人审的不是细节，是意图对没对齐。审批绑定提案摘要，看得见改什么、批的是哪一版。代表作：[审批不是审查细节，是对齐意图](/blog/agentic-platform-kernel-approval-intent/)。演示看正常调用全线：提案→审批→执行→证据。
5. **证据**——每一次放行和拦截都留痕，事后能复盘、能对比、能交代。原创代表作在建，先看[雷达 005：平台必须为其 Agent 的所作所为给出交代](/blog/radar-005-evidence-rings/)。演示看 Run Delta：本次运行与基线的语义差异。

环境定边界，句柄定手里有什么，Gate 在调用时判定，审批把人的意图钉在判定之前，证据把判定之后的一切留下来——五柱是一条线上的五站，不是五个孤岛。术语速记：Project 是应用系统 × 环境的行动单元；句柄是对动作的受限引用而非密钥；Gate 是确定性判定门；EvidenceBundle 是一次运行的证据包。

文章清单（按时间）：

- [Agent 本身趋同，差异化在环境供给](/blog/agentic-platform-kernel-environment-supply/)（2026-12-18）
- [Project 是什么：应用系统 × 环境，和四种所有权形态](/blog/agentic-platform-kernel-project-ownership/)（2026-12-22）
- [Gate 有两种形态，缺一不可](/blog/agentic-platform-kernel-hybrid-gate/)（2026-12-22）
- [意图可以人人提，生产不能人人捅](/blog/agentic-platform-kernel-intent-frontdoor/)（2026-12-28）
- [企业平台最容易长成的四种样子](/blog/agentic-platform-kernel-platform-four-shapes/)（2026-12-28）
- [别给 Agent 发长期工牌](/blog/agentic-platform-kernel-agent-credential/)（2026-12-28）
- [审批不是审查细节，是对齐意图](/blog/agentic-platform-kernel-approval-intent/)（2026-12-28）
- [人变少了，边界更要划清](/blog/agentic-platform-kernel-multi-project-boundary/)（2026-12-28）

后续路线图：Hybrid Golden Path → 持久执行与 Evidence → 五幕演示复盘。

## Agent 记忆系统

Agent 的上下文怎么供给：记忆的写入、压缩、检索与遗忘，以及这些机制在真实噪声下的失效方式。以可复现实验为主，结论先行、数据跟上。

- [Agent 记忆不是魔法，它是一个存储引擎](/blog/agent-memory-is-a-storage-engine/)（2026-12-18）

后续路线图：我预测错了一次（三组实验复盘）→ 记忆是一种资源（owner、边界与生命周期）。

## 企业上下文

业务层定义有争议时，企业上下文谁说了算、归谁所有。指标定义、业务规则、那条只有老员工知道的口径——真值不是被发现的，是被裁决的；裁决之后还要分发到 Agent 的每一次检索里。

- [活跃客户，到底谁说了算](/blog/enterprise-context-01-active-customer/)（2026-12-24）
- [企业上下文归谁所有](/blog/enterprise-context-02-context-ownership/)（2026-12-24）

后续路线图：AI 起草定义的签字权 → 口径变更的分发与过期通知。

## 可观测性 2.0

反馈与证据怎么供给：宽事件、列式存储与 BubbleUp 如何改变故障定位的方式，以及为什么可观测性是 Agent 环境供给的一部分，而不只是人的仪表盘。

首篇筹备中。路线图：列式存储为什么适合宽事件 → 从指标告警到宽事件探索。

## AI Infra 学习笔记

模型层怎么工程化：推理工程、后训练与本地部署的动手记录。这一系列是学习输出，标注为学习笔记，不冒充生产经验。

子线「AI 的母语」：当 AI 成为代码的主要作者，编程语言的设计目标从「人写得舒服」变成「机器能验证」——语言是环境供给的一层，编译器与证明检查器是这一层的 Gate。先以子线试两篇，再决定是否升格独立栏目。

- [AI 写代码之后，编程语言在比什么](/blog/ai-native-language-01-verifiability/)（2026-12-21，「AI 的母语」第 1 篇）
- [Rattle：Anthropic 把「证明代码正确」做成了语言](/blog/ai-native-language-02-rattle/)（2026-12-21，「AI 的母语」第 2 篇）

后续路线图：AI 写 Rust 为什么先被编译器骂一顿反而更可信 → Hylo 取消引用；本地模型服务的吞吐与延迟调优记录 → 后训练实验的最小闭环。

## 企业级 AI 雷达

追踪企业级 Agent 架构的外部信号：值得看的原文全文翻译，只加一句话点评。判断标准不变——先建身份、Gate 与证据这条问责链，其余都是扩展。

- [雷达 001：Agent 基础设施是机房，不是配件](/blog/radar-001-agent-infrastructure/)（2026-12-21，Weave Intelligence 全文翻译）
- [雷达 002：什么是 Agentic Platform？](/blog/radar-002-what-is-agentic-platform/)（2026-12-21，Weave Intelligence 全文翻译）
- [雷达 003：Agent harness 设计是一项平台工程工作](/blog/radar-003-agent-harness-design/)（2026-12-21，Weave Intelligence 全文翻译）
- [雷达 004：什么是 AI 软件工厂？](/blog/radar-004-ai-software-factory/)（2026-12-21，Weave Intelligence 全文翻译）
- [雷达 005：平台必须为其 Agent 的所作所为给出交代](/blog/radar-005-evidence-rings/)（2026-12-22，CNCF 全文翻译）
- [雷达 006：掌控 harness，才能拥有你的主权](/blog/radar-006-control-the-harness/)（2026-12-22，CNCF 全文翻译）
- [雷达 007：当黄金路径变成黄金笼子](/blog/radar-007-golden-cages/)（2026-12-22，platformengineering.com 全文翻译）
- [雷达 008：我们正在进入软件奇点](/blog/radar-008-software-singularity/)（2026-12-22，Boris Cherny 全文翻译）
