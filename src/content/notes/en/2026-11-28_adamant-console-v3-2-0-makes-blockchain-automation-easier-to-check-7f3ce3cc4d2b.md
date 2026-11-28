---
title: "ADAMANT Console v3.2.0 Improves Blockchain Automation Checks"
slug: "adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
description: "ADAMANT Console v3.2.0 introduces several improvements for verifying blockchain automation before transactions are executed. ADAMANT Console is an open source toolkit for intera…"
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
publishedAt: "2026-11-28T09:04:41.667Z"
author: "massivedev0 (Theo Bitner)"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:7f3ce3cc4d2b"
coverImage: "/images/engineering-notes/medium/7f3ce3cc4d2b/001-8ae53ae215.webp"
locale: "en"
placeholder: false
---

ADAMANT Console v3.2.0 introduces several improvements for verifying blockchain automation before transactions are executed. ADAMANT Console is an open-source toolkit for interacting with the ADAMANT blockchain via a terminal or custom software, supporting CLI, JSON-RPC, and JavaScript interfaces with local transaction signing.

You can now run `adm client` to view your active configuration, network, and account. When running Console as a JSON-RPC server, the startup log displays the default signing account, including those specified via the command line. The CLI also provides more helpful feedback on amount formats, and RPC clients receive clearer errors when send or vote requests use incorrect parameter formats.

Under the hood, the release supports ADAMANT Node v0.11 through adamant-api v3.2.0. It enhances chat filtering and verifies that a recipient's public key matches the intended ADAMANT address before encrypting a message.

ADAMANT Console v3.2.0 is available on npm. It requires Node.js 22.22.2 or later on the 22.x line, or Node.js 24.15.0 or later.
