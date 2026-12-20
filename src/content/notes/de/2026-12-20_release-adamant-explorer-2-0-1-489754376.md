---
title: "ADAMANT Explorer v2.0.1"
slug: "release-adamant-explorer-2-0-1-489754376"
description: "ADAMANT Explorer v2.0.1 ist ein Patch-Release nach v2.0.0. Es validiert öffentliche Empfängerschlüssel, aktualisiert npm-Abhängigkeiten und begrenzt Startwartezeiten."
category: "release"
source: "github"
sourceUrl: "https://github.com/Adamant-im/adamant-explorer/releases/tag/2.0.1"
publishedAt: "2026-12-20T06:05:42Z"
author: "adamant-al"
authorUrl: "https://github.com/adamant-al"
repo: "adamant-explorer"
tag: "2.0.1"
prerelease: false
cardSpan: "half"
originalId: "github-release:adamant-explorer:489754376"
locale: "de"
placeholder: false
---

ADAMANT Explorer v2.0.1 ist ein Patch-Release nach v2.0.0. Es validiert öffentliche Empfängerschlüssel vor der Transfer-Anreicherung, aktualisiert npm-Abhängigkeiten nach einer 7-tägigen Quarantäne und begrenzt die Wartezeiten beim Start von ADAMANT, während bestehende öffentliche Seiten-URLs und Deep-Links erhalten bleiben.

## Validierung öffentlicher Empfängerschlüssel

Der Explorer akzeptiert nun einen vom Node bereitgestellten öffentlichen Schlüssel nur dann, wenn dieser die angeforderte ADM-Adresse ableitet. Transfers bleiben verfügbar, wenn ein Empfängerschlüssel fehlerhaft, falsch oder nicht vorhanden ist. Die gleiche Bindungsprüfung wird auch bei Eigenüberweisungen angewendet.

## Startbereitschaft

HTTP-Wartezeiten für den Start von ADAMANT sind nun begrenzt; bei Zeitüberschreitung wird der Status HTTP 503 zurückgegeben. Getrennte Verbindungen werden verworfen, sodass die Wiederherstellung nur für aktive Anfragen fortgesetzt wird. Pro Socket.IO-Namespace wird nur ein einzelnes Abonnement für die Bereitschaft aufrechterhalten.

## Abhängigkeiten und Dokumentation

Produktions- und Entwicklungsabhängigkeiten wurden auf Releases aktualisiert, die seit mindestens 7 Tagen öffentlich verfügbar sind. Das Repository erzwingt `min-release-age=7` für neu aufgelöste npm-Versionen. Lockfile-Installationen verwenden weiterhin fixierte Versionen und sollten während der Überprüfung kontrolliert werden.

## Upgrade-Hinweise

Erstellen Sie das ignorierte `public/`-Bundle während der Bereitstellung mit `npm run build` neu. npm 12 und höher berücksichtigen die Quarantäne der Repository-`.npmrc`; ältere npm-Versionen installieren die im Lockfile fixierten Versionen. Bestehende Explorer-Seitenrouten und Deep-Links bleiben kompatibel.

## Verbleibende Hinweise

Ein vollständiger `npm audit`-Bericht zeigt weiterhin 3 moderate Fundstellen im Mocha 11 `glob` / `minimatch`-Baum. Deren Behebung erfordert das aufgeschobene Major-Upgrade auf `mocha` 12.

## Validierung

ESLint wurde erfolgreich durchlaufen. Die Prettier-Prüfung war erfolgreich. Der Produktions-Build wurde mit 7.090 transformierten Modulen erfolgreich abgeschlossen. Die Unit-Test-Suite wurde mit 238 Tests erfolgreich durchlaufen. Die Live-Testnet-API-Suite wurde mit 41 Tests auf dem veröffentlichten Quellcode-Baum erfolgreich abgeschlossen. Das Audit der Produktionsabhängigkeiten meldet 0 Schwachstellen.
