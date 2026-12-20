---
title: "ADAMANT Exchange Bot v3.0.1"
slug: "release-adamant-exchangebot-v3-0-1-489386964"
description: "ADAMANT Exchange Bot v3.0.1 是基于 v3.0.0 的维护版本。该版本更新了依赖项，修复了 npm audit 报告的问题，并更新了此前滞后的说明文档。"
category: "release"
source: "github"
sourceUrl: "https://github.com/Adamant-im/adamant-exchangebot/releases/tag/v3.0.1"
publishedAt: "2026-12-19T19:36:05Z"
author: "adamant-al"
authorUrl: "https://github.com/adamant-al"
repo: "adamant-exchangebot"
tag: "v3.0.1"
prerelease: false
cardSpan: "half"
originalId: "github-release:adamant-exchangebot:489386964"
locale: "zh"
placeholder: false
---

ADAMANT Exchange Bot v3.0.1 是基于 v3.0.0 的维护版本。该版本更新了依赖项，修复了 npm audit 报告的问题，并更新了此前滞后的说明文档。

### 依赖项更新

本次发布将 `adamant-api` 升级至 3.2.0，引入了接收者公钥检查、纯 KVS 过滤器以及更严格的 `onReady` 节点选择机制。其他更新的包包括 `axios` 1.22.0、`bitcoinjs-lib` 7.0.5、`ethers` 6.18.0 和 `mongodb` 7.10.1；其中 `mongodb` 包含针对此前生产环境公告中报告问题的驱动程序修复。ESLint、Prettier、Jest 及相关工具也已同步更新。

### 安全与审计

已修复 v3.0.0 版本中 `npm audit` 报告的生产环境问题。通过 npm overrides 锁定 Jest 的传递依赖 `glob` 和 `minimatch`，直至 Jest 本身依赖于已修复的版本。

### 说明与文档

KVS 查找注释现已与 `adamant-api` 3.2.0 保持一致；机器人仍会验证每一条返回的记录。启动说明中描述了更严格的 `onReady` 节点选择逻辑。`AGENTS.md` 现在指向 `Adamant-im/adamant` 中的 OpenAPI 规范。锁文件中的 `engines.node` 要求已更新为 `>=22.13.0`。

支付、退款、签名及地址派生行为保持不变。

操作员应拉取最新版本并运行 `npm ci`。`/version` 命令将显示 `3.0.1`。

本次发布包含 pull request #74 (Chore: Update dependencies and refresh outdated notes) 和 pull request #76 (Chore: Release v3.0.1)。
