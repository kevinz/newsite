---
title: "Rattle：Anthropic 把「证明代码正确」做成了语言"
description: Rattle 长得像 Rust，但函数带契约，证明一路验到可执行字节。它是研究预览、官方说**不要用于生产**。我更关心它暴露的判断：AI 时代的瓶颈从生成挪到了验证。
excerpt: "Rattle 长得像 Rust，但函数带契约，证明一路验到可执行字节。它是研究预览、官方说不要用于生产。我更关心它暴露的判断：瓶颈从生成挪到了验证。"
date: 2026-12-21
authors:
  - benz
tags:
  - 原创
  - AI 的母语
  - AI Infra 学习笔记
draft: false
---

> Ben Zeng，平台工程 / AI Infra 架构师。「AI 的母语」系列第二篇。上一篇讲可验证面，这一篇拆一个具体样本：Anthropic 刚开源的 Rattle。先说清边界：我没有把 Rattle 跑起来，原因在文末；本文是代码走读加对照，不是实测报告。

![同一函数的两种守法：Rust 版靠测试与运行时检查守边界、越界 panic；Rattle 版把边界写进 requires/ensures 契约，调用方必须证明下标合法、无运行时边界检查](/images/ai-native-language-02-rattle-hero.svg)

*图：同一函数的两种守法。左：Rust 版靠测试与运行时检查守边界；右：Rattle 版把边界写进 requires/ensures 契约，调用方必须证明。Rattle 代码出自官方 guide 与 README 示例。*

:::note[判断]
Rattle 不是产品，是**信号**：AI 写代码的瓶颈已经从生成转到验证。
:::

我原来以为，形式化验证是那种写在论文里、离生产十万八千里的东西。证明一个函数正确，要写比函数本身还长的证明，人写不起，所以几十年了它只活在航天和芯片的角落里。

## 成本结构被 AI 改了

Anthropic 的判断是，这个成本结构被 AI 改了。写证明是苦力活，苦力活正是模型便宜的地方；验算证明是机械活，一个小而严格的检查器就能裁决。于是他们在 12 月 17 日开源了 Rattle：一门 Rust-like 的系统语言，语法、类型系统、标准库都跟着 Rust 走，borrow checker 用的是 Polonius 方案。新增的东西只有一件，但很大：函数可以带**契约**。

## 契约长这样

契约长这样。这是官方 guide 的第一个例子，一个取较大值的函数：

```rust
#[total]
pub fn max(x: u8, y: u8) -> u8
    ensures { result ≡ specs.larger x y }
{
    if x < y { y } else { x }
}
```

`ensures` 后面花括号里的东西不是代码，永远不会运行，它是一个数学命题：返回值等于 x 和 y 里较大的那个。`#[total]` 是另一个承诺：这个函数不会 panic（崩溃），也一定会终止。这些承诺都要被证明，证明写在 AnTT 里，那是 Anthropic 随语言一起开源的证明助手。编译器在证明通过之前，拒绝产出可执行文件。

再看一个更能说明问题的例子，标准库里 Vec 的取值函数：

```rust
#[total]
pub fn at(&self, index: usize) -> &T
    requires { index < length self.now }
    ensures { specs.IsAt self.now index result.now }
{
    unsafe { &*self.buffer.as_ptr().add(index) }
}
```

## 约束从运行时兜底，搬进签名

注意这里没有运行时边界检查。Rust 里越界访问会 panic，Rattle 里连检查都不需要，因为 `requires` 把「下标必须在范围内」变成了调用方的**证明义务**：你调用之前得先证明下标合法，证明不了就编不过。约束从运行时的兜底，搬到了签名里的义务。这正是上一篇说的可验证面扩大：Rust 的编译器守形状，Rattle 想让证明守契约，而且一路守到 x86 可执行文件的字节，中间的编译后端也是验证过的。

Rattle 的另外两个目标同样冲着 Rust 的痛点去：debug 构建比 Rust 快 10 倍，增量模式下从改一行到出二进制不到 100 毫秒。这两个都是目标，不是实测结论，引用时要分清。

## 信任基：没证明的都列清楚了

现在说信任基，这是我认为整份 README 最值得读的部分。Anthropic 把没证明的东西列得很清楚：源码到中间表示这一步是 trusted（被信任的），不是 proved（被证明的），因为表面语言还没有形式化语义；证明止于一个 x86 和 Linux 的模型，模型和真机是否一致靠测试，不靠证明；AnTT 本身还没被验证；Rattle 和 AnTT 都有已知漏洞，官方原话是不要用于生产。它只支持 x86-64 Linux，不带 glibc，没有包仓库，构建一次要四到六个小时、32GiB 内存。我的两台机器内存都不够，所以这篇没有实测，只有走读。谁要是写「我上手了 Rattle」，先问他 bootstrap 跑了多久。

所以我的判断是：Rattle 不是产品，是信号。信号的内容是，头部实验室认为 AI 写代码的瓶颈已经从生成转到验证，并且愿意为这个判断重做一门语言。对企业现在有用的不是学 Rattle，是把它的思路搬回现有流水线：接口契约能不能写成机器可查的形式，门禁能不能从「人看一眼」变成「机器裁决」，验证的成本能不能让 AI 来付。我的 env-kernel 里 Gate 和 Evidence 干的就是这件事，只是发生在平台层；Rattle 把它下沉到了语言层。

## 还没想清的

还没想清的是契约的维护成本。契约写错了，证明越严，错得越理直气壮。谁来审契约、契约和业务意图漂移了怎么发现，这个问题在平台层我也没有完全想清。下一篇回到 Rust：当 AI 真的去写一门约束密的语言时，它挨多少骂，又换来什么。

## 参考

- Rattle 仓库：[github.com/anthropics/rattle](https://github.com/anthropics/rattle)，2026-12-17 发布，Apache 2.0。文中代码出自其 guide 与 README 示例，状态与信任基描述出自 README。
- 解析报道（用于交叉核对仓库内容）：[dev.to](https://dev.to/aurozenai/anthropic-rattle-explained-the-programming-language-that-proves-ai-written-code-correct-down-to-8m5)、[4Geeks](https://4geeks.com/en/blog/ai-tools/what-is-anthropic-rattle)、[spinny.dev](https://www.spinny.dev/en/blog/anthropic-rattle-verified-rust-language)。
- 编译速度的 10 倍与 100 毫秒为 README 写明的目标，非独立实测；bootstrap 时长与内存要求为报道转述的仓库说明。
- 本文未运行 Rattle：构建需约 32GiB 内存，作者机器不满足；走读范围为 README、guide 示例与报道中引用的仓库文档。
