# Biblioteca de funciones — taskflow-backend

> Versión: v1.0.1 · Generado por `documentar` el 2026-12-02 · NO editar a mano (se regenera).
> Funciones y métodos no privados con su descripción funcional y técnica (de los KDoc/docstrings). Los archivos de prueba no se listan.

**Totales:** 67 archivos de código (3 de prueba omitidos) · 268 funciones · 161 con descripción (60 %).

## Índice por paquete

| Módulo | Paquete | Archivos | Funciones |
|---|---|---:|---:|
| taskflow | `taskflow` | 1 | 0 |
| taskflow | `taskflow.backend` | 2 | 5 |
| taskflow | `taskflow.backend.app` | 2 | 1 |
| taskflow | `taskflow.backend.app.api` | 12 | 112 |
| taskflow | `taskflow.backend.app.core` | 3 | 1 |
| taskflow | `taskflow.backend.app.models` | 4 | 0 |
| taskflow | `taskflow.backend.app.services` | 3 | 3 |
| taskflow | `taskflow.frontend` | 7 | 4 |
| taskflow | `taskflow.widget` | 1 | 24 |
| taskflow/frontend/src | `taskflow.frontend.src` | 2 | 2 |
| taskflow/frontend/src/api | `taskflow.frontend.src.api` | 1 | 8 |
| taskflow/frontend/src/components | `taskflow.frontend.src.components` | 3 | 4 |
| taskflow/frontend/src/components | `taskflow.frontend.src.components.admin` | 7 | 19 |
| taskflow/frontend/src/components | `taskflow.frontend.src.components.dashboard` | 3 | 4 |
| taskflow/frontend/src/components | `taskflow.frontend.src.components.tareas` | 1 | 4 |
| taskflow/frontend/src/context | `taskflow.frontend.src.context` | 1 | 1 |
| taskflow/frontend/src/hooks | `taskflow.frontend.src.hooks` | 2 | 3 |
| taskflow/frontend/src/pages | `taskflow.frontend.src.pages` | 10 | 65 |
| taskflow/frontend/src/utils | `taskflow.frontend.src.utils` | 2 | 8 |

## Módulo `taskflow`

### Paquete `taskflow.backend`

#### `taskflow/backend/job_nocturno.py`

_TaskFlow Pro — Job nocturno automático_

- `async def ejecutar_mantenimiento()` — _(sin descripción)_

#### `taskflow/backend/main.py`

- `async def unhandled_exception_handler(request: Request, exc: Exception)` — Captura excepciones no manejadas y devuelve un JSON 500 que pasa por CORSMiddleware, garantizando que el header Access-Control-Allow-Origin esté presente en respuestas de error.
- `async def startup()` — _(sin descripción)_
- `async def root()` — _(sin descripción)_
- `async def health()` — _(sin descripción)_

### Paquete `taskflow.backend.app`

#### `taskflow/backend/app/scheduler.py` (v1.0.0)

_Archivo: scheduler.py_

- `async def iniciar_scheduler()` — Inicia los loops del scheduler como tareas de asyncio en background. Llamar desde el evento startup de FastAPI en main.py.

### Paquete `taskflow.backend.app.api`

#### `taskflow/backend/app/api/auditoria.py` (v1.0.0)

_Archivo: auditoria_endpoints.py_

- `async def listar_auditoria(desde: date=Query(default=None), hasta: date=Query(default=None), tabla: Optional[str]=Query(default=None), operacion: Optional[str]=Query(def…` — DESCRIPCION FUNCIONAL: Lista el log de auditoría con filtros opcionales. Solo accesible para administradores y dueños. DESCRIPCION TECNICA: JOIN con usuarios para obtener nombre del responsable. Filtros dinámicos por tabla, operacion y rango de fechas. Ordenado por timestamp descendente (más reciente primero).

#### `taskflow/backend/app/api/auth.py`

_Autenticación con Google OAuth 2.0 + JWT interno_

