---
title: "手机端直接就能运行的AI Agent，我推荐这几款"
description: "电脑端能做的，手机端大部分也能做。根据 GitHub 上的项目，推荐几款我自己用过、体验过的手机端直接运行的开源 Agent：DSH-GO、DSHA、OpenMinis、Mika 和 AIcode，聊聊它们各自的特点与适合的人群。"
pubDate: 2026-12-27
tags: ['AI Agent', '开源', '手机端']
draft: false
slug: mobile-ai-agent-recommendations
coverImage: '/images/blog/mobile-ai-agent-recommendations/cover.jpg'
---

现在大部分的 AI 工作都还在使用电脑来完成，但是实际生活当中大家用的更多的其实是手机。电脑端能做的绝大部分工作手机端都可以做，很多手机配置甚至比电脑还要高。

那么接下来，我根据 GitHub 上面的项目，给大家推荐几款我自己用过、体验过的手机端直接运行的开源 Agent 项目。这些项目不用你连接云端服务器，也不用你一直开着电脑，都是直接运行在你的手机当中。

## DSH-GO

![DSH-GO 项目主页：基于 DeepSeek Harness 的社区客户端](/images/blog/mobile-ai-agent-recommendations/dsh-go.png)

这个项目我体验了好久，GitHub 上面 star 数非常高，达到惊人的77K。非常火的一个项目，功能也非常强大。

它是基于 DeepSeek Harness 的社区客户端，也支持接入其他编码 Agent，覆盖 Android 、 iOS 、 鸿蒙 、 Windows 、 macOS 、 Linux等多个平台。手机上直接用原生界面和 DSH 聊，也能随时切到电脑上的 Claude Code、Codex、Antigravity、Gemini CLI、OpenCode、Qwen Code、Goose、Pi 以及自定义 ACP。

在模型渠道里填一次 API Key，就能共享给兼容的各个后端；电脑没装 DSH 也没关系，SSH 连上去就能跑独立 Agent 主机。

它除了常规用法之外，还支持桌宠、酒馆、蜂巢模式等等。功能非常强大，强大到不知道作者要主攻什么方向。

所以，普通用户玩玩还是不错的，但是如果你是做某一方面工作，它还是太全面了。对于开发人员来说，主要任务是编程做项目，DSH-GO大而全的风格属实不太合适。

所以我后来卸载了，然后体验了另外一款也是用 DSH 作为内核的产品，叫 DSHA。

## DSHA

![DSHA 手机界面：DSH 已就绪，可进入工作台](/images/blog/mobile-ai-agent-recommendations/dsha.png)

DSHA项目介绍是：免 ROOT 免 Termux，在手机上跑 DeepSeek Harness。完整 Ubuntu 环境 + proroot 零 ptrace 开销 · AI 输出实时上屏 · ADB 直连 · 数据不丢。

它的项目更新可能没有 DSH-GO 那么活跃，已经过去一个多月了还没有更新。现在 deepseek harness 版本已经更新到0.4了，它还是0.2.2版本。

但是它有一个其他手机 Agent 没有的模式，就是可以通过局域网，用浏览器访问局域网里面其它手机安装的的 DSHA agent，这一点就比较厉害了。相当于把备用手机当做一个免费的远程服务器，你用电脑连接这个远程服务器来工作，agent是运行在手机上的。你也可以直接在手机上面运行，它也是支持的，只是界面没有DSH-GO清爽。

我认为它作为备用方案，还是非常有用的。

## OpenMinis

![OpenMinis 官网：你的私有设备端 AI 智能体](/images/blog/mobile-ai-agent-recommendations/openminis.png)

然后还体验了一款叫 openminis 的产品。Openminis 除了是手机 Agent 以外，它还在于手机的一个操控方面。它支持的模型很多，用法类似 claude code，可以添加 MCP，也可以添加 skills 技能。不像 DeepSeek Harness 他们用的是插件。而且 openminis 是支持苹果端的，可以用在苹果手机上面。

前面两款启动引擎需要几十秒时间，首次安装设置感觉稍复杂。但是openminis启动速度比较快，几乎是秒启动，打开就能用。而且界面比较简洁，首次安装设置比上面两款也更丝滑。

综合测试下来，普通任务还不错，但是感觉编程能力很一般，执行时间偏长。不过作为普通的手机助理来使用还是非常合适的。我认为它是最适合普通人的一款手机Agent工具。

## Mika

![Mika：一个 App，把手机变成 AI 手机](/images/blog/mobile-ai-agent-recommendations/mika.png)

Mika开源的时间会晚一点，它的优势在于替你干活，确切的说更像是手机本地运行的muse。它在编程方面能力一般，但是在其他方面一点都不含糊，尤其是手机自动化方面。

它的项目介绍是：一个 App，把手机变成 AI 手机

说一句话，它在后台替你办完。操作 App、上网、跑代码、接打电话，全程不占你的屏幕。

我感觉它是最接近未来AI手机的形态。手机在未来可能会成为AI重要的载体，也会有越来越多的AI应用是以手机App的形式出现的。

国内大厂因为各自的利益考虑，都不愿意授权第三方自动化操作，导致国内在这方面要比国外落后。但是Mika 是开源的，很大程度上弥补了这方面的不足。我认为在AI手机这一块，开源是调解各方利益最好的方式。

在继移动办公普及之后，手机端AI应用也一定会迎来爆发。

## AIcode

![AIcode 手机界面：新会话，支持终端、Git 等](/images/blog/mobile-ai-agent-recommendations/aicode.jpg)

然后还有一款是我最近一直以来经常用的，叫 AIcode。它是灵感来自于 opencode 开发的移动端 Agent。它没有花里胡哨的一些功能，比较贴合开发者这个人群。它的定位是手机上的 AI 编程工具与移动工作站。无需电脑，在手机上即可完成从写代码、调试到提交的完整开发流程。

把 Linux 开发环境装进手机，支持本地运行与远程 SSH

它内置有 git 功能而且它支持调用技能和 MCP 协议扩展。目前也增加了插件功能，更新也算是比较勤快的。它的 star 数比较少，但是作为程序员来说我用着却是最好用的一款。

还有就是 AIcode，它的安装包比较小，只有十几兆。OpenMinis80多兆， 其余的都是上百兆。对于强迫症的开发者来说，这款工具是比较好用的。

## 结束语

一般情况下，使用 AI 服务有三种运行方式。

一个是电脑端运行，程序跑在电脑端，要用AI办公就必须老老实实坐在电脑旁。在移动办公高度发达的今天，感觉似乎有点技术倒退。

另外一个是用手机控制电脑端或者云端服务器运行，虽然比坐在电脑旁方便了，但是仍然有一些问题。用自己的电脑电脑要一直开着，感觉比较麻烦。用云端服务器要花钱配置，成本较高。用现成的AI云服务，基本上没有免费的，而且很容易被服务商绑定。

还有一种是直接在手机端运行，这种最简单也最方便，成本也是最低的，数据都存在自己的手机上。这是巨大的优势，人们不用再守着电脑去使用 Codex或者 Claude Code工作，无论你在地铁上还是在上厕所，直接对着手机口喷就行了。

目前大厂基本上都还没有仔细在这一块布局，但是网上有一大堆这方面的开源项目，其中不乏有些star数非常高的项目。

如果你是电脑小白，不方便用电脑或者不喜欢一直开着电脑，可以试试上面这些手机端直接运行的 Agent 工具。他们的功能一点也不比Claude Code，Codex，workbuddy差，而且全部是开源免费的，用着还更方便。

以上就是今天的内容，希望能够帮到大家。
