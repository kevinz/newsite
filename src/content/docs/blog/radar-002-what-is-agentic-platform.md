---
title: "企业级 AI 雷达 002：什么是 Agentic Platform？"
description: "Weave Intelligence《What is an Agentic Platform?》全文翻译：工具层、path spec、Agent 基础设施三层，以及为什么工作单元是 path 而不是 Agent。文末一句话点评。"
excerpt: "Weave Intelligence《What is an Agentic Platform?》全文翻译：工具层、path spec、Agent 基础设施三层，以及为什么工作单元是 path 而不是 Agent。文末一句话点评。"
date: 2026-12-21
authors:
  - benz
tags:
  - 行业译介
  - 企业级 AI 雷达
  - Agentic Platform
draft: false
---

> 「企业级 AI 雷达」栏目：追踪企业级 Agent 架构的外部信号，译介原文、只加一句话点评。本文为全文翻译，原文出处见下。

**Ben Zeng** · 企业级 AI 雷达 · 全文翻译
原文：Weave Intelligence，《What is an Agentic Platform?》，2026-11-10
https://weaveintelligence.io/blog/what-is-an-agentic-platform
译者注：AI 辅助翻译、作者核对数字与术语；术语首次出现加中文注释。

---

Agentic Platform（AxP，Agent 平台）是企业构建的数字环境，目的是让 AI Agent 能够在各个业务部门安全地开展工作。Agentic Platform 由 AI 平台团队与各业务部门协作，作为产品来打造。它们共享同一个底座：Agent 基础设施。搭建在这套基础设施之上的工具层和 path 因业务线而异，从而使平台变成例如 Agentic Engineering Platform、Agentic Sales Platform 或 Agentic Finance Platform。

![图 1：Agentic Platform 参考架构——工具层、path spec、Agent 基础设施三层](/images/radar-002-fig1-reference-architecture.svg)
*图 1. Agentic Platform 的参考架构，展示了其三个层级：工具层、path spec 和 Agent 基础设施。图源：Weave Intelligence*

Agentic Platform 分为三层。最上层是工具层，即各业务部门完成工作所需的软件和数据存储。中间层是 path spec，包括 agent path（供 Agent 遵循的规范）和确定性 path（流水线）。可以把它理解为穿过整个平台的导航图。最底层是 Agent 基础设施，顾名思义，就是支撑 Agent 运行的基础设施。

![图 2：Agentic Platform 的多种接入界面](/images/radar-002-fig2-interfaces.svg)
*图 2. Agentic Platform 可通过多种界面访问，具体取决于哪种方式最契合终端用户的工作流。图源：Weave Intelligence*

工作从哪个入口进来，Agentic Platform 就通过哪个界面提供服务。这个入口可能是聊天机器人、用户界面、定时任务，或是通过 API 或 MCP（Model Context Protocol，模型上下文协议）触发的信号。

Agentic Platform 不只是一个聊天机器人、一个模型或一个工作流引擎，尽管它可以把这些都作为组件包含在内。本文将探讨为什么 Agent 需要 Agentic Platform、每一层分别承担什么职责、path 如何在平台上运行、平台如何适配不同的业务线，最后再讨论该如何着手建设这样一个平台。

## 为什么 Agent 需要平台

给全员发前沿模型的许可证，并不是什么战略。要想让 Agent 自主工作并真正带来生产力提升，就必须在一个专门为它们优化的环境中加以管理。我们在最近的一篇文章中做过一个类比：你招了一个实习生，却从来不给做入职培训。结果他胡言乱语、毫无产出，你一点也不会意外。正常情况下，你在第一天就会给他一份手册、一张工牌、一套工具，还有一位评审人。Agent 也是如此。只有当环境具备以下四个条件时，才算为 Agent 做好了准备：可读（上下文有文档记录且机器可读）、可知（每个 Agent 都有身份、权限范围和预算）、可用（工具通过 Agent 可调用的接口暴露出来），以及可检（输出结果会对照 definition of done（完成定义）进行评估，失败情况会回流反馈）。这些要求共同构成了规范。Agentic Platform 能在整个企业范围内一次性满足这些要求，而不需要让各个团队各自为政、重复建设。

## 工作单元是 agent path，而不是 Agent

从技术角度来看，Agent 这种东西并不存在——至少在一次请求运行的那几秒或几分钟之外不存在。一个 Agent 本质上就是一次运行：运行前被定义，执行期间处于活跃状态，结束后被记录和核算。就像蜉蝣一样，它的生命周期非常短暂。真正持久存在的是 path。

![图 3：Agent 只存在几秒或几分钟，稳定可维护的单元是 agent path](/images/radar-002-fig3-agent-mayfly.svg)
*图 3. 一个 Agent 通常只存在几秒或几分钟。真正稳定、可维护的单元是 agent path。图源：Weave Intelligence*

