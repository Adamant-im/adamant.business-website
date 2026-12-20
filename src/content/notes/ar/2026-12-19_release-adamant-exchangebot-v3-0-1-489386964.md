---
title: "ADAMANT Exchange Bot v3.0.1"
slug: "release-adamant-exchangebot-v3-0-1-489386964"
description: "يعد إصدار ADAMANT Exchange Bot v3.0.1 إصدار صيانة يعتمد على v3.0.0، حيث يعمل على تحديث التبعيات، ومعالجة ثغرات npm audit، وتحديث الملاحظات الفنية."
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
locale: "ar"
placeholder: false
---

يعد إصدار ADAMANT Exchange Bot v3.0.1 إصدار صيانة يعتمد على v3.0.0. يعمل هذا الإصدار على تحديث التبعيات، ومعالجة ثغرات npm audit التي تم الإبلاغ عنها، وتحديث الملاحظات التي لم تعد متوافقة مع التغييرات الأخيرة.

### تحديثات التبعيات

يرفع هذا الإصدار `adamant-api` إلى النسخة 3.2.0، مما يضيف ميزات التحقق من المفاتيح العامة للمستلم، وفلاتر KVS البسيطة، واختياراً أكثر صرامة للعقدة عند حالة `onReady`. كما تم تحديث حزم أخرى تشمل `axios` 1.22.0، و`bitcoinjs-lib` 7.0.5، و`ethers` 6.18.0، و`mongodb` 7.10.1، حيث يتضمن الأخير إصلاحات للمشغل (driver) كانت مطلوبة في التنبيهات السابقة للبيئة الإنتاجية. كما تم تحديث أدوات ESLint وPrettier وJest والأدوات ذات الصلة.

### الأمن والتدقيق

تمت معالجة ثغرات `npm audit` التي ظهرت في بيئة الإنتاج في الإصدار v3.0.0. تم تثبيت إصدارات `glob` و`minimatch` التابعة لـ Jest عبر خاصية npm overrides حتى تعتمد Jest نفسها على النسخ المصححة.

### ملاحظات وتوثيق

تتوافق تعليقات البحث في KVS الآن مع `adamant-api` 3.2.0؛ ولا يزال البوت يتحقق من كل سجل يتم استرجاعه. تصف ملاحظات بدء التشغيل عملية اختيار العقدة الأكثر صرامة عند حالة `onReady`. يشير ملف `AGENTS.md` الآن إلى مواصفات OpenAPI في `Adamant-im/adamant`. يتوافق إصدار `engines.node` في ملف القفل (lockfile) مع `>=22.13.0`.

تظل سلوكيات الدفع، واسترداد الأموال، والتوقيع، واشتقاق العناوين دون تغيير.

يجب على المشغلين سحب الإصدار الجديد وتشغيل `npm ci`. سيظهر الأمر `/version` الإصدار `3.0.1`.

يتضمن هذا الإصدار طلب السحب #74 (تحديث التبعيات وتحديث الملاحظات القديمة) وطلب السحب #76 (إصدار v3.0.1).
