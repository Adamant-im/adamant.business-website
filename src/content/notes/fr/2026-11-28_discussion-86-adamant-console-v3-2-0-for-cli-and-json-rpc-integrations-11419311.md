---
title: "ADAMANT Console v3.2.0 pour les intégrations CLI et JSON-RPC"
slug: "discussion-86-adamant-console-v3-2-0-for-cli-and-json-rpc-integrations-11419311"
description: "ADAMANT Console v3.2.0 est disponible. Elle inclut la commande adm, un serveur JSON-RPC et une bibliothèque JavaScript pour interagir avec la blockchain ADAMANT."
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/86"
publishedAt: "2026-11-28T08:47:20Z"
author: "massivedev0"
authorUrl: "https://github.com/massivedev0"
discussionCategory: "Developers & API"
cardSpan: "half"
originalId: "github-discussion:11419311"
locale: "fr"
placeholder: false
---

ADAMANT Console v3.2.0 est disponible. Console fournit la commande `adm`, un serveur JSON-RPC et une bibliothèque JavaScript pour interagir avec la blockchain ADAMANT. Utilisez-la pour inspecter les données du réseau, envoyer des ADM ou des messages chiffrés, et voter pour des délégués depuis des scripts ou le terminal. La signature s'effectue localement.

La version 3.2.0 apporte plusieurs améliorations. Vous pouvez désormais exécuter `adm client` pour vérifier le fichier de configuration, le réseau et le compte avant toute action ; le journal de démarrage RPC affiche également le compte de signature par défaut, y compris en cas d'utilisation d'une phrase secrète de remplacement. Le rapport d'erreurs est plus explicite : l'interface CLI indique comment saisir les montants ADM décimaux et le serveur JSON-RPC renvoie des erreurs claires en cas de format de paramètre incorrect lors des opérations d'envoi ou de vote. Les requêtes de chat sont plus prévisibles, car Console envoie désormais des filtres pris en charge à la fois par les nœuds hérités et récents, tout en rejetant les doublons conflictuels et les filtres `or:` non supportés. De plus, le SDK mis à jour vérifie que la clé publique du destinataire est valide et correspond à l'adresse ADAMANT prévue avant de chiffrer un message.

Si votre intégration dépend de `toHeight` pour les transactions de chat, configurez uniquement ADAMANT Node v0.11.0 ou une version ultérieure. Les nœuds plus anciens peuvent ignorer cette limite supérieure. Console nécessite désormais Node.js 22.22.2+ sur la branche 22.x, ou 24.15.0+.

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

## Références

- [Notes de version de Console v3.2.0](https://github.com/Adamant-im/adamant-console/releases/tag/v3.2.0)
- [Documentation de Console](https://console.docs.adamant.im/)
- [PR de version #77](https://github.com/Adamant-im/adamant-console/pull/77)
- [Discussion technique sur adamant-api v3.2.0](https://github.com/orgs/Adamant-im/discussions/85)
- [Référence de l'API ADAMANT Node](https://docs.adamant.im/schema/)