path 是从意图到可用产出之间的一条可重复路线。agent path 指的是其中全部或部分步骤由 Agent 在共享的 Agent 基础设施上执行的 path。path 拥有输入、能力以及可对照策略进行校验的输出。每条 path 都有负责人、生命周期以及 definition of done。每当一条 path 被走完一遍，就会留下一次运行记录。Agentic Platform 负责承载这些 path，并产出对应的运行记录。我们在 *Why agents are mayflies* 一文中对此有更详细的讨论。

![图 4：市场团队创建营销活动简报的 agent path](/images/radar-002-fig4-marketing-path.svg)
*图 4. 一个供市场团队创建营销活动简报的 agent path。输入通过多种界面进入，能力在后台运行，输出是一份结构化简报。该 path 运行在 Agentic Platform 之上。图源：Weave Intelligence*

## 每一层的作用

如前所述，Agentic Platform 有三层：工具层、path spec 和 Agent 基础设施。下面我们来逐一详细说明。

### 工具层：实际工作发生的地方

工具层归属各条业务线：销售部门的 CRM（客户关系管理系统）、软件工程部门的 Git 仓库、财务部门的 ERP（企业资源计划系统），或市场部门的 CMS（内容管理系统）。平台不是去替换这些工具，而是通过 Agent 可调用的接口把它们开放出来。每个接口都有定义输入和输出的契约，并经过注册，以便各条 path 能够发现它。业务部门原本就拥有并熟悉这一层，因此所有权依然归他们保留。AI 平台团队的职责是实现可发现性和可访问性，而不是取代现有工具。

![图 5：Agentic Engineering Platform 的工具层](/images/radar-002-fig5-tooling-layer.svg)
*图 5. Agentic Engineering Platform 的工具层，展示了管理软件所需的各类工具。图源：Weave Intelligence*

### Path spec：平台的导航图

agent path 和流水线都会被文档化，从而让系统（而不仅仅是人）能够顺畅地在平台中导航。一份 path spec 定义了意图以及它所调用的能力，同时还定义了「完成」的标准是什么、由哪个 Gate 来做判定，以及这条路线是确定性的、概率性的，还是两者之间的循环。spec 由各业务线编写——因为那里的团队最清楚有价值的产出长什么样——然后由平台的 enablement function（赋能职能）进行评审和推广。这一层让企业的部落知识（只存在于老员工经验里、没写下来的隐性知识）变得可执行，把大多数组织从未正式成文的经验转化为明确定义的 path。

### Agent 基础设施：机房

这里是绝大部分工程建设发生的地方，包含三个独立部分。

![图 6：Agent 基础设施——harness、治理层、模型层](/images/radar-002-fig6-agent-infrastructure.svg)
*图 6. Agent 基础设施是 Agentic Platform 的共享底座，由 harness、治理层和模型层组成。图源：Weave Intelligence*

harness 是围绕单个 Agent 的操作系统。

**执行（Execution）**：编排、网关与模型路由、运行时及其沙箱。

**上下文（Context）**：服务图谱与本体、检索、记忆与状态，让 Agent 知道组织所掌握的信息。

**能力（Capability）**：工具网关、契约与注册中心，使 Agent 能够以受控的方式访问工具层。

**评估（Evaluation）**：evals、goldens 与 rubrics、回放，以及任何内容上线前 path 必须通过的变更安全 Gate。

正是 harness 让整个环境变得可读、可用且可检。

治理层面向所有 Agent 提供统一服务。身份系统为每个 Agent 赋予一个 workload identity（工作负载身份），并配套管理其密钥和预算。Agent 安全模块集中处理输出护栏、合规检查和数据防泄漏。Agent 可观测性提供链路追踪和审计日志，以及成本归因，用来搞清楚哪个 Agent 做了什么、花了多少钱。治理层是为整个 Agent 集群一次性建成的，而不是为每个 Agent 单独搭建，因为逐个管理 Agent 的治理只会留下一堆谁也审计不了的烂摊子。这一层正是让 Agent 变得「可知」的关键。

模型层涵盖模型供应商组合与推理端点，在有主权或运营要求时也包括自托管部署。人们很容易把这件事当成单纯的采购工作，但如果没人统一负责，最终每个团队都会各自去管模型路由、速率限制以及成本追踪。

基础设施中的每一个组件，都在回答以下三个问题之一：Agent 如何完成工作？谁被允许做什么？正在消耗什么样的智能能力？

## path 如何在平台上运行

当有任务需要处理时，它会通过某个界面被触发。这个界面可以是用户界面、聊天机器人、API 调用、MCP 服务器或自动化触发器，具体是什么界面并不重要。随后一条 agent path 被调用，这意味着 Agent 基础设施会读取它的规范，并开始一步步执行。沙箱被启动，身份完成绑定，上下文和能力被加载，接着便开始概率性推理。

path 分为三类。确定性 path 就是流水线：相同的输入产生相同的输出，它们早在 Agent 出现之前就已存在。概率性 path 是由 Agent 驱动的（这也是我们称之为 agent path 的原因）：模型负责干活，evals 和人类负责验证结果。

