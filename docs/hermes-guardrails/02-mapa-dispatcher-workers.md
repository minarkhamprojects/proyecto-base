# Mapa 2/3 — Dispatcher del kanban y workers (Hermes Agent v0.16.0)

> Exploración sobre el repo público en HEAD (= v0.16.0). Verificar líneas
> contra `~/.hermes/hermes-agent` antes de tocar código.

## Dónde vive el dispatcher

- **Watcher en gateway:** `gateway/kanban_watchers.py:559` —
  `_kanban_dispatcher_watcher()` (mixin `GatewayKanbanWatchersMixin`).
  Corre `dispatch_once` cada N segundos (`kanban.dispatch_interval_seconds`,
  default 60s). Registrado como tarea asyncio en `gateway/run.py:5107`.
- **Kernel:** `hermes_cli/kanban_db.py:6025` — `dispatch_once(conn, *, spawn_fn,
  max_spawn, max_in_progress, max_in_progress_per_profile, failure_limit, ...)`.
- **Spawn real:** `hermes_cli/kanban_db.py:6678` — `_default_spawn()` lanza
  subprocess `hermes -p <assignee> chat -q "work kanban task <id>"` y retorna PID.
- **Loop de decisión:** `kanban_db.py:6167-6330` — itera tareas `ready`, chequea
  asignee → `max_spawn` (línea 6168) → cap por perfil (6243-6248) → respawn
  guard (6258-6270) → `claim_task()` + spawn.

## Auto-descomposición (la causa de la cascada)

- `gateway/kanban_watchers.py:921-996` — `_auto_decompose_tick()`: cada tick
  descompone hasta `kanban.auto_decompose_per_tick` (default 3) tareas en triage.
- `hermes_cli/kanban_db.py:4385` — `decompose_triage_task()`: crea hijos
  (4498-4536), los enlaza a la raíz (4538-4562) y con `auto_promote=True` los
  deja en `ready` → el dispatcher les spawnea workers.
- **❌ NO HAY límite de profundidad/recursión.** La clase `Task`
  (`kanban_db.py:733`) no tiene campo de profundidad; nada impide que hijos
  generen más triage tasks que se descomponen en el siguiente tick.
  Patrón exponencial = el incidente de 43M tokens.

## Controles que SÍ existen hoy (reutilizables)

| Control | Dónde | Default |
|---|---|---|
| `max_spawn` (workers concurrentes globales) | `kanban_db.py:6104-6109` | — |
| `max_in_progress` (tareas running) | `kanban_db.py:6120-6129` | — |
| `max_in_progress_per_profile` | `kanban_db.py:6243-6248` | — |
| `auto_decompose_per_tick` | `kanban_watchers.py:913-919` | 3 |
| `failure_limit` (circuit breaker) | `kanban_db.py:6094` | 2 |
| `kanban.auto_decompose` (on/off) | config.yaml | True |

## Contabilidad de tokens/costo

- **⚠️ Corrección al goal:** NO existe `~/.hermes/skills/.usage.json` en el
  código v0.16.0. El uso se registra en **SQLite (`SessionDB`)**, en
  `hermes_state.py`. (Si el archivo existe en el Mac, lo escribe algo externo
  — p. ej. una skill — no el core. Verificar localmente.)
- Columnas por sesión (`agent/insights.py:171-175`): `input_tokens`,
  `output_tokens`, `cache_read_tokens`, `cache_write_tokens`,
  `estimated_cost_usd`, `actual_cost_usd`, `model`, `source`, timestamps.
- `hermes insights` (`hermes_cli/main.py:10982`) → `InsightsEngine.generate()`
  (`agent/insights.py:84`) lee directo de la BD.
- → **El Guardrail 2 debe leer de SessionDB** (queries por ventana de tiempo
  sobre `started_at`/tokens/costo), no del JSON.

## Pausa del dispatcher (mecanismos existentes)

- Loop gateado por `self._running` (`kanban_watchers.py:1001`) y por
  `kanban.dispatch_in_gateway` en config / env `HERMES_KANBAN_DISPATCH_IN_GATEWAY`
  (líneas 586-597).
- Por tarea: `hermes kanban reclaim|block|unblock <task_id>`
  (`hermes_cli/kanban.py:443-580`).
- Timeout de worker: SIGTERM → SIGKILL al exceder `max_runtime`
  (`kanban_db.py:2090`).
- → G2 puede implementar "kill switch" como **flag persistente que
  `dispatch_once` consulta al inicio de cada tick** (spawn=0 si está activo),
  sin matar el gateway.

## Notificar por Telegram desde el dispatcher

- Ya existe un notificador: `gateway/kanban_watchers.py:29` —
  `_kanban_notifier_watcher()` pollea la tabla `kanban_notify_subs`
  (`kanban_db.py:1116-1138`) cada 5s y envía vía `adapter.send(platform=
  "telegram", chat_id=...)` (líneas 303-307).
- → G2 puede reutilizar el mismo adapter/patrón para alertas de presupuesto.

## Diseño G2 propuesto (resumen)

1. **Budget check en `dispatch_once`**: antes de spawnear, consultar SessionDB
   (tokens/costo en la última hora / día). Umbral alerta → notificar Telegram.
   Umbral duro → activar flag de pausa + notificar.
2. **`max_decompose_depth`**: añadir profundidad al linaje de tareas (contar
   ancestros vía parent links existentes) y rechazar descomposición más allá
   del límite configurable (default sugerido: 2).
3. **Defaults seguros en config.yaml**: `max_spawn` y `max_in_progress` ya
   existen como parámetros — exponerlos con defaults conservadores (p. ej. 3)
   si no están seteados.
