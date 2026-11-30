---
title: "ADAMANT Tradebot v11.0.0"
slug: "release-adamant-tradebot-v11-0-0-463359563"
description: "ADAMANT Tradebot v11.0.0は、オープンソースのマーケットメイキングボットにQutradeスポットコネクタを追加し、注文復旧機能とリリース供給チェーンの安全性を強化しました。"
category: "release"
source: "github"
sourceUrl: "https://github.com/Adamant-im/adamant-tradebot/releases/tag/v11.0.0"
publishedAt: "2026-11-30T12:43:44Z"
author: "adamantmm"
authorUrl: "https://github.com/adamantmm"
repo: "adamant-tradebot"
tag: "v11.0.0"
prerelease: false
cardSpan: "half"
originalId: "github-release:adamant-tradebot:463359563"
locale: "ja"
placeholder: false
---

ADAMANT Tradebot v11.0.0では、オープンソースのマーケットメイキングボットに完全なQutradeスポットコネクタが追加され、注文復旧機能およびリリース供給チェーンの安全性が強化されました。本ボットは引き続きセルフホスト型であり、APIキーと資金は運用者の管理下に留まります。

新しいQutrade v2スポットコネクタは、認証済み市場データ、残高、未決済および保留中の注文、注文詳細、注文の発注・キャンセル、取引、ローソク足、入金アドレスの読み取り機能を提供します。注文送信の復旧処理は、永続的なローカル送信エビデンス、ラベルベースの照合、不確実なレスポンスへの対応、および保留中の注文のキャンセルチェックを通じてより安全になり、注文の孤立や重複のリスクを低減します。Qutradeへのプライベートリクエストはリダイレクトに従わなくなったため、API署名や認証情報が別のオリジンへ転送されることはありません。

安全な配布に向けた改善として、GitHub Actions OIDC Trusted Publishingによるnpm公開、およびビルドの来歴（provenance）を伴うGHCR公開に対応しました。リリースワークフローでは明示的なタグ付けが必須となり、トリガーとなるコミットと`master`ブランチの整合性が検証され、パッケージバージョンが一致しない場合は拒否されるようになります。互換性のある直接および推移的依存関係は更新済みであり、`npm audit`において脆弱性は検出されていません。

## インストール

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## 互換性

本リリースにおいて、ランタイムやパブリックAPIに関する破壊的な変更はありません。ボットは引き続きNode.js `>=22.12.0`を必要とし、CommonJS、ES2021、およびJSDocベースのアーキテクチャを維持しています。QutradeのWebSocketおよびパーペチュアル取引は、本リリースの対象外です。

## 検証

35のテストスイートおよび691のテストすべてにおいて検証を完了しました。ESLintによるチェックでエラーは検出されていません。WebUI APIおよびQutradeの型チェックも通過済みです。`npm audit --audit-level=low`の結果、脆弱性は0件でした。npmパッケージのドライランでは`adamant-tradebot@11.0.0`が生成されました。
