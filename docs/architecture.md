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
## 3. Core Entities (الكيانات الأساسية)
### Asset (الأصل / الجهاز)
- `id`: معرّف فريد للجهاز.
- `name`: اسم الجهاز (مثال: `core-router-01`).
- `ip_address`: عنوان الـ IP (مثال: `192.168.1.1`).
- `asset_type`: نوع الجهاز (`router`, `server`, `workstation`).
- `status`: حالة الجهاز (`active`, `inactive`).
- `last_seen`: تاريخ ووقت آخر فحص.

### Alert (التنبيه)
- `id`: معرّف فريد للتنبيه.
- `asset_id`: رقم الجهاز المرتبط بالتنبيه.
- `severity`: مستوى الخطورة (`low`, `medium`, `high`, `critical`).
- `source`: مصدر التنبيه (`manual` أو `sensor`).
- `status`: حالة التنبيه (`open`, `ack`, `closed`).
- `occurred_at`: وقت وقوع الحدث.
- `message`: وصف مختصر للتنبيه.

## 4. Scope & Boundaries (نطاق النسخة الأولى v1)
- مخصص للشبكات الداخلية والمختبرات التعليمية فقط.
- لا يقوم بجمع حزم الشبكة (Packet Sniffing) تلقائياً في v1.