混合 path 则把前两者放进一个循环里。概率性步骤生成一个候选结果，确定性 Gate 对其进行评估，这个循环会一直持续，直到通过 Gate 或预算耗尽为止。Agentic Platform 上运行的大多数任务都将是混合型的，因为正是在这个循环中，自主性与安全性不再是一对非此即彼的权衡。

![图 7：混合循环：输出被质量 Gate 拦截直到达标](/images/radar-002-fig7-hybrid-loop.svg)
*图 7. 混合循环。未达到要求标准的输出会被质量 Gate 拦截，直到达标为止。图源：Weave Intelligence*

## 一个平台，多条业务线

组织里在 AI 上走得最远的第一个部门，十有八九是工程团队。但软件开发者用 AI 写代码，并不意味着你就成了一家 Agentic 企业。

研发业务线对应的实例是 Agentic Engineering Platform，也就是当 Agent 也成为用户之后，IDP（Internal Developer Platform，内部开发者平台）演进而成的形态。销售、市场、财务和临床团队使用的是同一套技术栈，只是在上面搭建了不同的工具层和不同的 path。底层的 Agent 基础设施保持不变。

这种一致性让一个平台能够服务整个企业，而不只是服务工程部门。这也是为什么 Agent 基础设施只有一个负责人，而 path 却有众多负责人。

path 之间还可以串联输入。一条趋势 path 负责对市场热点进行排序，一条规划 path 将其转化为议程，接着一条发布 path 再把议程变成排期在周一 09:30 发出的帖子。

多条 path 沿着价值流排列，共同指向一个业务结果，这就构成了我们在 *Thinking in Platforms* 一书中描述的 Paths to Outcome（通往结果的 path）模型。当走在这些 path 上的是 Agent 时，呈现出来的就是 Agentic Platform。

![图 8：面向内容价值流的 Paths to Outcome 模型](/images/radar-002-fig8-paths-to-outcome.svg)
*图 8. 面向内容价值流的 Paths to Outcome 模型，采用 Agent 优先的设计方法。图源：Weave Intelligence*

## 由谁来建设

Agent 基础设施只有一个负责人：AI 平台团队，该团队将其作为产品来构建和运营。团队成员包括一位 AI 平台负责人和一名产品经理，并由专精于 Agent 基础设施层各项能力的专家提供支持。此外，还有一个 enablement function 充当 AI 平台团队与各业务部门之间的桥梁。

工具层和 path 则有多个负责人：各自熟悉自身工作流的业务线。划分这些职责的规则很简单：path 的编写权下放给各业务线，而身份、预算、评估和审计则保持集中管控。我们在 *What is an AI platform team* 一文中详细介绍了该团队、其职能以及汇报关系。

## 平台如何演进

Agentic Platform 并不是从第一天起就为了实现完全自主而建的。在 *The four levels of agentic development* 中，我们用人类仍需承担多少工作作为衡量标准，描述了组织允许 Agent 走多远——从 Agent 辅助、人类执行，到 Agent 在护栏内自主发起工作。平台必须随着这种自主程度的提升而成长，每一个层级都会对平台提出新的要求。

在 Level 1，Agent 提供辅助，人类负责执行。平台需要一个网关、上下文以及一组初始的流水线。

在 Level 2，Agent 生成工作成果交由人类审批。平台需要增加「向 Agent 分派工作」（Dispatch Work to Agents）path 和 workload identity，同时还要增加一个审核队列，让 Agent 的输出在那里等待人工批准。

在 Level 3，Agent 在后台执行长周期运行的 path，人类负责编排。评估和混合循环成为重心，即便不是每一步都有人参与，治理体系也必须稳固有效。

在 Level 4，Agent 在护栏内主动发起 path，平台将它们视作与人类并列的一类用户。

这个顺序至关重要。那些试图在 Level 1 的 substrate（底层基座）上强行推进 Level 3 的组织，很可能会面临 Agent 跑得比护栏还快的风险。

## 如何起步

遵循平台工程十年来已经验证过的模式：把平台当作一个面向用户的产品来运营，而不是一个有结束日期的项目。

从一个 MVP（Minimum Viable Platform，最小可行平台）开始，把网关作为第一优先级。这是痛点最先出现的地方——尤其是在费用支出和模型供应商接入方面——也是单个核心基础设施组件见效最快的地方。从一开始就把身份、预算和评估内置进去，因为这些能力日后再补建的难度要大得多。

先把一条业务线的 path 接入平台，再接入十条，并且让那条业务线自己来编写这些 path。然后一个职能接一个职能、一条 path 接一条 path 地向外扩展。一个组织不会在某个星期二突然就变成 Agentic 企业。它是一次一条 path 这样逐步演进的，而 Agentic Platform 会让每新增一条 path 的成本都比上一条更低。

---

**一句话点评：** 工具层、path spec、Agent 基础设施这三层切法，和我说的「差异化在环境供给」是同一个判断——Agent 本体趋同，平台的活是把环境供给做好。

---
