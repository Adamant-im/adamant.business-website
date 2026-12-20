---
title: "ADAMANT Exchange Bot v3.0.1"
slug: "release-adamant-exchangebot-v3-0-1-489386964"
description: "ADAMANT Exchange Bot v3.0.1 es una versión de mantenimiento de la v3.0.0 que actualiza dependencias, resuelve hallazgos de npm audit y actualiza la documentación."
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
locale: "es"
placeholder: false
---

ADAMANT Exchange Bot v3.0.1 es una versión de mantenimiento basada en la v3.0.0. Esta actualización mejora las dependencias, resuelve los hallazgos reportados por npm audit y actualiza las notas que habían quedado desfasadas tras el lanzamiento anterior.

### Actualizaciones de dependencias

Esta versión actualiza `adamant-api` a la versión 3.2.0, la cual incorpora comprobaciones de claves públicas de destinatarios, filtros KVS simples y una selección de nodos `onReady` más estricta. Otros paquetes actualizados incluyen `axios` 1.22.0, `bitcoinjs-lib` 7.0.5, `ethers` 6.18.0 y `mongodb` 7.10.1; este último incluye correcciones del controlador para avisos de producción reportados anteriormente. ESLint, Prettier, Jest y herramientas relacionadas también han sido actualizados.

### Seguridad y auditoría

Se han resuelto los hallazgos de `npm audit` en producción presentes en la v3.0.0. Las dependencias transitivas `glob` y `minimatch` de Jest se han fijado mediante anulaciones (overrides) de npm hasta que Jest dependa directamente de las versiones corregidas.

### Notas y documentación

Los comentarios de búsqueda en KVS ahora coinciden con `adamant-api` 3.2.0; el bot sigue validando cada registro devuelto. Las notas de inicio describen la selección más estricta de nodos `onReady`. El archivo `AGENTS.md` ahora apunta a la especificación OpenAPI en `Adamant-im/adamant`. El parámetro `engines.node` en el archivo de bloqueo coincide con `>=22.13.0`.

El comportamiento de los pagos, reembolsos, firmas y derivación de direcciones permanece sin cambios.

Los operadores deben descargar la nueva versión y ejecutar `npm ci`. El comando `/version` reportará `3.0.1`.

Esta versión incluye el pull request #74 (Chore: Update dependencies and refresh outdated notes) y el pull request #76 (Chore: Release v3.0.1).
