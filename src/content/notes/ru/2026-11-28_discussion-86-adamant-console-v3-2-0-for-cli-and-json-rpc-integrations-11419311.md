---
title: "ADAMANT Console v3.2.0 для CLI и интеграций JSON-RPC"
slug: "discussion-86-adamant-console-v3-2-0-for-cli-and-json-rpc-integrations-11419311"
description: "Вышла версия ADAMANT Console v3.2.0. Консоль предоставляет команду adm, JSON-RPC сервер и JavaScript-библиотеку для работы с блокчейном ADAMANT."
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/86"
publishedAt: "2026-11-28T08:47:20Z"
author: "massivedev0"
authorUrl: "https://github.com/massivedev0"
discussionCategory: "Developers & API"
cardSpan: "half"
originalId: "github-discussion:11419311"
locale: "ru"
placeholder: false
---

Вышла версия ADAMANT Console v3.2.0. Консоль предоставляет команду `adm`, JSON-RPC сервер и JavaScript-библиотеку для взаимодействия с блокчейном ADAMANT. Используйте их для проверки сетевых данных, отправки ADM или зашифрованных сообщений, а также для голосования за делегатов из скриптов или терминала. Подпись транзакций выполняется локально.

Версия 3.2.0 содержит ряд улучшений. Теперь можно запустить `adm client` для проверки файла конфигурации, сети и учетной записи перед выполнением действий; в журнале запуска RPC также отображается учетная запись для подписи по умолчанию, в том числе при запуске с переопределением парольной фразы. Отчеты об ошибках стали более информативными: CLI поясняет правила ввода сумм ADM в десятичном формате, а JSON-RPC возвращает явные ошибки при некорректном формате параметров для операций отправки или голосования. Запросы чата стали более предсказуемыми, так как Console теперь отправляет фильтры, поддерживаемые как старыми, так и новыми узлами, отклоняя конфликтующие дубликаты и неподдерживаемые фильтры `or:`. Кроме того, обновленный SDK проверяет, является ли публичный ключ получателя валидным и соответствует ли он целевому адресу ADAMANT перед шифрованием сообщения.

Если ваша интеграция использует `toHeight` для транзакций чата, настройте работу только с ADAMANT Node v0.11.0 или выше. Более старые узлы могут игнорировать эту верхнюю границу. Сама Console теперь требует Node.js версии 22.22.2+ (в рамках ветки 22.x) или 24.15.0+.

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

## Ссылки

- [Примечания к выпуску Console v3.2.0](https://github.com/Adamant-im/adamant-console/releases/tag/v3.2.0)
- [Документация Console](https://console.docs.adamant.im/)
- [Pull Request выпуска #77](https://github.com/Adamant-im/adamant-console/pull/77)
- [Техническое обсуждение adamant-api v3.2.0](https://github.com/orgs/Adamant-im/discussions/85)
- [Справочник API ADAMANT Node](https://docs.adamant.im/schema/)
