---
title: "企业级 AI 雷达 003：Agent harness 设计是一项平台工程工作"
description: "Weave Intelligence《Agent harness design is a platform engineering job》全文翻译：同一模型只换 harness 带来 34 个百分点差距，上下文、能力、执行、评估四组件。文末一句话点评。"
excerpt: "Weave Intelligence《Agent harness design is a platform engineering job》全文翻译：同一模型只换 harness 带来 34 个百分点差距，上下文、能力、执行、评估四组件。文末一句话点评。"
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
原文：Weave Intelligence，《Agent harness design is a platform engineering job》，2026-11-27
https://weaveintelligence.io/blog/agent-harness-design-platform-engineering
译者注：AI 辅助翻译、作者核对数字与术语；术语首次出现加中文注释。

---

越来越多的平台工程团队被要求让 Agent 能够执行企业级任务。这把焦点推到了 Agent harness（运行层，模型外围把推理变成工作的整套机制）上。然而，企业 AI 项目仍然把相当大一部分精力花在同一个问题上：该统一选用哪个模型。

采购部门在对比各家供应商，架构委员会在争论上下文窗口大小，每一次指导委员会会议上都在传阅各类 Benchmark（基准测试）图表。但证据指向了别处。最常决定一个 Agent 能否完成任务的系统部分，并不是模型，而是模型外围的 harness；而作为 Agentic Platform（Agent 平台）中 Agent 基础设施的一部分，harness 正是企业需要自己构建的那一部分。Agentic Platform 让 Agent 能够大规模执行 path（路径），在提供必要上下文的同时强制执行 guardrails（护栏）和 Gate（验收检查点）。平台上的每一个 Agent，本质上都是运行在 harness 上的模型。

![图 1：Agentic Platform 参考架构，展示其三个层级：工具层、path 规范和 Agent 基础设施](/images/radar-003-figure1-agentic-platform.svg)

*图 1. Agentic Platform 参考架构，展示其三个层级：工具层、path 规范和 Agent 基础设施。图源：Weave Intelligence*

模型负责推理。harness 则是模型外围将推理转化为实际工作的一切机制：Agent 看到的上下文、它可以调用的工具、它在哪里运行，以及如何检查它的输出。在平台内部，harness 与治理（governance）和模型一起，构成 Agent 基础设施层的三个平面。这使得 harness 设计成了一项平台工程工作。AI 平台团队只需构建一次 harness，平台上运行的每条 path 都可以共享它。

## 证据：仅 harness 一项就带来 34 个百分点的差距

harness 在很大程度上也决定了 Agent 的表现好坏。以软件开发为例：给同一个模型 Claude Sonnet 4.5 分配来自 SWE-bench Verified Mini 的 50 个编程任务。使用 SWE-agent harness 时，它解决了其中的 68%；而使用 HAL Generalist Agent 时，它只解决了 34%（数据来自 Holistic Agent Leaderboard，2026 年 5 月 27 日采样）。模型和任务都保持不变，变化的只有 harness。

这 34 个百分点的差距比大多数情况都要大，而在同一对比中，o4-mini 的差距甚至更大，接近 48 个百分点。许多已公布的纯 harness 差异都在两位数以上。在这些对比中，同一批任务上 harness 带来的方差大约是模型方差的两倍（arXiv:2605.23950，第 4.1 节，2026 年 5 月）。目前的证据基数仍然较小。虽然 harness 和模型的相对重要性可能因工作负载而异，但这些发现为我们优先投入 harness 设计提供了理由。

## 什么是 Agent harness，它处于什么位置

harness 是包裹每次 Agent 运行的四个组件（上下文、能力、执行和评估）的集合，也是 Agent 完成工作的方式。你可以把它看作单个 Agent 外围的操作系统：它让运行环境清晰可读、具备能力、边界明确且受到检查。

