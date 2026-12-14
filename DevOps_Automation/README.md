# DevOps_Automation، التشغيل والجودة

## الأدوات

| الأداة | وظيفتها | الترخيص | اللينك |
|---|---|---|---|
| Docker | تشغيل المشروع في بيئة واحدة على أي جهاز | Apache-2.0 | https://github.com/moby/moby |
| Docker Compose | تشغيل أكتر من خدمة بأمر واحد | Apache-2.0 | https://github.com/docker/compose |
| GitHub Actions | تشغيل الفحص والاختبار والنشر تلقائيًا | مجاني للمستودعات العامة | https://github.com/features/actions |
| ESLint | اكتشاف أخطاء الجافاسكريبت قبل التشغيل | MIT | https://github.com/eslint/eslint |
| Prettier | تنسيق كود موحّد | MIT | https://github.com/prettier/prettier |
| Vitest | اختبارات سريعة لمشاريع الويب | MIT | https://github.com/vitest-dev/vitest |
| Playwright | اختبار المتصفح من أوله لآخره | Apache-2.0 | https://github.com/microsoft/playwright |

## الملفات الجاهزة في المجلد ده

- `docker-compose.yml`: قاعدة بيانات PostgreSQL + خدمة API جاهزة للتعديل.
- `github-actions-ci.yml`: فحص واختبار وبناء تلقائي على كل تعديل.

## إزاي تستخدمهم

1. انسخ `docker-compose.yml` في جذر مشروعك وعدّل أسماء الخدمات.
2. انسخ `github-actions-ci.yml` إلى `.github/workflows/ci.yml` في مشروعك.
3. شغّل `docker compose up -d` للخدمات، و`npm test` أو `pytest` للاختبارات.

## قاعدة

أي خطوة بتتكرر أكتر من مرتين بتتحول لأمر واحد أو ملف. والملف بيتكتب مرة ويتستخدم كل مرة.
