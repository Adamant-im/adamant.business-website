---
title: "ADAMANT Console v3.2.0：ブロックチェーン自動化チェック機能を強化"
slug: "adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
description: "ADAMANT Console v3.2.0では、トランザクション実行前のブロックチェーン自動化検証機能が向上しました。ADAMANT Consoleは、ADAMANTブロックチェーンを操作するためのオープンソースツールキットです。"
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
publishedAt: "2026-11-28T09:04:41.667Z"
author: "massivedev0 (Theo Bitner)"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:7f3ce3cc4d2b"
coverImage: "/images/engineering-notes/medium/7f3ce3cc4d2b/001-8ae53ae215.webp"
locale: "ja"
placeholder: false
---

ADAMANT Console v3.2.0では、トランザクション実行前のブロックチェーン自動化検証に関するいくつかの改善が行われました。ADAMANT Consoleは、ターミナルやカスタムソフトウェアからADAMANTブロックチェーンを操作するためのオープンソースツールキットであり、CLI、JSON-RPC、JavaScriptインターフェースをサポートし、ローカルでのトランザクション署名が可能です。

`adm client`コマンドを実行することで、アクティブな設定、ネットワーク、アカウントを確認できるようになりました。ConsoleをJSON-RPCサーバーとして実行する場合、起動ログにデフォルトの署名アカウントが表示されるようになり、コマンドライン経由で指定されたアカウントも含まれます。また、CLIは金額形式に関するより詳細なフィードバックを提供するようになり、RPCクライアントは送信や投票のリクエストで誤ったパラメータ形式が使用された場合に、より明確なエラーメッセージを受け取れるようになりました。

内部的には、本リリースはADAMANT Node v0.11からadamant-api v3.2.0までをサポートしています。チャットフィルタリングが強化されたほか、メッセージを暗号化する前に、受信者の公開鍵が意図したADAMANTアドレスと一致しているかを確認する検証機能が追加されました。

ADAMANT Console v3.2.0はnpmから入手可能です。Node.js 22.x系であれば22.22.2以降、またはNode.js 24.15.0以降が必要です。
