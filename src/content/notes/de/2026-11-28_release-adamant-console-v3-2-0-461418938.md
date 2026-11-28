---
title: "ADAMANT Console v3.2.0"
slug: "release-adamant-console-v3-2-0-461418938"
description: "ADAMANT Console v3.2.0 aktualisiert das adm CLI, den JSON-RPC-Server und die JavaScript-Bibliothek für ADAMANT Node v0.11 und adamant-api v3.2.0."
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
locale: "de"
placeholder: false
---

ADAMANT Console v3.2.0 aktualisiert das `adm` CLI, den JSON-RPC-Server und die JavaScript-Bibliothek für ADAMANT Node v0.11 und `adamant-api` v3.2.0.

Das SDK verifiziert nun die öffentlichen Schlüssel der Empfänger vor der Nachrichtenverschlüsselung und prüft, ob die aufgelösten Schlüssel die erwartete ADAMANT-Adresse ableiten, während die Transaktionssignierung lokal verbleibt. Die Konsole sendet einfache Filter für Chats und Chatrooms, weist nicht unterstützte `or:`-Filter sowie widersprüchliche doppelte Werte zurück und behält die `or:`-Unterstützung für allgemeine Transaktionsabfragen bei.

Auf der CLI- und RPC-Seite zeigt `adm client` die aktive Konfiguration, das Netzwerk und das Konto an. Der RPC-Start meldet das standardmäßige Signierungskonto, einschließlich einer `--passphrase`-Überschreibung. Die Methoden zum Senden und Abstimmen liefern klarere Fehlermeldungen bei Eingabefehlern. Die Tools und Dokumentationen wurden mit aktualisierten Abhängigkeiten gemäß der dokumentierten Release-Age-Richtlinie, einer synchronisierten Liste von Standard-Mainnet-Nodes sowie erweiterten Anleitungen für Installation, CLI und JSON-RPC aktualisiert.

## Upgrade

Verwenden Sie Node.js **22.22.2 oder neuer auf 22.x** oder **24.15.0 oder neuer** mit npm 10 oder neuer.

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

Verwenden Sie `0.5ADM` für ein halbes ADM oder übergeben Sie eine Ganzzahl in Token-Einheiten. Bei `getChatTransactions` erfordert eine zuverlässige `toHeight`-Obergrenze ADAMANT Node v0.11.0 oder neuer in der gesamten konfigurierten Node-Liste.

## Überprüfung

Alle 37 Tests wurden unter Node.js 22.22.2 und 24.15.0 erfolgreich bestanden. Linting, Formatierung und der Dokumentations-Build waren erfolgreich. Lokale HTTP-Tests überprüften das Signierungskonto und die Verarbeitung verschlüsselter Nachrichten.
