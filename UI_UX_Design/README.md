# UI_UX_Design، المكونات والتصميم

## الأدوات

| الأداة | وظيفتها | الترخيص | اللينك |
|---|---|---|---|
| shadcn/ui | مكونات جاهزة بتتنسخ في مشروعك وتتعدل زي ما تحب | MIT | https://github.com/shadcn-ui/ui |
| Radix UI | مكونات أساسية بدون ستايل، مع سهولة وصول صحيحة | MIT | https://github.com/radix-ui/primitives |
| Motion (Framer Motion) | أنيميشن وحركة للواجهة | MIT | https://github.com/motiondivision/motion |
| Lucide Icons | مجموعة أيقونات نظيفة ومتسقة | ISC | https://github.com/lucide-icons/lucide |
| Penpot | تصميم واجهات وتعاون في المتصفح | MPL-2.0 | https://github.com/penpot/penpot |

## إمتى تستخدم إيه

- **shadcn/ui**: أي مشروع React/Next.js. بتنسخ المكوّن وتبقى مالكه.
- **Radix**: لما تحتاج سلوك صح (قوائم، نوافذ، تبويبات) وتصميمك الخاص.
- **Motion**: أي حركة ليها معنى. الحركة بلا سبب بتشتت.
- **Lucide**: الأيقونات الافتراضية لكل المشاريع.
- **Penpot**: تصميم قبل الكود، أو مراجعة واجهة مع حد تاني.

## البدء

```
npx shadcn@latest init
npx shadcn@latest add button card dialog
npm i lucide-react motion
```

## قاعدة

مكوّن واحد بيتكرر في المشروع بيتعمل مرة واحدة في مكان واحد. النسخ واللزق هو اللي بيكسّر الواجهات بعد شهر.
