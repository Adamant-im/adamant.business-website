---
title: "ADAMANT Explorer v2.0.1"
slug: "release-adamant-explorer-2-0-1-489754376"
description: "ADAMANT Explorer v2.0.1 是 v2.0.0 之后的补丁版本。它在转账丰富化前验证接收者公钥，更新了已过 7 天隔离期的 npm 依赖，并限制了 ADAMANT 启动等待时间，同时保留了现有的公共页面 URL 和深度链接。"
category: "release"
source: "github"
sourceUrl: "https://github.com/Adamant-im/adamant-explorer/releases/tag/2.0.1"
publishedAt: "2026-12-20T06:05:42Z"
author: "adamant-al"
authorUrl: "https://github.com/adamant-al"
repo: "adamant-explorer"
tag: "2.0.1"
prerelease: false
cardSpan: "half"
originalId: "github-release:adamant-explorer:489754376"
locale: "zh"
placeholder: false
---

ADAMANT Explorer v2.0.1 是 v2.0.0 之后的补丁版本。它在转账丰富化前验证接收者公钥，更新了已过 7 天隔离期的 npm 依赖，并限制了 ADAMANT 启动等待时间，同时保留了现有的公共页面 URL 和深度链接。

## 接收者公钥验证

现在，只有当节点提供的公钥能够推导出所请求的 ADM 地址时，浏览器才会接受该公钥。当接收者公钥格式错误、不匹配或缺失时，转账功能依然可用。同样的绑定检查也适用于自转账。

## 启动就绪状态

HTTP 对 ADAMANT 启动的等待时间现已受到限制，超时将返回 HTTP 503 错误。断开连接的等待请求将被丢弃，以便仅对活跃请求继续进行恢复操作。每个 Socket.IO 命名空间仅保留一个就绪状态订阅。

## 依赖项与文档

生产环境和开发环境的依赖项已更新至发布至少 7 天的版本。代码仓库对新解析的 npm 版本强制执行 `min-release-age=7` 策略。锁文件（Lockfile）安装仍使用固定版本，应在审查期间进行检查。

## 升级说明

请在部署期间使用 `npm run build` 重新构建被忽略的 `public/` 捆绑包。npm 12 及更高版本会遵守仓库的 `.npmrc` 隔离策略；较旧的 npm 版本则会安装锁文件中的固定版本。现有的 Explorer 页面路由和深度链接保持兼容。

## 遗留建议

完整的 `npm audit` 报告显示 Mocha 11 的 `glob` / `minimatch` 树中仍存在 3 个中等风险问题。修复这些问题需要等待 `mocha` 12 的重大版本升级。

## 验证

ESLint 已通过。Prettier 检查已通过。生产环境构建已通过，共转换 7,090 个模块。单元测试套件已通过，共 238 个测试。实时测试网（Testnet）API 套件在发布的源代码树上已通过，共 41 个测试。生产环境依赖审计报告显示 0 个漏洞。
