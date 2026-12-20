---
title: "ADAMANT Explorer v2.0.1"
slug: "release-adamant-explorer-2-0-1-489754376"
description: "ADAMANT Explorer v2.0.1 es una versión de parche posterior a la v2.0.0. Valida claves públicas de destinatarios, actualiza dependencias npm y limita los tiempos de espera."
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
locale: "es"
placeholder: false
---

ADAMANT Explorer v2.0.1 es una versión de parche posterior a la v2.0.0. Valida las claves públicas de los destinatarios antes del enriquecimiento de transferencias, actualiza las dependencias de npm tras una cuarentena de 7 días y limita los tiempos de espera de inicio de ADAMANT, manteniendo al mismo tiempo las URLs de las páginas públicas y los enlaces directos existentes.

## Validación de la clave pública del destinatario

El explorador ahora acepta una clave pública proporcionada por el nodo solo cuando deriva la dirección ADM solicitada. Las transferencias siguen estando disponibles cuando una clave de destinatario está mal formada, no coincide o falta. La misma comprobación de vinculación se aplica a las autotransferencias.

## Disponibilidad durante el inicio

Las esperas HTTP para el inicio de ADAMANT ahora están limitadas, devolviendo un error HTTP 503 en caso de tiempo de espera agotado. Las conexiones en espera desconectadas se eliminan para que la recuperación continúe solo para las solicitudes activas. Se mantiene una única suscripción de disponibilidad por cada espacio de nombres de Socket.IO.

## Dependencias y documentación

Las dependencias de producción y desarrollo se actualizaron a versiones que han estado disponibles públicamente durante al menos 7 días. El repositorio aplica `min-release-age=7` para las versiones de npm resueltas recientemente. Las instalaciones mediante el archivo de bloqueo (lockfile) siguen utilizando versiones fijas y deben revisarse durante la auditoría.

## Notas de actualización

Recompile el paquete `public/` ignorado durante el despliegue con `npm run build`. npm 12 y versiones posteriores respetan la cuarentena definida en el archivo `.npmrc` del repositorio; las versiones anteriores de npm instalan los pines del archivo de bloqueo. Las rutas de página y los enlaces directos existentes del Explorer siguen siendo compatibles.

## Avisos pendientes

La auditoría completa `npm audit` sigue reportando 3 hallazgos moderados en el árbol `glob` / `minimatch` de Mocha 11. Su resolución requiere la actualización mayor pendiente a `mocha` 12.

## Validación

ESLint superado. Verificación de Prettier superada. Compilación de producción superada con 7.090 módulos transformados. Suite de pruebas unitarias superada con 238 pruebas. Suite de API de Testnet en vivo superada con 41 pruebas en el árbol de código fuente publicado. La auditoría de dependencias de producción reporta 0 vulnerabilidades.
