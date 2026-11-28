---
title: "ADAMANT Console v3.2.0"
slug: "release-adamant-console-v3-2-0-461418938"
description: "ADAMANT Console v3.2.0 actualiza la CLI adm, el servidor JSON-RPC y la biblioteca JavaScript para ADAMANT Node v0.11 y adamant-api v3.2.0."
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
locale: "es"
placeholder: false
---

ADAMANT Console v3.2.0 actualiza la CLI `adm`, el servidor JSON-RPC y la biblioteca JavaScript para ADAMANT Node v0.11 y `adamant-api` v3.2.0.

El SDK ahora verifica las claves públicas de los destinatarios antes de cifrar los mensajes y comprueba que las claves resueltas se deriven de la dirección ADAMANT esperada, mientras que la firma de transacciones permanece local. La consola envía filtros simples para chats y salas de chat, rechaza los filtros `or:` no admitidos y los valores duplicados en conflicto, y conserva la compatibilidad con `or:` para consultas generales de transacciones.

En cuanto a la CLI y RPC, `adm client` muestra la configuración, la red y la cuenta activas. El inicio de RPC informa sobre la cuenta de firma predeterminada, incluyendo una anulación mediante `--passphrase`. Los métodos de envío y votación ofrecen errores de entrada más claros. Las herramientas y la documentación se han actualizado con dependencias renovadas bajo la política de antigüedad de versiones documentada, una lista sincronizada de nodos de mainnet predeterminados y guías ampliadas de instalación, CLI y JSON-RPC.

## Actualización

Utilice Node.js **22.22.2 o superior en 22.x**, o **24.15.0 o superior**, con npm 10 o superior.

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

Utilice `0.5ADM` para medio ADM o pase un número entero en unidades de token. En `getChatTransactions`, un límite superior `toHeight` fiable requiere ADAMANT Node v0.11.0 o superior en toda la lista de nodos configurada.

## Verificación

Las 37 pruebas se superaron correctamente en Node.js 22.22.2 y 24.15.0. El linting, el formato y la compilación de la documentación se completaron sin errores. Las pruebas HTTP locales verificaron la cuenta de firma y el manejo de mensajes cifrados.
