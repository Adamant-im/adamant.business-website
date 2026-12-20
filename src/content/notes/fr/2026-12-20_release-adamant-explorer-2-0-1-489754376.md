---
title: "ADAMANT Explorer v2.0.1"
slug: "release-adamant-explorer-2-0-1-489754376"
description: "ADAMANT Explorer v2.0.1 est une version corrective faisant suite à la v2.0.0. Elle valide les clés publiques des destinataires et met à jour les dépendances npm."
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
locale: "fr"
placeholder: false
---

ADAMANT Explorer v2.0.1 est une version corrective faisant suite à la v2.0.0. Elle valide les clés publiques des destinataires avant l'enrichissement des transferts, met à jour les dépendances npm après une quarantaine de 7 jours et limite les temps d'attente au démarrage d'ADAMANT, tout en préservant les URL des pages publiques et les liens profonds existants.

## Validation de la clé publique du destinataire

L'explorateur n'accepte désormais une clé publique fournie par un nœud que si elle permet de dériver l'adresse ADM demandée. Les transferts restent disponibles si la clé du destinataire est mal formée, ne correspond pas ou est manquante. La même vérification de liaison est appliquée aux auto-transferts.

## Disponibilité au démarrage

Les attentes HTTP lors du démarrage d'ADAMANT sont désormais limitées, renvoyant une erreur HTTP 503 en cas de dépassement de délai. Les requêtes en attente déconnectées sont abandonnées afin que la récupération se poursuive uniquement pour les requêtes actives. Un seul abonnement de disponibilité est conservé par espace de noms Socket.IO.

## Dépendances et documentation

Les dépendances de production et de développement ont été mises à jour vers des versions publiques depuis au moins 7 jours. Le dépôt impose `min-release-age=7` pour les nouvelles versions npm résolues. Les installations via le fichier de verrouillage (lockfile) utilisent toujours des versions épinglées et doivent être vérifiées lors de la revue.

## Notes de mise à jour

Reconstruisez le bundle `public/` ignoré lors du déploiement avec `npm run build`. npm 12 et versions ultérieures respectent la quarantaine définie dans le fichier `.npmrc` du dépôt ; les versions plus anciennes de npm installent les versions épinglées dans le lockfile. Les routes des pages et les liens profonds de l'Explorer restent compatibles.

## Avis restants

L'audit complet `npm audit` signale toujours 3 vulnérabilités modérées dans l'arborescence `glob` / `minimatch` de Mocha 11. Leur résolution nécessite la mise à jour majeure vers `mocha` 12, qui est différée.

## Validation

ESLint a réussi. La vérification Prettier a réussi. La compilation de production a réussi avec 7 090 modules transformés. La suite de tests unitaires a réussi avec 238 tests. La suite de tests API sur le Testnet a réussi avec 41 tests sur l'arborescence source publiée. L'audit des dépendances de production signale 0 vulnérabilité.
