---
title: "إصدار ADAMANT Console v3.2.0 لتكاملات CLI و JSON-RPC"
slug: "discussion-86-adamant-console-v3-2-0-for-cli-and-json-rpc-integrations-11419311"
description: "تم إطلاق ADAMANT Console v3.2.0، الذي يوفر أمر adm وخادم JSON RPC ومكتبة JavaScript للتعامل مع بلوكشين ADAMANT وفحص بيانات الشبكة."
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/86"
publishedAt: "2026-11-28T08:47:20Z"
author: "massivedev0"
authorUrl: "https://github.com/massivedev0"
discussionCategory: "Developers & API"
cardSpan: "half"
originalId: "github-discussion:11419311"
locale: "ar"
placeholder: false
---

تم إطلاق ADAMANT Console v3.2.0. يوفر Console أمر `adm` وخادم JSON-RPC ومكتبة JavaScript للعمل مع بلوكشين ADAMANT. استخدمه لفحص بيانات الشبكة، أو إرسال ADM أو رسائل مشفرة، أو التصويت للمندوبين من خلال النصوص البرمجية (scripts) أو واجهة الأوامر. تتم عملية التوقيع محلياً.

يقدم الإصدار 3.2.0 العديد من التحسينات. يمكنك الآن تشغيل `adm client` للتحقق من ملف الإعدادات والشبكة والحساب قبل اتخاذ أي إجراء؛ كما يعرض سجل بدء تشغيل RPC حساب التوقيع الافتراضي، بما في ذلك عند البدء باستخدام تجاوز عبارة المرور (passphrase override). أصبحت تقارير الأخطاء أكثر وضوحاً، حيث توضح واجهة CLI كيفية إدخال مبالغ ADM العشرية، وتُرجع JSON-RPC أخطاء صريحة عند وجود تنسيقات معلمات غير صحيحة في عمليات الإرسال أو التصويت. أصبحت استعلامات الدردشة أكثر قابلية للتنبؤ لأن Console يرسل الآن فلاتر مدعومة من قبل العقد القديمة والحديثة على حد سواء، مع رفض التكرارات المتعارضة وفلاتر `or:` غير المدعومة. بالإضافة إلى ذلك، تتحقق حزمة SDK المحدثة من أن المفتاح العام للمستلم صالح ومطابق لعنوان ADAMANT المقصود قبل تشفير الرسالة.

إذا كان تكاملك يعتمد على `toHeight` لمعاملات الدردشة، فقم بتهيئة ADAMANT Node v0.11.0 أو إصدار أحدث فقط. يمكن للعقد الأقدم تجاهل هذا الحد الأعلى. يتطلب Console نفسه الآن Node.js 22.22.2+ ضمن إصدارات 22.x، أو 24.15.0+.

```sh
npm install --global adamant-console@3.2.0 --ignore-scripts
adm client
```

## المراجع

- [ملاحظات إصدار Console v3.2.0](https://github.com/Adamant-im/adamant-console/releases/tag/v3.2.0)
- [وثائق Console](https://console.docs.adamant.im/)
- [طلب السحب للإصدار #77](https://github.com/Adamant-im/adamant-console/pull/77)
- [نقاش تقني حول adamant-api v3.2.0](https://github.com/orgs/Adamant-im/discussions/85)
- [مرجع واجهة برمجة تطبيقات ADAMANT Node](https://docs.adamant.im/schema/)
