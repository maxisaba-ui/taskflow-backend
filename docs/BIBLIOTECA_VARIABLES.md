# Biblioteca de variables — taskflow-backend

> Versión: v1.0.1 · Generado por `documentar` el 2026-12-02 · NO editar a mano (se regenera).
> Constantes y variables de módulo/objeto, más los diccionarios de variables escritos en los encabezados.

**Totales:** 57 constantes/variables en 29 archivos · 0 diccionarios de encabezado.


## Módulo `taskflow`

### Paquete `taskflow.backend`

#### `taskflow/backend/job_nocturno.py`

| Nombre | Tipo | Valor |
|---|---|---|
| `DATABASE_URL` | — | os.environ.get('DATABASE_URL', '') |
| `TZ` | — | pytz.timezone('America/Argentina/Buenos_Aires') |

### Paquete `taskflow.backend.app.api`

#### `taskflow/backend/app/api/auth.py`

| Nombre | Tipo | Valor |
|---|---|---|
| `TZ` | — | pytz.timezone(settings.TIMEZONE) |

#### `taskflow/backend/app/api/notificaciones.py`

| Nombre | Tipo | Valor |
|---|---|---|
| `TZ` | — | pytz.timezone(settings.TIMEZONE) |

#### `taskflow/backend/app/api/reportes.py`

| Nombre | Tipo | Valor |
|---|---|---|
| `TZ` | — | pytz.timezone(settings.TIMEZONE) |

#### `taskflow/backend/app/api/seguimiento.py`

| Nombre | Tipo | Valor |
|---|---|---|
| `TZ` | — | pytz.timezone(settings.TIMEZONE) |

#### `taskflow/backend/app/api/tareas.py`

| Nombre | Tipo | Valor |
|---|---|---|
| `TZ` | — | pytz.timezone('America/Argentina/Buenos_Aires') |

#### `taskflow/backend/app/api/tareas_complejas.py`

| Nombre | Tipo | Valor |
|---|---|---|
| `TZ` | — | pytz.timezone('America/Argentina/Buenos_Aires') |

### Paquete `taskflow.backend.app.core`

#### `taskflow/backend/app/core/database.py`

| Nombre | Tipo | Valor |
|---|---|---|
| `DATABASE_URL` | — | (expresión) |

### Paquete `taskflow.backend.app.services`

#### `taskflow/backend/app/services/auditoria.py`

| Nombre | Tipo | Valor |
|---|---|---|
| `TZ_ARG` | — | pytz.timezone('America/Argentina/Buenos_Aires') |

#### `taskflow/backend/app/services/email_service.py`

| Nombre | Tipo | Valor |
|---|---|---|
| `VARIABLES_DISPONIBLES` | — | (expresión) |

### Paquete `taskflow.widget`

#### `taskflow/widget/widget.py`

| Nombre | Tipo | Valor |
|---|---|---|
| `API_BASE_URL` | — | (expresión) |
| `APP_NAME` | — | 'TaskFlow Pro Widget' |
| `VERSION` | — | '2.0.0' |
| `COLORES` | — | (expresión) |
| `PRIO_COLOR` | — | (expresión) |

## Módulo `taskflow/frontend/src/api`

### Paquete `taskflow.frontend.src.api`

#### `taskflow/frontend/src/api/client.js`

| Nombre | Tipo | Valor |
|---|---|---|
| `BASE_URL` | — | (expresión) |

## Módulo `taskflow/frontend/src/components`

### Paquete `taskflow.frontend.src.components`

#### `taskflow/frontend/src/components/Layout.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `MENU` | — | [ |

#### `taskflow/frontend/src/components/TareaCard.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `ESTADO_CONFIG` | — | { |
| `PRIORIDAD_COLOR` | — | { |

### Paquete `taskflow.frontend.src.components.admin`

#### `taskflow/frontend/src/components/admin/GestionFeriados.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `TIPOS` | — | [ |
| `TIPO_COLORES` | — | { |

#### `taskflow/frontend/src/components/admin/GestionRubros.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `COLORES_PRESET` | — | [ |
| `ICONOS_PRESET` | — | (expresión) |

#### `taskflow/frontend/src/components/admin/GestionServicios.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `TIPOS_CAL` | — | [ |
| `REGLAS` | — | [ |
| `REFS` | — | [ |
| `CON_N` | — | (expresión) |
| `CON_REF` | — | ["dias_habiles_despues","dias_habiles_antes"] |
| `REF_CON_VAL` | — | ["dia_corrido","dia_habil"] |
| `MESES` | — | [ |
| `COLORES_RUBRO` | — | { |

#### `taskflow/frontend/src/components/admin/GestionUsuarios.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `PERFILES_DISPONIBLES` | — | (expresión) |
| `PERFIL_LABELS` | — | { |
| `PERFIL_COLORES` | — | { |

### Paquete `taskflow.frontend.src.components.dashboard`

#### `taskflow/frontend/src/components/dashboard/PanelSupervisor.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `COL` | — | { |

### Paquete `taskflow.frontend.src.components.tareas`

#### `taskflow/frontend/src/components/tareas/TarjetaTarea.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `ESTADO_CONFIG` | — | { |
| `PRIO_COLOR` | — | { |

## Módulo `taskflow/frontend/src/pages`

### Paquete `taskflow.frontend.src.pages`

#### `taskflow/frontend/src/pages/Administracion.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `TABS_BASE` | — | [ |
| `TAB_EMPRESAS` | — | (expresión) |

#### `taskflow/frontend/src/pages/Agenda.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `DIAS_SEMANA_7` | — | ["Lun","Mar","Mié","Jue","Vie","Sáb","Dom"] |
| `DIAS_SEMANA_5` | — | ["Lun","Mar","Mié","Jue","Vie"] |
| `MESES` | — | (expresión) |
| `PRIORIDADES` | — | [ |
| `COLOR_ESTADO` | — | { |
| `PRIO_COLOR` | — | { |

#### `taskflow/frontend/src/pages/Clientes.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `PROVINCIAS` | — | [ |

#### `taskflow/frontend/src/pages/Dashboard.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `TODOS` | — | "TODOS" |
| `PRIO_COLOR` | — | (expresión) |
| `ESTADO_COLOR` | — | { |

#### `taskflow/frontend/src/pages/Login.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `GOOGLE_CLIENT_ID` | — | import.meta.env.VITE_GOOGLE_CLIENT_ID |

#### `taskflow/frontend/src/pages/RegistroTrabajo.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `MESES` | — | (expresión) |
| `ESTADO_CFG` | — | { |

#### `taskflow/frontend/src/pages/Reportes.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `MESES` | — | (expresión) |

#### `taskflow/frontend/src/pages/Seguimiento.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `ESTADO_CONFIG` | — | { |
| `PRIO_COLOR` | — | { |

#### `taskflow/frontend/src/pages/SeguimientoComplejo.jsx`

| Nombre | Tipo | Valor |
|---|---|---|
| `ESTADO_ETAPA` | — | { |
