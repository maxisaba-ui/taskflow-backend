# Índice de programas — taskflow-backend

> Generado automáticamente el 2026-12-02.
> No editar a mano: se regenera con `~/proyectos/.toolkit/bin/indice taskflow-backend`.

**52 archivos fuente.** ⚠️ 41 sin encabezado documentado.

## (raíz)

### `INSTALAR_TASKFLOW.sh`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `iniciar_sistema.sh`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

## taskflow

### `borrarlo.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `iniciar_local.sh`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

## taskflow/backend

### `job_nocturno.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `main.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `mi_script_borrar.sh`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

## taskflow/backend/app

### `__init__.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `scheduler.py` `v1.0.0`

**Funcional:** Scheduler de tareas automáticas del sistema. v1.0.0: herencia automática de tareas no finalizadas al día hábil siguiente. Se ejecuta a las 23:30 de cada día hábil. También purga el log de auditoría cada 90 días.

**Técnica:** Usa asyncio.create_task para no bloquear el servidor. Se registra en el evento startup de FastAPI. Calcula el próximo día hábil consultando la tabla feriados. R…

## taskflow/backend/app/api

### `__init__.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `auditoria.py` `v1.0.0`

**Funcional:** Endpoints REST para consulta del log de auditoría. Solo accesible para administradores y dueños. GET /auditoria/ con filtros de fecha, tabla y operacion. =============================================================

