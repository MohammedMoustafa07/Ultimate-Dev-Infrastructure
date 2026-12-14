# قالب: API بـFastAPI و PostgreSQL

## أول أمر

```
python -m venv .venv && source .venv/bin/activate
pip install fastapi "uvicorn[standard]" sqlalchemy psycopg[binary] pydantic-settings
docker compose up -d db
uvicorn main:app --reload
```

## الهيكل

```
main.py             # تشغيل التطبيق
models.py           # جداول قاعدة البيانات
schemas.py          # أشكال البيانات الداخلة والخارجة
routers/
  items.py          # مسارات القسم
db.py               # الاتصال بقاعدة البيانات
.env                # الأسرار، مش بيترفع
```

## أول تعديل

اعمل جدول واحد ومساريْن: قراءة وإضافة. شغّل `/docs` وشوف التوثيق التلقائي بيتحدّث لوحده.

## قبل النشر

- كل مدخل بيتحقق منه بـPydantic.
- `DATABASE_URL` من البيئة، مش مكتوب في الكود.
- نسخة احتياطية من قاعدة البيانات قبل أي ترحيل.
