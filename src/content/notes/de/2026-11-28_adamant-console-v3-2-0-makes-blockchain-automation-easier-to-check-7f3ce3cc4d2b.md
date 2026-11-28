---
title: "ADAMANT Console v3.2.0 verbessert Prüfungen für Blockchain-Automatisierung"
slug: "adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
description: "ADAMANT Console v3.2.0 führt Verbesserungen bei der Überprüfung der Blockchain-Automatisierung vor Transaktionsausführungen ein."
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
publishedAt: "2026-11-28T09:04:41.667Z"
author: "massivedev0 (Theo Bitner)"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:7f3ce3cc4d2b"
coverImage: "/images/engineering-notes/medium/7f3ce3cc4d2b/001-8ae53ae215.webp"
locale: "de"
placeholder: false
---

ADAMANT Console v3.2.0 führt mehrere Verbesserungen bei der Überprüfung der Blockchain-Automatisierung vor der Ausführung von Transaktionen ein. ADAMANT Console ist ein Open-Source-Toolkit für die Interaktion mit der ADAMANT-Blockchain über ein Terminal oder eine benutzerdefinierte Software und unterstützt CLI-, JSON-RPC- und JavaScript-Schnittstellen mit lokaler Transaktionssignierung.

Sie können jetzt `adm client` ausführen, um Ihre aktive Konfiguration, das Netzwerk und das Konto anzuzeigen. Wenn die Console als JSON-RPC-Server ausgeführt wird, zeigt das Startprotokoll das standardmäßige Signierungskonto an, einschließlich der über die Befehlszeile angegebenen Konten. Die CLI bietet zudem hilfreicheres Feedback zu Betragsformaten, und RPC-Clients erhalten klarere Fehlermeldungen, wenn Sende- oder Abstimmungsanfragen falsche Parameterformate verwenden.

Unter der Haube unterstützt das Release ADAMANT Node v0.11 bis adamant-api v3.2.0. Es verbessert die Chat-Filterung und überprüft vor der Verschlüsselung einer Nachricht, ob der öffentliche Schlüssel eines Empfängers mit der vorgesehenen ADAMANT-Adresse übereinstimmt.

ADAMANT Console v3.2.0 ist über npm verfügbar. Es erfordert Node.js 22.22.2 oder höher aus der 22.x-Reihe oder Node.js 24.15.0 oder höher.
