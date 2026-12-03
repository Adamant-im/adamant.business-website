---
title: "Ya está disponible ADAMANT TradeBot v11.0.0"
slug: "discussion-87-adamant-tradebot-v11-0-0-is-available-11450498"
description: "La versión 11.0.0 añade un conector spot completo para Qutrade y mejora el manejo de respuestas de exchanges que pudieron haber sido aceptadas sin confirmación."
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/87"
publishedAt: "2026-12-02T07:40:02Z"
author: "adamantmm"
authorUrl: "https://github.com/adamantmm"
discussionCategory: "MarketMaking.app"
cardSpan: "half"
originalId: "github-discussion:11450498"
locale: "es"
placeholder: false
---

# Ya está disponible ADAMANT TradeBot v11.0.0

La versión 11.0.0 añade un conector spot completo para Qutrade y mejora la forma en que el bot gestiona las respuestas de los exchanges que pueden haber sido aceptadas sin devolver una confirmación fiable.

## ¿Qué ha cambiado?

El soporte para Qutrade ahora abarca datos de mercado, saldos, operaciones, velas, órdenes abiertas y pendientes, colocación de órdenes y cancelación. Esto hace que el conector spot sea funcionalmente completo para el alcance actual, aunque los WebSockets y el trading de perpetuos quedan fuera de esta versión.

La recuperación tras envíos inciertos es más segura. El bot registra la orden prevista localmente antes de enviarla y puede consultarla de nuevo en lugar de enviar un reemplazo a ciegas. La cancelación de órdenes pendientes también se verifica: las órdenes encontradas en la lista de pendientes solo se cancelan después de confirmar su mercado, dirección e identidad.

El aislamiento de las solicitudes es más robusto para las peticiones firmadas de Qutrade, las cuales ya no siguen redirecciones, evitando así que los datos de autenticación se reenvíen a otro origen.

Se ha actualizado la cadena de suministro de la versión. La publicación en npm utiliza GitHub OIDC Trusted Publishing, mientras que los paquetes npm y GHCR incluyen procedencia SLSA verificable.

## Compatibilidad

No existen cambios conocidos que rompan la compatibilidad en tiempo de ejecución o en la API pública. El bot sigue requiriendo Node.js 22.12.0 o superior.

## Instalación

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## Verificación

La versión ha superado 35 conjuntos de pruebas con 691 tests, linting, ambas comprobaciones de tipos y una auditoría de npm con cero vulnerabilidades reportadas.

- [Notas de la versión](https://github.com/Adamant-im/adamant-tradebot/releases/tag/v11.0.0)
- [Paquete npm](https://www.npmjs.com/package/adamant-tradebot/v/11.0.0)
- [Paquete GHCR](https://github.com/Adamant-im/adamant-tradebot/pkgs/container/adamant-tradebot)
- [Guía de instalación](https://marketmaking.app/cex-mm/installation/)
