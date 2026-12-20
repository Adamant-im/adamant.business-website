---
title: "ADAMANT Exchange Bot v3.0.1"
slug: "release-adamant-exchangebot-v3-0-1-489386964"
description: "ADAMANT Exchange Bot v3.0.1 est une version de maintenance basée sur la v3.0.0, mettant à jour les dépendances et corrigeant les vulnérabilités npm audit."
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
locale: "fr"
placeholder: false
---

ADAMANT Exchange Bot v3.0.1 est une version de maintenance basée sur la v3.0.0. Elle met à jour les dépendances, corrige les vulnérabilités signalées par npm audit et actualise la documentation devenue obsolète après la version précédente.

### Mises à jour des dépendances

Cette version fait passer `adamant-api` à la version 3.2.0, ce qui apporte des vérifications de clés publiques pour les destinataires, des filtres KVS simples et une sélection de nœuds `onReady` plus rigoureuse. Parmi les autres paquets mis à jour, on trouve `axios` 1.22.0, `bitcoinjs-lib` 7.0.5, `ethers` 6.18.0 et `mongodb` 7.10.1, ce dernier incluant des correctifs de pilote pour des avis de production précédemment signalés. ESLint, Prettier, Jest et les outils associés ont également été mis à jour.

### Sécurité et audit

Les vulnérabilités `npm audit` identifiées en production dans la v3.0.0 ont été corrigées. Les dépendances transitives `glob` et `minimatch` de Jest sont verrouillées via des remplacements npm (npm overrides) en attendant que Jest dépende lui-même des versions corrigées.

### Notes et documentation

Les commentaires relatifs à la recherche KVS correspondent désormais à `adamant-api` 3.2.0 ; le bot continue de valider chaque enregistrement renvoyé. Les notes de démarrage décrivent la sélection plus stricte des nœuds `onReady`. `AGENTS.md` pointe vers la spécification OpenAPI dans `Adamant-im/adamant`. La version `engines.node` du fichier de verrouillage correspond désormais à `>=22.13.0`.

Le comportement concernant les paiements, les remboursements, la signature et la dérivation d'adresses reste inchangé.

Les opérateurs doivent récupérer cette version et exécuter `npm ci`. La commande `/version` indique désormais `3.0.1`.

Cette version inclut la pull request #74 (Chore : Mise à jour des dépendances et actualisation des notes obsolètes) et la pull request #76 (Chore : Publication de la v3.0.1).
