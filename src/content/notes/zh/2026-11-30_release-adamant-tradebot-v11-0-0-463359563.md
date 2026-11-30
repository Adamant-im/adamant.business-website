---
title: "ADAMANT Tradebot v11.0.0"
slug: "release-adamant-tradebot-v11-0-0-463359563"
description: "ADAMANT Tradebot v11.0.0 扩展了开源做市机器人，增加了完整的 Qutrade 现货连接器，并增强了订单恢复能力和发布供应链安全性。"
category: "release"
source: "github"
sourceUrl: "https://github.com/Adamant-im/adamant-tradebot/releases/tag/v11.0.0"
publishedAt: "2026-11-30T12:43:44Z"
author: "adamantmm"
authorUrl: "https://github.com/adamantmm"
repo: "adamant-tradebot"
tag: "v11.0.0"
prerelease: false
cardSpan: "half"
originalId: "github-release:adamant-tradebot:463359563"
locale: "zh"
placeholder: false
---

ADAMANT Tradebot v11.0.0 扩展了这款开源做市机器人，增加了完整的 Qutrade 现货连接器，并增强了订单恢复能力和发布供应链的安全性。该机器人保持自托管模式：API 密钥和资金始终由操作员掌控。

全新的 Qutrade v2 现货连接器提供了经过身份验证的市场数据、余额、挂单与待处理订单、订单详情、下单、撤单、交易、K 线以及充值地址读取功能。通过持久化的本地提交证据、基于标签的对账、不确定响应处理以及待处理订单撤销检查，订单提交恢复变得更加安全，从而降低了出现孤立订单或重复订单的风险。私有的 Qutrade 请求不再遵循重定向，防止了 API 签名和凭据被转发到其他源。

安全分发方面的改进包括通过 GitHub Actions OIDC 受信任发布进行 npm 发布，以及带有构建溯源的 GHCR 发布。发布工作流现在需要显式标签，验证触发提交和 `master` 分支的继承关系，并拒绝不匹配的包版本。兼容的直接和传递依赖项已更新，`npm audit` 报告零漏洞。

## 安装

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## 兼容性

此版本未发现运行时或公共 API 的破坏性变更。该机器人继续要求 Node.js `>=22.12.0`，并保留了基于 CommonJS、ES2021 和 JSDoc 的架构。Qutrade WebSocket 和永续合约交易不在本次发布范围内。

## 验证

验证工作已完成，共通过 35 个测试套件和 691 个测试用例。ESLint 完成且无错误。WebUI API 和 Qutrade 类型检查均已通过。`npm audit --audit-level=low` 报告 0 个漏洞。npm 包试运行生成了 `adamant-tradebot@11.0.0`。
