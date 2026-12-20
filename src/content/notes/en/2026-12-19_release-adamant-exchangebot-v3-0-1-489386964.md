---
title: "ADAMANT Exchange Bot v3.0.1"
slug: "release-adamant-exchangebot-v3-0-1-489386964"
description: "ADAMANT Exchange Bot v3.0.1 is a maintenance release on top of v3.0.0. It updates dependencies, clears the reported npm audit findings, and refreshes notes that drifted after th…"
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
locale: "en"
placeholder: false
---

ADAMANT Exchange Bot v3.0.1 is a maintenance release on top of v3.0.0. It updates dependencies, clears the reported npm audit findings, and refreshes notes that drifted after the previous release.

### Dependency updates

The release bumps `adamant-api` to 3.2.0, which brings recipient public-key checks, plain KVS filters, and stricter `onReady` node selection. Other updated packages include `axios` 1.22.0, `bitcoinjs-lib` 7.0.5, `ethers` 6.18.0, and `mongodb` 7.10.1, the last of which includes driver fixes for previously reported production advisories. ESLint, Prettier, Jest, and related tooling have also been refreshed.

### Security and audit

Production `npm audit` findings from v3.0.0 are cleared. Jest's transitive `glob` and `minimatch` are pinned through npm overrides until Jest depends on the patched lines itself.

### Notes and documentation

KVS lookup comments now match `adamant-api` 3.2.0; the bot still validates every returned record. Startup notes describe the stricter `onReady` node selection. `AGENTS.md` points at the OpenAPI specification in `Adamant-im/adamant`. The lockfile `engines.node` matches `>=22.13.0`.

Payout, refund, signing, and address-derivation behaviour are unchanged.

Operators should pull the release and run `npm ci`. `/version` reports `3.0.1`.

The release includes pull request #74 (Chore: Update dependencies and refresh outdated notes) and pull request #76 (Chore: Release v3.0.1).
