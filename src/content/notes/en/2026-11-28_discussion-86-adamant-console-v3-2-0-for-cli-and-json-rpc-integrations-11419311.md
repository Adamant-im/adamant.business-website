---
title: "ADAMANT Console v3.2.0 for CLI and JSON-RPC Integrations"
slug: "discussion-86-adamant-console-v3-2-0-for-cli-and-json-rpc-integrations-11419311"
description: "ADAMANT Console v3.2.0 is out. Console gives you the adm command, a JSON RPC server, and a JavaScript library for working with the ADAMANT blockchain. Use it to inspect network…"
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/86"
publishedAt: "2026-11-28T08:47:20Z"
author: "massivedev0"
authorUrl: "https://github.com/massivedev0"
discussionCategory: "Developers & API"
cardSpan: "half"
originalId: "github-discussion:11419311"
locale: "en"
placeholder: false
---

ADAMANT Console v3.2.0 is out. Console gives you the `adm` command, a JSON-RPC server, and a JavaScript library for working with the ADAMANT blockchain. Use it to inspect network data, send ADM or encrypted messages, and vote for delegates from scripts or the terminal. Signing happens locally.

Version 3.2.0 introduces several improvements. You can now run `adm client` to verify the config file, network, and account before acting; the RPC startup log also displays the default signing account, including when started with a passphrase override. Error reporting is clearer, with the CLI explaining how to enter decimal ADM amounts and JSON-RPC returning explicit errors for incorrect parameter formats on send or vote operations. Chat queries are more predictable because Console now sends filters supported by both legacy and recent nodes, rejecting conflicting duplicates and unsupported `or:` filters. Additionally, the updated SDK verifies that a recipient public key is valid and matches the intended ADAMANT address before encrypting a message.

If your integration depends on `toHeight` for chat transactions, configure only ADAMANT Node v0.11.0 or later. Older nodes can ignore that upper bound. Console itself now requires Node.js 22.22.2+ on 22.x, or 24.15.0+.

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

## References

- [Console v3.2.0 release notes](https://github.com/Adamant-im/adamant-console/releases/tag/v3.2.0)
- [Console documentation](https://console.docs.adamant.im/)
- [Release PR #77](https://github.com/Adamant-im/adamant-console/pull/77)
- [adamant-api v3.2.0 technical discussion](https://github.com/orgs/Adamant-im/discussions/85)
- [ADAMANT Node API reference](https://docs.adamant.im/schema/)
