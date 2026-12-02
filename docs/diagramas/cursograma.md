# Cursograma — jornada de una tarea y herencia nocturna

```mermaid
flowchart TD
  A([Tarea creada o sugerida por servicio]) --> B[pendiente]
  B -->|Operador inicia| C[en_curso]
  C -->|Pausa con motivo| D[pausada]
  D -->|Reanuda| C
  C -->|Finaliza| E[completada]
  E --> F{¿Requiere aviso?}
  F -->|Sí| G[Email / notificación al supervisor]
  F -->|No| H([Fin])
  G --> H
  B --> N
  C --> N
  D --> N
  N{{Cierre del día 23:30 / 23:59}} --> Q{¿Día hábil y no finalizada?}
  Q -->|Sí| R[Hereda al siguiente día hábil\nmarca fue_vencida si pasó la fecha]
  Q -->|No| S([Queda como está])
  R --> B
```
