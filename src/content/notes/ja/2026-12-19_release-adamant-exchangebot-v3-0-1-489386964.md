---
title: "ADAMANT Exchange Bot v3.0.1"
slug: "release-adamant-exchangebot-v3-0-1-489386964"
description: "ADAMANT Exchange Bot v3.0.1はv3.0.0のメンテナンスリリースです。依存関係の更新、npm audit指摘事項の解消、およびドキュメントの更新を行いました。"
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
locale: "ja"
placeholder: false
---

ADAMANT Exchange Bot v3.0.1は、v3.0.0に対するメンテナンスリリースです。依存関係の更新、報告されていたnpm audit指摘事項の解消、および前回のリリース後に乖離が生じていた注釈の修正を行いました。

### 依存関係の更新

本リリースでは `adamant-api` を3.2.0に更新しました。これにより、受信者の公開鍵チェック、プレーンKVSフィルター、およびより厳格な `onReady` ノード選択が導入されます。その他の更新パッケージには `axios` 1.22.0、`bitcoinjs-lib` 7.0.5、`ethers` 6.18.0、`mongodb` 7.10.1が含まれます。特に `mongodb` では、以前報告されていた本番環境向けのアドバイザリに対するドライバー修正が適用されています。また、ESLint、Prettier、Jestおよび関連ツールも最新の状態に更新されました。

### セキュリティと監査

v3.0.0で報告されていた本番環境の `npm audit` 指摘事項は解消されました。Jestが依存する推移的パッケージである `glob` および `minimatch` については、Jest自体がパッチ適用済みバージョンに依存するまでの間、npmのoverrides機能を使用してバージョンを固定しています。

### 注釈およびドキュメント

KVSルックアップに関するコメントを `adamant-api` 3.2.0の内容に合わせて更新しました。ボットは引き続き、返されるすべてのレコードを検証します。起動時の注釈には、より厳格になった `onReady` ノード選択についての説明を追加しました。`AGENTS.md` は `Adamant-im/adamant` のOpenAPI仕様を参照するように更新されています。ロックファイルの `engines.node` は `>=22.13.0` となっています。

支払い、返金、署名、およびアドレス生成の動作に変更はありません。

運用担当者は、本リリースをプルし `npm ci` を実行してください。`/version` コマンドで `3.0.1` と表示されます。

本リリースには、プルリクエスト #74 (Chore: Update dependencies and refresh outdated notes) およびプルリクエスト #76 (Chore: Release v3.0.1) が含まれています。
