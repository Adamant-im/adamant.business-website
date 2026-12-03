---
title: "Market-Making App 11.0: Qutrade-Unterstützung, sicherere Order-Wiederherstellung und verifizierbare Releases"
slug: "market-making-app-11-0-qutrade-support-safer-order-recovery-and-verifiable-releases-050e02eab767"
description: "ADAMANT TradeBot v11.0.0 verbessert die Zuverlässigkeit und erweitert die Exchange-Abdeckung, inklusive Qutrade v2-Support und verbesserter Sicherheit bei der Order-Abwicklung."
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/market-making-app-11-0-qutrade-support-safer-order-recovery-and-verifiable-releases-050e02eab767"
publishedAt: "2026-12-02T07:20:47.125Z"
author: "Nick Barton"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:050e02eab767"
coverImage: "/images/engineering-notes/medium/050e02eab767/001-2e7d76e216.webp"
locale: "de"
placeholder: false
---

ADAMANT TradeBot v11.0.0 konzentriert sich auf die Lösung praktischer Zuverlässigkeitsprobleme und erweitert gleichzeitig die Abdeckung von Börsen. Der Open-Source-Bot enthält nun einen Qutrade v2 Spot-REST-Connector, der produktive Market-Making-Vorgänge unterstützt, wie z. B. Markt-Metadaten, Preise, Orderbücher, Trades, Candles, Guthaben, Einzahlungsadressen, offene und ausstehende Orders, Orderdetails, Platzierung und Stornierung. Der Connector validiert die Genauigkeit der Börse, normalisiert Order-Status, koordiniert das Anfragetempo und bewahrt große numerische Identifikatoren ohne JavaScript-Rundungsfehler. Qutrade WebSocket und Perpetual-Märkte sind nicht Teil dieses Releases.

![Market-Making App 11.0: Qutrade-Unterstützung, sicherere Order-Wiederherstellung und verifizierbare Releases](/images/engineering-notes/medium/050e02eab767/002-dcbc6a3677.webp)

Ein gefährlicher Fehler beim Market-Making tritt auf, wenn eine Order die Börse erreicht, der Bot jedoch ein Timeout, eine fehlerhafte Antwort oder einen Serverfehler erhält. Ein blindes erneutes Senden kann zu einer doppelten Order führen. Um dies zu verhindern, schreibt v11.0.0 einen dauerhaften lokalen Übermittlungsdatensatz, bevor eine Qutrade-Platzierung gesendet wird. Der Datensatz enthält ein eindeutiges Label und die beabsichtigten Order-Parameter, ohne API-Anmeldedaten zu speichern. Wenn die Bestätigung unsicher ist, gleicht der Bot die Daten anhand des Labels über offene Orders und den kürzlichen Orderverlauf ab, anstatt die Order automatisch erneut zu platzieren. Das Journal unterstützt vollständige Lebenszyklus-Aufzeichnungen – ausstehend, bestätigt, wiederhergestellt, unsicher und abgelehnt – und erkennt unvollständige Schreibvorgänge, bevor diese spätere Einträge beschädigen können. Die Stornierung unterstützt auch Orders, die nur in der Liste der ausstehenden Orders von Qutrade gefunden werden, jedoch erst, nachdem der Connector die Order-ID, den Markt und die Seite verifiziert hat.

Signierte Börsenanfragen enthalten Authentifizierungs-Header und signierte POST-Bodys. Das Folgen einer Weiterleitung vom konfigurierten Endpunkt könnte diese Werte einem anderen Ursprung offenlegen. Private Qutrade-Anfragen lehnen Weiterleitungen nun ab, anstatt ihnen zu folgen. Eine Weiterleitung wird als nicht verifiziertes Mutationsergebnis behandelt und kann denselben Abgleichpfad wie andere unsichere Antworten durchlaufen.

Die Release-Infrastruktur ist Teil der Software-Lieferkette, daher verschärft v11.0.0 die Art und Weise, wie Artefakte veröffentlicht werden. Das npm-Paket wird über GitHub Actions OIDC Trusted Publishing mit npm publish und SLSA-Provenienz-Attestierungen veröffentlicht. Das GHCR-Container-Image wird mit einer signierten SLSA-Provenienz-Erklärung veröffentlicht. Beide Release-Workflows erfordern ein explizites Versionstag, verifizieren den auslösenden Commit, bestätigen, dass sich das Tag auf dem Master-Branch befindet, und prüfen, ob das Tag mit der Paketversion übereinstimmt, bevor die Veröffentlichung erfolgt.

Das Release behält die bestehende CommonJS-, ES2021- und JSDoc-Architektur bei und erfordert Node.js 22.12.0 oder neuer. Es sind keine Änderungen bekannt, die die Laufzeit oder die öffentliche API beeinträchtigen könnten. Vor der Veröffentlichung bestand v11.0.0 35 automatisierte Testsuiten mit 691 Tests, ESLint, WebUI-API- und Qutrade-Typenprüfungen, npm audit ohne gemeldete Schwachstellen sowie eine Validierung des npm-Paketinhalts.

So installieren Sie das Release:

```
npm install --global adamant-tradebot@11.0.0
```

Oder ziehen Sie das verifizierte Container-Image:

```
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

ADAMANT TradeBot bleibt Open Source und selbst gehostet. Die Betreiber behalten die Kontrolle über ihren Server, ihre API-Schlüssel, ihr Börsenkonto und ihre Gelder, ohne diese an einen Market Maker eines Drittanbieters weiterzugeben.
