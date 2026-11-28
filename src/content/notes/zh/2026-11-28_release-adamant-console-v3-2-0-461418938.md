---
title: "ADAMANT Console v3.2.0"
slug: "release-adamant-console-v3-2-0-461418938"
description: "ADAMANT Console v3.2.0 更新了 adm CLI、JSON RPC 服务器和 JavaScript 库，以支持 ADAMANT Node v0.11 和 adamant-api v3.2.0。SDK 现在会在加密消息前验证收件人公钥。"
category: "release"
source: "github"
sourceUrl: "https://github.com/Adamant-im/adamant-console/releases/tag/v3.2.0"
publishedAt: "2026-11-28T08:43:55Z"
author: "massivedev0"
authorUrl: "https://github.com/massivedev0"
repo: "adamant-console"
tag: "v3.2.0"
prerelease: false
cardSpan: "half"
originalId: "github-release:adamant-console:461418938"
locale: "zh"
placeholder: false
---

ADAMANT Console v3.2.0 更新了 `adm` CLI、JSON-RPC 服务器和 JavaScript 库，以支持 ADAMANT Node v0.11 和 `adamant-api` v3.2.0。

SDK 现在会在加密消息前验证收件人公钥，并检查解析出的公钥是否推导出预期的 ADAMANT 地址，同时交易签名保持在本地进行。Console 现在为聊天和聊天室发送纯过滤器，拒绝不支持的 `or:` 过滤器和冲突的重复值，并保留了对通用交易查询的 `or:` 支持。

在 CLI 和 RPC 方面，`adm client` 会显示当前的配置、网络和账户。RPC 启动时会报告默认签名账户，包括 `--passphrase` 覆盖项。发送和投票方法提供了更清晰的输入错误提示。工具和文档已根据既定的发布周期策略更新了依赖项，同步了默认主网节点列表，并扩展了安装、CLI 和 JSON-RPC 指南。

## 升级

请使用 Node.js **22.22.2 或更高版本（22.x 系列）**，或 **24.15.0 或更高版本**，并配合 npm 10 或更高版本。

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

请使用 `0.5ADM` 表示 0.5 ADM，或以代币单位传入整数。在 `getChatTransactions` 中，若要获得可靠的 `toHeight` 上限，要求配置的节点列表中所有节点均运行 ADAMANT Node v0.11.0 或更高版本。

## 验证

所有 37 项测试均在 Node.js 22.22.2 和 24.15.0 环境下通过。Lint 检查、格式化以及文档构建均已通过。本地 HTTP 测试验证了签名账户和加密消息处理功能。
