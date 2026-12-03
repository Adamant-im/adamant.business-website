---
title: "إصدار ADAMANT TradeBot v11.0.0 متاح الآن"
slug: "discussion-87-adamant-tradebot-v11-0-0-is-available-11450498"
description: "يتضمن الإصدار 11.0.0 موصل Qutrade الفوري بالكامل، ويحسن معالجة استجابات المنصات التي قد تُقبل دون تأكيد موثوق."
category: "discussion"
source: "github"
sourceUrl: "https://github.com/orgs/Adamant-im/discussions/87"
publishedAt: "2026-12-02T07:40:02Z"
author: "adamantmm"
authorUrl: "https://github.com/adamantmm"
discussionCategory: "MarketMaking.app"
cardSpan: "half"
originalId: "github-discussion:11450498"
locale: "ar"
placeholder: false
---

# إصدار ADAMANT TradeBot v11.0.0 متاح الآن

يضيف الإصدار 11.0.0 موصل Qutrade الفوري بالكامل، ويحسن كيفية تعامل البوت مع استجابات المنصات التي قد يتم قبولها دون إرجاع تأكيد موثوق.

## التغييرات

يغطي دعم Qutrade الآن بيانات السوق، والأرصدة، وعمليات التداول، والشموع، والأوامر المفتوحة والمعلقة، ووضع الأوامر، وإلغائها. وهذا يجعل الموصل الفوري مكتملاً وظيفياً للنطاق الحالي، على الرغم من أن التداول عبر WebSocket والتداول الدائم يظلان خارج نطاق هذا الإصدار.

أصبحت عملية الاسترداد بعد عمليات الإرسال غير المؤكدة أكثر أماناً. حيث يقوم البوت بتسجيل الأمر المقصود محلياً قبل إرساله، ويمكنه البحث عنه مرة أخرى بدلاً من إرسال أمر بديل بشكل عشوائي. كما يتم التحقق من إلغاء الأوامر المعلقة: حيث لا يتم إلغاء الأوامر الموجودة في قائمة الانتظار إلا بعد التأكد من سوقها، واتجاهها، وهويتها.

تم تعزيز عزل الطلبات لطلبات Qutrade الموقعة، والتي لم تعد تتبع عمليات إعادة التوجيه، بحيث لا يتم إرسال بيانات المصادقة إلى مصدر آخر.

تم تحديث سلسلة توريد الإصدار. يستخدم نشر npm الآن ميزة GitHub OIDC Trusted Publishing، بينما تتضمن حزم npm و GHCR سجل منشأ SLSA قابلاً للتحقق.

## التوافق

لا توجد تغييرات جذرية معروفة في وقت التشغيل أو في واجهة برمجة التطبيقات العامة. لا يزال البوت يتطلب Node.js 22.12.0 أو أحدث.

## التثبيت

```bash
npm install --global adamant-tradebot@11.0.0
```

```bash
docker pull ghcr.io/adamant-im/adamant-tradebot:11.0.0
```

## التحقق

اجتاز الإصدار 35 مجموعة اختبارات تتضمن 691 اختباراً، وفحص الكود (linting)، واختبارات الأنواع، بالإضافة إلى تدقيق npm الذي لم يظهر أي ثغرات أمنية.

- [ملاحظات الإصدار](https://github.com/Adamant-im/adamant-tradebot/releases/tag/v11.0.0)
- [حزمة npm](https://www.npmjs.com/package/adamant-tradebot/v/11.0.0)
- [حزمة GHCR](https://github.com/Adamant-im/adamant-tradebot/pkgs/container/adamant-tradebot)
- [دليل التثبيت](https://marketmaking.app/cex-mm/installation/)
