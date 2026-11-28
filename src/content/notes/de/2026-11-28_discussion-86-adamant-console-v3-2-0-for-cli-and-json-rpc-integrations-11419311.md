---
title: "ADAMANT Console v3.2.0 für CLI- und JSON-RPC-Integrationen"
slug: "discussion-86-adamant-console-v3-2-0-for-cli-and-json-rpc-integrations-11419311"
description: "ADAMANT Console v3.2.0 ist verfügbar. Sie bietet den adm-Befehl, einen JSON-RPC-Server und eine JavaScript-Bibliothek für die ADAMANT-Blockchain."
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/86"
publishedAt: "2026-11-28T08:47:20Z"
author: "massivedev0"
authorUrl: "https://github.com/massivedev0"
discussionCategory: "Developers & API"
cardSpan: "half"
originalId: "github-discussion:11419311"
locale: "de"
placeholder: false
---

ADAMANT Console v3.2.0 ist jetzt verfügbar. Console stellt den `adm`-Befehl, einen JSON-RPC-Server sowie eine JavaScript-Bibliothek für die Arbeit mit der ADAMANT-Blockchain bereit. Nutzen Sie diese, um Netzwerkdaten zu prüfen, ADM oder verschlüsselte Nachrichten zu versenden sowie aus Skripten oder dem Terminal heraus für Delegierte abzustimmen. Die Signierung erfolgt dabei lokal.

Version 3.2.0 führt diverse Verbesserungen ein. Sie können nun `adm client` ausführen, um die Konfigurationsdatei, das Netzwerk und das Konto vor der Ausführung von Aktionen zu verifizieren; das RPC-Startprotokoll zeigt zudem das standardmäßige Signierkonto an, auch wenn der Start mit einem Passphrase-Override erfolgt. Die Fehlerberichterstattung wurde präzisiert: Die CLI erläutert nun die Eingabe von ADM-Dezimalbeträgen, und der JSON-RPC gibt bei Sende- oder Abstimmungsoperationen explizite Fehler für inkorrekte Parameterformate zurück. Chat-Abfragen sind nun konsistenter, da Console Filter sendet, die sowohl von älteren als auch von aktuellen Nodes unterstützt werden, während widersprüchliche Duplikate und nicht unterstützte `or:`-Filter abgelehnt werden. Zusätzlich verifiziert das aktualisierte SDK vor der Nachrichtenverschlüsselung, ob ein öffentlicher Schlüssel des Empfängers gültig ist und zur vorgesehenen ADAMANT-Adresse passt.

Falls Ihre Integration für Chat-Transaktionen auf `toHeight` angewiesen ist, konfigurieren Sie bitte ausschließlich ADAMANT Node v0.11.0 oder höher. Ältere Nodes können diese Obergrenze ignorieren. Console selbst erfordert nun Node.js 22.22.2+ (innerhalb der 22.x-Reihe) oder 24.15.0+.

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

## Referenzen

- [Console v3.2.0 Versionshinweise](https://github.com/Adamant-im/adamant-console/releases/tag/v3.2.0)
- [Console-Dokumentation](https://console.docs.adamant.im/)
- [Release PR #77](https://github.com/Adamant-im/adamant-console/pull/77)
- [adamant-api v3.2.0 technische Diskussion](https://github.com/orgs/Adamant-im/discussions/85)
- [ADAMANT Node API-Referenz](https://docs.adamant.im/schema/)
