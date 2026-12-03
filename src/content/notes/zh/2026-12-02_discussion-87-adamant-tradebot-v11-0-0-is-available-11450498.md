---
title: "ADAMANT TradeBot v11.0.0 现已发布"
slug: "discussion-87-adamant-tradebot-v11-0-0-is-available-11450498"
description: "ADAMANT TradeBot v11.0.0 现已发布。11.0.0 版本新增了完整的 Qutrade 现货连接器，并改进了机器人处理未返回可靠确认的交易所响应的方式。"
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/87"
publishedAt: "2026-12-02T07:40:02Z"
author: "adamantmm"
authorUrl: "https://github.com/adamantmm"
discussionCategory: "MarketMaking.app"
cardSpan: "half"
originalId: "github-discussion:11450498"
locale: "zh"
placeholder: false
---

# ADAMANT TradeBot v11.0.0 现已发布

11.0.0 版本新增了完整的 Qutrade 现货连接器，并改进了机器人处理未返回可靠确认的交易所响应的方式。

## 更新内容

Qutrade 支持现已涵盖市场数据、余额、交易、K 线、挂单与待处理订单、下单以及撤单功能。这使得该现货连接器在当前范围内功能完备，但 WebSocket 和永续合约交易暂不包含在此次发布中。

针对不确定提交的恢复机制更加安全。机器人在发送订单前会在本地记录意图，随后可进行回溯查询，而非盲目提交替换订单。待处理订单的撤销也经过了验证：只有在确认了市场、方向和身份后，才会撤销待处理列表中的订单。

针对 Qutrade 签名请求的隔离性得到了增强，请求不再跟随重定向，从而确保身份验证数据不会被转发至其他源。

更新了发布供应链。npm 发布现已使用 GitHub OIDC 可信发布（Trusted Publishing），且 npm 和 GHCR 软件包均包含可验证的 SLSA 溯源信息。

## 兼容性

目前没有已知的运行时或公共 API 破坏性变更。该机器人仍要求使用 Node.js 22.12.0 或更高版本。

## 安装

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## 验证

本次发布通过了 35 个测试套件（共 691 项测试）、代码检查（linting）、双重类型检查，以及 npm audit 安全审计，未报告任何漏洞。

- [发布说明](https://github.com/Adamant-im/adamant-tradebot/releases/tag/v11.0.0)
- [npm 软件包](https://www.npmjs.com/package/adamant-tradebot/v/11.0.0)
- [GHCR 软件包](https://github.com/Adamant-im/adamant-tradebot/pkgs/container/adamant-tradebot)
- [安装指南](https://marketmaking.app/cex-mm/installation/)
