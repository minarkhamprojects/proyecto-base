# Guardrails de seguridad para Hermes Agent v0.16.0

Tres guardrails que operan **fuera del control del modelo** — interceptores en el
path de ejecución de tools y de orquestación, no prompts ni skills.
Implementados y probados contra el código v0.16.0 (46 tests pytest en verde,
cero regresiones sobre la suite existente).

## Qué se intercepta

### G1 — Confirmación humana dura (`plugins/guardrails/`)

Gate en el hook `pre_tool_call` del core (se evalúa en los 3 paths de ejecución
de tools; el modelo no puede saltárselo). Toda tool de la lista protegida queda
**bloqueada** hasta que confirmes por Telegram (botones Approve/Deny o
`/approve`/`/deny`), con resumen ELI5 de qué se va a hacer. Sin respuesta en
`timeout_seconds` → NO se ejecuta (el silencio es negación). Workers del kanban
y cron (sin canal interactivo) → bloqueo directo con instrucción de no
reintentar. El modo yolo NO salta este gate.

Protegidas por default: `send_message` (excepto hacia tu propio Telegram),
`mcp_oauth_manager`, y wildcards de Gmail send/delete/trash y Calendar
delete/update/cancel.

### G2 — Tope de costo + anti-cascada (`hermes_cli/guardrails_budget.py` + hooks en dispatcher)

- Lee el uso real (tokens y USD) de la base de sesiones SQLite, por ventana de
  1h y 24h, en cada tick del dispatcher.
- Umbral de **alerta** → aviso por Telegram (dedupe 1/hora).
- Umbral **duro** → crea el flag `~/.hermes/guardrails/dispatcher_paused.json`,
  el dispatcher deja de lanzar workers (los en curso terminan), y te avisa.
  Reanudar: `/guardrails resume`. Estado: `/guardrails status`.
- Anti-cascada estructural (activo aunque el budget esté off):
  `max_spawn`/`max_in_progress` con default 3 si no los configuraste, y
  profundidad máxima de auto-descomposición 2 (más allá, la tarea se ejecuta
  como hoja en vez de generar hijos).

### G3 — Resiliencia de provider

- `fallback_providers` en config activa la cadena de failover ya existente en
  Hermes: DeepSeek falla tras retries → conmuta a Anthropic in-place **dentro
  del mismo turno** (el mensaje no se pierde) → al turno siguiente reintenta
  DeepSeek automáticamente.
- Fix de caché: un agente que terminó en error de provider se expulsa del
  caché de sesión (antes quedaba "muerto" contaminando los turnos siguientes).
- Health-check en `/model`: una completion mínima (1 token, 10s timeout) valida
  el modelo nuevo ANTES de persistirlo; si no responde, mantienes el actual.
- Cada failover queda logueado (`provider_failover from=... to=... reason=...`,
  nunca secrets).

## Configuración (añadir a `~/.hermes/config.yaml`)

Ver `config-guardrails.yaml` en esta carpeta para el bloque completo listo
para pegar. Umbrales por default: alerta $1/h y $5/día; corte duro $3/h y
$10/día; respaldo en tokens 2M/h y 10M/día.

## Cómo desactivar cada guardrail

| Qué | Cómo |
|---|---|
| Todo | `guardrails.enabled: false` |
| Solo G1 (confirmación) | `guardrails.confirmation.enabled: false` (o quitar `guardrails` de `plugins.enabled`) |
| Solo corte de presupuesto | `guardrails.budget.enabled: false` (los límites de workers/profundidad siguen) |
| Límites de workers | setear `kanban.max_spawn` / `kanban.max_in_progress` explícitos (tus valores mandan) |
| Health-check de /model | `guardrails.provider.model_healthcheck: false` |
| Fallback de provider | borrar `fallback_providers` del config |
| Reanudar dispatcher pausado | `/guardrails resume` (o borrar `~/.hermes/guardrails/dispatcher_paused.json`) |

## Archivos tocados y por qué

**Nuevos:**
- `plugins/guardrails/` (8 archivos) — plugin G1 completo: gate, matcher con
  wildcards/exenciones, plantillas ELI5, lector de config, comando `/guardrails`.
- `hermes_cli/guardrails_budget.py` — módulo G2: queries de uso, evaluación de
  umbrales, flag de pausa (fail-safe), notificación con dedupe.
- `tests/test_guardrails_g1.py` (22 tests), `_g2.py` (8), `_g3.py` (16).

**Modificados (388 líneas añadidas, 6 borradas en total):**
- `tools/approval.py` — 2 cambios aditivos: accessor público del callback de
  notificación y timeout opcional en la espera de aprobación (G1 reutiliza la
  infraestructura de aprobación existente).
- `hermes_cli/kanban_db.py` — kill-switch al inicio de `dispatch_once` (campo
  `paused` en `DispatchResult`) y límite de profundidad en
  `decompose_triage_task` (G2).
- `gateway/kanban_watchers.py` — evaluación de presupuesto por tick + defaults
  conservadores de workers (G2).
- `gateway/run.py` — eviction del agente cacheado tras fallo de provider (G3).
- `gateway/slash_commands.py` — health-check en los 2 sitios de switch de
  `/model` (G3).
- `agent/chat_completion_helpers.py` — log estructurado de failover (G3).

## Criterios de aceptación → tests

| Criterio | Test |
|---|---|
| (a) tool protegida BLOQUEADA sin confirmación | `test_guardrails_g1.py::test_protected_tool_blocked_*` |
| (b) solo-lectura pasa sin fricción | `test_guardrails_g1.py::test_readonly_tool_passes` |
| (c) tope de costo corta y avisa | `test_guardrails_g2.py::test_budget_hard_cut_and_alert` |
| (d) límite workers/recursión impide cascada | `test_guardrails_g2.py::test_max_spawn_caps_cascade` (19 tareas → ≤3 spawns) y `::test_decompose_depth_limit` |
| (e) fallo de provider hace failover sin caer | `test_guardrails_g3.py::TestFailoverSwitchesProvider` |

Correr: `cd ~/.hermes/hermes-agent && venv/bin/pytest tests/test_guardrails_g*.py -q`

## Nota operativa

Los cambios al core viven en tu clon local. Un `hermes update` futuro puede
pisarlos: guarda este patch y re-aplícalo (`git apply`) tras actualizar, o
revisa si el update ya trae equivalentes.
