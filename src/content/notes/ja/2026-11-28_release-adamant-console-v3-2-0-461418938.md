---
title: "ADAMANT Console v3.2.0"
slug: "release-adamant-console-v3-2-0-461418938"
description: "ADAMANT Console v3.2.0では、adm CLI、JSON RPCサーバー、JavaScriptライブラリが更新され、ADAMANT Node v0.11およびadamant-api v3.2.0に対応しました。"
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
locale: "ja"
placeholder: false
---

ADAMANT Console v3.2.0では、`adm` CLI、JSON-RPCサーバー、およびJavaScriptライブラリが更新され、ADAMANT Node v0.11および`adamant-api` v3.2.0に対応しました。

SDKは、メッセージを暗号化する前に受信者の公開鍵を検証し、解決された鍵が期待されるADAMANTアドレスから導出されているかを確認するようになりました。なお、トランザクションの署名は引き続きローカルで行われます。Consoleは、チャットおよびチャットルームに対してプレーンフィルターを送信するようになり、サポートされていない`or:`フィルターや競合する重複値を拒否する一方、一般的なトランザクションクエリに対する`or:`のサポートは維持されます。

CLIおよびRPC側では、`adm client`コマンドでアクティブな構成、ネットワーク、アカウントが表示されるようになりました。RPC起動時には、`--passphrase`による上書きを含め、デフォルトの署名アカウントが報告されます。送信および投票メソッドでは、入力エラーがより明確に表示されるようになりました。ツールとドキュメントは、規定のリリース期間ポリシーに基づいた依存関係の更新、同期されたデフォルトのメインネットノードリスト、およびインストール、CLI、JSON-RPCガイドの拡充により刷新されています。

## アップグレード

Node.js **22.22.2以降（22.x系）** または **24.15.0以降** と、npm 10以降を使用してください。

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

0.5 ADMを指定する場合は`0.5ADM`を使用するか、トークン単位の整数値を渡してください。`getChatTransactions`において信頼性の高い`toHeight`の上限値を設定するには、構成されたノードリスト全体でADAMANT Node v0.11.0以降が必要です。

## 検証

Node.js 22.22.2および24.15.0において、全37件のテストに合格しました。Lint、フォーマット、およびドキュメントのビルドも正常に完了しています。ローカルのHTTPテストでは、署名アカウントと暗号化メッセージの処理が確認されました。
