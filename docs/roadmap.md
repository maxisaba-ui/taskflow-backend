# Roadmap — taskflow-backend

Fuente: `taskflow/docs/05_QUE_ESTA_HECHO_Y_QUE_FALTA.md` y el código.

## Hecho
- Base PostgreSQL (21 tablas), scripts 01 a 06, multi-empresa.
- Backend FastAPI: auth con Google + JWT, tareas (iniciar/pausar/reanudar/finalizar), clientes, usuarios, servicios, seguimiento complejo, reportes, parámetros, notificaciones, auditoría.
- Scheduler de herencia diaria y purga de auditoría; job nocturno.
- Frontend React (agenda, administración, dashboard) y widget de escritorio.
- Pruebas automatizadas (`taskflow/backend/tests`).
- Documentación funcional, instalación, manual, DER y glosario.

## En curso
- Documentación profunda y catálogos generados (este trabajo).

## Pendiente
1. Email automático del resumen diario (job programado).
2. Reportes en PDF.
3. UI para configurar servicios y calendarización automática.
4. UI para crear seguimientos complejos manualmente.
5. Notificaciones del sistema operativo en el widget.
6. Corrección manual de hora de inicio por el supervisor.
7. App móvil (no incluida; el .gitignore ya prevé `taskflow-mobile`).
8. Exportar reportes a Excel.
9. Limpieza del repo: archivos `.~lock.*` de LibreOffice versionados, `borrarlo.py`, `mi_script_borrar.sh`.
10. Encabezados de código (Descripción Funcional/Técnica y versión): 54 de 70 archivos sin versión.
