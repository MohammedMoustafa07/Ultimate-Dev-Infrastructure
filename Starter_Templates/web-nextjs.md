# قالب: موقع أو لوحة تحكم بـNext.js

## أول أمر

```
npx create-next-app@latest my-app --ts --tailwind --app --eslint --src-dir
cd my-app
npx shadcn@latest init
npm i lucide-react motion
npm run dev
```

## الهيكل

```
src/
  app/
    layout.tsx        # الإطار العام
    page.tsx          # الصفحة الرئيسية
    (dashboard)/      # صفحات لوحة التحكم
      layout.tsx
      page.tsx
  components/
    ui/               # مكونات shadcn
  lib/
    utils.ts
```

## أول تعديل

افتح `src/app/page.tsx` وامسح المحتوى الافتراضي، وابدأ بعنوان واحد وزر واحد. بعدها زوّد قسم واحد في كل مرة.

## قبل النشر

- `npm run build` لازم ينجح بدون أخطاء أنواع.
- أي صورة كبيرة تتضغط.
- أي مفتاح API في `.env.local`، ومش بيترفع.
