---
title: "Project 是什么：应用系统 × 环境，和四种所有权形态"
description: Agent 行动之前，先要回答它住在哪、能碰什么。Project 不是团队也不是租户，而是应用系统 × 环境；资源与它的关系分四种形态，因为所有权模型不能撒谎。
excerpt: "权限是第二问，所有权是第一问。Project 不是团队也不是租户，而是应用系统 × 环境；资源分四种所有权形态，因为所有权模型如果撒谎，后面每一层都会跟着撒谎。"
date: 2026-12-18
authors:
  - benz
tags:
  - 原创
  - Agentic Platform Kernel
  - Agent 可操作平台
  - 可信与治理
draft: false
---

> Ben Zeng，平台工程 / AI Infra 架构师。这是「Agentic Platform Kernel」系列的第二篇，只讲一个判断：为什么所有权是 Agent 环境供给的第一个问题。上一篇讲[本身趋同、差异化在环境供给](/blog/agentic-platform-kernel-environment-supply/)，细节在代码仓库 [kevinz/env-kernel](https://github.com/kevinz/env-kernel) 里。

![Project = 应用系统 × 环境，四种所有权形态从 Native Owned 到 External Unowned，控制力递减、行动约束递增](/images/agentic-platform-kernel-project-ownership-hero.svg)

:::note[判断]
权限是第二问，所有权是第一问——所有权模型如果撒谎，后面每一层都会跟着撒谎。
:::

我以前以为，Agent 的行动边界是个权限问题：给它发对凭证，配好工具白名单，剩下的靠模型自觉。

做 env-kernel 的时候我改主意了。权限是第二问，第一问是所有权：这个 Agent 住在哪，它碰的东西到底是谁的。

## 撒谎的模型比没有模型更危险

画模型时最顺手的假设，是所有资源都被平台纳管——生命周期完整、状态可查、归属清楚。企业现实不是这样。大量资源在外部系统里，是共享的，是遗留的，甚至没人真正拥有。

这时候模型只有两个选择，都不好。只承认「完全拥有」，外部资源就被排除在行动面之外，Agent 能干的活被切碎，最后它只能去模拟点击控制台。假装它们都被拥有，授权和审计就会撒谎——而**撒谎的模型比没有模型更危险**，因为后面每一层都建立在它之上。

Agent 的「住址」按什么粒度切，也是个问题。按团队？同一个支付系统，prod 和 staging 的风险等级、审批要求、可用工具完全不同，放进同一个容器，权限边界只能取最宽或最严，前者危险，后者难用。按环境？prod 这个大筐里装几百个系统，所有权边界就没了意义。

## Project 是应用系统 × 环境，两个维度缺一不可

我的定义只有一句：**Project（项目）= 一个应用系统 × 一个环境**。比如支付系统的生产环境、支付系统的预发环境，是两个 Project。它拥有属于这个系统—环境对的 DevOps（开发运维）资源、基础设施资源、Agent 资源和上下文资源。一次具体变更永远发生在某个环境里，Gate（门禁）判定需要知道「这是不是生产」；所有权归属的是系统，所以两个维度缺一不可。

Agent 要行动，前提是世界对它来说是资源化的：有名字、有归属、状态可查。只有控制台点击和口头约定的系统，Agent 再聪明也只能模拟点击，那是把 RPA（机器人流程自动化）换了个名字。

资源与 Project 的关系，我分成四种形态。

- **Native Owned（原生拥有）**：生命周期和状态都在 Project 内，内核的**九个资源**大多属于这一类。
- **Bound（绑定）**：外部资源通过显式声明进入 Project 的所有权图谱，底层系统仍在外部。比如支付配置的 Git 仓库不在平台内，但「配置回滚可以作用于这个仓库」被显式声明，风险等级也随之标明。
- **Shared Provider（共享提供者）**：资源由另一个 Provider Project（提供者项目）拥有，本 Project 是消费者，比如共享的模型服务。所有权在提供者那边，消费关系要显式。
- **External Unowned（外部无主）**：只能引用，不能拥有或完全控制，遗留系统和第三方服务多属此类。对它能做什么必须更克制，而且这种克制要写在模型里，不是靠 prompt（提示词）提醒模型「小心点」。

## 授权和门禁要的是诚实输入

四种形态的意义不在分类本身，在于它给授权、门禁和证据提供了一个**诚实的输入**。同样是「改配置」，改 Native Owned 资源和改 External Unowned 资源，风险判定和审批要求不应该一样。所有权模型如果撒谎，后面每一层都会跟着撒谎——这是我现在最确定的一句。

还有一条配套纪律：平台管理员创建和治理 Project，团队在 Project 内部自治。Project 的存在本身、基线策略、风险等级，不是团队或 Agent 能自助放宽的。住址由平台供给，住法由团队决定。

## 还没想清：登记诚实谁来保证

四种形态的边界在真实企业里会不会糊掉，我没验证过。Bound 资源的状态同步靠什么保证、Shared Provider 的配额和故障隔离怎么算、External Unowned 到底允许哪几类动作——演示只覆盖了 Bound 一种形态的回滚切片，其余三种是模型先行、证据未到。还有一个更实际的问题：存量系统往这个图谱里登记的成本谁付，登记错了谁发现。模型诚实的前提是**登记诚实**，这一步我还没有答案。

下一篇讲授权三分：所有权图谱有了，谁能对它做什么。

## 附录：实现载体与演示

env-kernel 里 Project 由一个 Kubernetes Namespace（命名空间）实现，比如演示里的 `payment-prod`：payment 是应用系统，prod 是环境。用 Namespace 不是为了做容器调度——这个内核恰恰不做调度，借的是 Kubernetes 的资源语义：有名字、有归属、状态可查、权限有 RBAC（基于角色的访问控制）。

Bound 形态通过显式的 ResourceBinding（资源绑定）声明：演示里的支付配置 Git 仓库不在集群里，但「payment-prod 的配置回滚可以作用于这个仓库」被显式声明，风险标为 High。演示真跑过的是 Bound 这一格：配置回滚作用于一个 Bound 的 Git 仓库，越权提案在策略层被拒，整条链的判定输入都来自所有权图谱，而不是模型的自述。代码与演示脚本在 [kevinz/env-kernel](https://github.com/kevinz/env-kernel)。

## 参考

- 本文 POC 代码、ADR（架构决策记录）与五幕演示脚本：[kevinz/env-kernel](https://github.com/kevinz/env-kernel)
- 系列上一篇：[Agent 本身趋同，差异化在环境供给](/blog/agentic-platform-kernel-environment-supply/)
- Kubernetes Namespace 与资源模型：[kubernetes.io](https://kubernetes.io/docs/concepts/overview/working-with-objects/)

---

本文在[五根柱子地图](/series/#五根柱子这个系列的地图)上：**环境柱** · 下一站句柄 · [看真实演示](https://agenv.pages.dev/)
