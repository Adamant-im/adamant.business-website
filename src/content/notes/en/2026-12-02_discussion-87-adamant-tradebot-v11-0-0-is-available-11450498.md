---
title: "ADAMANT TradeBot v11.0.0 is available"
slug: "discussion-87-adamant-tradebot-v11-0-0-is-available-11450498"
description: "ADAMANT TradeBot v11.0.0 is available Version 11.0.0 adds a complete Qutrade spot connector and improves how the bot handles exchange responses that may have been accepted witho…"
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/87"
publishedAt: "2026-12-02T07:40:02Z"
author: "adamantmm"
authorUrl: "https://github.com/adamantmm"
discussionCategory: "MarketMaking.app"
cardSpan: "half"
originalId: "github-discussion:11450498"
locale: "en"
placeholder: false
---

# ADAMANT TradeBot v11.0.0 is available

Version 11.0.0 adds a complete Qutrade spot connector and improves how the bot handles exchange responses that may have been accepted without returning a reliable acknowledgement.

## What changed

Qutrade support now covers market data, balances, trades, candles, open and pending orders, order placement, and cancellation. This makes the spot connector functionally complete for the current scope, though WebSocket and perpetual trading remain outside this release.

Recovery after uncertain submissions is safer. The bot records the intended order locally before sending it and can look it up again instead of blindly submitting a replacement. Pending-order cancellation is also verified: orders found in the pending list are cancelled only after their market, direction, and identity are confirmed.

Request isolation is stronger for signed Qutrade requests, which no longer follow redirects, so authentication data is not forwarded to another origin.

The release supply chain is updated. npm publishing uses GitHub OIDC Trusted Publishing, while npm and GHCR packages include verifiable SLSA provenance.

## Compatibility

There are no known runtime or public API breaking changes. The bot still requires Node.js 22.12.0 or newer.

## Install

bash
npm install --global adamant-tradebot@11.0.0
```

bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0


## Verification

The release passed 35 test suites with 691 tests, linting, both type checks, and an npm audit with zero reported vulnerabilities.

- [Release notes](https://github.com/Adamant-im/adamant-tradebot/releases/tag/v11.0.0)
- [npm package](https://www.npmjs.com/package/adamant-tradebot/v/11.0.0)
- [GHCR package](https://github.com/Adamant-im/adamant-tradebot/pkgs/container/adamant-tradebot)
- [Installation guide](https://marketmaking.app/cex-mm/installation/)
