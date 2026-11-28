---
title: "ADAMANT Console v3.2.0 para integraciones CLI y JSON-RPC"
slug: "discussion-86-adamant-console-v3-2-0-for-cli-and-json-rpc-integrations-11419311"
description: "Ya está disponible ADAMANT Console v3.2.0, que incluye el comando adm, un servidor JSON-RPC y una biblioteca JavaScript para interactuar con la blockchain de ADAMANT."
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/86"
publishedAt: "2026-11-28T08:47:20Z"
author: "massivedev0"
authorUrl: "https://github.com/massivedev0"
discussionCategory: "Developers & API"
cardSpan: "half"
originalId: "github-discussion:11419311"
locale: "es"
placeholder: false
---

Ya está disponible ADAMANT Console v3.2.0. Console proporciona el comando `adm`, un servidor JSON-RPC y una biblioteca JavaScript para trabajar con la blockchain de ADAMANT. Utilícela para inspeccionar datos de la red, enviar ADM o mensajes cifrados, y votar por delegados desde scripts o la terminal. La firma se realiza de forma local.

La versión 3.2.0 introduce varias mejoras. Ahora puede ejecutar `adm client` para verificar el archivo de configuración, la red y la cuenta antes de realizar acciones; el registro de inicio de RPC también muestra la cuenta de firma predeterminada, incluso cuando se inicia con una anulación de frase de contraseña. Los informes de errores son más claros: la CLI explica cómo introducir cantidades decimales de ADM y JSON-RPC devuelve errores explícitos ante formatos de parámetros incorrectos en operaciones de envío o voto. Las consultas de chat son más predecibles porque Console ahora envía filtros compatibles tanto con nodos antiguos como recientes, rechazando duplicados conflictivos y filtros `or:` no admitidos. Además, el SDK actualizado verifica que la clave pública del destinatario sea válida y coincida con la dirección de ADAMANT prevista antes de cifrar un mensaje.

Si su integración depende de `toHeight` para transacciones de chat, configure únicamente ADAMANT Node v0.11.0 o posterior. Los nodos más antiguos pueden ignorar ese límite superior. Console requiere ahora Node.js 22.22.2+ en la rama 22.x, o 24.15.0+.

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

## Referencias

- [Notas de la versión de Console v3.2.0](https://github.com/Adamant-im/adamant-console/releases/tag/v3.2.0)
- [Documentación de Console](https://console.docs.adamant.im/)
- [PR de lanzamiento #77](https://github.com/Adamant-im/adamant-console/pull/77)
- [Discusión técnica de adamant-api v3.2.0](https://github.com/orgs/Adamant-im/discussions/85)
- [Referencia de la API de ADAMANT Node](https://docs.adamant.im/schema/)
