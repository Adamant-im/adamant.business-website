---
title: "Market-Making App 11.0 : Prise en charge de Qutrade, récupération d'ordres sécurisée et versions vérifiables"
slug: "market-making-app-11-0-qutrade-support-safer-order-recovery-and-verifiable-releases-050e02eab767"
description: "ADAMANT TradeBot v11.0.0 améliore la fiabilité et étend la couverture des échanges, incluant désormais un connecteur Qutrade v2 et des processus de publication sécurisés."
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/market-making-app-11-0-qutrade-support-safer-order-recovery-and-verifiable-releases-050e02eab767"
publishedAt: "2026-12-02T07:20:47.125Z"
author: "Nick Barton"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:050e02eab767"
coverImage: "/images/engineering-notes/medium/050e02eab767/001-2e7d76e216.webp"
locale: "fr"
placeholder: false
---

ADAMANT TradeBot v11.0.0 se concentre sur des problèmes de fiabilité pratique tout en étendant la couverture des échanges. Le bot open source inclut désormais un connecteur REST spot Qutrade v2 prenant en charge les opérations de market making en production telles que les métadonnées de marché, les prix, les carnets d'ordres, les transactions, les bougies, les soldes, les adresses de dépôt, les ordres ouverts et en attente, les détails des ordres, ainsi que leur placement et leur annulation. Le connecteur valide la précision de l'échange, normalise les états des ordres, coordonne le rythme des requêtes et préserve les grands identifiants numériques sans erreurs d'arrondi JavaScript. Le WebSocket Qutrade et les marchés perpétuels ne font pas partie du périmètre de cette version.

![Market-Making App 11.0 : Prise en charge de Qutrade, récupération d'ordres sécurisée et versions vérifiables](/images/engineering-notes/medium/050e02eab767/002-dcbc6a3677.webp)

Une défaillance dangereuse en market making survient lorsqu'un ordre atteint l'échange mais que le bot reçoit un délai d'attente, une réponse malformée ou une erreur de serveur. Réessayer aveuglément peut créer un ordre en double. Pour éviter cela, la v11.0.0 écrit un enregistrement de soumission local durable avant d'envoyer un placement sur Qutrade. L'enregistrement inclut une étiquette unique et les paramètres d'ordre prévus, sans stocker les identifiants API. Si l'accusé de réception est incertain, le bot effectue un rapprochement par étiquette via les ordres ouverts et l'historique récent des ordres au lieu de replacer automatiquement l'ordre. Le journal prend en charge des enregistrements de cycle de vie complets — en attente, accusé de réception, récupéré, incertain et rejeté — et détecte les écritures incomplètes avant qu'elles ne puissent endommager les entrées ultérieures. L'annulation prend également en charge les ordres trouvés uniquement dans la liste des ordres en attente de Qutrade, mais uniquement après que le connecteur a vérifié l'ID de l'ordre, le marché et le côté.

Les requêtes d'échange signées comportent des en-têtes d'authentification et des corps POST signés. Suivre une redirection depuis le point de terminaison configuré pourrait exposer ces valeurs à une autre origine. Les requêtes privées Qutrade rejettent désormais les redirections au lieu de les suivre. Une redirection est traitée comme un résultat de mutation non vérifié et peut suivre le même chemin de rapprochement que les autres réponses incertaines.

L'infrastructure de publication fait partie de la chaîne d'approvisionnement logicielle, c'est pourquoi la v11.0.0 renforce la manière dont les artefacts sont publiés. Le paquet npm est publié via GitHub Actions OIDC Trusted Publishing, avec npm publish et des attestations de provenance SLSA. Le conteneur GHCR est publié avec une déclaration de provenance SLSA signée. Les deux flux de travail de publication nécessitent une balise de version explicite, vérifient le commit déclencheur, confirment que la balise est sur master et vérifient que la balise correspond à la version du paquet avant la publication.

Cette version conserve l'architecture existante CommonJS, ES2021 et JSDoc et nécessite Node.js 22.12.0 ou une version ultérieure. Aucun changement cassant au niveau du runtime ou de l'API publique n'est connu. Avant sa publication, la v11.0.0 a réussi 35 suites de tests automatisés comprenant 691 tests, ESLint, des vérifications de type WebUI API et Qutrade, un audit npm avec zéro vulnérabilité signalée, et une validation du contenu du paquet npm.

Pour installer cette version :

```
npm install --global adamant-tradebot@11.0.0
```

Ou récupérez l'image de conteneur vérifiée :

```
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

ADAMANT TradeBot reste open source et auto-hébergé. Les opérateurs conservent le contrôle de leur serveur, de leurs clés API, de leur compte d'échange et de leurs fonds sans les confier à un teneur de marché tiers.
