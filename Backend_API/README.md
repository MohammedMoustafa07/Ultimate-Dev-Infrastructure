# Backend_API، السيرفر وقواعد البيانات

## الأدوات

| الأداة | وظيفتها | الترخيص | اللينك |
|---|---|---|---|
| FastAPI | إطار API ببايثون، سريع وتوثيقه تلقائي | MIT | https://github.com/fastapi/fastapi |
| NestJS | إطار Node.js منظم للمشاريع الكبيرة | MIT | https://github.com/nestjs/nest |
| PostgreSQL | قاعدة بيانات علائقية قوية | PostgreSQL License (شبه MIT) | https://github.com/postgres/postgres |
| SQLite | قاعدة بيانات في ملف واحد، بدون سيرفر | Public Domain | https://github.com/sqlite/sqlite |
| Prisma | ORM مع TypeScript، أنواع آمنة وترحيلات | Apache-2.0 | https://github.com/prisma/prisma |
| SQLAlchemy | ORM لبايثون، مرن وقوي | MIT | https://github.com/sqlalchemy/sqlalchemy |

## إمتى تستخدم إيه

- **FastAPI + SQLAlchemy + PostgreSQL**: الاختيار الافتراضي لأي API جديد.
- **NestJS**: لو الفريق جافاسكريبت وعايز تنظيم شبيه بـAngular.
- **SQLite**: مشروع صغير، أداة داخلية، أو نسخة تجريبية. مش للتحميل العالي.
- **Prisma**: مع TypeScript. **SQLAlchemy**: مع بايثون.

## البدء

```
python -m venv .venv && source .venv/bin/activate
pip install fastapi uvicorn sqlalchemy psycopg[binary]
uvicorn main:app --reload
```

## قاعدة

مفيش كلمة سر أو مفتاح في الكود. كل حاجة من `.env`، والملف ده مش بيترفع.
