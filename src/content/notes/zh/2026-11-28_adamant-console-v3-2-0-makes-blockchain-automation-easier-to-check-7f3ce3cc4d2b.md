---
title: "ADAMANT Console v3.2.0 改进了区块链自动化检查功能"
slug: "adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
description: "ADAMANT Console v3.2.0 引入了多项改进，可在执行交易前验证区块链自动化操作。ADAMANT Console 是一个用于与 ADAMANT 区块链交互的开源工具包。"
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
publishedAt: "2026-11-28T09:04:41.667Z"
author: "massivedev0 (Theo Bitner)"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:7f3ce3cc4d2b"
coverImage: "/images/engineering-notes/medium/7f3ce3cc4d2b/001-8ae53ae215.webp"
locale: "zh"
placeholder: false
---

ADAMANT Console v3.2.0 引入了多项改进，可在执行交易前验证区块链自动化操作。ADAMANT Console 是一个开源工具包，支持通过终端或自定义软件与 ADAMANT 区块链进行交互，并提供 CLI、JSON-RPC 和 JavaScript 接口，同时支持本地交易签名。

现在，您可以运行 `adm client` 来查看当前的配置、网络和账户信息。当以 JSON-RPC 服务器模式运行 Console 时，启动日志会显示默认的签名账户，包括通过命令行指定的账户。CLI 还针对金额格式提供了更实用的反馈，当发送或投票请求使用错误的参数格式时，RPC 客户端也会收到更清晰的错误提示。

在底层架构方面，此版本支持 ADAMANT Node v0.11 到 adamant-api v3.2.0。它增强了聊天过滤功能，并在加密消息前验证接收者的公钥是否与预期的 ADAMANT 地址匹配。

ADAMANT Console v3.2.0 现已在 npm 上发布。它要求使用 22.x 系列中 Node.js 22.22.2 或更高版本，或者 Node.js 24.15.0 或更高版本。
