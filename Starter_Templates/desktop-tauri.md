# قالب: برنامج سطح مكتب بـTauri

## أول أمر

```
npm create tauri-app@latest my-app
cd my-app
npm run tauri dev
```

## الهيكل

```
src/                # الواجهة (HTML/CSS/JS أو React)
src-tauri/
  src/main.rs       # قلب البرنامج بلغة Rust
  tauri.conf.json   # اسم البرنامج والأيقونة والصلاحيات
```

## أول تعديل

غيّر اسم البرنامج والأيقونة في `tauri.conf.json`، وابني نسخة تجريبية بأمر `npm run tauri build`.

## قبل النشر

- الصلاحيات في `tauri.conf.json` تكون أقل ما يمكن.
- البرنامج يتجرب على ويندوز فعلي، مش على المتصفح بس.
- حجم الملف النهائي يتقاس ويتقارن بالتوقّع.
