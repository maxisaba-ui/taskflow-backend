# Inventario de datos — taskflow-backend

> Versión: v1.0.1 · Generado por `documentar` el 2026-12-02 · NO editar a mano (se regenera).
> Entidades de datos con sus campos. Las marcadas SERIALIZABLE son las que viajan a Drive/disco (@Serializable).

**Totales:** 31 entidades · 0 serializables · 31 enum/modelo

## Serializables (viajan a Drive/disco)

| Entidad | Tipo | Archivo |
|---|---|---|

## Módulo `taskflow`

### Paquete `taskflow.backend.app.api`

#### GoogleTokenRequest

enum/modelo · `taskflow/backend/app/api/auth.py`

Autenticación con Google OAuth 2.0 + JWT interno

- `token: str`

#### LoginResponse

enum/modelo · `taskflow/backend/app/api/auth.py`

Autenticación con Google OAuth 2.0 + JWT interno

- `access_token: str`
- `token_type: str = 'bearer'`
- `usuario: dict`

#### SeleccionarEmpresaRequest

enum/modelo · `taskflow/backend/app/api/auth.py`

Autenticación con Google OAuth 2.0 + JWT interno

- `empresa_id: str`

#### ClienteCrear

enum/modelo · `taskflow/backend/app/api/clientes.py`

Esquema para crear o editar un cliente.

- `razon_social: str`
- `cuit: Optional[str] = None`
- `email: Optional[str] = None`
- `telefono: Optional[str] = None`
- `direccion: Optional[str] = None`
- `localidad: Optional[str] = None`
- `provincia: Optional[str] = 'Buenos Aires'`
- `responsable_interno_id: Optional[str] = None`
- `notas: Optional[str] = None`

#### ClienteServicioAsignar

enum/modelo · `taskflow/backend/app/api/clientes.py`

DESCRIPCIÓN FUNCIONAL: Esquema para asignar un servicio a un cliente. DESCRIPCIÓN TÉCNICA: fecha_fin nula significa servicio vigente sin fecha de vencimiento. notas es texto libre de la asignación.

- `servicio_id: str`
- `fecha_inicio: Optional[date] = None`
- `fecha_fin: Optional[date] = None`
- `notas: Optional[str] = None`

#### ClienteServicioBaja

enum/modelo · `taskflow/backend/app/api/clientes.py`

DESCRIPCIÓN FUNCIONAL: Esquema para dar de baja un servicio de un cliente. DESCRIPCIÓN TÉCNICA: Registra la fecha_fin en la relación cliente_servicios. Si fecha_fin es None se limpia la fecha (reactiva el servicio).

- `fecha_fin: Optional[date] = None`
- `notas: Optional[str] = None`

#### EmpresaActualizar

enum/modelo · `taskflow/backend/app/api/parametros.py`

Archivo: parametros.py

- `nombre: Optional[str] = None`
- `logo_url: Optional[str] = None`
- `horario_inicio_default: Optional[str] = None`
- `horario_fin_default: Optional[str] = None`
- `email_notificaciones: Optional[str] = None`
- `zona_horaria: Optional[str] = None`
- `color_primario: Optional[str] = None`
- `smtp_host: Optional[str] = None`
- `smtp_puerto: Optional[int] = None`
- `smtp_usuario: Optional[str] = None`
- `smtp_password_enc: Optional[str] = None`

#### EmpresaCrear

enum/modelo · `taskflow/backend/app/api/parametros.py`

Archivo: parametros.py

- `nombre: str`
- `zona_horaria: str = 'America/Argentina/Buen…`
- `color_primario: Optional[str] = '#6366f1'`
- `email_notificaciones: Optional[str] = None`

#### FeriadoCrear

enum/modelo · `taskflow/backend/app/api/parametros.py`

Archivo: parametros.py

- `fecha: date`
- `nombre: str`
- `tipo: str = 'nacional'`

#### FeriadoDuplicarAnio

