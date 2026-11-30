---
title: "ADAMANT Tradebot v11.0.0"
slug: "release-adamant-tradebot-v11-0-0-463359563"
description: "ADAMANT Tradebot v11.0.0 amplía el bot de market making de código abierto con un conector spot de Qutrade y refuerza la recuperación de órdenes y la seguridad de la cadena."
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
locale: "es"
placeholder: false
---

ADAMANT Tradebot v11.0.0 amplía el bot de market making de código abierto con un conector spot completo para Qutrade y refuerza la seguridad en la recuperación de órdenes y en la cadena de suministro de las versiones. El bot sigue siendo autohospedado: las claves API y los fondos permanecen bajo el control del operador.

El nuevo conector spot de Qutrade v2 proporciona datos de mercado autenticados, saldos, órdenes abiertas y pendientes, detalles de órdenes, colocación, cancelación, operaciones, velas y lectura de direcciones de depósito. La recuperación del envío de órdenes es ahora más segura gracias a la evidencia de envío local persistente, la conciliación basada en etiquetas, el manejo de respuestas inciertas y comprobaciones de cancelación de órdenes pendientes que reducen el riesgo de órdenes huérfanas o duplicadas. Las solicitudes privadas a Qutrade ya no siguen redirecciones, lo que evita que las firmas de API y las credenciales se reenvíen a otro origen.

Las mejoras en la distribución segura incluyen la publicación en npm mediante OIDC Trusted Publishing de GitHub Actions y la publicación en GHCR con procedencia de compilación. Los flujos de trabajo de lanzamiento ahora requieren una etiqueta explícita, validan el commit que los activa y la ascendencia de `master`, y rechazan versiones de paquetes que no coincidan. Se han actualizado las dependencias directas y transitivas compatibles, y `npm audit` reporta cero vulnerabilidades.

## Instalación

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## Compatibilidad

No se conocen cambios que rompan la compatibilidad en el tiempo de ejecución o en la API pública en esta versión. El bot sigue requiriendo Node.js `>=22.12.0` y conserva la arquitectura basada en CommonJS, ES2021 y JSDoc. El WebSocket de Qutrade y el trading perpetuo quedan fuera del alcance de esta versión.

## Validación

La validación se completó con 35 suites de pruebas y 691 pruebas superadas. ESLint finalizó sin errores. Las comprobaciones de tipo de la API WebUI y de Qutrade fueron exitosas. `npm audit --audit-level=low` reportó 0 vulnerabilidades. La ejecución de prueba del paquete npm generó `adamant-tradebot@11.0.0`.
