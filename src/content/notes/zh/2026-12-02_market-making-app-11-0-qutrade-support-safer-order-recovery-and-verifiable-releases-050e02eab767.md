---
title: "Market-Making App 11.0：支持 Qutrade、更安全的订单恢复及可验证发布"
slug: "market-making-app-11-0-qutrade-support-safer-order-recovery-and-verifiable-releases-050e02eab767"
description: "ADAMANT TradeBot v11.0.0 专注于解决实际的可靠性问题，并扩大了交易所覆盖范围。该开源机器人现已支持 Qutrade v2 现货 REST 连接器。"
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/market-making-app-11-0-qutrade-support-safer-order-recovery-and-verifiable-releases-050e02eab767"
publishedAt: "2026-12-02T07:20:47.125Z"
author: "Nick Barton"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:050e02eab767"
coverImage: "/images/engineering-notes/medium/050e02eab767/001-2e7d76e216.webp"
locale: "zh"
placeholder: false
---

ADAMANT TradeBot v11.0.0 专注于解决实际的可靠性问题，并扩大了交易所覆盖范围。该开源机器人现已包含一个 Qutrade v2 现货 REST 连接器，支持市场元数据、价格、订单簿、交易、K 线、余额、充值地址、挂单与待处理订单、订单详情、下单及撤单等生产环境做市操作。该连接器可验证交易所精度、标准化订单状态、协调请求频率，并保留大数值标识符，避免出现 JavaScript 舍入错误。Qutrade WebSocket 和永续合约市场不在本次发布范围内。

![Market-Making App 11.0：支持 Qutrade、更安全的订单恢复及可验证发布](/images/engineering-notes/medium/050e02eab767/002-dcbc6a3677.webp)

当订单已到达交易所，但机器人收到超时、格式错误的响应或服务器错误时，会发生危险的做市故障。盲目重试可能会创建重复订单。为防止这种情况，v11.0.0 在发送 Qutrade 下单请求前会写入一条持久化的本地提交记录。该记录包含唯一标签和预期的订单参数，且不存储 API 凭据。如果确认状态不确定，机器人会通过标签在挂单和近期订单历史中进行对账，而不是自动再次下单。该日志支持完整的生命周期记录（待处理、已确认、已恢复、不确定和已拒绝），并能在不完整写入损坏后续条目之前检测到它们。撤单功能也支持仅在 Qutrade 待处理订单列表中找到的订单，但前提是连接器必须先验证订单 ID、市场和方向。

已签名的交易所请求带有身份验证标头和已签名的 POST 正文。跟随来自已配置端点的重定向可能会将这些值暴露给其他源。私有的 Qutrade 请求现在会拒绝重定向，而不是跟随它们。重定向被视为未经验证的变动结果，并可通过与处理其他不确定响应相同的对账路径进行处理。

发布基础设施是软件供应链的一部分，因此 v11.0.0 加强了工件发布的方式。npm 包通过 GitHub Actions OIDC 可信发布进行发布，并带有 npm publish 和 SLSA 溯源证明。GHCR 容器发布时附带了已签名的 SLSA 溯源声明。两个发布工作流都需要显式的版本标签，验证触发提交，确认标签位于 master 分支，并在发布前检查标签是否与包版本匹配。

本次发布保留了现有的 CommonJS、ES2021 和 JSDoc 架构，并要求 Node.js 22.12.0 或更高版本。目前未发现运行时或公共 API 的破坏性变更。发布前，v11.0.0 通过了 35 个自动化测试套件（包含 691 个测试）、ESLint、WebUI API 和 Qutrade 类型检查，npm audit 报告零漏洞，并完成了 npm 包内容验证。

安装此版本：

```
npm install --global adamant-tradebot@11.0.0
```

或拉取已验证的容器镜像：

```
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

ADAMANT TradeBot 保持开源且可自托管。运营者可以完全掌控自己的服务器、API 密钥、交易所账户和资金，无需将其交给第三方做市商。