单独的原始大语言模型（LLM）调用不提供持久化状态、工具权限、执行控制或端到端可观测性。没有 harness，Agent 就会凭假设行事，工具调用也会失去控制；循环会缺乏明确的停止条件，输出质量也无法得到验证。

在三层的 Agentic Platform 中，harness 位于 Agent 基础设施层内：

- **工具层（Tooling）：** 由各业务域自有的工具，例如用于软件开发的现有内部开发者平台（Internal Developer Platform，IDP），或与垂直业务相关的系统，如 CRM（用于市场和销售）或 ERP
- **path 规范（Path specifications）：** 一张可重复动作的地图
- **Agent 基础设施（Agent infrastructure）：** 引擎室，包含三个平面：harness、治理和模型

有必要把 harness 与相近概念区分开来。像 LangGraph 这样的框架是 harness 可能用于编排的工具，而 SDK 只是一个代码库。path 是定义，编排器（orchestrator）负责遍历这张图，而 harness 则是图运行所处的、由平台方拥有并配置好的环境。

模型供应商也会提供各自的 harness，例如 Claude Code 和 OpenAI Codex。它们对单个开发者和单个模型来说很好用。但企业仍然需要自己的 harness 体系，因为决定结果好坏的组件是企业特有的。上下文来自企业自身的目录和支撑记录，例如工单和架构决策记录（ADR）。Entitlement（工具调用授权）来自企业自身的身份提供商和策略引擎。审计追踪必须落入企业自身的账本。而且当团队切换模型或非工程职能部门接入时，同样的控制措施必须继续生效。供应商的 harness 可以作为企业更广泛 harness 体系中的一个执行选项，但它无法取而代之。

## Agent harness 的 4 个组成部分

每个组件都对应一个平台团队在 Agent 运行前必须回答的问题。无论属于哪个垂直领域或用例，这四个组件都会包裹每一次运行。

![图 2：Agent harness 的四个组成部分](/images/radar-003-figure2-four-components.svg)

*图 2. Agent harness 的四个组成部分。图源：Weave Intelligence*

### 上下文（Context）：Agent 知道什么

平台为每次运行组装上下文，并将其作为代码进行版本管理。path 定义流程。在上下文组装过程中，一条 path 会绑定到本次运行涉及的具体实体：服务、负责人、等级和数据密级。

上下文窗口是一个 token 预算。检索层、记忆层以及遥测数据都会消耗这个预算。因此，排序和截断属于平台层，而不是模型层。在上下文到达模型之前就应先进行过滤，因为发送超出 Agent 所需的信息可能会降低上下文窗口的有效性，并增加 token 成本。

这里的失效模式很隐蔽。当上下文缺失时，Agent 就会凭假设继续往下走，结果质量随之下降。

在重试时，harness 会把来自 Gate 的反馈添加到上下文中，包括 eval（评估）分数、失败检查的详情以及相关的测试输出。这些额外的信息依据能提高混合循环收敛的概率。

### 能力（Capability）：Agent 能做什么

能力通过白名单明确授予。网关让针对 Agent 行为的限制变得确定可控。通常有三种机制共同强制执行这一点：

- **工具注册表（Tool registry）：** 每个可调用的工具都以代码形式声明。如果工具不在注册表中，Agent 就无法通过 harness 访问它。
- **网关（Gateway）：** 所有调用的统一入口，将鉴权、限流和审计集中在一起。MCP 网关是常见选择，但 API 网关或工具代理（tool broker）也可以承担同样的角色。
- **工具调用授权映射（Entitlement map）：** 权限按 path 和按操作动词（verb）限定范围。

只有当每条外部访问路径都经过注册表和网关时，这项保证才成立。直接的网络访问、shell 访问、嵌入的凭证或未注册的 API 都可能绕过这些控制，因此必须通过沙箱和出口流量控制（egress controls）封堵这些通道。

### 执行（Execution）：Agent 在哪里以及如何运行

