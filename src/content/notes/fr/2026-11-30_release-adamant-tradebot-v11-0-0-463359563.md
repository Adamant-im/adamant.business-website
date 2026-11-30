---
title: "ADAMANT Tradebot v11.0.0"
slug: "release-adamant-tradebot-v11-0-0-463359563"
description: "ADAMANT Tradebot v11.0.0 enrichit le bot de market making open source avec un connecteur Qutrade complet et renforce la récupération des ordres et la sécurité de la chaîne."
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
locale: "fr"
placeholder: false
---

ADAMANT Tradebot v11.0.0 enrichit le bot de market making open source avec un connecteur spot Qutrade complet et renforce la récupération des ordres ainsi que la sécurité de la chaîne d'approvisionnement des versions. Le bot reste auto-hébergé : les clés API et les fonds demeurent sous le contrôle de l'opérateur.

Le nouveau connecteur spot Qutrade v2 fournit des données de marché authentifiées, les soldes, les ordres ouverts et en attente, les détails des ordres, le placement, l'annulation, les transactions, les bougies et la lecture des adresses de dépôt. La récupération de la soumission des ordres est désormais plus sûre grâce à une preuve de soumission locale durable, une réconciliation basée sur des étiquettes, la gestion des réponses incertaines et des vérifications d'annulation des ordres en attente qui réduisent le risque d'ordres orphelins ou dupliqués. Les requêtes privées Qutrade ne suivent plus les redirections, empêchant ainsi les signatures API et les identifiants d'être transmis à une autre origine.

Les améliorations de la distribution sécurisée incluent la publication npm via GitHub Actions OIDC Trusted Publishing et la publication GHCR avec provenance de build. Les workflows de version exigent désormais une balise explicite, valident le commit déclencheur et l'ascendance `master`, et rejettent les versions de paquets incompatibles. Les dépendances directes et transitives compatibles sont mises à jour, avec `npm audit` rapportant zéro vulnérabilité.

## Installation

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## Compatibilité

Aucun changement cassant au niveau de l'exécution ou de l'API publique n'est connu dans cette version. Le bot continue de nécessiter Node.js `>=22.12.0` et préserve l'architecture basée sur CommonJS, ES2021 et JSDoc. Le WebSocket Qutrade et le trading perpétuel sont hors du périmètre de cette version.

## Validation

La validation a été effectuée avec 35 suites de tests et 691 tests réussis. ESLint a été terminé sans erreur. Les vérifications de l'API WebUI et des types Qutrade ont été validées. `npm audit --audit-level=low` a rapporté 0 vulnérabilité. Le test à blanc du paquet npm a produit `adamant-tradebot@11.0.0`.
