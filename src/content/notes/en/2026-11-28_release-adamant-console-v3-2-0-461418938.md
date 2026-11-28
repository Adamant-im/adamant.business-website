---
title: "ADAMANT Console v3.2.0"
slug: "release-adamant-console-v3-2-0-461418938"
description: "ADAMANT Console v3.2.0 updates the adm CLI, JSON RPC server, and JavaScript library for ADAMANT Node v0.11 and adamant api v3.2.0. The SDK now verifies recipient public keys bef…"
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
locale: "en"
placeholder: false
---

ADAMANT Console v3.2.0 updates the `adm` CLI, JSON-RPC server, and JavaScript library for ADAMANT Node v0.11 and `adamant-api` v3.2.0.

The SDK now verifies recipient public keys before encrypting messages and checks that resolved keys derive the expected ADAMANT address, while transaction signing stays local. Console sends plain filters for chats and chatrooms, rejects unsupported `or:` filters and conflicting duplicate values, and preserves `or:` support for general transaction queries.

On the CLI and RPC side, `adm client` shows the active configuration, network, and account. RPC startup reports the default signing account, including a `--passphrase` override. Send and vote methods provide clearer input errors. Tooling and docs have been refreshed with updated dependencies under the documented release-age policy, a synced default mainnet node list, and expanded installation, CLI, and JSON-RPC guides.

## Upgrade

Use Node.js **22.22.2 or newer on 22.x**, or **24.15.0 or newer**, with npm 10 or newer.

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

Use `0.5ADM` for half an ADM or pass an integer in token units. On `getChatTransactions`, a reliable `toHeight` upper bound requires ADAMANT Node v0.11.0 or newer throughout the configured node list.

## Verification

All 37 tests passed on Node.js 22.22.2 and 24.15.0. Lint, formatting, and the documentation build passed. Local HTTP tests checked the signing account and encrypted message handling.
