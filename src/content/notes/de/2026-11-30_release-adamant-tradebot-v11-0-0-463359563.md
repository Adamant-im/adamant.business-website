---
title: "ADAMANT Tradebot v11.0.0"
slug: "release-adamant-tradebot-v11-0-0-463359563"
description: "ADAMANT Tradebot v11.0.0 erweitert den Open-Source-Market-Making-Bot um einen vollständigen Qutrade-Spot-Konnektor und verbessert die Sicherheit."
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
locale: "de"
placeholder: false
---

ADAMANT Tradebot v11.0.0 erweitert den Open-Source-Market-Making-Bot um einen vollständigen Qutrade-Spot-Konnektor und stärkt die Sicherheit bei der Auftragsabwicklung sowie in der Release-Lieferkette. Der Bot bleibt selbst gehostet: API-Schlüssel und Guthaben verbleiben unter der Kontrolle des Betreibers.

Der neue Qutrade v2-Spot-Konnektor bietet authentifizierte Marktdaten, Salden, offene und ausstehende Aufträge, Auftragsdetails, Platzierung, Stornierung, Trades, Kerzencharts sowie das Auslesen von Einzahlungsadressen. Die Wiederherstellung bei der Auftragserteilung ist nun sicherer durch dauerhafte lokale Nachweise, einen Abgleich auf Basis von Labels, die Handhabung unsicherer Antworten sowie Prüfungen bei der Stornierung ausstehender Aufträge, wodurch das Risiko verwaister oder doppelter Aufträge reduziert wird. Private Qutrade-Anfragen folgen keinen Redirects mehr, um zu verhindern, dass API-Signaturen und Anmeldedaten an einen anderen Ursprung weitergeleitet werden.

Verbesserungen bei der sicheren Distribution umfassen die npm-Veröffentlichung mittels GitHub Actions OIDC Trusted Publishing sowie die GHCR-Veröffentlichung mit Build-Provenienz. Release-Workflows erfordern nun ein explizites Tag, validieren den auslösenden Commit sowie die Abstammung von `master` und weisen nicht übereinstimmende Paketversionen zurück. Kompatible direkte und transitive Abhängigkeiten wurden aktualisiert, wobei `npm audit` null Schwachstellen meldet.

## Installation

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## Kompatibilität

In dieser Version sind keine Änderungen bekannt, die die Laufzeit oder die öffentliche API beeinträchtigen. Der Bot erfordert weiterhin Node.js `>=22.12.0` und behält die auf CommonJS, ES2021 und JSDoc basierende Architektur bei. Qutrade WebSocket und Perpetual Trading sind nicht Teil dieses Releases.

## Validierung

Die Validierung wurde mit 35 Test-Suites und 691 erfolgreichen Tests abgeschlossen. ESLint wurde ohne Fehler durchlaufen. Die WebUI-API- und Qutrade-Typenprüfungen waren erfolgreich. `npm audit --audit-level=low` meldete 0 Schwachstellen. Der npm-Paket-Trockenlauf ergab `adamant-tradebot@11.0.0`.