编排器负责调度步骤，并管理重试与交接。每次运行都会获得一个临时工作区（ephemeral workspace），即一个一次性的沙箱，在其中进行 lint（代码规范检查）以及执行构建和测试。隔离可以防止并发运行之间相互污染，并支持可比较、可复现的结果。可复现性还取决于锁定的依赖、稳定的测试夹具（fixtures）、版本化的模型以及记录下来的上下文。

单次运行遵循六个步骤：

- 启动一个干净的临时工作区。
- 将任务路由到已获批准的模型。
- 执行步骤并对会话状态做检查点（checkpoint）保存。
- 在工作区中运行 lint，随后运行构建和测试。
- 输出产物（artifacts）和遥测数据以及结果。
- 销毁工作区，确保本地不保留任何内容。

现在把规模扩大到 200 个并发运行。容量、配额和成本会成为你的控制变量。如果没有编排和干净的会话处理，事情很快就会失控。

### 评估（Evaluation）：输出是否可接受

在运行开始前就定义好评估标准。这个 Gate 把概率性的结果转化为可控的验收决策。它包含三层：

- **确定性测试：** lint、构建和单元测试。只要测试环境受控，这些测试通常比基于模型的评估更便宜，并能给出明确的通过或失败结果。不过，庞大的测试套件仍然可能很慢或不稳定（flaky）。
- **概率性评估：** 由裁判（judge，可以是独立的子 Agent）进行的基于评分标准（rubric）的评估。这类评估本质上仍是概率性的。
- **准入与回滚规则：** 在运行开始前就定义好什么可以发布、什么需要重试，以及什么必须回滚。

这里的工程设计启发式原则是：尽可能用确定性手段，必要时再用概率性手段。失败运行的输出会成为下一次尝试的上下文，这有助于循环收敛。但收敛并非必然，因此你仍然需要设置迭代次数上限、停滞检测和成本预算。

## 一套 harness，覆盖所有垂直领域

市场、销售、财务和研发领域的 Agent 都可以运行在同一套 Agent 基础设施之上。当垂直领域发生变化时，概念层面的 harness 与治理要求保持一致，变化的只是工具和 path。不过，控制的严格程度和具体实现细节仍会因各业务域在合规、数据主权、延迟和审计方面的要求不同而有所差异。

共享基础设施正是支持由平台团队统一负责的组织依据。跨领域的通用基础设施本来就是平台团队的职责，只需构建一次，即可供各个业务域使用。有些组织会把所有权拆分给平台、安全和 AI 基础设施团队，但核心底座依然锚定在统一的标准之上。

这正是 agentic enterprise（Agent 化企业）所依赖的基础。在 Agent 化企业中，各业务职能里如今由知识工作者承担的大部分工作将由 Agent 完成，而人类则引导它们朝向业务成果。要让这种模式跑通，每个职能部门的 path 都必须运行在同一套底座之上。如果每个团队各自独立地构建和集成 Agent，就会破坏这种做法。harness 正是共享底座与每次 Agent 运行交汇的地方。它在 Agent 基础设施层中构建一次，就能让每个新职能部门只需声明自己的 path 即可接入。这里有一个检验你的方法是否奏效的实用标准：如果你的第四条 path 需要自己单独的编排器，那你就不是在迈向 Agent 化企业，而只是拥有了几个恰好共用同一个云账号的 Agent 而已。把 harness 当作面向内部客户的产品来对待，按照服务多类用例的标准来构建它。harness 设计属于平台工程：它是企业里每个 Agent 获取上下文、控制机制和检查手段的唯一统一入口。不妨去了解下 Agent 工具生态格局，看看各团队在 harness 的每个组成部分上都在使用哪些工具。
---

**一句话点评：** Claude Code、Codex 这类 harness 本体会越来越趋同，企业真正要自建的差异化不在循环本身，而在给 Agent 供给的上下文、权限与 Gate 这套环境。

---
