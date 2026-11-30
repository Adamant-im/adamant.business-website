---
title: "ADAMANT Tradebot v11.0.0"
slug: "release-adamant-tradebot-v11-0-0-463359563"
description: "ADAMANT Tradebot v11.0.0 expands the open source market making bot with a complete Qutrade spot connector and strengthens order recovery and release supply chain safety. The bot…"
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
locale: "en"
placeholder: false
---

ADAMANT Tradebot v11.0.0 expands the open-source market-making bot with a complete Qutrade spot connector and strengthens order-recovery and release-supply-chain safety. The bot remains self-hosted: API keys and funds stay under the operator's control.

The new Qutrade v2 spot connector provides authenticated market data, balances, open and pending orders, order details, placement, cancellation, trades, candles, and deposit-address reads. Order submission recovery is now safer through durable local submission evidence, label-based reconciliation, uncertain-response handling, and pending-order cancellation checks that reduce the risk of orphaned or duplicated orders. Private Qutrade requests no longer follow redirects, preventing API signatures and credentials from being forwarded to another origin.

Secure distribution improvements include npm publishing via GitHub Actions OIDC Trusted Publishing and GHCR publishing with build provenance. Release workflows now require an explicit tag, validate the triggering commit and `master` ancestry, and reject mismatched package versions. Compatible direct and transitive dependencies are updated, with `npm audit` reporting zero vulnerabilities.

## Installation

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## Compatibility

No runtime or public API breaking changes are known in this release. The bot continues to require Node.js `>=22.12.0` and preserves the CommonJS, ES2021, and JSDoc-based architecture. Qutrade WebSocket and perpetual trading are outside this release's scope.

## Validation

Validation completed with 35 test suites and 691 tests passing. ESLint completed with no errors. WebUI API and Qutrade type checks passed. `npm audit --audit-level=low` reported 0 vulnerabilities. The npm package dry run produced `adamant-tradebot@11.0.0`.
