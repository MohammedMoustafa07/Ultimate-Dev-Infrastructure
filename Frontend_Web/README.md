# Frontend_Web، واجهات الويب

## الأدوات

| الأداة | وظيفتها | الترخيص | اللينك |
|---|---|---|---|
| Next.js | إطار العمل الأساسي: صفحات، مسارات، صور محسّنة، API جوه المشروع | MIT | https://github.com/vercel/next.js |
| React | مكتبة بناء الواجهة بالمكونات | MIT | https://github.com/facebook/react |
| TypeScript | أنواع ثابتة تمنع أخطاء الأسماء والحقول قبل التشغيل | Apache-2.0 | https://github.com/microsoft/TypeScript |
| Tailwind CSS | تنسيق سريع بأصناف جاهزة جنب العنصر | MIT | https://github.com/tailwindlabs/tailwindcss |
| Vite | سيرفر تطوير سريع لمشاريع React البسيطة | MIT | https://github.com/vitejs/vite |

## إمتى تستخدم إيه

- **Next.js**: أي موقع محتاج سرعة، أو SEO، أو مسارات API.
- **Vite + React**: لوحة تحكم داخلية أو صفحة واحدة مش محتاجة سيرفر.
- **TypeScript**: في أي مشروع فيه أكتر من ملف واحد. مش اختياري.

## البدء

```
npx create-next-app@latest my-app --ts --tailwind --app --eslint
cd my-app && npm run dev
```

## قاعدة

مفيش `any` في TypeScript. لو النوع مش معروف، اكتبه صح بدل ما تسكّت المترجم.
