---
title: "ADAMANT Console v3.2.0 mejora las comprobaciones de automatización de blockchain"
slug: "adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
description: "ADAMANT Console v3.2.0 introduce mejoras para verificar la automatización de blockchain antes de ejecutar transacciones. Es un kit de herramientas de código abierto."
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
publishedAt: "2026-11-28T09:04:41.667Z"
author: "massivedev0 (Theo Bitner)"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:7f3ce3cc4d2b"
coverImage: "/images/engineering-notes/medium/7f3ce3cc4d2b/001-8ae53ae215.webp"
locale: "es"
placeholder: false
---

ADAMANT Console v3.2.0 introduce varias mejoras para verificar la automatización de blockchain antes de que se ejecuten las transacciones. ADAMANT Console es un kit de herramientas de código abierto para interactuar con la blockchain de ADAMANT a través de una terminal o software personalizado, compatible con interfaces CLI, JSON-RPC y JavaScript con firma de transacciones local.

Ahora puede ejecutar `adm client` para ver su configuración, red y cuenta activas. Al ejecutar Console como servidor JSON-RPC, el registro de inicio muestra la cuenta de firma predeterminada, incluidas las especificadas a través de la línea de comandos. La CLI también proporciona comentarios más útiles sobre los formatos de cantidad, y los clientes RPC reciben errores más claros cuando las solicitudes de envío o voto utilizan formatos de parámetros incorrectos.

Internamente, esta versión es compatible con ADAMANT Node v0.11 hasta adamant-api v3.2.0. Mejora el filtrado de chats y verifica que la clave pública del destinatario coincida con la dirección de ADAMANT prevista antes de cifrar un mensaje.

ADAMANT Console v3.2.0 está disponible en npm. Requiere Node.js 22.22.2 o posterior en la línea 22.x, o Node.js 24.15.0 o posterior.