**Técnica:** JOIN con usuarios para obtener nombre del responsable. Filtros dinámicos por tabla, operacion y rango de fechas. Ordenado por timestamp descendente (más recient…

### `auth.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `clientes.py` `v1.1.1`

**Funcional:** API REST para gestión de clientes del estudio contable. Permite listar, crear, editar, desactivar y reactivar clientes. Incluye validación del CUIT argentino (algoritmo AFIP módulo 11) y endpoints para gestionar servicio…

**Técnica:** Router FastAPI con SQLAlchemy async (psycopg). GET /clientes/ incluye cantidad_servicios (vigentes) por cliente. GET /clientes/{id}/servicios devuelve todos los…

### `notificaciones.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `parametros.py` `v1.1.0`

**Funcional:** API REST para gestión de parámetros del sistema: empresa, feriados, catálogo de tareas y rubros. v1.1.0: catálogo incluye prioridad_default por tarea. HISTORIAL: v1.0.0 - CRUD completo de empresa, feriados, catálogo, rub…

### `reportes.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `seguimiento.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `servicios.py` `v1.1.0`

**Funcional:** API REST para gestión de servicios del estudio contable. Permite crear, editar y eliminar servicios y sus tareas asociadas. Los servicios pueden anidarse (un servicio puede tener servicios hijos). Incluye endpoints para …

**Técnica:** Router FastAPI con SQLAlchemy async sobre PostgreSQL (psycopg). Todas las operaciones de escritura usan db.flush() para integración con el sistema de transaccio…

### `tareas.py` `v1.0.3`

**Funcional:** Lista las tareas del día para el usuario logueado. FIX v1.0.3: los operadores SIEMPRE ven solo SUS tareas, ignorando el parámetro usuario_id si viene en la request. Los supervisores pueden ver las de cualquier operador.

**Técnica:** SQL directo con JOINs para enriquecer nombres. El filtro de usuario se aplica según el perfil: operador → WHERE asignado_a_id = usuario_actual.id (forzado) supe…

### `tareas_complejas.py` `v1.0.2`

**Funcional:** Endpoints REST para el módulo de tareas complejas con etapas. Usa las tablas propias del módulo: tarea_compleja_plantilla_etapas (plantilla del catálogo) tarea_compleja_ejecucion (instancia por tarea asignada) tarea_comp…

**Técnica:** Todos los INSERT/UPDATE usan text() (SQL directo) para evitar el NoReferencedTableError del ORM de SQLAlchemy. Se registra auditoría en cada operación relevante…

### `usuarios.py`

**Funcional:** API REST para gestión de usuarios del sistema. Permite listar, crear, editar perfiles, desactivar y reactivar usuarios. Los usuarios acceden con Google OAuth; aquí se pre-registran sus emails y se les asignan perfiles (o…

**Técnica:** Router FastAPI con SQLAlchemy async (psycopg). Los perfiles se gestionan en la tabla usuario_perfiles (relación N:M). Al editar perfiles se hace baja lógica de …

## taskflow/backend/app/core

### `__init__.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `config.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `database.py`

**Funcional:** Configura la conexión asíncrona a PostgreSQL (Supabase) y provee la dependencia get_db() para inyección en los endpoints de FastAPI. Maneja commit/rollback automático por request.

**Técnica:** Usa SQLAlchemy async con psycopg3 (psycopg, NO asyncpg). El parámetro prepared_statement_cache_size=0 en connect_args resuelve el error "DuplicatePreparedStatem…

## taskflow/backend/app/models

### `__init__.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `cliente.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `tarea.py` `v1.0.1`

**Funcional:** Modelos ORM de Tareas, Pausas y Comentarios.

**Técnica:** Fix v1.0.1: la FK a seguimiento_complejo se define con use_alter=True para que SQLAlchemy no intente resolver la tabla referenciada al construir el metadata. La…

### `usuario.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

## taskflow/backend/app/services

### `__init__.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `auditoria.py` `v1.0.1`

**Funcional:** Servicio de auditoría que registra todos los cambios importantes del sistema en la tabla auditoria_log.

**Técnica:** Fix v1.0.1: la columna ip_address en auditoria_log es de tipo INET en PostgreSQL, pero el ORM la define como String. SQLAlchemy enviaba VARCHAR y PostgreSQL rec…

### `email_service.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

## taskflow/backend/tests

### `__init__.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `test_integracion.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `test_sistema.py`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

## taskflow/frontend

### `borrar.sh`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `borrar2.sh`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `ejecutaYborra.sh`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `postcss.config.js`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `tailwind.config.js`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `vite.config.js`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

## taskflow/frontend/src/api

### `client.js`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

## taskflow/frontend/src/hooks

### `useResponsive.js`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

## taskflow/frontend/src/utils

### `dateHelpers.js`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

## taskflow/scripts

### `01_crear_base_de_datos.sql`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `02_datos_de_prueba.sql`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `03_crear_admin.sql`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `04_fue_vencida.sql`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `04_mantenimiento_nocturno.sql`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `05_migracion_multi_empresa.sql`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `06_email_al_completar.sql`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

## taskflow/widget

### `compilar_widget_linux.sh`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

### `widget.py` `v2.0.0`

> ⚠️ Sin encabezado funcional/técnico. Agregarlo.

---

## Pendientes de documentar

- `INSTALAR_TASKFLOW.sh`
- `iniciar_sistema.sh`
- `taskflow/backend/app/__init__.py`
- `taskflow/backend/app/api/__init__.py`
- `taskflow/backend/app/api/auth.py`
- `taskflow/backend/app/api/notificaciones.py`
- `taskflow/backend/app/api/reportes.py`
- `taskflow/backend/app/api/seguimiento.py`
- `taskflow/backend/app/core/__init__.py`
- `taskflow/backend/app/core/config.py`
- `taskflow/backend/app/models/__init__.py`
- `taskflow/backend/app/models/cliente.py`
- `taskflow/backend/app/models/usuario.py`
- `taskflow/backend/app/services/__init__.py`
- `taskflow/backend/app/services/email_service.py`
- `taskflow/backend/job_nocturno.py`
- `taskflow/backend/main.py`
- `taskflow/backend/mi_script_borrar.sh`
- `taskflow/backend/tests/__init__.py`
- `taskflow/backend/tests/test_integracion.py`
- `taskflow/backend/tests/test_sistema.py`
- `taskflow/borrarlo.py`
- `taskflow/frontend/borrar.sh`
- `taskflow/frontend/borrar2.sh`
- `taskflow/frontend/ejecutaYborra.sh`
- `taskflow/frontend/postcss.config.js`
- `taskflow/frontend/src/api/client.js`
- `taskflow/frontend/src/hooks/useResponsive.js`
- `taskflow/frontend/src/utils/dateHelpers.js`
- `taskflow/frontend/tailwind.config.js`
- `taskflow/frontend/vite.config.js`
- `taskflow/iniciar_local.sh`
- `taskflow/scripts/01_crear_base_de_datos.sql`
- `taskflow/scripts/02_datos_de_prueba.sql`
- `taskflow/scripts/03_crear_admin.sql`
- `taskflow/scripts/04_fue_vencida.sql`
- `taskflow/scripts/04_mantenimiento_nocturno.sql`
- `taskflow/scripts/05_migracion_multi_empresa.sql`
- `taskflow/scripts/06_email_al_completar.sql`
- `taskflow/widget/compilar_widget_linux.sh`
- `taskflow/widget/widget.py`
