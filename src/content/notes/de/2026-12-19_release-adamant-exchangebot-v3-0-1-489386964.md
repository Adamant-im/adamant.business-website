---
title: "ADAMANT Exchange Bot v3.0.1"
slug: "release-adamant-exchangebot-v3-0-1-489386964"
description: "ADAMANT Exchange Bot v3.0.1 ist ein Wartungs-Release für v3.0.0. Es aktualisiert Abhängigkeiten, behebt npm-Audit-Meldungen und aktualisiert die Dokumentation."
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
locale: "de"
placeholder: false
---

ADAMANT Exchange Bot v3.0.1 ist ein Wartungs-Release, das auf v3.0.0 aufbaut. Es aktualisiert Abhängigkeiten, behebt die gemeldeten npm-Audit-Befunde und aktualisiert Hinweise, die seit der vorherigen Version nicht mehr aktuell waren.

### Aktualisierung der Abhängigkeiten

Dieses Release hebt `adamant-api` auf Version 3.2.0 an, was Prüfungen für öffentliche Empfängerschlüssel, einfache KVS-Filter und eine strengere Knotenauswahl bei `onReady` einführt. Weitere aktualisierte Pakete sind `axios` 1.22.0, `bitcoinjs-lib` 7.0.5, `ethers` 6.18.0 und `mongodb` 7.10.1; letzteres enthält Treiber-Korrekturen für zuvor gemeldete Produktionshinweise. ESLint, Prettier, Jest und zugehörige Werkzeuge wurden ebenfalls aktualisiert.

### Sicherheit und Audit

Die `npm audit`-Befunde aus der Produktion von v3.0.0 wurden behoben. Die transitiven Abhängigkeiten `glob` und `minimatch` von Jest werden über npm-Overrides fixiert, bis Jest selbst von den gepatchten Versionen abhängt.

### Hinweise und Dokumentation

Die KVS-Suchkommentare entsprechen nun `adamant-api` 3.2.0; der Bot validiert weiterhin jeden zurückgegebenen Datensatz. Die Start-Hinweise beschreiben nun die strengere `onReady`-Knotenauswahl. `AGENTS.md` verweist auf die OpenAPI-Spezifikation in `Adamant-im/adamant`. Die `engines.node`-Einstellung in der Lockfile entspricht nun `>=22.13.0`.

Das Verhalten bei Auszahlungen, Rückerstattungen, Signierungen und Adressableitungen bleibt unverändert.

Betreiber sollten das Release abrufen und `npm ci` ausführen. `/version` meldet nun `3.0.1`.

Das Release umfasst Pull Request #74 (Chore: Update dependencies and refresh outdated notes) und Pull Request #76 (Chore: Release v3.0.1).
