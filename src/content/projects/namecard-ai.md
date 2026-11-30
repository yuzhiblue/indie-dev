---
title: 'NameCard.ai — 用 Agent ID 做链上去中心化个人名片'
description: '一个由 AI Agent 驱动、用币安 Agent ID（name.ai）做身份的链上个人名片：名片经 Agentic Wallet 在币安 App 内签名上链，私钥全程不离开 App；网页端只读展示，创建、编辑、删除、打赏全部由 Agent 完成。合约已部署 BNB 智能链主网并验证，19 项测试覆盖防冒充、防抢注与权限边界。'
pubDate: 2026-11-19
updatedDate: 2026-11-24
tags: ['Web3', 'BNB Chain', 'Agent ID', 'AI Agent', 'Solidity', '开源']
featured: false
coverImage: '/projects/namecard-ai/cover.png'
github: 'https://cnb.cool/yuzhiblue/NameCard.ai'
website: 'https://namecard-ai.vercel.app'
lang: 'zh'
applicationCategory: 'WebApplication'
operatingSystem: 'Any'
i18nKey: 'namecard-ai'
draft: false
---

## 一句话说清楚它是什么

NameCard.ai 是一张**写在你自己 Agent ID 名下的链上名片**。用户名就是你的 `name.ai`，访客不用复制一长串 `0x` 地址，搜名字就能找到你；名片上的头像、简介、社交链接都存于 BNB 智能链，归属永久可验证。

它和常见的 Web3 个人主页有个根本区别：**写操作不由网页发起**。创建、编辑、删除名片，以及给人打赏，全部由你自己的 AI Agent 通过币安 Agentic Wallet 完成，签名确认发生在币安 App 内，私钥全程不导出、不交给网页。网页端只做展示和查询，纯只读，不需要连接钱包。

## 为什么要做成 Agent 驱动

Agent ID（也就是 `name.ai`）是币安 Agentic Wallet 里的独立 AI 代理钱包身份，它天然不提供网页注入式连接。换句话说，传统「网页接钱包」那一套在 Agent ID 上走不通。

既然签名主体本来就是 Agent，那就让 Agent 来干活：对装了 NameCard 技能的 AI Agent 说一句「帮我创建名片，简介是 Building on BNB Chain，附上我的 GitHub」，Agent 会读取你的 Agent ID、算出 tokenId、编码交易、预览并做风险检查，在你确认后才上链。整个过程里，用户只需要在币安 App 里完成钱包确认——这既是最自然的交互方式，也是唯一合规的方式。

| 动作 | 谁来签名 | 入口 |
| --- | --- | --- |
| 创建 / 编辑 / 删除名片 | 你自己的 Agent ID 钱包 | 对装有 NameCard 技能的 Agent 说一句话 |
| 打赏某张名片 | 你的 Agent ID 钱包 | 对 Agent 说「给 xxx.ai 打赏」，或直接转账 |
| 查看 / 搜索名片 | 无需签名 | 网页搜索 name.ai 或按地址查询 |

## 身份校验：防止冒充和抢注的核心

这个项目的技术重心在合约的 `NameCardRegistry`：Agent ID 是不可转让（soulbound）的 ERC-721，合约用 `ownerOf(tokenId) == msg.sender` 做硬校验。

- 创建名片必须传入自己的 `tokenId`，合约直接验证你是不是这个 Agent ID 的持有者。
- Agent ID 不可转让，因此名片归属永久有效，绑定的地址不会被别人夺走。
- 一个地址只能有一张名片，一个 tokenId 只能注册一次。
- 普通名字要求 `tokenId == keccak256(name)`，链上自证；premium 名字的 tokenId 不满足这个等式，需要 owner 先用 `approvePremium(name, tokenId)` 预绑定。
- Owner 权限被刻意压缩到最小：只能暂停合约、为 premium 名字做绑定，**无法转移或篡改任何人的名片**。

测试套件覆盖了 19 项场景，包括「用别人的 tokenId 抢注」「非持有者更新名片」「premium 名字用别人的 tokenId」「打赏 0 金额」「给自己打赏」「直接转账到 TipJar」等边界情况——把攻击面在测试层就堵住。

## 打赏合约：不收手续费，也不碰资金

`TipJar` 的设计同样克制：通过 `name.ai` 打赏时，合约直接把 BNB 转发给名片持有者，**不抽成、不托管、不持有资金**。想给人打赏，既可以让 Agent 调用 `tip`，也可以直接向名片收款地址转账。整套流程里不涉及任何代币增发，也没有无限授权。

一次 `createCard` 大约消耗 23,730 gas，正常 gas 价下远低于 0.0001 BNB。Gas 由用户自己的 Agent ID 钱包支付，项目方不代付、不碰私钥。

## 技术栈与工程结构

- **合约**：Solidity 0.8.26 + Hardhat + OpenZeppelin，EVM 目标 Cancun；`NameCardRegistry` 与 `TipJar` 均已部署到 BNB 智能链**主网**并在 BscScan 验证。
- **前端**：Next.js 15 + React 19 + viem + Tailwind，纯只读展示，无钱包连接逻辑；提供首页搜索、`/card/[name]` 名片页、按地址查询页与 `/edit` 编辑引导页。
- **Agent 侧**：币安 Agentic Wallet CLI（`baw contract-call`），技能脚本用 viem 编码 calldata；技能包内置预览、风险检查、Developer Mode 校验与用户二次确认流程。
- **安全红线**：不收集私钥 / 助记词 / 配对码，不做网页扫码登录 Agentic Wallet，不冒用币安品牌，用户随时可删除自己的名片。

前端之所以坚持只读，是因为 Agent ID 不存在网页注入式签名——硬要做只会引入钓鱼风险。把写操作收拢到 Agent + 币安 App 内确认，反而让整个产品的安全模型变简单了。

## NameCard 技能：给 AI Agent 装上的一张名片说明书

`namecard-skill/` 是随项目开源的 Agent 技能，包含 SKILL.md 与创建、更新、删除、打赏、查询的完整流程文档。安装后，Agent 就知道如何读取你的 Agent ID、编码合约调用、检查 Developer Mode 状态、先把交易预览给你看，等你明确确认才真正执行。

技能里写死了几条硬规则：不编造名片内容、`name` 必须是钱包真正拥有的 Agent ID、不记录私钥和配对码、更新前必须预览确认。这些规则不是形式主义——链上更新会覆盖旧数据且无法由项目方撤销，一次误操作就是永久损失。

## 地址与体验

线上产品：https://namecard-ai.vercel.app

示例名片：https://namecard-ai.vercel.app/card/yuzhiblue

源码仓库：https://cnb.cool/yuzhiblue/NameCard.ai

想亲自试的话，需要先在币安 App 里领取一个 Agent ID（也就是你的 `name.ai`）——还没有币安账号的，可以用我的邀请码 **GROKBOT** 注册（[邀请链接](https://www.bsmkweb.net/join?ref=GROKBOT)），不影响任何功能，只是对我的一点支持。领到 Agent ID 后给 Agent 装上 NameCard 技能，一句话就能把名片发到链上。
