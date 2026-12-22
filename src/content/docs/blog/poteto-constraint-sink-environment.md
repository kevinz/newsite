---
title: "从土豆姐直播谈起：别再拿 Skill 兜底，把 Agent 约束下沉到环境层"
description: "靠 Skill 和提示词约束 Agent 最贵也最脆。云原生早有的策略引擎才是切入护栏最好的起点，硬约束应该沉淀为确定性的环境：策略、门禁与资源模型共同界定。"
excerpt: "靠 Skill 和提示词约束 Agent 最贵也最脆，策略引擎才是切入护栏最好的起点，硬约束应该下沉到环境层。"
date: 2026-12-22
authors:
  - benz
tags:
  - 原创
  - Agentic Platform Kernel
draft: false
---

> Ben Zeng，平台工程 / AI Infra 架构师。只讲一个判断：Agent 的硬约束不该散落在提示词里，而该下沉到环境层。

![Lauren Tan 软件工厂直播封面](/images/poteto-cover.svg)

*图源：Lauren Tan 直播《Software factories, the future of engineering, and mindset with Lauren Tan》，https://www.youtube.com/watch?v=7_kbBlaCQ9k*

最近一场直播聊到了一个热门却含糊的词——「软件工厂（software factory）」。2026 年 12 月 9 日，Lauren Tan（@poteto，社区常称「土豆姐」）与 Matt Palmer 在[一场 X 直播](https://www.youtube.com/watch?v=7_kbBlaCQ9k)《Software factories, the future of engineering, and mindset with Lauren Tan》里，先把这个词拆开了：工厂等于「触发器 + 循环」，真正要问的是这个循环值不值得自动化。别自动化烂循环，而应先从低信任走到高信任，再接自动触发器；判据之一，是能否让 Agent（智能体）做到 one-shot（一次成型）并自己合并 PR（Pull Request，拉取请求）。

从低信任走到高信任，靠什么守住底线？

## 约束 Agent 最好的切入点不是 Skill，而是云原生早有的 Policy

聊 Agent 护栏时，最容易让人一头扎进提示词和 Skill（技能规则），但最便宜、最硬的约束其实在云原生领域早就有现成答案：用代码写的 policy（策略），比如 OPA / Kyverno（云原生开源策略引擎）里的 admission（准入控制）这类 policy engine（策略引擎）。它在入口处做确定性拦截，不指望被约束方「记住规则」。**读者对 policy 已经有现成认知，这既是讨论 Agent 约束最好的切入点，也是最便宜、最硬的一层防线**——与其重新发明一套自然语言规范，不如直接把工程团队熟悉的策略引擎逻辑搬到 Agent 的运行边界上。

直播里提到的 Poteto Pyramid（土豆金字塔）信任成本阶梯，从下到上依次是代码库形状、静态分析、验证、文字规则、人工复核，原则是把纠正尽量往下层搬。放到这个阶梯里对比就更清楚：**靠自然语言和 Skill 约束 Agent，恰恰是最贵也最脆的一层**。Skill 全量注入持续吃掉上下文，有没有效还得靠 evals（评估集）反复证明；更关键的是，Agent 会忘，但 CI（持续集成）和策略引擎不会忘。直播中提到，语言本身是一种 Harness（运行约束框架），词汇量构成了提示精度的上限——把可靠性押在语言精度上，天生有天花板。哪怕开工前用类似 `grill-me` 这种先追问对齐意图、落成文档的做法，解决的也只是会话层对齐，替代不了运行时的硬约束。

## 约束不该散落在提示词里，而该沉淀为 Agent 运行的「环境」

:::note[判断]
靠 Skill 和提示词约束 Agent 最贵也最脆；读者早已熟悉的策略引擎才是切入护栏最好的起点。真正低成本、硬性的边界，应该用代码定义并收敛进确定性的「环境」——由策略、门禁与资源模型共同界定，且这套模式同样适用于运维与业务流程。
:::

顺着这个思路再往深走一步，硬约束不该散落在各次会话的提示词里，而该**把约束沉淀到确定性的「环境」里**，变成一等实体：policy、gate（门禁）和资源模型共同决定 Agent 能看什么、能调什么、满足什么条件才能放行。其中，执行流程本身跑在这个受约束的环境里——`GoldenPath`（黄金路径）定义的是受控的执行路径，而不是用来替代硬约束的文字规则；残留的软性提示与角色约定，则尽量做薄、收拢到 `AgentDefinition`（智能体定义）里。

从这个视角看，Poteto Pyramid 本质上是约束从会话层下沉到环境层。把金字塔的每一层翻译成环境里的约束实体，大致可以这样对应：

![Poteto Pyramid 信任成本阶梯到环境约束实体的映射：人工复核对应 Approval、文字规则对应做薄的 AgentDefinition、验证对应指标 Gate 与 EvidenceBundle、静态分析与代码库形状对应 Cedar Policy Gate 与资源边界](/images/poteto-mapping.svg)

*图：作者映射、非原直播内容。Poteto Pyramid 每一层翻译成环境里的约束实体。*

## Coding 只是环境中的一种活动，Golden Path 的边界远不止写代码

公平地说，[这场直播](https://www.youtube.com/watch?v=7_kbBlaCQ9k)聚焦在 coding（编码）阶段：用 fuzzing（模糊测试）与 property-based testing（基于属性的测试）把验证规模化、把可观测性当传感器层、让工程师下沉去做平台建设者或「园丁」，并强调反馈延迟是吞吐硬顶、产品先于工厂以及 100% 云端 Agent。对编码之后的运维与业务环境，直播里涉猎较少。

但 **Coding 本身就是项目环境里的一种活动**，它跑在具体的 project（项目）环境里，受仓库边界、权限和测试环境约束。一旦抬升到「环境供给」视角，Golden Path 便不止于写代码：

- 编码是项目环境内的一类活动，受策略、门禁和验证闭环约束；
- SRE（站点可靠性工程）Agent 在运维环境里做排障、变更与日常维护，同样需要策略准入、指标门禁、传感器与审批；
- 业务流程也可以按同样方式建模，把人工决策与自动执行编排进同一条 Hybrid Golden Path（混合黄金路径）。

无论是写代码、修故障还是推进业务流程，底层真正需要的都是有边界的环境，而不是不断膨胀的提示词模板。

## 从单仓库信任阶梯到企业多资源控制面，缺的是归属与边界层

我和这场直播的分歧不在「要不要把约束往下沉」，而在出发点不同。Lauren Tan 从单代码库的信任成本出发，在单仓库语境里非常务实；但进入多团队、多系统的企业现场，**单代码库的信任阶梯，到企业落地还缺归属权、身份与多资源控制面**。ownership（归属权）到底归谁、以什么身份跨仓库和工具调用资源、每次变更的证据怎么留存，这些在单仓库视角里很少展开。

如果把「触发器 + 循环」放到控制面里看，大致就对应 Golden Path 加上 Gate 与 Evidence（证据）。围绕这个判断，我们在 `env-kernel`（[kevinz/env-kernel](https://github.com/kevinz/env-kernel)）中收束了一个最小控制面：

这套最小控制面的资源清单与 Gate 形态放在文末附录，正文只留判断。

这套模型还在持续演进，也不打算包打天下。但回到开头的问题，判断其实很直接：让 Agent 稳稳走进生产，关键往往不在于再写一份更聪明的 Skill，而在于我们是否愿意从早已熟悉的策略引擎出发，把确定性约束沉进环境，用代码和边界替它守住底线，把自然语言留给意图表达与人机协作。

## 附录：env-kernel 最小控制面

- 九资源模型：`AgentDefinition`（智能体定义）、`GoldenPath`（黄金路径）、`PathRun`（路径运行实例）、`Trigger`（触发器）、`ToolGrant`（工具授权）、`ToolAdapter`（工具适配器）、`Approval`（审批）、`EvidenceBundle`（证据包）、`ResourceBinding`（资源绑定）。
- 双形态 Gate：一边是 Cedar policy gate（基于 Cedar 策略语言的声明式策略门禁），负责硬规则准入拦截；一边是指标 Gate，依据验证或观测指标决定是否放行。
- 两条底线：Agent 永不直接持有 secrets（密钥与凭据），且在机制上不允许自己审批自己的改动。

实现细节见 [kevinz/env-kernel](https://github.com/kevinz/env-kernel)。

## 参考

- Lauren Tan（@poteto）、Matt Palmer，《Software factories, the future of engineering, and mindset with Lauren Tan》（2026-12-09 X 直播录播）：https://www.youtube.com/watch?v=7_kbBlaCQ9k
- env-kernel 仓库：https://github.com/kevinz/env-kernel
