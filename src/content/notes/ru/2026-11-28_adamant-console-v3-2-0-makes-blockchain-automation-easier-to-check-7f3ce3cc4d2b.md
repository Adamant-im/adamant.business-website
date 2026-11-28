---
title: "ADAMANT Console v3.2.0: улучшенные проверки автоматизации блокчейна"
slug: "adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
description: "В ADAMANT Console v3.2.0 представлен ряд улучшений для проверки автоматизации блокчейна перед выполнением транзакций."
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
publishedAt: "2026-11-28T09:04:41.667Z"
author: "massivedev0 (Theo Bitner)"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:7f3ce3cc4d2b"
coverImage: "/images/engineering-notes/medium/7f3ce3cc4d2b/001-8ae53ae215.webp"
locale: "ru"
placeholder: false
---

В ADAMANT Console v3.2.0 представлен ряд улучшений для проверки автоматизации блокчейна перед выполнением транзакций. ADAMANT Console — это набор инструментов с открытым исходным кодом для взаимодействия с блокчейном ADAMANT через терминал или пользовательское программное обеспечение, поддерживающий интерфейсы CLI, JSON-RPC и JavaScript с локальной подписью транзакций.

Теперь вы можете выполнить команду `adm client` для просмотра текущей конфигурации, сети и учетной записи. При запуске Console в качестве сервера JSON-RPC в журнале запуска отображается учетная запись для подписи по умолчанию, включая те, что были указаны через командную строку. CLI также предоставляет более информативные сообщения о форматах сумм, а RPC-клиенты получают более понятные ошибки при использовании неверных форматов параметров в запросах на отправку или голосование.

Внутренние изменения включают поддержку ADAMANT Node v0.11 через adamant-api v3.2.0. Улучшена фильтрация чатов, а также добавлена проверка соответствия публичного ключа получателя целевому адресу ADAMANT перед шифрованием сообщения.

ADAMANT Console v3.2.0 доступна на npm. Для работы требуется Node.js версии 22.22.2 или выше (ветка 22.x) либо Node.js версии 24.15.0 или выше.
