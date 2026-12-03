---
title: "Market-Making App 11.0：Qutradeサポート、より安全な注文復旧、および検証可能なリリース"
slug: "market-making-app-11-0-qutrade-support-safer-order-recovery-and-verifiable-releases-050e02eab767"
description: "ADAMANT TradeBot v11.0.0は、実用的な信頼性の向上と取引所対応の拡大に注力しています。このオープンソースボットは、Qutrade v2スポットRESTコネクタを新たに搭載しました。"
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/market-making-app-11-0-qutrade-support-safer-order-recovery-and-verifiable-releases-050e02eab767"
publishedAt: "2026-12-02T07:20:47.125Z"
author: "Nick Barton"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:050e02eab767"
coverImage: "/images/engineering-notes/medium/050e02eab767/001-2e7d76e216.webp"
locale: "ja"
placeholder: false
---

ADAMANT TradeBot v11.0.0は、実用的な信頼性の向上と取引所対応の拡大に注力しています。このオープンソースボットには、Qutrade v2スポットRESTコネクタが新たに追加されました。これにより、市場メタデータ、価格、オーダーブック、取引、ローソク足、残高、入金アドレス、未決済・保留中の注文、注文詳細、注文発注、注文キャンセルといった、本番環境でのマーケットメイキング運用が可能になります。このコネクタは、取引所の精度検証、注文状態の正規化、リクエスト間隔の調整を行い、JavaScriptの丸め誤差を発生させることなく大きな数値識別子を保持します。なお、Qutrade WebSocketおよび無期限先物市場は、今回のリリースの対象外です。

![Market-Making App 11.0：Qutradeサポート、より安全な注文復旧、および検証可能なリリース](/images/engineering-notes/medium/050e02eab767/002-dcbc6a3677.webp)

マーケットメイキングにおける危険な障害として、注文が取引所に到達したにもかかわらず、ボット側でタイムアウト、不正なレスポンス、またはサーバーエラーが発生するケースがあります。この際、盲目的に再試行を行うと注文が重複する恐れがあります。これを防ぐため、v11.0.0ではQutradeへの発注前に、ローカルで永続的な送信記録を作成するようにしました。この記録には、API認証情報を含めずに、一意のラベルと意図した注文パラメータが保存されます。確認応答が不明確な場合、ボットは自動的に再注文を行うのではなく、ラベルに基づいて未決済注文や最近の注文履歴と照合を行います。このジャーナルは、保留中、承認済み、復旧済み、不確実、拒否済みといった完全なライフサイクル記録をサポートしており、後続の記録を損なう前に書き込みの不完全さを検出します。キャンセル処理も、Qutradeの保留中注文リストにのみ存在する注文に対応していますが、コネクタが注文ID、市場、およびサイドを検証した後にのみ実行されます。

署名付きの取引所リクエストには、認証ヘッダーと署名付きPOSTボディが含まれます。設定されたエンドポイントからのリダイレクトに従うと、これらの値が別のオリジンに漏洩する可能性があります。そのため、Qutradeへのプライベートリクエストでは、リダイレクトに従うのではなく拒否するように変更しました。リダイレクトは未検証の変更結果として扱われ、他の不確実なレスポンスと同様の照合パスを経て処理されます。

リリースインフラストラクチャはソフトウェアサプライチェーンの一部であるため、v11.0.0ではアーティファクトの公開プロセスを強化しました。npmパッケージは、GitHub Actions OIDC Trusted Publishingを通じて、npm publishおよびSLSA来歴証明とともに公開されます。GHCRコンテナは、署名付きのSLSA来歴証明とともに公開されます。いずれのリリースワークフローも、明示的なバージョンタグを必要とし、トリガーとなったコミットの検証、タグがmasterブランチにあることの確認、および公開前にタグとパッケージバージョンが一致していることの確認を行います。

本リリースは、既存のCommonJS、ES2021、およびJSDocアーキテクチャを維持しており、Node.js 22.12.0以降が必要です。ランタイムやパブリックAPIにおける破壊的な変更はありません。公開前に、v11.0.0は691のテストからなる35の自動テストスイート、ESLint、WebUI APIおよびQutradeの型チェックを通過し、npm auditで脆弱性がゼロであることを確認済みであり、npmパッケージの内容検証も完了しています。

インストール方法：

```
npm install --global adamant-tradebot@11.0.0
```

または、検証済みコンテナイメージをプルしてください：

```
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

ADAMANT TradeBotは引き続きオープンソースであり、セルフホスト型です。オペレーターは、サーバー、APIキー、取引所アカウント、および資金を第三者のマーケットメーカーに委ねることなく、自ら管理し続けることができます。
