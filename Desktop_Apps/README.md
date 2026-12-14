# Desktop_Apps، برامج سطح المكتب

## الأدوات

| الأداة | وظيفتها | الترخيص | اللينك |
|---|---|---|---|
| Tauri | برنامج سطح مكتب بحجم صغير جدًا، الواجهة ويب والقلب Rust | Apache-2.0 | https://github.com/tauri-apps/tauri |
| Electron | برنامج سطح مكتب بجافاسكريبت، نظام إضافات أوسع | MIT | https://github.com/electron/electron |
| PySide6 (Qt for Python) | واجهات سطح مكتب ببايثون | LGPL-3.0 | https://github.com/pyside/pyside-setup |

## إمتى تستخدم إيه

- **Tauri**: برنامج للعميل، عايز حجم صغير وسرعة وذاكرة أقل.
- **Electron**: محتاج إضافات أو مكتبات Node.js مش متاحة في Tauri.
- **PySide6**: نظام إداري ببايثون، أو أداة داخلية بتتعامل مع ملفات وقواعد بيانات.

## البدء

Tauri:
```
npm create tauri-app@latest
```
PySide6:
```
pip install PySide6
python -c "from PySide6.QtWidgets import QApplication,QLabel; a=QApplication([]); QLabel('تمام').show(); a.exec()"
```

## قاعدة

حجم الملف النهائي جزء من التصميم. Tauri بيطلع ميغابايتات، Electron بيطلع مئات. اختار على أساس الاستخدام الحقيقي.
