---
title: "ADAMANT Console v3.2.0"
slug: "release-adamant-console-v3-2-0-461418938"
description: "يُحدِّث إصدار ADAMANT Console v3.2.0 واجهة adm CLI، وخادم JSON-RPC، ومكتبة JavaScript لدعم ADAMANT Node v0.11 و adamant-api v3.2.0."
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
locale: "ar"
placeholder: false
---

يُحدِّث إصدار ADAMANT Console v3.2.0 واجهة `adm` CLI، وخادم JSON-RPC، ومكتبة JavaScript لدعم ADAMANT Node v0.11 و `adamant-api` v3.2.0.

تقوم حزمة SDK الآن بالتحقق من مفاتيح المستلمين العامة قبل تشفير الرسائل، وتتأكد من أن المفاتيح التي تم حلها تشتق عنوان ADAMANT المتوقع، مع بقاء توقيع المعاملات محلياً. ترسل Console فلاتر بسيطة للمحادثات وغرف الدردشة، وترفض فلاتر `or:` غير المدعومة والقيم المكررة المتعارضة، مع الحفاظ على دعم `or:` لاستعلامات المعاملات العامة.

بالنسبة لـ CLI و RPC، يعرض `adm client` التكوين النشط والشبكة والحساب. يُبلغ بدء تشغيل RPC عن حساب التوقيع الافتراضي، بما في ذلك تجاوز `--passphrase`. توفر طرق الإرسال والتصويت رسائل خطأ أكثر وضوحاً للمدخلات. تم تحديث الأدوات والوثائق مع تحديث التبعيات وفقاً لسياسة عمر الإصدار الموثقة، وقائمة عقد الشبكة الرئيسية الافتراضية المتزامنة، وأدلة التثبيت و CLI و JSON-RPC الموسعة.

## الترقية

استخدم Node.js **22.22.2 أو أحدث من الإصدار 22.x**، أو **24.15.0 أو أحدث**، مع npm 10 أو أحدث.

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

استخدم `0.5ADM` لنصف ADM أو مرر عدداً صحيحاً بوحدات الرموز. في `getChatTransactions`، يتطلب الحد الأعلى الموثوق لـ `toHeight` استخدام ADAMANT Node v0.11.0 أو أحدث عبر قائمة العقد المكونة.

## التحقق

اجتازت جميع الاختبارات الـ 37 بنجاح على Node.js 22.22.2 و 24.15.0. كما تمت عمليات التدقيق (Lint)، والتنسيق، وبناء الوثائق بنجاح. تحققت اختبارات HTTP المحلية من حساب التوقيع ومعالجة الرسائل المشفرة.
