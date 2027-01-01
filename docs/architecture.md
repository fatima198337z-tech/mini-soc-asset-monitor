# Architecture — Mini SOC & Asset Monitor (v1)

## 1. Tech Stack Decision (القرار التقني)
- **Language & Framework:** Python + FastAPI (تحقق تلقائي من المدخلات وتوثيق تفاعلي).
- **Database:** SQLite (ملف محلي خفيف مناسب لـ v1 دون تعقيد تشغيلي).
- **ORM:** SQLAlchemy / SQLModel (ربط الجداول بنماذج برمجية قابلة للصيانة).

## 2. High-Level Data Flow (المخطط المعماري — 3 صناديق)
```mermaid
flowchart LR
    Client["Client / Inputs<br/>(curl, scripts, pytest)"] --> API["REST API<br/>(FastAPI: Validation & Routing)"]
    API --> DB[("Database<br/>(SQLite: assets & alerts)")]
