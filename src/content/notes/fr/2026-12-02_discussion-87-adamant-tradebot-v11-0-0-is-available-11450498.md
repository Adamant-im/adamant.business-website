---
title: "ADAMANT TradeBot v11.0.0 est disponible"
slug: "discussion-87-adamant-tradebot-v11-0-0-is-available-11450498"
description: "La version 11.0.0 ajoute un connecteur spot complet pour Qutrade et améliore la gestion des réponses d'échange sans accusé de réception fiable."
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/87"
publishedAt: "2026-12-02T07:40:02Z"
author: "adamantmm"
authorUrl: "https://github.com/adamantmm"
discussionCategory: "MarketMaking.app"
cardSpan: "half"
originalId: "github-discussion:11450498"
locale: "fr"
placeholder: false
---

# ADAMANT TradeBot v11.0.0 est disponible

La version 11.0.0 ajoute un connecteur spot complet pour Qutrade et améliore la manière dont le bot traite les réponses d'échange qui auraient pu être acceptées sans renvoyer d'accusé de réception fiable.

## Ce qui a changé

La prise en charge de Qutrade couvre désormais les données de marché, les soldes, les transactions, les bougies, les ordres ouverts et en attente, ainsi que le placement et l'annulation d'ordres. Cela rend le connecteur spot fonctionnellement complet pour le périmètre actuel, bien que les WebSocket et le trading perpétuel restent exclus de cette version.

La récupération après des soumissions incertaines est plus sécurisée. Le bot enregistre l'ordre prévu localement avant de l'envoyer et peut le consulter à nouveau au lieu de soumettre aveuglément un remplacement. L'annulation des ordres en attente est également vérifiée : les ordres trouvés dans la liste en attente ne sont annulés qu'après confirmation de leur marché, de leur direction et de leur identité.

L'isolation des requêtes est renforcée pour les requêtes Qutrade signées, qui ne suivent plus les redirections, évitant ainsi que les données d'authentification ne soient transmises à une autre origine.

La chaîne d'approvisionnement de la version a été mise à jour. La publication npm utilise désormais le « Trusted Publishing » OIDC de GitHub, tandis que les paquets npm et GHCR incluent une provenance SLSA vérifiable.

## Compatibilité

Il n'y a aucun changement connu affectant l'exécution ou l'API publique. Le bot nécessite toujours Node.js 22.12.0 ou une version ultérieure.

## Installation

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## Vérification

Cette version a passé avec succès 35 suites de tests comprenant 691 tests, le linting, les deux types de vérifications de type, ainsi qu'un audit npm sans aucune vulnérabilité signalée.

- [Notes de version](https://github.com/Adamant-im/adamant-tradebot/releases/tag/v11.0.0)
- [Paquet npm](https://www.npmjs.com/package/adamant-tradebot/v/11.0.0)
- [Paquet GHCR](https://github.com/Adamant-im/adamant-tradebot/pkgs/container/adamant-tradebot)
- [Guide d'installation](https://marketmaking.app/cex-mm/installation/)
