---
title: "ADAMANT Explorer v2.0.1"
slug: "release-adamant-explorer-2-0-1-489754376"
description: "ADAMANT Explorer v2.0.1 is a patch release after v2.0.0. It validates recipient public keys before transfer enrichment, updates npm dependencies past a 7 day quarantine, and bou…"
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
locale: "en"
placeholder: false
---

ADAMANT Explorer v2.0.1 is a patch release after v2.0.0. It validates recipient public keys before transfer enrichment, updates npm dependencies past a 7-day quarantine, and bounds ADAMANT startup waits while preserving existing public page URLs and deep links.

## Recipient public-key validation

The explorer now accepts a node-supplied public key only when it derives the requested ADM address. Transfers remain available when a recipient key is malformed, mismatched, or missing. The same binding check is applied to self-transfers.

## Startup readiness

HTTP waits for ADAMANT startup are now bounded, returning HTTP 503 on timeout. Disconnected waiters are dropped so recovery continues only for live requests. A single readiness subscription is kept per Socket.IO namespace.

## Dependencies and documentation

Production and development dependencies were updated to releases that had been public for at least 7 days. The repository enforces `min-release-age=7` for newly resolved npm versions. Lockfile installs still use pinned versions and should be checked during review.

## Upgrade notes

Rebuild the ignored `public/` bundle during deployment with `npm run build`. npm 12 and later honor the repository `.npmrc` quarantine; older npm versions install the lockfile pins. Existing Explorer page routes and deep links remain compatible.

## Remaining advisories

Full `npm audit` still reports 3 moderate findings in the Mocha 11 `glob` / `minimatch` tree. Closing them requires the deferred `mocha` 12 major upgrade.

## Validation

ESLint passed. Prettier check passed. Production build passed with 7,090 modules transformed. Unit suite passed with 238 tests. Live Testnet API suite passed with 41 tests on the released source tree. Production dependency audit reports 0 vulnerabilities.
