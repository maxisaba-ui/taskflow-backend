# CLAUDE.md — taskflow-backend

> Contexto específico de este proyecto. Lo universal (cómo trabajar conmigo,
> formato de respuesta, estándares de código) está en `~/.claude/CLAUDE.md`
> y se carga solo — no hace falta repetirlo acá.

---

## Qué es este proyecto

TaskFlow: sistema de tareas para estudios contables (backend FastAPI + PostgreSQL, frontend React/Vite, widget de escritorio en Python/Qt).

<!-- Ampliá acá: para qué existe, quién lo usa, qué problema resuelve. -->

---

## Estado actual

Fase inicial. Ver `docs/roadmap.md` para el plan y los pendientes.

---

## Dónde está cada cosa

| Qué | Dónde |
|---|---|
| Código y scripts | este repo |
| Documentación / corpus | `/mnt/c/Obsidian/taskflow-backend` (bóveda Obsidian) |
| Grafo navegable | `/mnt/c/Obsidian/taskflow-backend-grafo` (bóveda derivada, se regenera) |
| Herramientas compartidas | `~/proyectos/.toolkit` |

---

## Cómo consultar antes de responder

**Primero el grafo de este proyecto, después lo demás.** Antes de leer
archivos a ciegas o hacer grep sobre todo, consultá el grafo de conocimiento
de la bóveda:

```bash
~/proyectos/.toolkit/bin/consultar "taskflow-backend" "tu pregunta"
```

Si el grafo no tiene la respuesta, recién ahí ampliá a leer la bóveda
completa o el código.

---

## Comandos del proyecto

```bash
# Traer documentos nuevos (los convierte a markdown y los mete al grafo)
~/proyectos/.toolkit/bin/ingestar taskflow-backend <archivo-o-carpeta>

# Actualizar el grafo con lo que haya nuevo en la bóveda
~/proyectos/.toolkit/bin/actualizar-grafo taskflow-backend

# Respaldo
~/proyectos/.toolkit/bin/backup taskflow-backend
```

---

## Convenciones propias de este proyecto

<!-- Todo lo que sea específico de acá: stack, restricciones, vocabulario
     del dominio, reglas duras que no se negocian. -->

---

## Entregables permanentes

Además de lo que pida cada tarea, este proyecto mantiene siempre:

- `docs/INDICE_PROGRAMAS.md` — inventario de todos los fuentes con su
  descripción funcional y técnica (se regenera con el toolkit).
- `docs/diagramas/` — arquitectura, secuencia, DER y cursograma en Mermaid.
- `docs/roadmap.md` — qué está hecho, qué está en curso, qué falta.
- Backups verificados antes de cada cambio grande.
