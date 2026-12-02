# Modelo de datos (DER) — taskflow-backend

Derivado de `taskflow/scripts/01_crear_base_de_datos.sql` y `05_migracion_multi_empresa.sql` (21 tablas). Detalle de columnas en `docs/INVENTARIO_DATOS.md`.

```mermaid
erDiagram
  EMPRESAS ||--o{ USUARIO_EMPRESAS : tiene
  USUARIOS ||--o{ USUARIO_EMPRESAS : pertenece
  USUARIOS ||--o{ USUARIO_PERFILES : tiene
  PERFILES ||--o{ USUARIO_PERFILES : asigna
  USUARIOS ||--o{ SUPERVISOR_OPERADOR : supervisa
  USUARIOS ||--o{ SESIONES : abre
  USUARIOS ||--o{ NOTIFICACIONES : recibe
  USUARIOS ||--o{ CIERRES_DIA : cierra
  USUARIOS ||--o{ AUDITORIA_LOG : genera
  RUBROS_TAREA ||--o{ CATALOGO_TAREAS : agrupa
  RUBROS_TAREA ||--o{ SERVICIOS : agrupa
  SERVICIOS ||--o{ SERVICIO_TAREAS : compone
  CATALOGO_TAREAS ||--o{ SERVICIO_TAREAS : "regla de"
  CLIENTES ||--o{ CLIENTE_SERVICIOS : contrata
  SERVICIOS ||--o{ CLIENTE_SERVICIOS : "es contratado"
  CLIENTES ||--o{ TAREAS : "para"
  USUARIOS ||--o{ TAREAS : "asignada a"
  CATALOGO_TAREAS ||--o{ TAREAS : "tipo"
  SERVICIOS ||--o{ TAREAS : "origen"
  TAREAS ||--o{ TAREA_PAUSAS : tiene
  TAREAS ||--o{ TAREA_COMENTARIOS : tiene
  TAREAS ||--o| TAREAS : "hereda de"
  CLIENTES ||--o{ SEGUIMIENTO_COMPLEJO : tiene
  SERVICIOS ||--o{ SEGUIMIENTO_COMPLEJO : "de"
  SEGUIMIENTO_COMPLEJO ||--o{ SEGUIMIENTO_ETAPAS : etapas
  USUARIOS ||--o| CLIENTES : "responsable interno"
  FERIADOS {
    date fecha
    string tipo
  }
  TAREAS {
    uuid id
    string estado "pendiente|en_curso|pausada|completada"
    date fecha_planificada
    date fecha_vencimiento
  }
```
