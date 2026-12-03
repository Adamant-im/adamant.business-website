---
title: "ADAMANT TradeBot v11.0.0 リリースのお知らせ"
slug: "discussion-87-adamant-tradebot-v11-0-0-is-available-11450498"
description: "ADAMANT TradeBot v11.0.0が利用可能になりました。Qutradeスポットコネクタの完全実装に加え、信頼性の低いレスポンスに対する処理の改善が行われています。"
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/87"
publishedAt: "2026-12-02T07:40:02Z"
author: "adamantmm"
authorUrl: "https://github.com/adamantmm"
discussionCategory: "MarketMaking.app"
cardSpan: "half"
originalId: "github-discussion:11450498"
locale: "ja"
placeholder: false
---

# ADAMANT TradeBot v11.0.0 リリースのお知らせ

バージョン11.0.0では、Qutradeスポットコネクタが完全に実装されたほか、信頼性の高い確認応答が得られない場合のエクスチェンジからのレスポンス処理が改善されました。

## 主な変更点

Qutradeのサポート範囲が拡大され、市場データ、残高、取引、ローソク足、未決済および保留中の注文、注文の発注、キャンセルに対応しました。これにより、現時点でのスコープにおいてスポットコネクタは機能的に完成しましたが、WebSocketおよび無期限取引については本リリースでは対象外となります。

不確実な送信後のリカバリ処理がより安全になりました。ボットは注文を送信する前にローカルで意図した注文を記録し、単に再送信するのではなく、その記録を参照できるようになりました。保留中の注文のキャンセルについても検証が強化され、保留リストにある注文は、市場、方向、識別子が確認された後にのみキャンセルされます。

Qutradeの署名付きリクエストに対するリクエスト分離が強化されました。リダイレクトに従わないようになったため、認証データが別のオリジンに転送されることはありません。

リリースサプライチェーンも更新されました。npmの公開にはGitHub OIDC Trusted Publishingを使用し、npmおよびGHCRパッケージには検証可能なSLSAプロベナンスが含まれています。

## 互換性

ランタイムやパブリックAPIにおける破壊的な変更はありません。引き続きNode.js 22.12.0以降が必要です。

## インストール

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## 検証

本リリースは35のテストスイート（691件のテスト）、リンティング、型チェック、およびnpm auditを通過しており、脆弱性は報告されていません。

- [リリースノート](https://github.com/Adamant-im/adamant-tradebot/releases/tag/v11.0.0)
- [npmパッケージ](https://www.npmjs.com/package/adamant-tradebot/v/11.0.0)
- [GHCRパッケージ](https://github.com/Adamant-im/adamant-tradebot/pkgs/container/adamant-tradebot)
- [インストールガイド](https://marketmaking.app/cex-mm/installation/)
