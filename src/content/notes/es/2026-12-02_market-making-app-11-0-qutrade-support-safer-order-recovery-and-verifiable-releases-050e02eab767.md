---
title: "Market-Making App 11.0: Soporte para Qutrade, recuperación de órdenes más segura y versiones verificables"
slug: "market-making-app-11-0-qutrade-support-safer-order-recovery-and-verifiable-releases-050e02eab767"
description: "ADAMANT TradeBot v11.0.0 se centra en problemas de fiabilidad práctica y amplía la cobertura de exchanges, incluyendo soporte para Qutrade v2."
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/market-making-app-11-0-qutrade-support-safer-order-recovery-and-verifiable-releases-050e02eab767"
publishedAt: "2026-12-02T07:20:47.125Z"
author: "Nick Barton"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:050e02eab767"
coverImage: "/images/engineering-notes/medium/050e02eab767/001-2e7d76e216.webp"
locale: "es"
placeholder: false
---

ADAMANT TradeBot v11.0.0 se centra en resolver problemas de fiabilidad práctica mientras amplía la cobertura de exchanges. El bot de código abierto ahora incluye un conector REST para el mercado spot de Qutrade v2, que admite operaciones de market making en producción como metadatos de mercado, precios, libros de órdenes, operaciones, velas, saldos, direcciones de depósito, órdenes abiertas y pendientes, detalles de órdenes, colocación y cancelación. El conector valida la precisión del exchange, normaliza los estados de las órdenes, coordina el ritmo de las solicitudes y preserva los identificadores numéricos grandes sin errores de redondeo de JavaScript. Los mercados perpetuos y el WebSocket de Qutrade quedan fuera del alcance de esta versión.

![Market-Making App 11.0: Soporte para Qutrade, recuperación de órdenes más segura y versiones verificables](/images/engineering-notes/medium/050e02eab767/002-dcbc6a3677.webp)

Un fallo peligroso en el market making ocurre cuando una orden llega al exchange pero el bot recibe un tiempo de espera agotado, una respuesta mal formada o un error del servidor. Reintentar a ciegas puede crear una orden duplicada. Para evitar esto, la v11.0.0 escribe un registro de envío local duradero antes de enviar una colocación a Qutrade. El registro incluye una etiqueta única y los parámetros de la orden previstos, sin almacenar credenciales de API. Si la confirmación es incierta, el bot realiza una conciliación por etiqueta a través de las órdenes abiertas y el historial reciente de órdenes en lugar de colocar la orden automáticamente de nuevo. El diario admite registros completos del ciclo de vida (pendiente, confirmado, recuperado, incierto y rechazado) y detecta escrituras incompletas antes de que puedan dañar entradas posteriores. La cancelación también admite órdenes encontradas únicamente en la lista de órdenes pendientes de Qutrade, pero solo después de que el conector verifique el ID de la orden, el mercado y el lado de la operación.

Las solicitudes firmadas al exchange incluyen encabezados de autenticación y cuerpos POST firmados. Seguir una redirección desde el endpoint configurado podría exponer esos valores a otro origen. Las solicitudes privadas a Qutrade ahora rechazan las redirecciones en lugar de seguirlas. Una redirección se trata como un resultado de mutación no verificado y puede seguir el mismo proceso de conciliación que otras respuestas inciertas.

La infraestructura de lanzamiento es parte de la cadena de suministro de software, por lo que la v11.0.0 refuerza cómo se publican los artefactos. El paquete npm se publica a través de GitHub Actions OIDC Trusted Publishing, con npm publish y atestaciones de procedencia SLSA. El contenedor en GHCR se publica con una declaración de procedencia SLSA firmada. Ambos flujos de trabajo de lanzamiento requieren una etiqueta de versión explícita, verifican el commit que los activa, confirman que la etiqueta está en master y comprueban que la etiqueta coincida con la versión del paquete antes de publicar.

El lanzamiento mantiene la arquitectura existente de CommonJS, ES2021 y JSDoc, y requiere Node.js 22.12.0 o superior. No se conocen cambios que rompan la compatibilidad en tiempo de ejecución o en la API pública. Antes de su publicación, la v11.0.0 superó 35 suites de pruebas automatizadas que comprenden 691 pruebas, ESLint, comprobaciones de tipos de la API de WebUI y Qutrade, npm audit con cero vulnerabilidades reportadas y validación del contenido del paquete npm.

Para instalar la versión:

```
npm install --global adamant-tradebot@11.0.0
```

O descargue la imagen de contenedor verificada:

```
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

ADAMANT TradeBot sigue siendo de código abierto y autohospedado. Los operadores mantienen el control de su servidor, claves API, cuenta de exchange y fondos sin entregarlos a un creador de mercado externo.