enum/modelo · `taskflow/backend/app/api/parametros.py`

Esquema para duplicar feriados de un año a otro.

- `anio_origen: int`
- `anio_destino: int`

#### CatalogoTareaCrear

enum/modelo · `taskflow/backend/app/api/parametros.py`

DESCRIPCION FUNCIONAL: Esquema para crear o editar tarea del catálogo. v1.2.0: agrega configuración de email al completar.

- `codigo: str`
- `nombre: str`
- `descripcion: Optional[str] = None`
- `rubro_id: str`
- `duracion_estimada_minutos: Optional[int] = None`
- `requiere_cliente: bool = True`
- `es_compleja: bool = False`
- `prioridad_default: str = 'media'`
- `sla_horas_default: Optional[int] = None`
- `enviar_email_al_completar: bool = False`
- `email_asunto: Optional[str] = None`
- `email_cuerpo: Optional[str] = None`

#### RubroCrear

enum/modelo · `taskflow/backend/app/api/parametros.py`

Esquema para crear o editar un rubro.

- `codigo: str`
- `nombre: str`
- `color_hex: Optional[str] = '#6366f1'`
- `icono: Optional[str] = '📁'`
- `orden: Optional[int] = 99`

#### SeguimientoCrear

enum/modelo · `taskflow/backend/app/api/seguimiento.py`

API de Seguimiento Complejo

- `nombre: str`
- `cliente_id: UUID4`
- `servicio_id: UUID4`
- `responsable_id: UUID4`
- `periodo: str`
- `tipo: str = 'hacia_adelante'`
- `fecha_vencimiento: Optional[date] = None`
- `notas: Optional[str] = None`

#### EtapaCrear

enum/modelo · `taskflow/backend/app/api/seguimiento.py`

API de Seguimiento Complejo

- `orden: int`
- `nombre: str`
- `es_obligatoria: bool = True`
- `tipo_limite: Optional[str] = None`
- `limite_cantidad: Optional[int] = None`

#### CompletarEtapaRequest

enum/modelo · `taskflow/backend/app/api/seguimiento.py`

API de Seguimiento Complejo

- `notas: Optional[str] = None`

#### ServicioCrear

enum/modelo · `taskflow/backend/app/api/servicios.py`

DESCRIPCIÓN FUNCIONAL: Esquema de datos para crear o editar un servicio. DESCRIPCIÓN TÉCNICA: Pydantic BaseModel. servicio_padre_id es opcional (None = servicio raíz).

- `codigo: str`
- `nombre: str`
- `descripcion: Optional[str] = None`
- `servicio_padre_id: Optional[str] = None`

#### TareaServicioCrear

enum/modelo · `taskflow/backend/app/api/servicios.py`

DESCRIPCIÓN FUNCIONAL: Esquema de datos para agregar o editar una tarea dentro de un servicio. DESCRIPCIÓN TÉCNICA: Incluye todos los campos de calendarización: tipo, regla, valor N y referencia temporal. Los campos de regla solo aplican cuando tipo_calendarizacion == 'automatica'.

- `catalogo_tarea_id: Optional[str] = None`
- `tipo_calendarizacion: str = 'excepcional'`
- `regla_tipo: Optional[str] = None`
- `regla_valor_n: Optional[int] = None`
- `ref_tipo: Optional[str] = None`
- `ref_valor: Optional[int] = None`
- `es_obligatoria: bool = True`
- `orden: int = 0`
- `duracion_estimada_minutos: int = 30`
- `meses_activos: Optional[str] = None`

#### TareaCrear

enum/modelo · `taskflow/backend/app/api/tareas.py`

API de Tareas — Módulo central del sistema

- `catalogo_tarea_id: Optional[UUID4] = None`
- `nombre_personalizado: Optional[str] = None`
- `descripcion: Optional[str] = None`
- `rubro_id: UUID4`
- `asignado_a_id: UUID4`
- `cliente_id: Optional[UUID4] = None`
- `servicio_id: Optional[UUID4] = None`
- `fecha_planificada: date`
- `fecha_vencimiento: Optional[date] = None`
- `sla_horas: Optional[int] = None`
- `prioridad: str = 'media'`
- `comentario_supervisor: Optional[str] = None`

