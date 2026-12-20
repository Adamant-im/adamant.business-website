---
title: "ADAMANT Exchange Bot v3.0.1"
slug: "release-adamant-exchangebot-v3-0-1-489386964"
description: "ADAMANT Exchange Bot v3.0.1 — это технический релиз, обновляющий зависимости, устраняющий уязвимости npm audit и актуализирующий документацию."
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
locale: "ru"
placeholder: false
---

ADAMANT Exchange Bot v3.0.1 — это технический релиз, выпущенный на базе версии 3.0.0. Он содержит обновления зависимостей, устраняет выявленные уязвимости npm audit и актуализирует документацию, которая устарела после предыдущего релиза.

### Обновление зависимостей

В этом релизе версия `adamant-api` обновлена до 3.2.0, что добавляет проверку публичных ключей получателей, простые фильтры KVS и более строгий выбор узла `onReady`. Также обновлены другие пакеты, включая `axios` 1.22.0, `bitcoinjs-lib` 7.0.5, `ethers` 6.18.0 и `mongodb` 7.10.1; последний включает исправления драйвера для ранее зарегистрированных производственных уведомлений. Инструменты ESLint, Prettier, Jest и связанные с ними компоненты также были обновлены.

### Безопасность и аудит

Устранены уязвимости, выявленные в ходе `npm audit` в версии 3.0.0. Транзитивные зависимости Jest `glob` и `minimatch` зафиксированы через npm overrides до тех пор, пока Jest не начнет использовать исправленные версии напрямую.

### Заметки и документация

Комментарии к поиску KVS теперь соответствуют `adamant-api` 3.2.0; бот по-прежнему проверяет каждую возвращаемую запись. Заметки при запуске описывают более строгий выбор узла `onReady`. Файл `AGENTS.md` теперь ссылается на спецификацию OpenAPI в репозитории `Adamant-im/adamant`. Параметр `engines.node` в lock-файле соответствует версии `>=22.13.0`.

Алгоритмы выплат, возвратов, подписи и генерации адресов остались без изменений.

Операторам рекомендуется загрузить новую версию и выполнить команду `npm ci`. Команда `/version` теперь возвращает `3.0.1`.

Релиз включает pull request #74 (Chore: Update dependencies and refresh outdated notes) и pull request #76 (Chore: Release v3.0.1).
