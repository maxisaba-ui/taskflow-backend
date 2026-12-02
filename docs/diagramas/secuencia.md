# Secuencia — flujo principal: login y ciclo de vida de una tarea

```mermaid
sequenceDiagram
  actor Op as Operador
  participant Web as Frontend / Widget
  participant G as Google OAuth
  participant API as FastAPI (/api/v1)
  participant DB as PostgreSQL
  Op->>Web: Ingresa con Google
  Web->>G: Pide credencial
  G-->>Web: token de Google
  Web->>API: POST /auth/google
  API->>G: valida token
  API->>DB: busca usuario, empresas, crea sesión
  API-->>Web: JWT (usuario + empresa)
  Op->>Web: Inicia una tarea
  Web->>API: POST /tareas/{id}/iniciar
  API->>DB: estado = en_curso, registra hora y auditoría
  Op->>Web: Pausa (motivo)
  Web->>API: POST /tareas/{id}/pausar
  API->>DB: tarea_pausas + estado = pausada
  Op->>Web: Reanuda / Finaliza
  Web->>API: POST /tareas/{id}/reanudar o /finalizar
  API->>DB: estado = en_curso o completada, notificación a supervisor
  API-->>Web: tarea actualizada
```