#### TareaActualizar

enum/modelo · `taskflow/backend/app/api/tareas.py`

API de Tareas — Módulo central del sistema

- `descripcion: Optional[str] = None`
- `fecha_planificada: Optional[date] = None`
- `prioridad: Optional[str] = None`
- `comentario_supervisor: Optional[str] = None`
- `comentario_operador: Optional[str] = None`

#### PausarTareaRequest

enum/modelo · `taskflow/backend/app/api/tareas.py`

API de Tareas — Módulo central del sistema

- `motivo: str`

#### FinalizarTareaRequest

enum/modelo · `taskflow/backend/app/api/tareas.py`

API de Tareas — Módulo central del sistema

- `comentario_operador: Optional[str] = None`

#### ComentarioRequest

enum/modelo · `taskflow/backend/app/api/tareas.py`

API de Tareas — Módulo central del sistema

- `comentario: str`
- `tipo: str = 'general'`

#### CambiarPrioridadRequest

enum/modelo · `taskflow/backend/app/api/tareas.py`

Esquema para cambiar la prioridad de una tarea.

- `prioridad: str`

#### EtapaPlantillaCrear

enum/modelo · `taskflow/backend/app/api/tareas_complejas.py`

Esquema para crear/editar un paso en la plantilla de tarea compleja.

- `orden: int`
- `nombre: str`
- `descripcion: Optional[str] = None`
- `responsable_tipo: str = 'operador_asignado'`
- `usuario_especifico_id: Optional[str] = None`
- `requiere_validacion_supervisor: bool = False`
- `sla_validacion_horas: Optional[int] = None`

#### AccionEtapaRequest

enum/modelo · `taskflow/backend/app/api/tareas_complejas.py`

Datos opcionales para acciones sobre una etapa.

- `comentario: Optional[str] = None`
- `motivo: Optional[str] = None`

#### ReasignarEtapaRequest

enum/modelo · `taskflow/backend/app/api/tareas_complejas.py`

Solicitud de reasignación de una etapa a otro usuario.

- `nuevo_asignado_id: str`
- `motivo: str`

#### ValidarEtapaRequest

enum/modelo · `taskflow/backend/app/api/tareas_complejas.py`

Aprobación o rechazo de una etapa por el supervisor.

- `aprobada: bool`
- `comentario: Optional[str] = None`
- `accion_rechazo: Optional[str] = 'corregir'`
- `prioridad_rechazo: Optional[str] = None`

#### UsuarioCrear

enum/modelo · `taskflow/backend/app/api/usuarios.py`

DESCRIPCIÓN FUNCIONAL: Esquema para crear un nuevo usuario. DESCRIPCIÓN TÉCNICA: email es el identificador de login con Google.

- `email: str`
- `nombre: str`
- `apellido: str`
- `perfiles: list[str] = ['operador']`
- `horario_inicio: Optional[str] = None`
- `horario_fin: Optional[str] = None`

#### UsuarioEditarPerfiles

enum/modelo · `taskflow/backend/app/api/usuarios.py`

DESCRIPCIÓN FUNCIONAL: Esquema para editar los perfiles de un usuario. DESCRIPCIÓN TÉCNICA: Reemplaza todos los perfiles actuales con los nuevos.

- `perfiles: list[str]`

#### AsignarSupervisorRequest

enum/modelo · `taskflow/backend/app/api/usuarios.py`

Archivo: usuarios.py

- `supervisor_id: str`
- `operador_id: str`

#### AsignarSupervisorRequest

enum/modelo · `taskflow/backend/app/api/usuarios.py`

Archivo: usuarios.py

- `supervisor_id: str`
- `operador_id: str`
