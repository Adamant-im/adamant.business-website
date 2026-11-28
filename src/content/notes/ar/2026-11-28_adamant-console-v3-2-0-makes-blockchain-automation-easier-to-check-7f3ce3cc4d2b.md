---
title: "إصدار ADAMANT Console v3.2.0 يعزز عمليات التحقق من أتمتة البلوكشين"
slug: "adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
description: "يقدم إصدار ADAMANT Console v3.2.0 تحسينات للتحقق من أتمتة البلوكشين قبل تنفيذ المعاملات، وهو مجموعة أدوات مفتوحة المصدر للتفاعل مع بلوكشين ADAMANT."
category: "article"
source: "medium"
sourceUrl: "https://news.adamant.im/adamant-console-v3-2-0-makes-blockchain-automation-easier-to-check-7f3ce3cc4d2b"
publishedAt: "2026-11-28T09:04:41.667Z"
author: "massivedev0 (Theo Bitner)"
sourceAccount: "adamant-im"
cardSpan: "full"
originalId: "medium:7f3ce3cc4d2b"
coverImage: "/images/engineering-notes/medium/7f3ce3cc4d2b/001-8ae53ae215.webp"
locale: "ar"
placeholder: false
---

يقدم إصدار ADAMANT Console v3.2.0 العديد من التحسينات للتحقق من أتمتة البلوكشين قبل تنفيذ المعاملات. تُعد ADAMANT Console مجموعة أدوات مفتوحة المصدر للتفاعل مع بلوكشين ADAMANT عبر واجهة الأوامر (CLI) أو البرمجيات المخصصة، مع دعم واجهات CLI وJSON-RPC وJavaScript وتوقيع المعاملات محلياً.

يمكنك الآن تشغيل `adm client` لعرض التكوين النشط والشبكة والحساب الخاص بك. عند تشغيل Console كخادم JSON-RPC، يعرض سجل بدء التشغيل حساب التوقيع الافتراضي، بما في ذلك الحسابات المحددة عبر سطر الأوامر. كما توفر واجهة CLI ملاحظات أكثر فائدة حول تنسيقات المبالغ، وتتلقى عملاء RPC رسائل خطأ أكثر وضوحاً عند استخدام تنسيقات معاملات غير صحيحة في طلبات الإرسال أو التصويت.

من الناحية التقنية، يدعم هذا الإصدار ADAMANT Node v0.11 من خلال adamant-api v3.2.0. كما يعمل على تحسين تصفية الدردشة والتحقق من تطابق المفتاح العام للمستلم مع عنوان ADAMANT المقصود قبل تشفير الرسالة.

يتوفر ADAMANT Console v3.2.0 على npm. يتطلب الإصدار Node.js 22.22.2 أو أحدث من سلسلة 22.x، أو Node.js 24.15.0 أو أحدث.
