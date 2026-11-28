---
title: "用于 CLI 和 JSON-RPC 集成的 ADAMANT Console v3.2.0"
slug: "discussion-86-adamant-console-v3-2-0-for-cli-and-json-rpc-integrations-11419311"
description: "ADAMANT Console v3.2.0 现已发布。它提供 adm 命令、JSON-RPC 服务器及用于 ADAMANT 区块链交互的 JavaScript 库，支持网络数据检查、ADM 转账、加密消息发送及代理投票。"
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/86"
publishedAt: "2026-11-28T08:47:20Z"
author: "massivedev0"
authorUrl: "https://github.com/massivedev0"
discussionCategory: "Developers & API"
cardSpan: "half"
originalId: "github-discussion:11419311"
locale: "zh"
placeholder: false
---

ADAMANT Console v3.2.0 现已发布。Console 提供 `adm` 命令、JSON-RPC 服务器以及用于与 ADAMANT 区块链交互的 JavaScript 库。您可以使用它来检查网络数据、发送 ADM 或加密消息，并通过脚本或终端为代理投票。所有签名均在本地完成。

版本 3.2.0 引入了多项改进。现在，您可以运行 `adm client` 在执行操作前验证配置文件、网络和账户；RPC 启动日志现在会显示默认签名账户，包括在使用密码短语覆盖启动时的情况。错误报告更加清晰：CLI 会说明如何输入十进制 ADM 金额，而 JSON-RPC 在发送或投票操作中遇到参数格式错误时会返回明确的错误信息。聊天查询的结果更具可预测性，因为 Console 现在会发送旧版和新版节点均支持的过滤器，并拒绝冲突的重复项及不受支持的 `or:` 过滤器。此外，更新后的 SDK 在加密消息前会验证接收者的公钥是否有效，并确保其与预期的 ADAMANT 地址匹配。

如果您的集成依赖于聊天交易的 `toHeight` 参数，请确保仅配置 ADAMANT Node v0.11.0 或更高版本。旧版本节点会忽略该上限。Console 本身现在要求 Node.js 22.22.2+ (22.x 版本) 或 24.15.0+。

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

## 参考资料

- [Console v3.2.0 发行说明](https://github.com/Adamant-im/adamant-console/releases/tag/v3.2.0)
- [Console 文档](https://console.docs.adamant.im/)
- [发布 PR #77](https://github.com/Adamant-im/adamant-console/pull/77)
- [adamant-api v3.2.0 技术讨论](https://github.com/orgs/Adamant-im/discussions/85)
- [ADAMANT Node API 参考](https://docs.adamant.im/schema/)
