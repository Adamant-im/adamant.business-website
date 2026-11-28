---
title: "ADAMANT Console v3.2.0"
slug: "release-adamant-console-v3-2-0-461418938"
description: "ADAMANT Console v3.2.0 met à jour l'interface CLI adm, le serveur JSON RPC et la bibliothèque JavaScript pour ADAMANT Node v0.11 et adamant-api v3.2.0."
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
locale: "fr"
placeholder: false
---

ADAMANT Console v3.2.0 met à jour l'interface CLI `adm`, le serveur JSON-RPC et la bibliothèque JavaScript pour ADAMANT Node v0.11 et `adamant-api` v3.2.0.

Le SDK vérifie désormais les clés publiques des destinataires avant de chiffrer les messages et s'assure que les clés résolues correspondent à l'adresse ADAMANT attendue, tandis que la signature des transactions reste locale. La console envoie des filtres simples pour les discussions et les salons, rejette les filtres `or:` non pris en charge ainsi que les valeurs en double contradictoires, tout en préservant la prise en charge de `or:` pour les requêtes de transactions générales.

Côté CLI et RPC, `adm client` affiche la configuration, le réseau et le compte actifs. Le démarrage du RPC indique le compte de signature par défaut, incluant une option de remplacement `--passphrase`. Les méthodes d'envoi et de vote fournissent des messages d'erreur plus explicites. Les outils et la documentation ont été actualisés avec des dépendances mises à jour selon la politique de cycle de vie des versions, une liste de nœuds mainnet par défaut synchronisée, ainsi que des guides étendus pour l'installation, la CLI et JSON-RPC.

## Mise à niveau

Utilisez Node.js **22.22.2 ou une version ultérieure de la branche 22.x**, ou **24.15.0 ou une version ultérieure**, avec npm 10 ou une version supérieure.

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

Utilisez `0.5ADM` pour un demi ADM ou transmettez un entier en unités de jetons. Pour `getChatTransactions`, une borne supérieure `toHeight` fiable nécessite ADAMANT Node v0.11.0 ou une version ultérieure sur l'ensemble de la liste des nœuds configurés.

## Vérification

Les 37 tests ont été validés avec succès sur Node.js 22.22.2 et 24.15.0. Le linting, le formatage et la génération de la documentation ont été effectués sans erreur. Les tests HTTP locaux ont permis de vérifier le compte de signature et la gestion des messages chiffrés.
