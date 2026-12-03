---
title: "ADAMANT TradeBot v11.0.0 ist verfügbar"
slug: "discussion-87-adamant-tradebot-v11-0-0-is-available-11450498"
description: "ADAMANT TradeBot v11.0.0 ist verfügbar. Version 11.0.0 ergänzt einen vollständigen Qutrade-Spot-Connector und verbessert die Fehlerbehandlung bei unsicheren Antworten."
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/87"
publishedAt: "2026-12-02T07:40:02Z"
author: "adamantmm"
authorUrl: "https://github.com/adamantmm"
discussionCategory: "MarketMaking.app"
cardSpan: "half"
originalId: "github-discussion:11450498"
locale: "de"
placeholder: false
---

# ADAMANT TradeBot v11.0.0 ist verfügbar

Version 11.0.0 ergänzt einen vollständigen Qutrade-Spot-Connector und verbessert die Art und Weise, wie der Bot auf Börsenantworten reagiert, die möglicherweise ohne verlässliche Bestätigung akzeptiert wurden.

## Was hat sich geändert

Die Qutrade-Unterstützung umfasst nun Marktdaten, Salden, Trades, Kerzendiagramme, offene und ausstehende Orders sowie die Platzierung und Stornierung von Orders. Damit ist der Spot-Connector für den aktuellen Funktionsumfang vollständig, wobei WebSocket- und Perpetual-Trading nicht Teil dieses Releases sind.

Die Wiederherstellung nach unsicheren Übermittlungen ist nun sicherer. Der Bot protokolliert die beabsichtigte Order lokal, bevor er sie sendet, und kann sie bei Bedarf erneut abrufen, anstatt blind eine Ersatzorder zu übermitteln. Auch die Stornierung ausstehender Orders wird nun verifiziert: Orders aus der Liste der ausstehenden Aufträge werden erst storniert, nachdem Markt, Richtung und Identität bestätigt wurden.

Die Anforderungsisolierung für signierte Qutrade-Anfragen wurde verstärkt. Diese folgen nun keinen Redirects mehr, sodass Authentifizierungsdaten nicht an andere Ursprünge weitergeleitet werden.

Die Release-Supply-Chain wurde aktualisiert. Die npm-Veröffentlichung nutzt nun GitHub OIDC Trusted Publishing, und sowohl npm- als auch GHCR-Pakete enthalten eine verifizierbare SLSA-Provenienz.

## Kompatibilität

Es gibt keine bekannten Breaking Changes bei der Laufzeitumgebung oder der öffentlichen API. Der Bot erfordert weiterhin Node.js 22.12.0 oder neuer.

## Installation

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## Verifizierung

Das Release hat 35 Test-Suites mit 691 Tests, Linting, beide Typ-Prüfungen sowie ein npm-Audit ohne gemeldete Sicherheitslücken erfolgreich durchlaufen.

- [Release Notes](https://github.com/Adamant-im/adamant-tradebot/releases/tag/v11.0.0)
- [npm-Paket](https://www.npmjs.com/package/adamant-tradebot/v/11.0.0)
- [GHCR-Paket](https://github.com/Adamant-im/adamant-tradebot/pkgs/container/adamant-tradebot)
- [Installationsanleitung](https://marketmaking.app/cex-mm/installation/)
