---
title: "CLIおよびJSON-RPC統合向けADAMANT Console v3.2.0"
slug: "discussion-86-adamant-console-v3-2-0-for-cli-and-json-rpc-integrations-11419311"
description: "ADAMANT Console v3.2.0がリリースされました。admコマンド、JSON-RPCサーバー、JavaScriptライブラリを提供し、ADAMANTブロックチェーンの操作やネットワークデータの確認を可能にします。"
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/86"
publishedAt: "2026-11-28T08:47:20Z"
author: "massivedev0"
authorUrl: "https://github.com/massivedev0"
discussionCategory: "Developers & API"
cardSpan: "half"
originalId: "github-discussion:11419311"
locale: "ja"
placeholder: false
---

ADAMANT Console v3.2.0がリリースされました。Consoleは、ADAMANTブロックチェーンを操作するための`adm`コマンド、JSON-RPCサーバー、およびJavaScriptライブラリを提供します。これらを使用することで、ネットワークデータの確認、ADMや暗号化メッセージの送信、スクリプトやターミナルからのデリゲートへの投票が可能になります。署名はローカルで行われます。

バージョン3.2.0では、いくつかの改善が導入されました。`adm client`を実行して、操作前に設定ファイル、ネットワーク、アカウントを検証できるようになりました。また、RPCの起動ログには、パスフレーズの上書きで起動した場合を含め、デフォルトの署名アカウントが表示されるようになります。エラー報告も明確化され、CLIではADMの小数点以下の入力方法が説明されるようになり、JSON-RPCでは送信や投票操作においてパラメータ形式が誤っている場合に明確なエラーが返されるようになりました。チャットクエリはより予測可能になり、Consoleはレガシーノードと最新ノードの両方でサポートされるフィルターを送信し、競合する重複やサポートされていない`or:`フィルターを拒否するようになりました。さらに、更新されたSDKでは、メッセージを暗号化する前に、受信者の公開鍵が有効であり、対象のADAMANTアドレスと一致していることが検証されます。

チャットトランザクションで`toHeight`に依存する統合を行っている場合は、ADAMANT Node v0.11.0以降のみを設定してください。古いノードではその上限が無視される可能性があります。Console自体は、Node.js 22.22.2以降（22.x系）または24.15.0以降を必要とするようになりました。

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

## 参照

- [Console v3.2.0 リリースノート](https://github.com/Adamant-im/adamant-console/releases/tag/v3.2.0)
- [Console ドキュメント](https://console.docs.adamant.im/)
- [リリース PR #77](https://github.com/Adamant-im/adamant-console/pull/77)
- [adamant-api v3.2.0 技術ディスカッション](https://github.com/orgs/Adamant-im/discussions/85)
- [ADAMANT Node API リファレンス](https://docs.adamant.im/schema/)