- `def crear_jwt(usuario_id: str, empresa_id: str=None) -> str` — Crea un token JWT para el usuario. Incluye empresa_id para el filtrado multi-empresa en todos los endpoints.
- `async def obtener_usuario_actual(credentials: HTTPAuthorizationCredentials=Depends(security), db: AsyncSession=Depends(get_db)) -> Usuario` — Dependency: verifica el JWT y devuelve el usuario actual. Se usa en todos los endpoints protegidos.
- `async def login_con_google(request: GoogleTokenRequest, db: AsyncSession=Depends(get_db))` — 1. Recibe el token de Google desde el frontend 2. Verifica que sea válido con Google 3. Verifica que el email esté en la lista blanca del sistema 4. Devuelve un JWT propio del sistema
- `async def logout(credentials: HTTPAuthorizationCredentials=Depends(security), db: AsyncSession=Depends(get_db))` — Cierra la sesión invalidando el token
- `async def mi_perfil(credentials: HTTPAuthorizationCredentials=Depends(security), usuario: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Devuelve los datos completos del usuario autenticado, incluyendo perfiles activos. Se llama al recargar la app para restaurar el estado de sesion sin hacer login de nuevo. DESCRIPCION TECNICA: JOIN entre usuario_perfiles y perfiles para obtener los codigos de perfil activos. Sin esto, el frontend pierde los perfiles al recargar y el sistema de roles falla.
- `async def mis_empresas(usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Lista las empresas a las que pertenece el usuario autenticado. El frontend usa esto para mostrar el selector de empresa.
- `async def seleccionar_empresa(datos: SeleccionarEmpresaRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Cambia la empresa activa del usuario generando un nuevo JWT con el empresa_id seleccionado. El frontend reemplaza el token en localStorage y recarga los datos con la nueva empresa. DESCRIPCION TECNICA: Verifica pertenencia en usuario_empresas antes de generar el token.
- `async def obtener_empresa_id(credentials: HTTPAuthorizationCredentials=Depends(security)) -> str` — DESCRIPCION FUNCIONAL: Extrae el empresa_id del JWT del usuario autenticado. Se usa como dependencia en todos los endpoints que necesitan filtrar datos por empresa. DESCRIPCION TECNICA: Decodifica el token JWT y retorna empresa_id. Si no tiene empresa_id (token viejo), retorna None.

#### `taskflow/backend/app/api/clientes.py` (v1.1.1)

_Archivo: clientes.py_

- `def validar_cuit(cuit: str) -> bool` — DESCRIPCIÓN FUNCIONAL: Valida CUIT argentino con algoritmo AFIP módulo 11. DESCRIPCIÓN TÉCNICA: Pesos [5,4,3,2,7,6,5,4,3,2]. Retorna True si válido.
- `async def listar_clientes(activo: bool=Query(default=True), busqueda: Optional[str]=Query(default=None), db: AsyncSession=Depends(get_db), usuario_actual: Usuario=Depend…` — DESCRIPCIÓN FUNCIONAL: Lista clientes con filtro opcional de texto libre. Incluye cantidad_servicios: servicios vigentes de cada cliente (activo=TRUE y fecha_fin nula o futura). DESCRIPCIÓN TÉCNICA: Subquery con COUNT para servicios vigentes. LEFT JOIN para que clientes sin servicios muestren 0.
- `async def obtener_cliente(cliente_id: str, db: AsyncSession=Depends(get_db), usuario_actual: Usuario=Depends(obtener_usuario_actual))` — Retorna todos los datos de un cliente específico.
- `async def crear_cliente(datos: ClienteCrear, db: AsyncSession=Depends(get_db), usuario_actual: Usuario=Depends(obtener_usuario_actual), empresa_id: str=Depends(obtener_e…` — Crea un nuevo cliente. Valida CUIT y unicidad si se proporcionó.
- `async def editar_cliente(cliente_id: str, datos: ClienteCrear, db: AsyncSession=Depends(get_db), usuario_actual: Usuario=Depends(obtener_usuario_actual))` — Edita datos del cliente. Valida CUIT y unicidad excluyendo el propio.
- `async def desactivar_cliente(cliente_id: str, db: AsyncSession=Depends(get_db), usuario_actual: Usuario=Depends(obtener_usuario_actual))` — Baja lógica de un cliente (activo=FALSE).
- `async def reactivar_cliente(cliente_id: str, db: AsyncSession=Depends(get_db), usuario_actual: Usuario=Depends(obtener_usuario_actual))` — Reactiva un cliente desactivado.
- `async def servicios_del_cliente(cliente_id: str, db: AsyncSession=Depends(get_db), usuario_actual: Usuario=Depends(obtener_usuario_actual))` — DESCRIPCIÓN FUNCIONAL: Lista todos los servicios de un cliente (activos e inactivos por fecha_fin). Calcula el campo 'vigente' server-side: activo=TRUE y fecha_fin nula o futura. DESCRIPCIÓN TÉCNICA: Incluye fecha_fin y notas de la asignación. El frontend usa 'vigente' para distinguir servicios activos de los dados de baja por fecha.
- `async def asignar_servicio(cliente_id: str, datos: ClienteServicioAsignar, db: AsyncSession=Depends(get_db), usuario_actual: Usuario=Depends(obtener_usuario_actual))` — DESCRIPCIÓN FUNCIONAL: Asigna un servicio al cliente con fecha_inicio, fecha_fin y notas opcionales. Si existía una asignación inactiva, la reactiva actualizando las fechas. DESCRIPCIÓN TÉCNICA: ON CONFLICT via lógica Python: busca existente activo o inactivo antes de insertar.
- `async def actualizar_servicio_asignado(cliente_id: str, servicio_id: str, datos: ClienteServicioBaja, db: AsyncSession=Depends(get_db), usuario_actual: Usuario=Depends(o…` — DESCRIPCIÓN FUNCIONAL: Actualiza la fecha_fin y notas de la asignación de un servicio a un cliente. Si fecha_fin tiene valor → el servicio queda dado de baja a esa fecha. Si fecha_fin es None → se limpia la fecha de baja (servicio queda vigente). DESCRIPCIÓN TÉCNICA: UPDATE directo en cliente_servicios filtrando por cliente_id y servicio_id.
- `async def quitar_servicio(cliente_id: str, servicio_id: str, db: AsyncSession=Depends(get_db), usuario_actual: Usuario=Depends(obtener_usuario_actual))` — DESCRIPCIÓN FUNCIONAL: Elimina la asignación del servicio al cliente (baja lógica). DESCRIPCIÓN TÉCNICA: UPDATE activo=FALSE. Diferente de fecha_fin: esto desvincula definitivamente; fecha_fin solo marca el período de vigencia.

#### `taskflow/backend/app/api/notificaciones.py`

_API de Notificaciones_

- `async def listar_notificaciones(solo_no_leidas: bool=Query(default=False), limite: int=Query(default=20, le=100), usuario_actual: Usuario=Depends(obtener_usuario_actual)…` — Lista las notificaciones del usuario actual
- `async def contar_no_leidas(usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Cuenta rápida de notificaciones sin leer (para el badge del ícono)
- `async def marcar_leida(notificacion_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Marca una notificación como leída
- `async def marcar_todas_leidas(usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Marca todas las notificaciones del usuario como leídas
- `async def generar_alertas_diarias(usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Genera notificaciones para el día: - Tareas heredadas (venían de ayer sin completar) - Tareas que vencen hoy - Etapas de seguimiento que vencen hoy Solo administradores/supervisores pueden ejecutar esto manualmente. Normalmente se ejecuta por el job nocturno automático.

#### `taskflow/backend/app/api/parametros.py` (v1.1.0)

_Archivo: parametros.py_

- `async def obtener_empresa(empresa_id_override: Optional[str]=Query(default=None), usuario_actual: Usuario=Depends(obtener_usuario_actual), empresa_id: str=Depends(obtene…` — _(sin descripción)_
- `async def actualizar_empresa(datos: EmpresaActualizar, empresa_id_override: Optional[str]=Query(default=None), usuario_actual: Usuario=Depends(obtener_usuario_actual), e…` — _(sin descripción)_
- `async def listar_empresas(usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Lista todas las empresas. Solo admin/dueño.
- `async def crear_empresa(datos: EmpresaCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Crea una nueva empresa y asigna al usuario actual como admin.
- `async def usuarios_de_empresa(empresa_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Lista los usuarios asignados a una empresa.
- `async def asignar_usuario_empresa(empresa_id: str, usuario_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Asigna un usuario a una empresa (upsert explícito).
- `async def quitar_usuario_empresa(empresa_id: str, usuario_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Quita un usuario de una empresa (baja lógica).
- `async def listar_feriados(anio: Optional[int]=Query(default=None), usuario_actual: Usuario=Depends(obtener_usuario_actual), empresa_id: str=Depends(obtener_empresa_id), …` — _(sin descripción)_
- `async def crear_feriado(datos: FeriadoCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — _(sin descripción)_
- `async def duplicar_anio_feriados(datos: FeriadoDuplicarAnio, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Copia todos los feriados del año origen al año destino. Ajusta fechas (mismo dia/mes, año distinto). Maneja 29/Feb. No pisa feriados ya existentes en el año destino.
- `async def editar_feriado(feriado_id: str, datos: FeriadoCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — _(sin descripción)_
- `async def eliminar_feriado(feriado_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — _(sin descripción)_
- `async def listar_catalogo(activo: bool=Query(default=True), usuario_actual: Usuario=Depends(obtener_usuario_actual), empresa_id: str=Depends(obtener_empresa_id), db: Asy…` — Lista tareas del catálogo con prioridad_default incluida.
- `async def crear_tarea_catalogo(datos: CatalogoTareaCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — _(sin descripción)_
- `async def editar_tarea_catalogo(tarea_id: str, datos: CatalogoTareaCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — _(sin descripción)_
- `async def desactivar_tarea_catalogo(tarea_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — _(sin descripción)_
- `async def listar_rubros(usuario_actual: Usuario=Depends(obtener_usuario_actual), empresa_id: str=Depends(obtener_empresa_id), db: AsyncSession=Depends(get_db))` — _(sin descripción)_
- `async def es_dia_habil(fecha: date=Query(...), usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — _(sin descripción)_
- `async def crear_rubro(datos: RubroCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Crea un nuevo rubro para categorizar tareas del catálogo. Pueden crearlo: administrador, dueño y supervisor. El código debe ser único (case-insensitive). Preparado para multi-empresa: agregar empresa_id al INSERT cuando se implemente el Bloque B. DESCRIPCION TECNICA: INSERT con text() para evitar NoReferencedTableError del ORM. Verifica unicidad del código antes de insertar.
- `async def actualizar_rubro(rubro_id: str, datos: RubroCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Actualiza los datos de un rubro existente. Verifica unicidad del código excluyendo el rubro actual.
- `async def desactivar_rubro(rubro_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Baja lógica de un rubro (activo = FALSE). Solo puede desactivarse si no tiene tareas activas asociadas. Administradores y dueños únicamente (no supervisores).
- `async def subir_logo_empresa(archivo: UploadFile=File(...), empresa_id_override: Optional[str]=Query(default=None), usuario_actual: Usuario=Depends(obtener_usuario_actua…` — Sube el logo de la empresa a Supabase Storage.

#### `taskflow/backend/app/api/reportes.py`

_API de Reportes — Métricas diarias, mensuales, por cliente y por tarea_

- `async def reporte_diario(usuario_id: str, fecha: Optional[date]=Query(default=None), usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(ge…` — Reporte diario de un operador: - Hora de inicio/fin de jornada - Horas en tareas vs. sin tareas - Brecha más larga sin tareas - Listado completo de tareas
- `async def reporte_mensual(usuario_id: str, anio: int=Query(default=None), mes: int=Query(default=None, ge=1, le=12), usuario_actual: Usuario=Depends(obtener_usuario_actu…` — Reporte mensual de un operador
- `async def reporte_por_cliente(anio: int=Query(default=None), mes: int=Query(default=None, ge=1, le=12), cliente_id: Optional[str]=Query(default=None), usuario_actual: Us…` — Tiempo dedicado por cliente, desglosado por rubro
- `async def reporte_por_rubro(anio: int=Query(default=None), mes: int=Query(default=None, ge=1, le=12), usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncS…` — Tiempo dedicado por tipo de tarea (rubro), sin importar el cliente
- `async def reporte_comparativo(anio: int=Query(default=None), mes: int=Query(default=None, ge=1, le=12), usuario_actual: Usuario=Depends(obtener_usuario_actual), db: Asyn…` — Comparativo de rendimiento entre operadores del mes
- `async def registro_trabajo(anio: int=Query(...), mes: int=Query(..., ge=1, le=12), cliente_ids: Optional[str]=Query(default=None, description='IDs separados por coma'), …` — Retorna todas las tareas ejecutadas en el mes indicado para la empresa del usuario autenticado. Opcionalmente filtra por cliente(s) y/o tarea(s) del catálogo. Para tareas complejas incluye el detalle de sus etapas.

#### `taskflow/backend/app/api/seguimiento.py`

_API de Seguimiento Complejo_

- `async def listar_seguimientos(periodo: Optional[str]=Query(default=None, description='Formato: YYYY-MM'), cliente_id: Optional[str]=Query(default=None), solo_alertas: bo…` — Lista seguimientos complejos con sus etapas. Calcula automáticamente el estado semáforo de cada uno.
- `async def crear_seguimiento(datos: SeguimientoCrear, etapas: List[EtapaCrear], usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Crea un nuevo seguimiento complejo con sus etapas
- `async def completar_etapa(seguimiento_id: str, etapa_id: str, datos: CompletarEtapaRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Dep…` — Marca una etapa como completada. Determina si fue a tiempo o tarde comparando con la fecha límite.
- `async def alertas_hoy(usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Devuelve todas las etapas que vencen hoy o están vencidas. Se usa para el panel de alertas en el Dashboard.

#### `taskflow/backend/app/api/servicios.py` (v1.1.0)

_Archivo: servicios.py_

- `async def listar_servicios(activo: bool=Query(default=True), usuario_actual: Usuario=Depends(obtener_usuario_actual), empresa_id: str=Depends(obtener_empresa_id), db: As…` — DESCRIPCIÓN FUNCIONAL: Lista todos los servicios del sistema con su información básica, incluyendo el nombre del servicio padre (si lo tiene) y la cantidad de tareas activas asociadas. DESCRIPCIÓN TÉCNICA: JOIN con tabla servicios (auto-join para padre) y servicio_tareas. GROUP BY para contar tareas. NULLS FIRST en ORDER BY agrupa primero los servicios raíz (sin padre).
- `async def crear_servicio(datos: ServicioCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), empresa_id: str=Depends(obtener_empresa_id), db: AsyncSession=Dep…` — DESCRIPCIÓN FUNCIONAL: Crea un nuevo servicio. El código debe ser único en el sistema. Puede ser raíz o sub-servicio de un padre existente. DESCRIPCIÓN TÉCNICA: Verifica unicidad de código y existencia del padre antes de insertar. Genera UUID nuevo para el registro. Retorna el ID creado.
- `async def editar_servicio(servicio_id: str, datos: ServicioCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCIÓN FUNCIONAL: Edita nombre, descripción y padre de un servicio existente. El código no se puede cambiar una vez creado (es el identificador natural). DESCRIPCIÓN TÉCNICA: Verifica existencia antes de actualizar. No modifica el campo codigo.
- `async def eliminar_servicio(servicio_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCIÓN FUNCIONAL: Desactiva un servicio (baja lógica, no elimina físicamente). Verifica que no tenga tareas activas pendientes asignadas antes de desactivar. El registro queda en BD con activo=FALSE para auditoría histórica. DESCRIPCIÓN TÉCNICA: Guard de rol: solo supervisores y administradores. Valida tareas activas (backlog ítem 4) antes de desactivar.
- `async def subservicios_del_servicio(servicio_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCIÓN FUNCIONAL: Retorna todos los sub-servicios directos (hijos de primer nivel) de un servicio padre. Para cada hijo muestra: id, código, nombre, descripción y cantidad de tareas activas propias. Se usa en el panel de tareas del padre para mostrar la jerarquía. DESCRIPCIÓN TÉCNICA: Filtra por servicio_padre_id = servicio_id. LEFT JOIN con servicio_tareas para contar las tareas de cada hijo. Solo sub-servicios activos. El front-end renderiza estos ítems como tarjetas especiales (no son tareas, son sub-servicios).
- `async def tareas_del_servicio(servicio_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCIÓN FUNCIONAL: Lista todas las tareas del catálogo asignadas a un servicio, con su parametría de calendarización completa: tipo, regla, valor N, referencia, duración estimada y obligatoriedad. DESCRIPCIÓN TÉCNICA: JOIN con catalogo_tareas y rubros_tarea. Solo registros activos en servicio_tareas. Ordenado por campo orden y luego por nombre.
- `async def agregar_tarea_servicio(servicio_id: str, datos: TareaServicioCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCIÓN FUNCIONAL: Agrega una tarea del catálogo a un servicio con su parametría de calendarización. Valida que el servicio y la tarea existan y que la tarea no esté ya asociada al servicio. DESCRIPCIÓN TÉCNICA: Verifica existencia en tres pasos: servicio, tarea del catálogo y duplicados. Genera UUID nuevo para la relación servicio-tarea.
- `async def editar_tarea_servicio(st_id: str, datos: TareaServicioCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCIÓN FUNCIONAL: Edita la parametría de calendarización de una tarea ya asignada a un servicio: tipo, regla, valores N y de referencia, obligatoriedad, orden y duración estimada. DESCRIPCIÓN TÉCNICA: No cambia qué tarea del catálogo es; solo actualiza los metadatos de la relación servicio_tareas. Verifica existencia antes de actualizar.
- `async def quitar_tarea_servicio(st_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCIÓN FUNCIONAL: Desvincula una tarea de un servicio mediante baja lógica. El registro queda en BD con activo=FALSE para historial. DESCRIPCIÓN TÉCNICA: Simple UPDATE del flag activo. Verifica existencia (sin filtro de activo) para poder informar si el ID es inválido.
- `async def servicios_de_cliente(cliente_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCIÓN FUNCIONAL: Lista los servicios contratados por un cliente específico, incluyendo la fecha de inicio del contrato y el estado activo. DESCRIPCIÓN TÉCNICA: JOIN entre cliente_servicios y servicios. Ordenado por nombre de servicio. Se usa en la pantalla de ABM clientes-servicios.

#### `taskflow/backend/app/api/tareas.py`

_API de Tareas — Módulo central del sistema_

- `async def listar_tareas(fecha: Optional[date]=Query(default=None), usuario_id: Optional[str]=Query(default=None), estado: Optional[str]=Query(default=None), usuario_actu…` — DESCRIPCION FUNCIONAL: Lista las tareas del día para el usuario logueado. FIX v1.0.3: los operadores SIEMPRE ven solo SUS tareas, ignorando el parámetro usuario_id si viene en la request. Los supervisores pueden ver las de cualquier operador. DESCRIPCION TECNICA: SQL directo con JOINs para enriquecer nombres. El filtro de usuario se aplica según el perfil: - operador → WHERE asignado_a_id = usuario_actual.id (forzado) - supervisor/admin → puede filtrar por usuario_id o ver todos
- `async def crear_tarea(datos: TareaCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), empresa_id: str=Depends(obtener_empresa_id), db: AsyncSession=Depends(g…` — DESCRIPCION FUNCIONAL: Crea una nueva tarea en el calendario. Valida permisos: operadores solo pueden crear para si mismos, supervisores pueden asignar a otros. DESCRIPCION TECNICA: FIX v1.0.2: usa INSERT con text() en lugar de ORM (db.add) para evitar NoReferencedTableError causado por tablas sin modelo ORM registrado en el metadata de SQLAlchemy (catalogo_tareas, rubros_tarea, servicios, clientes, etc). Genera UUID nuevo en Python. Retorna el dict de la tarea creada.
- `async def tareas_para_widget(fecha: Optional[date]=Query(default=None), usuario_actual: Usuario=Depends(obtener_usuario_actual), empresa_id: str=Depends(obtener_empresa_…` — DESCRIPCION FUNCIONAL: Endpoint para el widget Windows. Tareas simples: igual que listar_tareas. Tareas complejas: devuelve cada etapa asignada al usuario como un ítem independiente con contexto de la tarea global.
- `async def tareas_para_jornada(fecha: Optional[date]=Query(default=None), usuario_id: Optional[str]=Query(default=None, description='ID de usuario a consultar (solo super…` — DESCRIPCION FUNCIONAL: Endpoint para Mi Jornada en browser y widget Windows. Incluye TODAS las etapas (completadas con actividad). Agrega nombre del validador para etapas en validacion_pendiente. v1.1.0: acepta usuario_id para que supervisores vean la jornada de un operador específico o la propia.
- `async def historial_tareas(fecha_desde: Optional[date]=Query(default=None), fecha_hasta: Optional[date]=Query(default=None), usuario_id: Optional[str]=Query(default=None…` — DESCRIPCION FUNCIONAL: Retorna tareas de un rango de fechas con filtros opcionales. Operadores solo ven sus propias tareas. Supervisores pueden ver cualquier operador o todos. DESCRIPCION TECNICA: SQL directo con JOINs para nombres enriquecidos. Limita a 500 resultados para evitar sobrecarga. Ordenado por fecha_planificada DESC.
- `async def obtener_tarea(tarea_id: UUID4, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Obtiene el detalle de una tarea
- `async def iniciar_tarea(tarea_id: UUID4, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: PLAY — inicia una tarea pendiente. DESCRIPCION TECNICA: FIX v1.0.1 — UPDATE con text() para evitar NoReferencedTableError del ORM en el flush.
- `async def pausar_tarea(tarea_id: UUID4, datos: PausarTareaRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: PAUSA — pausa una tarea en curso. DESCRIPCION TECNICA: FIX v1.0.1 — INSERT de pausa y UPDATE de estado con text() para evitar NoReferencedTableError.
- `async def reanudar_tarea(tarea_id: UUID4, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: PLAY desde PAUSA — reanuda una tarea. DESCRIPCION TECNICA: FIX v1.0.1 — cierra la pausa activa y actualiza estado con text() para evitar NoReferencedTableError.
- `async def finalizar_tarea(tarea_id: UUID4, datos: FinalizarTareaRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: STOP — finaliza una tarea y calcula el tiempo total trabajado. REGLA: una tarea pausada NO puede finalizarse directamente. Debe reanudarse primero (para registrar el cierre de pausa) y luego finalizarse. Esto garantiza que el tiempo de pausa se contabilice correctamente. DESCRIPCION TECNICA: FIX v1.0.4: agrega validacion explícita de estado 'pausada'. Solo acepta estado 'en_curso' para finalizar. Todos los UPDATE usan text() para evitar NoReferencedTableError.
- `async def actualizar_tarea(tarea_id: UUID4, datos: TareaActualizar, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Actualiza datos de una tarea (con validación de permisos)
- `async def eliminar_tarea(tarea_id: UUID4, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Elimina logicamente una tarea (activa = FALSE). Operadores solo pueden eliminar sus propias tareas que ellos mismos crearon y que esten en estado pendiente. DESCRIPCION TECNICA: FIX v1.0.4: usa UPDATE con text() para evitar NoReferencedTableError del ORM al hacer flush.
- `async def obtener_pausas_tarea(tarea_id: UUID4, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Lista todas las pausas de una tarea
- `async def agregar_comentario(tarea_id: UUID4, datos: ComentarioRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Agrega un comentario a una tarea
- `async def heredar_tareas(fecha: date=Query(default=None), usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Hereda las tareas incompletas al siguiente día hábil. Solo admins/dueños pueden ejecutar esto manualmente. Normalmente se ejecuta automáticamente por un job nocturno.
- `async def agenda_mes(anio: int=Query(..., description='Año del mes a consultar'), mes: int=Query(..., description='Mes (1-12)'), usuario_id: Optional[str]=Query(default=…` — DESCRIPCION FUNCIONAL: Retorna todas las tareas del mes indicado agrupadas por dia. Incluye nombre del operador, cliente, servicio y tarea del catalogo. Los supervisores pueden ver todos los operadores o filtrar por uno. Los operadores solo ven sus propias tareas. DESCRIPCION TECNICA: JOIN con usuarios, clientes, servicios y catalogo_tareas. Agrupa el resultado en un dict {fecha_iso: [tareas]} para que el frontend arme la grilla del calendario directamente.
- `async def agenda_sugerencias(anio: int=Query(...), mes: int=Query(...), cliente_id: Optional[str]=Query(default=None), usuario_actual: Usuario=Depends(obtener_usuario_ac…` — DESCRIPCION FUNCIONAL: Calcula las tareas que deberian generarse en el mes indicado segun las reglas de calendarizacion de los servicios activos. FIX v1.0.1: excluye las sugerencias que ya tienen una tarea creada en la BD para el mismo cliente + catalogo_tarea en el mismo mes. Evita duplicados en la asignacion masiva. DESCRIPCION TECNICA: 1. Carga dias habiles del mes (excluye fines de semana y feriados). 2. Carga servicios activos con sus reglas de calendarizacion. 3. Aplica cada regla para calcular la fecha sugerida. 4. Consulta tareas ya existentes en la BD para ese mes agrupadas por (cliente_id, catalogo_tarea_id). 5. Filtra las sugerencias cuya combinacion ya existe.
- `async def cambiar_prioridad(tarea_id: UUID4, datos: CambiarPrioridadRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Cambia la prioridad de una tarea pendiente o pausada. Solo supervisores y dueños pueden cambiar la prioridad. Operadores no pueden modificar la prioridad de sus tareas. Se registra en auditoria el valor anterior y el nuevo. DESCRIPCION TECNICA: Valida que la tarea sea pendiente o pausada (no en_curso, no completada, no vencida). Registra el cambio en auditoria_log con valor_anterior y nuevo.
- `async def heredar_dia(fecha: Optional[date]=Query(default=None, description='Fecha a heredar (default: hoy)'), fecha_destino: Optional[date]=Query(default=None, descript…` — DESCRIPCION FUNCIONAL: Hereda las tareas no finalizadas de una fecha al siguiente dia habil. Las tareas pendientes y pausadas se copian al dia siguiente con estado 'pendiente' y marca es_heredada=TRUE. Las tareas pausadas se heredan como pendientes (sin inicio_real). Las tareas completadas y vencidas no se heredan. Solo supervisores, dueños y administradores pueden ejecutar esto. DESCRIPCION TECNICA: Calcula el siguiente dia habil consultando los feriados de la BD. Crea nuevas filas en tareas con heredada_de_id apuntando al original. No modifica las tareas originales. Evita duplicar: verifica que no exista ya una tarea heredada del mismo origen para ese dia destino.

#### `taskflow/backend/app/api/tareas_complejas.py` (v1.0.2)

_Archivo: tareas_complejas.py_

- `async def listar_etapas_plantilla(catalogo_tarea_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Lista los pasos definidos en la plantilla de una tarea compleja. DESCRIPCION TECNICA: JOIN con usuarios para mostrar el nombre del usuario específico.
- `async def crear_etapa_plantilla(catalogo_tarea_id: str, datos: EtapaPlantillaCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get…` — DESCRIPCION FUNCIONAL: Agrega un paso a la plantilla de una tarea compleja. Solo supervisores y admins. DESCRIPCION TECNICA: Verifica que la tarea del catálogo exista y sea compleja. Verifica unicidad de orden para esa tarea.
- `async def editar_etapa_plantilla(etapa_id: str, datos: EtapaPlantillaCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Edita un paso existente de la plantilla.
- `async def eliminar_etapa_plantilla(etapa_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — Baja lógica de un paso de la plantilla.
- `async def instanciar_ejecucion_compleja(tarea_id: str, catalogo_tarea_id: str, asignado_a_id: str, db: AsyncSession) -> Optional[str]` — DESCRIPCION FUNCIONAL: Crea la ejecución y sus etapas cuando se asigna una tarea compleja. Retorna el ejecucion_id creado, o None si la tarea no tiene etapas definidas en la plantilla. DESCRIPCION TECNICA: 1. Carga la plantilla de etapas ordenadas. 2. Resuelve el supervisor del operador. 3. Crea tarea_compleja_ejecucion. 4. Crea una tarea_compleja_etapas por cada paso: - 1ra etapa: estado 'pendiente' - Resto: estado 'bloqueada' (secuencial) 5. Actualiza tareas.seguimiento_complejo_id con el ejecucion_id.
- `async def obtener_etapas_tarea(tarea_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Retorna el seguimiento completo de una tarea compleja: estado general y lista de etapas. Usado por el widget, el dashboard y la pantalla de seguimiento.
- `async def iniciar_etapa(etapa_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: PLAY — inicia una etapa. Solo el asignado puede iniciarla. La etapa debe estar en estado 'pendiente'. No puede haber otra etapa en curso en la misma ejecución.
- `async def pausar_etapa(etapa_id: str, datos: AccionEtapaRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: PAUSA — el motivo es obligatorio. Acumula el tiempo parcial.
- `async def finalizar_etapa(etapa_id: str, datos: AccionEtapaRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: FIN — finaliza una etapa. Si requiere validación → pasa a 'validacion_pendiente' y genera una tarea de validación para el supervisor. Si no → pasa a 'completada' y desbloquea la siguiente etapa. Si era la última, completa la tarea global.
- `async def reasignar_etapa(etapa_id: str, datos: ReasignarEtapaRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: El operador reasigna una etapa a otro usuario. La responsabilidad de la tarea global sigue siendo del operador original. Queda registrado en auditoría.
- `async def bandeja_validaciones(usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Bandeja del supervisor con las etapas esperando su validación. Incluye el SLA restante y marca como urgente si quedan menos de 2h.
- `async def validar_etapa(etapa_id: str, datos: ValidarEtapaRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: El supervisor aprueba o rechaza una etapa en validacion_pendiente. Aprobada: completa la etapa y desbloquea la siguiente. Rechazada: la etapa vuelve a pendiente para que el operador rehaga.
- `async def bandeja_operador(usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Lista las etapas del operador que están esperando validación del supervisor. El operador ve en qué paso está bloqueado y quién debe validar.

#### `taskflow/backend/app/api/usuarios.py`

_Archivo: usuarios.py_

- `async def obtener_perfiles_usuario(db: AsyncSession, usuario_id: str) -> list[str]` — DESCRIPCIÓN FUNCIONAL: Retorna los códigos de perfil activos de un usuario. DESCRIPCIÓN TÉCNICA: JOIN entre usuario_perfiles y perfiles, filtrando por activo=TRUE.
- `async def listar_usuarios(activo: bool=True, todos: bool=False, usuario_actual: Usuario=Depends(obtener_usuario_actual), empresa_id: str=Depends(obtener_empresa_id), db:…` — Lista usuarios de la empresa activa con sus perfiles. Con todos=true (admin/dueño), retorna todos los usuarios del sistema.
- `async def crear_usuario(datos: UsuarioCrear, usuario_actual: Usuario=Depends(obtener_usuario_actual), empresa_id: str=Depends(obtener_empresa_id), db: AsyncSession=Depen…` — DESCRIPCIÓN FUNCIONAL: Registra un nuevo usuario en la lista blanca del sistema. Al hacer login con Google, el sistema busca el email aquí. Asigna los perfiles indicados. DESCRIPCIÓN TÉCNICA: Verifica que el email no esté ya registrado antes de crear. Inserta en usuario_perfiles por cada perfil indicado.
- `async def editar_perfiles_usuario(usuario_id: str, datos: UsuarioEditarPerfiles, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db…` — DESCRIPCIÓN FUNCIONAL: Reemplaza todos los perfiles activos de un usuario con los nuevos. Perfiles removidos quedan con activo=FALSE (baja lógica). Perfiles nuevos se insertan como activos. DESCRIPCIÓN TÉCNICA: 1. Desactiva todos los perfiles actuales del usuario 2. Para cada perfil nuevo: si ya existía (inactivo) lo reactiva, si no existía lo crea. Así se preserva el historial.
- `async def desactivar_usuario(usuario_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCIÓN FUNCIONAL: Desactiva un usuario: no podrá hacer login aunque tenga cuenta de Google. DESCRIPCIÓN TÉCNICA: Actualiza flag activo=False y registra fecha de baja.
- `async def reactivar_usuario(usuario_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCIÓN FUNCIONAL: Reactiva un usuario desactivado: podrá volver a hacer login. DESCRIPCIÓN TÉCNICA: Actualiza flag activo=True y limpia la fecha de baja.
- `async def obtener_supervisores(usuario_id: str, db: AsyncSession=Depends(get_db))` — DESCRIPCIÓN FUNCIONAL: Retorna los supervisores asignados a un operador específico. DESCRIPCIÓN TÉCNICA: JOIN entre usuarios y supervisor_operador filtrando por operador_id.
- `async def listar_supervisores_operadores(usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Lista todas las relaciones supervisor-operador activas. Solo administradores y dueños.
- `async def asignar_supervisor(datos: AsignarSupervisorRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Asigna un supervisor a un operador. Valida que no sea la misma persona y que no exista ya la relación.
- `async def quitar_supervisor(relacion_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Desactiva una relación supervisor-operador (baja lógica).
- `async def listar_supervisores_operadores(usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Lista todas las relaciones supervisor-operador activas. Solo administradores y dueños.
- `async def asignar_supervisor(datos: AsignarSupervisorRequest, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Asigna un supervisor a un operador. Valida que no sea la misma persona y que no exista ya la relación.
- `async def quitar_supervisor(relacion_id: str, usuario_actual: Usuario=Depends(obtener_usuario_actual), db: AsyncSession=Depends(get_db))` — DESCRIPCION FUNCIONAL: Desactiva una relación supervisor-operador (baja lógica).

### Paquete `taskflow.backend.app.core`

#### `taskflow/backend/app/core/database.py`

_Archivo: database.py_

- `async def get_db()` — DESCRIPCIÓN FUNCIONAL: Dependencia de FastAPI que provee una sesión de BD por request. Hace commit automático si el handler termina sin error, o rollback si ocurre una excepción. DESCRIPCIÓN TÉCNICA: Generador async usado con Depends(get_db) en los endpoints. El bloque try/except/finally garantiza que la sesión siempre se cierre, incluso si ocurre un error no manejado.

### Paquete `taskflow.backend.app.services`

#### `taskflow/backend/app/services/auditoria.py` (v1.0.1)

_Archivo: auditoria.py_

- `async def registrar_auditoria(db: AsyncSession, tabla: str, registro_id: str, operacion: str, campo: str=None, valor_anterior: str=None, valor_nuevo: str=None, usuario_i…` — DESCRIPCION FUNCIONAL: Registra un evento de auditoría en auditoria_log. Se llama desde cualquier endpoint que modifique datos críticos. DESCRIPCION TECNICA: Usa INSERT con text() en lugar de ORM para poder castear ip_address a INET correctamente. Si ip es None inserta NULL directamente sin el cast (CAST(NULL AS INET) también funciona pero es innecesario). El UUID del log se genera en Python para independencia del ORM.

#### `taskflow/backend/app/services/email_service.py`

_Servicio de envío de emails transaccionales._

- `def renderizar_template(template: str, variables: dict) -> str` — Reemplaza {{variable}} por su valor en el template.
- `async def enviar_email_tarea_completada(db, empresa_id: str, tarea_id: str) -> bool` — Busca la configuración SMTP de la empresa, obtiene los datos de la tarea y envía el email al cliente si el catálogo lo tiene configurado. Retorna True si se envió, False si no aplica o falla.

### Paquete `taskflow.frontend`

#### `taskflow/frontend/Dashboard.jsx`

- `export default function Dashboard()` — _(sin descripción)_

#### `taskflow/frontend/Reportes.jsx`

- `export default function Reportes()` — _(sin descripción)_

#### `taskflow/frontend/Seguimiento.jsx`

- `export default function Seguimiento()` — _(sin descripción)_

#### `taskflow/frontend/Supervisores.jsx`

- `export default function Supervisores()` — _(sin descripción)_

### Paquete `taskflow.widget`

#### `taskflow/widget/widget.py` (v2.0.0)

_TaskFlow Pro — Widget de Escritorio Windows_

- `ApiWorker.def __init__(self, metodo, endpoint, datos=None, token=None)` — _(sin descripción)_
- `ApiWorker.def run(self)` — _(sin descripción)_
- `DialogPausa.def __init__(self, parent=None)` — _(sin descripción)_
- `DialogPausa.def obtener_motivo(self)` — _(sin descripción)_
- `DialogValidar.def __init__(self, etapa_nombre: str, parent=None)` — _(sin descripción)_
- `DialogValidar.def obtener_resultado(self)` — Retorna (accion, comentario) donde accion = 'aprobar'|'rechazar'|'desestimar'.
- `DialogFinJornada.def __init__(self, hora_esperada: str, parent=None)` — _(sin descripción)_
- `DialogFinJornada.def obtener_datos(self)` — _(sin descripción)_
- `TareaCard.def __init__(self, item: dict, parent=None)` — _(sin descripción)_
- `VistaJornada.def __init__(self, token: str, parent=None)` — _(sin descripción)_
- `VentanaPrincipal.def __init__(self)` — _(sin descripción)_
- `VentanaPrincipal.def cargar_tareas(self)` — Carga tareas del día usando /tareas/para-widget con fecha local de la máquina.
- `VentanaPrincipal.def iniciar_tarea(self, tarea_id: str)` — _(sin descripción)_
- `VentanaPrincipal.def pausar_tarea(self, tarea_id: str)` — _(sin descripción)_
- `VentanaPrincipal.def reanudar_tarea(self, tarea_id: str)` — _(sin descripción)_
- `VentanaPrincipal.def finalizar_tarea(self, tarea_id: str)` — _(sin descripción)_
- `VentanaPrincipal.def iniciar_etapa(self, etapa_id: str)` — _(sin descripción)_
- `VentanaPrincipal.def pausar_etapa(self, etapa_id: str)` — _(sin descripción)_
- `VentanaPrincipal.def reanudar_etapa(self, etapa_id: str)` — _(sin descripción)_
- `VentanaPrincipal.def finalizar_etapa(self, etapa_id: str)` — _(sin descripción)_
- `VentanaPrincipal.def validar_etapa(self, tarea_id_signal: str, etapa_id: str)` — Maneja la validación de supervisor. Si tarea_id_signal empieza con 'rechazar:', el diálogo se abre en modo rechazo. El signal_validar de TareaCard emite (tarea_id | 'rechazar:tarea_id', etapa_id).
- `VentanaPrincipal.def fin_jornada(self)` — _(sin descripción)_
- `VentanaPrincipal.def closeEvent(self, event)` — _(sin descripción)_
- `def main()` — _(sin descripción)_

## Módulo `taskflow/frontend/src`

### Paquete `taskflow.frontend.src`

#### `taskflow/frontend/src/App.jsx`

_v1.2.0_

- `function RutaProtegida({ children })` — _(sin descripción)_
- `export default function App()` — _(sin descripción)_

## Módulo `taskflow/frontend/src/api`

### Paquete `taskflow.frontend.src.api`

#### `taskflow/frontend/src/api/client.js`

_frontend/src/api/client.js_

- `function obtenerToken()` — _(sin descripción)_
- `async function request(metodo, endpoint, body = null)` — _(sin descripción)_
- `export async function loginConGoogle(credencialGoogle)` — Auth de Google
- `export function logout()` — _(sin descripción)_
- `export const apiGet = (endpoint)` — Alias para compatibilidad con páginas que usan apiGet/apiPost
- `export const apiPost = (endpoint, body)` — _(sin descripción)_
- `export const apiPut = (endpoint, body)` — _(sin descripción)_
- `export const apiDelete = (endpoint)` — _(sin descripción)_

## Módulo `taskflow/frontend/src/components`

### Paquete `taskflow.frontend.src.components`

#### `taskflow/frontend/src/components/Layout.jsx` (v1.3.0)

_Archivo: Layout.jsx_

- `export default function Layout({ children })` — _(sin descripción)_

#### `taskflow/frontend/src/components/ResumenDia.jsx`

_src/components/ResumenDia.jsx_

- `export default function ResumenDia({ estadisticas, fecha })` — src/components/ResumenDia.jsx

#### `taskflow/frontend/src/components/TareaCard.jsx`

_TaskFlow Pro — Componente TareaCard_

- `export default function TareaCard({ tarea, onActualizar })` — _(sin descripción)_
- `function BtnAccion({ children, onClick, color, disabled })` — _(sin descripción)_

### Paquete `taskflow.frontend.src.components.admin`

#### `taskflow/frontend/src/components/admin/GestionCatalogo.jsx` (v1.0.1)

_Archivo: GestionCatalogo.jsx_

- `function FormTareaCatalogo({ inicial, rubros, onGuardar, onCancelar, titulo })` — Formulario de tarea del catálogo
- `function PanelEtapasCompleja({ catalogoTareaId, tituloTarea, usuarios })` — Panel de etapas de una tarea compleja
- `export default function GestionCatalogo()` — COMPONENTE PRINCIPAL: GestionCatalogo

#### `taskflow/frontend/src/components/admin/GestionEmpresa.jsx`

_v2.1.0_

- `function Msg({ msg, onClose })` — _(sin descripción)_
- `export default function GestionEmpresa()` — _(sin descripción)_

#### `taskflow/frontend/src/components/admin/GestionEmpresas.jsx`

_v1.0.0_

- `function Msg({ msg, onClose })` — _(sin descripción)_
- `export default function GestionEmpresas()` — _(sin descripción)_

#### `taskflow/frontend/src/components/admin/GestionFeriados.jsx`

_Archivo: GestionFeriados.jsx_

- `export default function GestionFeriados()` — COMPONENTE PRINCIPAL: GestionFeriados

#### `taskflow/frontend/src/components/admin/GestionRubros.jsx`

_v1.0.0_

- `function FormRubro({ inicial, onGuardar, onCancelar })` — _(sin descripción)_
- `export default function GestionRubros()` — _(sin descripción)_

#### `taskflow/frontend/src/components/admin/GestionServicios.jsx` (v1.1.0)

_Archivo: GestionServicios.jsx_

- `function colorRubro(nombre)` — DESCRIPCIÓN FUNCIONAL: Retorna el color de fondo para un badge de rubro. DESCRIPCIÓN TÉCNICA: Busca en COLORES_RUBRO por nombre normalizado a minúsculas.
- `function BuscadorDesplegable({ opciones, valor, onChange, placeholder })` — SUB-COMPONENTE: BuscadorDesplegable DESCRIPCIÓN FUNCIONAL: Desplegable con búsqueda en tiempo real para listas largas. DESCRIPCIÓN TÉCNICA: Filtra con String.includes() en minúsculas. Cierra al clic fuera via useRef + mousedown listener global.
- `function FormTarea({ inicial, catalogo, modoEdicion, onGuardar, onCancelar })` — SUB-COMPONENTE: FormTarea DESCRIPCIÓN FUNCIONAL: Formulario reutilizable para crear o editar una tarea dentro de un servicio. Creación: muestra selector de catálogo. Edición: muestra nombre fijo y permite cambiar parametría. DESCRIPCIÓN TÉCNICA: Estado local con validación en cascada según tipo_calendarizacion. Convierte strings a int antes de llamar a onGuardar.
- `function TarjetaSubServicio({ sub, onNavegar })` — SUB-COMPONENTE: TarjetaSubServicio DESCRIPCIÓN FUNCIONAL: Tarjeta azul del panel derecho que representa un sub-servicio hijo. Clicable para navegar directamente al sub-servicio. DESCRIPCIÓN TÉCNICA: Hover simulado con estado local. onNavegar recibe el objeto sub-servicio resumido; el padre busca el objeto completo.
- `function TarjetaServicio({ s, seleccionado, servicios, onClick, onEditar })` — SUB-COMPONENTE: TarjetaServicio DESCRIPCIÓN FUNCIONAL: Tarjeta de la lista izquierda con la misma riqueza visual que el panel derecho: badges de tareas y sub-servicios, ícono de tipo (padre 🗂️ / hijo ↳ / simple 📄), botón editar. DESCRIPCIÓN TÉCNICA: Calcula cantHijos filtrando la lista de servicios local (sin llamada extra al backend). Resaltado con borde índigo cuando seleccionado true.
- `export default function GestionServicios()` — COMPONENTE PRINCIPAL: GestionServicios DESCRIPCIÓN FUNCIONAL: Panel de gestión con lista izquierda y detalle a la derecha. Sub-servicios y tareas se muestran en secciones separadas. DESCRIPCIÓN TÉCNICA: Promise.all() para carga paralela. Retry único a 700ms. Conteo de hijos calculado localmente sin endpoint extra.

#### `taskflow/frontend/src/components/admin/GestionUsuarios.jsx`

_Archivo: GestionUsuarios.jsx_

- `function SelectorPerfiles({ seleccionados, onChange })` — SUB-COMPONENTE: SelectorPerfiles DESCRIPCIÓN FUNCIONAL: Botonera para seleccionar uno o más perfiles. Resalta los seleccionados con el color del perfil. DESCRIPCIÓN TÉCNICA: Recibe perfiles seleccionados y callback onChange. Toggle: agrega si no está, quita si está.
- `function PanelSupervisores({ usuarios })` — PanelSupervisores — gestión de relaciones supervisor-operador
- `export default function GestionUsuarios()` — _(sin descripción)_

### Paquete `taskflow.frontend.src.components.dashboard`

#### `taskflow/frontend/src/components/dashboard/GraficoDia.jsx`

- `export default function GraficoDia()` — _(sin descripción)_

#### `taskflow/frontend/src/components/dashboard/PanelSupervisor.jsx` (v1.0.1)

_Archivo: PanelSupervisor.jsx_

- `export default function PanelSupervisor({ fecha })` — _(sin descripción)_

#### `taskflow/frontend/src/components/dashboard/ResumenDia.jsx` (v1.0.0)

_Archivo: ResumenDia.jsx_

- `function fmtTiempo(minutos)` — DESCRIPCION FUNCIONAL: Formatea minutos como "Xh Ym".
- `export default function ResumenDia({ stats })` — _(sin descripción)_

### Paquete `taskflow.frontend.src.components.tareas`

#### `taskflow/frontend/src/components/tareas/TarjetaTarea.jsx`

- `function fmtTiempo(m)` — _(sin descripción)_
- `function ModalPausa({ onConfirmar, onCancelar })` — _(sin descripción)_
- `function ModalFinalizar({ onConfirmar, onCancelar })` — _(sin descripción)_
- `export default function TarjetaTarea(` — _(sin descripción)_

## Módulo `taskflow/frontend/src/context`

### Paquete `taskflow.frontend.src.context`

#### `taskflow/frontend/src/context/AuthContext.jsx`

_frontend/src/context/AuthContext.jsx_

- `export function AuthProvider({ children })` — _(sin descripción)_

## Módulo `taskflow/frontend/src/hooks`

### Paquete `taskflow.frontend.src.hooks`

#### `taskflow/frontend/src/hooks/useAuth.jsx`

_Hook de autenticación_

- `export function AuthProvider({ children })` — _(sin descripción)_
- `export function useAuth()` — _(sin descripción)_

#### `taskflow/frontend/src/hooks/useResponsive.js`

_useResponsive — detecta el ancho de ventana y expone breakpoints._

- `export function useResponsive()` — _(sin descripción)_

## Módulo `taskflow/frontend/src/pages`

### Paquete `taskflow.frontend.src.pages`

#### `taskflow/frontend/src/pages/Administracion.jsx`

- `export default function Administracion()` — _(sin descripción)_

#### `taskflow/frontend/src/pages/Agenda.jsx`

- `function construirGrilla(anio, mes, soloLaboral)` — _(sin descripción)_
- `function toISO(anio, mes, dia)` — _(sin descripción)_
- `function esHoy(anio, mes, dia)` — _(sin descripción)_
- `function claveSug(s)` — _(sin descripción)_
- `function BuscadorDesplegable({ opciones, valor, onChange, placeholder, disabled })` — _(sin descripción)_
- `function SelectorPrioridad({ valor, onChange })` — SelectorPrioridad compacto
- `function PipTarea({ tarea })` — PipTarea — bullet de color de prioridad
- `function PanelDia({ fecha, tareas, onCerrar, onTareaCreada, onEliminar, operadores, esSupervisor })` — PanelDia — con cambio de prioridad inline
- `function PanelSugerencias({ anio, mes, onConfirmada, onCerrar, operadores, catalogo })` — PanelSugerencias (igual que v1.3.1, sin cambios)
- `function SelectorVista({ vista, onChange })` — _(sin descripción)_
- `export default function Agenda()` — COMPONENTE PRINCIPAL: Agenda v1.4.0

#### `taskflow/frontend/src/pages/Clientes.jsx` (v1.1.0)

_Archivo: Clientes.jsx_

- `function validarCuit(cuit)` — DESCRIPCIÓN FUNCIONAL: Valida CUIT argentino con algoritmo AFIP módulo 11. DESCRIPCIÓN TÉCNICA: Pesos [5,4,3,2,7,6,5,4,3,2]. Acepta con/sin guiones.
- `function validarEmail(email)` — DESCRIPCIÓN FUNCIONAL: Valida formato de email. DESCRIPCIÓN TÉCNICA: Regex RFC 5322 simplificado. Extension 2-6 chars.
- `function formatearCuit(cuit)` — Formatea CUIT como XX-XXXXXXXX-X
- `function fmtFecha(f)` — Formatea fecha ISO YYYY-MM-DD a DD/MM/YYYY
- `function BadgeServicios({ clienteId, cantidad })` — SUB-COMPONENTE: BadgeServicios DESCRIPCION FUNCIONAL: Badge clickeable que muestra cantidad de servicios activos. Al hacer clic abre un popover con la lista completa. Cierra al hacer clic fuera o en la X. DESCRIPCION TECNICA: Carga servicios lazy (solo al primer clic). Popover con position:fixed para no quedar cortado por overflow:hidden de la tabla. getBoundingClientRect para posicionar debajo del badge. Ref para detectar clic fuera.
- `function FormCliente({ inicial, onGuardar, onCancelar, isMobile })` — SUB-COMPONENTE: FormCliente DESCRIPCION FUNCIONAL: Formulario reutilizable para crear o editar un cliente. Indicadores de validez en tiempo real para CUIT y email.
- `function PanelServiciosCliente({ cliente, onCerrar })` — SUB-COMPONENTE: PanelServiciosCliente DESCRIPCION FUNCIONAL: Panel inline completo para gestionar servicios de un cliente. Muestra vigentes y vencidos. Permite agregar con fecha_fin, editar fecha_fin de existentes, y quitar completamente. DESCRIPCION TECNICA: fecha_fin: campo en alta y editable inline por servicio. vigente: calculado en backend (fecha_fin nula o futura). PUT /{id}/servicios/{servicio_id} para editar fecha_fin.
- `export default function Clientes()` — COMPONENTE PRINCIPAL: Clientes

#### `taskflow/frontend/src/pages/Dashboard.jsx`

- `function fmtFechaLarga(iso)` — _(sin descripción)_
- `function StatCard({ label, valor, color })` — _(sin descripción)_
- `function fmtMinutos(mins)` — _(sin descripción)_
- `function fmtHora(iso)` — _(sin descripción)_
- `function calcularTiempoSinActividad(tareas)` — Calcula el tiempo sin actividad del día: Desde la primera tarea iniciada hasta ahora (o último fin_real), restando el tiempo efectivamente trabajado.
- `function gapMinutos(isoDesde, isoHasta)` — _(sin descripción)_
- `function buildTimeline(items, toleranciaMin = 5)` — _(sin descripción)_
- `function CardGap({ mins, horaDesde, horaHasta })` — _(sin descripción)_
- `function CardActividad({ item })` — _(sin descripción)_
- `function CardGrupoComplejo({ grupo })` — _(sin descripción)_
- `function MiJornada({ fecha, usuario, esSupervisor, esAdmin })` — _(sin descripción)_
- `export default function Dashboard()` — _(sin descripción)_

#### `taskflow/frontend/src/pages/Login.jsx`

- `export default function Login()` — _(sin descripción)_

#### `taskflow/frontend/src/pages/RegistroTrabajo.jsx`

_Registro de Trabajo_

- `function fmtFecha(iso)` — helpers
- `function fmtTiempo(m)` — _(sin descripción)_
- `function calcTiempo(item)` — _(sin descripción)_
- `function CeldaTiempo({ item })` — _(sin descripción)_
- `function exportarCSV(datos, nombre)` — _(sin descripción)_
- `function pasosDe(instancias)` — _(sin descripción)_
- `function MultiSelect({ opciones, seleccionados, onChange, placeholder })` — MultiSelect con checkboxes
- `function EstadoBadge({ estado })` — Badge estado
- `function BadgeVencida()` — Badge "fue vencida"
- `function TablaPorCliente({ tareas, mostrarVencida, mostrarSLA, esSupervisor })` — Tabla modo "por cliente"
- `function GrupoTarea({ grupo, mostrarVencida, mostrarSLA, esSupervisor })` — Grupo de tarea en modo "por tarea"
- `function TablaPorTarea({ tareas, mostrarVencida, mostrarSLA, esSupervisor })` — Tabla modo "por tarea"
- `export default function RegistroTrabajo()` — COMPONENTE PRINCIPAL

#### `taskflow/frontend/src/pages/Reportes.jsx`

_Panel de reportes con gráficos_

- `export default function Reportes()` — _(sin descripción)_

#### `taskflow/frontend/src/pages/Seguimiento.jsx` (v1.1.0)

_Archivo: Seguimiento.jsx_

- `function fmtFecha(iso)` — _(sin descripción)_
- `function fmtFechaHora(iso)` — _(sin descripción)_
- `function fmtTiempo(m)` — _(sin descripción)_
- `function exportarCSV(datos, nombre)` — _(sin descripción)_
- `function FilaEtapa({ etapa, esSupervisor, prioridad })` — FilaEtapa — detalle de un paso de tarea compleja
- `function TabHistorial({ esSupervisor })` — TabHistorial — espera búsqueda manual
- `function TabAuditoria()` — TabAuditoria — espera búsqueda manual
- `export default function Seguimiento()` — COMPONENTE PRINCIPAL: Seguimiento

#### `taskflow/frontend/src/pages/SeguimientoComplejo.jsx`

_v1.1.0_

- `function fmtMins(m)` — _(sin descripción)_
- `function fmtFechaHora(iso)` — _(sin descripción)_
- `function TarjetaEtapa({ etapa, totalEtapas, usuarioId, esSupervisor, onIniciar, onPausar, onFinalizar, onValidar, soloLectura = false })` — _(sin descripción)_
- `function ItemValidacion({ item, onValidar })` — _(sin descripción)_
- `function BandejaValidaciones({ usuario })` — _(sin descripción)_
- `function BandejaEsperandoValidacion()` — Sección inferior: etapas del usuario esperando validación del supervisor
- `function DetalleTareaCompleja({ tareaId, onVolver })` — _(sin descripción)_
- `export default function SeguimientoComplejo()` — _(sin descripción)_
- `function MisEtapasComplejas({ onVerDetalle, usuarioId })` — _(sin descripción)_

#### `taskflow/frontend/src/pages/Supervisores.jsx`

_Panel del supervisor_

- `export default function Supervisores()` — _(sin descripción)_

## Módulo `taskflow/frontend/src/utils`

### Paquete `taskflow.frontend.src.utils`

#### `taskflow/frontend/src/utils/dateHelpers.js`

_v1.0.0_

- `export function fmtHora(iso)` — Formatea una fecha ISO a hora local HH:MM @param {string} iso - Fecha ISO (ej: "2026-05-22T21:40:00+00:00") @returns {string} Hora local (ej: "18:40" en Argentina UTC-3)
- `export function fmtFecha(iso)` — Formatea fecha ISO a DD/MM/YYYY
- `export function fmtFechaHora(iso)` — Formatea fecha ISO a DD/MM/YYYY HH:MM hora local
- `export function hoyLocal()` — Retorna la fecha de hoy en formato YYYY-MM-DD en hora local (no UTC — evita que a las 21:00 ARG diga que es "mañana")

#### `taskflow/frontend/src/utils/slaHelpers.jsx`

_v1.0.0_

- `function horasHabilesAMs(horas)` — Convierte horas hábiles a milisegundos corridos aproximados. 1 día hábil = 8 horas hábiles = 24h corridas aprox (sin considerar feriados). Para SLA de alertas, es suficientemente preciso.
- `export function calcularSlaEfectivo(tarea)` — Calcula el SLA efectivo de una tarea. Retorna el Date más próximo entre fecha_vencimiento y fecha_planificada + sla_horas (horas hábiles). Si no hay ninguno, retorna null.
- `export function estadoSla(tarea)` — Retorna el estado visual del SLA de una tarea. color: color CSS del indicador icono: emoji del indicador texto: texto descriptivo urgente: true si está vencido o vence en menos de 2h hábiles
- `export function SLABadge({ tarea, style = {} })` — Componente React inline para mostrar el badge de SLA. Uso:
