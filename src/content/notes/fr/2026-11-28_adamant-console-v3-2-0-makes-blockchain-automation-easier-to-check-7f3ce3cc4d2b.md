---
title: "ADAMANT Console v3.2.0 améliore les contrôles d'automatisation de la blockchain"
slug: "adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
description: "ADAMANT Console v3.2.0 introduit des améliorations pour vérifier l'automatisation de la blockchain avant l'exécution des transactions."
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
publishedAt: "2026-11-28T09:04:41.667Z"
author: "massivedev0 (Theo Bitner)"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:7f3ce3cc4d2b"
coverImage: "/images/engineering-notes/medium/7f3ce3cc4d2b/001-8ae53ae215.webp"
locale: "fr"
placeholder: false
---

ADAMANT Console v3.2.0 introduit plusieurs améliorations destinées à vérifier l'automatisation de la blockchain avant l'exécution des transactions. ADAMANT Console est une boîte à outils open source permettant d'interagir avec la blockchain ADAMANT via un terminal ou un logiciel personnalisé, prenant en charge les interfaces CLI, JSON-RPC et JavaScript avec signature locale des transactions.

Vous pouvez désormais exécuter `adm client` pour afficher votre configuration, votre réseau et votre compte actifs. Lors de l'exécution de la console en tant que serveur JSON-RPC, le journal de démarrage affiche le compte de signature par défaut, y compris ceux spécifiés via la ligne de commande. L'interface CLI fournit également des retours plus utiles sur les formats de montant, et les clients RPC reçoivent des erreurs plus explicites lorsque les demandes d'envoi ou de vote utilisent des formats de paramètres incorrects.

Sous le capot, cette version prend en charge ADAMANT Node v0.11 via adamant-api v3.2.0. Elle améliore le filtrage des discussions et vérifie que la clé publique du destinataire correspond à l'adresse ADAMANT prévue avant de chiffrer un message.

ADAMANT Console v3.2.0 est disponible sur npm. Elle nécessite Node.js 22.22.2 ou une version ultérieure de la branche 22.x, ou Node.js 24.15.0 ou une version ultérieure.
