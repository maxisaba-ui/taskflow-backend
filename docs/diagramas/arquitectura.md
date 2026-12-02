# Arquitectura — taskflow-backend (TaskFlow)

Sistema de tareas para estudios contables. Tres clientes (web, widget de escritorio, y el job nocturno) hablan con un único backend FastAPI sobre PostgreSQL.

```mermaid
flowchart LR
  subgraph Clientes
    WEB["Frontend web\nReact + Vite + Tailwind\n(Vercel)"]
    WID["Widget Windows/Linux\nPython + Qt (widget.py)"]
  end
  subgraph Backend["Backend FastAPI (Railway)"]
    MAIN["main.py\nrouters /api/v1/*"]
    API["app/api\nauth, tareas, clientes, usuarios,\nservicios, seguimiento, reportes,\nparametros, notificaciones, auditoria"]
    SRV["app/services\nauditoria, email_service"]
    SCH["app/scheduler.py\nherencia diaria 23:30 + purga auditoría"]
    CORE["app/core\nconfig, database (SQLAlchemy async)"]
  end
  JOB["job_nocturno.py\n(cron 23:59, asyncpg)"]
  DB[("PostgreSQL\n(Supabase)")]
  GOOGLE["Google OAuth\n(login)"]
  SMTP["SMTP\n(emails)"]

  WEB -->|HTTPS + JWT| MAIN
  WID -->|HTTPS + JWT| MAIN
  MAIN --> API --> SRV
  API --> CORE --> DB
  SCH --> CORE
  JOB --> DB
  WEB -. credencial .-> GOOGLE
  API -->|valida token| GOOGLE
  SRV --> SMTP
```

## Capas del backend

| Capa | Carpeta | Rol |
|---|---|---|
| Entrada | `taskflow/backend/main.py` | Crea la app, CORS, monta los routers y arranca el scheduler |
| API | `taskflow/backend/app/api/` | Endpoints por dominio (11 módulos) |
| Servicios | `taskflow/backend/app/services/` | Auditoría y envío de email |
| Modelos | `taskflow/backend/app/models/` | SQLAlchemy: cliente, tarea, usuario |
| Núcleo | `taskflow/backend/app/core/` | Configuración (variables de entorno) y sesión de base |
| Tareas programadas | `app/scheduler.py`, `job_nocturno.py` | Herencia de tareas, vencidas, purga, sesiones |
