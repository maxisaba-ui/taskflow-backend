# handoff.md — taskflow-backend

> Memoria de sesión: sirve para arrancar una conversación nueva sin la vieja.
> Se actualiza después de cada cambio real. Armado de git log, roadmap y docs (no había conversaciones previas).
> Última actualización: 2026-12-02.

## 1. Objetivo
TaskFlow: sistema de tareas para estudios contables (backend FastAPI + PostgreSQL, frontend React/Vite, widget de escritorio Python/Qt). Etapa actual: documentación profunda y catálogos generados; después, atacar el pendiente funcional de `docs/roadmap.md`.

## 2. Dónde quedamos
- Rama `main`, árbol limpio, 63 commits, tag `v1.1-baseline`. App en v1.0.0 (`frontend/package.json`).
- Hecho: BD PostgreSQL (21 tablas, scripts 01-06, multi-empresa), backend completo (auth Google+JWT, tareas, clientes, reportes, seguimiento complejo, auditoría, scheduler), frontend, widget, manual HTML, tests.
- Alta en el toolkit y documentación profunda terminadas (catálogos, diagramas, roadmap).

## 3. Archivos en uso / claves
- `taskflow/backend/main.py`, `taskflow/backend/app/`, `job_nocturno.py`, tests en `taskflow/backend/tests/` (`test_sistema.py`, `test_integracion.py`).
- `taskflow/frontend/`, `taskflow/widget/`, `taskflow/scripts/` (SQL 01-06), `iniciar_sistema.sh`, `INSTALAR_TASKFLOW.sh`.
- Docs: `taskflow/docs/01..06_*.md`, `docs/roadmap.md`, `docs/BIBLIOTECA_*.md`, `docs/INDICE_PROGRAMAS.md`, `docs/diagramas/`.

## 4. Qué cambió
- `c8fc3a0` grafo: excluir catálogos generados que traban al modelo local.
- `4cd8cdd` alta en el toolkit + documentación profunda.
- `ca04d89` responsive web, guards de seguridad, widget build, mobile Android.
- `0fe7536`/`79c619b` manual de usuario HTML interactivo y flujograma.
- Antes: multi-empresa completo, email automático al cliente, historial con tareas complejas, Registro de Trabajo, fixes de CORS/timezone/widget.

## 5. Qué falló y por qué
- Sin fallas abiertas registradas. Históricos: 500 por UUID en asignar usuario (handler global de excepciones), "Failed to fetch" por import cruzado `tareas.py`/`parametros.py` (eliminado), COOP de Google Sign-In en Vercel.

## 6. Siguiente paso
Del `docs/roadmap.md`: 1º limpieza del repo (`.~lock.*` de LibreOffice, `borrarlo.py`, `mi_script_borrar.sh`); 2º encabezados de código (54 de 70 archivos sin versión); 3º email del resumen diario y reportes PDF/Excel.

## 7. [ACCIÓN MAXI] pendientes (resumen)
- Ninguno bloqueante registrado. Decidir prioridad entre pendientes funcionales (email diario, PDF, app móvil) y la limpieza del repo.
