# PLAN.md — Guardrails de seguridad para Hermes Agent v0.16.0

> Plan de implementación accionable (generado con Fable 5 como arquitecto, verificado contra el clon v0.16.0).
> Construye sobre GOAL.md y los mapas 01–03 (ya validados).
> Convención de rutas: `REPO` = `~/.hermes/hermes-agent`; `PLUGIN` = plugin `guardrails` (ver §0). Las líneas citadas están verificadas contra el clon v0.16.0; re-verificar con `grep -n` antes de editar.

## 0. Arquitectura general

Un único **plugin** `guardrails` concentra G1 (hook `pre_tool_call`) y el comando `/guardrails` (status/pausa/resume de G2). G2 y G3 requieren parches mínimos en el core (`REPO`) porque viven en el dispatcher y el gateway, fuera del alcance de hooks de plugin. Toda la configuración cuelga de una sección nueva `guardrails:` en `~/.hermes/config.yaml` (accesible vía `cfg_get` sin tocar el loader — mapa 1).

Hallazgo clave que mejora el diseño de G1: **ya existe una infraestructura completa de aprobación bloqueante en gateway** (`tools/approval.py:1172 _await_gateway_decision`, cola por sesión, comandos `/approve`–`/deny`, botones inline de Telegram vía `send_exec_approval` en `gateway/platforms/telegram.py:2697`, y timeout con default-deny). G1 la reutiliza casi entera.

---

## 1. G1 — Confirmación humana dura

### 1.1 Decisión de diseño: bloqueo síncrono del tool call (NO cola de pendientes)

Elegido: **bloqueo síncrono con timeout y default-deny**, reutilizando `tools/approval.py`.

Justificación: (1) la infraestructura ya existe completa y probada en producción — cola FIFO por sesión (`_gateway_queues`), `/approve`–`/deny`, botones inline de Telegram, heartbeat anti-watchdog y timeout con "silence is not consent"; (2) preserva la semántica del turno: la tool devuelve resultado o un mensaje BLOCKED definitivo, sin necesidad de persistir/reproducir tool calls fuera del turno; (3) una cola de aprobación posterior exigiría re-ejecutar la call con contexto posiblemente obsoleto (el email que se aprobó podría ya no ser el que se envía) — más invasivo y más peligroso.

### 1.2 Archivos nuevos (todos en `PLUGIN`)

| Archivo | Contenido |
|---|---|
| `plugin.yaml` | `name: guardrails`, `version: 1.0.0`, `hooks: [pre_tool_call]` |
| `__init__.py` | `register(ctx)`: hook `pre_tool_call` + comando `/guardrails` |
| `confirmation.py` | Lógica G1 (hook + espera de confirmación) |
| `matcher.py` | Matching de tools protegidas: `fnmatch` sobre nombre + reglas sobre args (`exempt_args`) |
| `eli5.py` | Render del resumen ELI5 por tool (plantillas por nombre; fallback genérico con args truncados y secrets redactados) |
| `gconfig.py` | Lector compartido de la sección `guardrails:` (usa `hermes_cli.config.load_config` + `cfg_get`) |
| `commands.py` | Handler de `/guardrails` (status/pause/resume; usa la API de G2 §2.1) |
| tests del plugin | Ver §5 |

### 1.3 Modificación de core (inevitable, mínima y aditiva): `REPO/tools/approval.py`

1. Nuevo accessor público (~8 líneas), debajo de `register_gateway_notify` (línea 641):
   ```python
   def get_gateway_notify_cb(session_key: str):
       """Public accessor for guardrail plugins; returns the per-session notify cb or None."""
       with _lock:
           return _gateway_notify_cbs.get(session_key)
   ```
2. Parámetro opcional `timeout_seconds: Optional[int] = None` en `_await_gateway_decision` (línea 1172): si viene, sustituye al `approvals.gateway_timeout` (línea 1228). Backward-compatible.

Nada más se toca en el core para G1. El gate es insaltable porque `get_pre_tool_call_block_message()` (`hermes_cli/plugins.py:1852`) se invoca en los tres paths de ejecución: `agent/tool_executor.py:346` (concurrente), `:837` (secuencial) y `model_tools.py:1031` (dispatcher) — mapa 1.

### 1.4 Config (`guardrails.confirmation`)

```yaml
guardrails:
  enabled: true                      # master switch de los 3 guardrails
  confirmation:
    enabled: true
    timeout_seconds: 300             # sin respuesta → DENY
    respect_yolo: false              # /yolo NO salta este gate
    non_interactive_action: deny     # workers kanban / cron sin canal de confirmación → bloquear
    allow_session_scope: false       # true habilita "aprobar para toda la sesión" por tool
    protected_tools:                 # fnmatch sobre el nombre real del registry
      - name: "send_message"         # email/SMS/WhatsApp/Slack... (tools/send_message_tool.py:166)
        exempt_args:                 # sin fricción para avisarle al propio Min
          target: "telegram:8076241384"
      - name: "mcp_oauth_manager"    # revocación/gestión de tokens OAuth
      - name: "mcp_*gmail*send*"
      - name: "mcp_*gmail*delete*"
      - name: "mcp_*gmail*trash*"
      - name: "mcp_*calendar*delete*"
      - name: "mcp_*calendar*update*"
      - name: "mcp_*event*cancel*"
    # opcionales, comentados por defecto (fricción alta):
    # - name: "write_file"
    # - name: "patch"
    # - name: "terminal"             # ya cubierto por dangerous-command approval
```

Defaults seguros: si la sección no existe, el plugin usa exactamente esta lista embebida (deny-by-default para las tools del incidente). `guardrails.confirmation.enabled: false` desactiva solo G1.

### 1.5 Flujo de runtime (paso a paso)

1. El modelo emite una tool call → `tool_executor` llama `get_pre_tool_call_block_message(tool_name, args, session_id, ...)` → dispara el hook del plugin.
2. `matcher.py`: si `tool_name` no matchea `protected_tools` (o matchea una `exempt_args`) → `return None` → la tool se ejecuta sin fricción (criterio (b)).
3. Si matchea: `session_key = approval.get_current_session_key()`; `notify_cb = approval.get_gateway_notify_cb(session_key)`.
4. **Sin canal** (`notify_cb is None`: worker kanban subprocess, cron, batch) → según `non_interactive_action` (default `deny`): `{"action": "block", "message": "GUARDRAIL: '<tool>' requiere confirmación humana y esta sesión no tiene canal interactivo. NO reintentes ni busques una vía alternativa; usa kanban_block/comenta la tarea y espera al usuario."}`.
5. **Con canal** (sesión Telegram del gateway): el plugin construye `approval_data = {"command": "<resumen compacto tool+args>", "description": "<ELI5>", "pattern_key": "guardrail:<tool>", "pattern_keys": [...], "allow_permanent": False}` y llama `approval._await_gateway_decision(session_key, notify_cb, approval_data, surface="guardrail", timeout_seconds=cfg)`. El hilo del agente queda bloqueado; el watchdog no lo mata (heartbeats).
6. El gateway entrega el prompt por el callback ya registrado por sesión (`gateway/run.py:14296 _approval_notify_sync`, registrado en `:14467`), que en Telegram renderiza botones inline Approve/Deny (`telegram.py:2697 send_exec_approval`).
7. Respuesta del usuario: botón inline, o texto `/approve` | `/deny` (ya ruteados a `resolve_gateway_approval`, `approval.py:666`).
8. Resultado: `choice in {"once","session","always"}` → el hook devuelve `None` (la tool se ejecuta una vez; "session" solo persiste vía `approve_session` si `allow_session_scope: true`; "always" se trata como "once" — `allow_permanent: False` evita allowlist permanente). `choice == "deny"` o timeout → block.

Protocolo del mensaje Telegram (campos `command`/`description` que renderiza `_approval_notify_sync`):

```
✋ CONFIRMACIÓN REQUERIDA
Hermes quiere: ENVIAR UN EMAIL
  → Para: bob@example.com
  → Asunto: "Re: presupuesto"
  → Primeras líneas: "Hola Bob, ..."
Si no respondes en 5 min, NO se hará.
[✅ Approve]  [❌ Deny]      (o /approve · /deny)
```

`eli5.py` tiene plantillas específicas para `send_message` (canal, destinatario, asunto, primeras ~200 chars), `mcp_oauth_manager` (operación + servicio) y genérica para `mcp_*` (args truncados a 400 chars, claves tipo `*token*`/`*key*`/`*password*` redactadas).

---

## 2. G2 — Tope de costo/tokens + límites de cascada

### 2.1 Archivos nuevos

| Archivo | Contenido |
|---|---|
| `REPO/hermes_cli/guardrails_budget.py` | **Módulo nuevo en el core** (el dispatcher no puede depender de un plugin de usuario): queries a SessionDB, evaluación de umbrales, flag de pausa, notificación |
| `PLUGIN/commands.py` | `/guardrails status|resume|pause` — solo llama a `hermes_cli.guardrails_budget` |
| `~/.hermes/guardrails/dispatcher_paused.json` | (runtime) flag persistente: `{"reason", "created_at", "window", "value_usd", "threshold_usd", "notified_at"}` |

API de `guardrails_budget.py`:
- `get_usage(window_seconds: int) -> Usage(tokens:int, cost_usd:float)` — SQLite read-only sobre `~/.hermes/state.db` (`hermes_state.py` `DEFAULT_DB_PATH`, tabla `sessions`):
  ```sql
  SELECT COALESCE(SUM(input_tokens + output_tokens + cache_read_tokens + cache_write_tokens), 0),
         COALESCE(SUM(COALESCE(actual_cost_usd, estimated_cost_usd, 0)), 0)
  FROM sessions
  WHERE COALESCE(ended_at, strftime('%s','now')) >= :window_start
  ```
  Cuenta cualquier sesión **activa dentro de la ventana** (sobreestima → conservador → correcto para un tope de gasto). Ventanas: hora = `now-3600`, día = `now-86400`. Conexión con `timeout=2s` y fail-open con log si la BD no está disponible.
- `evaluate(cfg) -> BudgetStatus` con `level ∈ {ok, alert, hard}` + métricas (el peor nivel gana).
- `is_dispatch_paused() -> bool` / `set_paused(reason, metrics)` / `clear_paused()` — sobre el JSON flag. Flag ilegible/corrupto → tratar como **pausado** (fail-safe).
- `evaluate_and_act(adapter=...)` — evalúa, notifica (dedupe 1/h vía `notified_at`), pausa si `hard`.
- `notify_telegram(text)` — patrón del notifier existente (`gateway/kanban_watchers.py:303-307`).

### 2.2 Modificaciones de core (exactas)

1. **`REPO/hermes_cli/kanban_db.py` (`dispatch_once`, al inicio, ~línea 6069):** kill-switch persistente — si `is_dispatch_paused()`, devolver `DispatchResult` vacío con campo nuevo `paused=True` (default False para no romper tests existentes). Cubre también el daemon externo `hermes kanban daemon`.
2. **`REPO/gateway/kanban_watchers.py:1015-1018`** (loop del dispatcher, antes de `_auto_decompose_tick` y `_tick_once`): `evaluate_and_act()` en `asyncio.to_thread`; si `hard` → `continue` (ni decompose ni dispatch este tick).
3. **`REPO/hermes_cli/kanban_db.py:4385`** (`decompose_triage_task`, al inicio) — límite de profundidad con los parent links existentes (`task_links`), CTE recursiva (tope 32, DAG garantizado por `_would_cycle`). Si `depth >= guardrails.workers.max_decompose_depth` (default 2): **no fan-out** — promover la tarea triage a `todo` como hoja (evita reintentos cada tick), `task_event` con razón, devolver `None`.
4. **`REPO/gateway/kanban_watchers.py:620,628`** — defaults conservadores si el usuario no seteó nada: `max_spawn` → `guardrails.workers.max_spawn_default` (3); ídem `max_in_progress` (3). Log informativo.

### 2.3 Config

```yaml
guardrails:
  budget:
    enabled: true
    hourly_usd_alert: 1.0
    hourly_usd_hard: 3.0
    daily_usd_alert: 5.0
    daily_usd_hard: 10.0
    hourly_tokens_hard: 2000000      # red de seguridad si el provider no reporta costo
    daily_tokens_hard: 10000000
    notify_chat_id: "8076241384"
  workers:
    max_spawn_default: 3             # solo aplica si kanban.max_spawn no está seteado
    max_in_progress_default: 3
    max_decompose_depth: 2
```

Con la sección ausente se usan estos mismos valores; `budget.enabled: false` desactiva el corte pero deja los límites de workers/profundidad (que son los que matan la cascada).

### 2.4 Flujo de runtime (alerta → corte → aviso)

1. Tick del watcher (60s): `evaluate_and_act()` consulta SessionDB (hora y día).
2. **Alerta** → Telegram: `"⚠️ Presupuesto: $1.12 en la última hora (alerta: $1.00). El dispatcher sigue activo. Corte duro: $3.00/h."` (dedupe 1/h).
3. **Duro** → `set_paused()` + Telegram: `"⛔ CORTE AUTOMÁTICO: $3.20/h ≥ $3.00/h. Dispatcher kanban PAUSADO (workers en curso terminan; no se lanzan nuevos). Reanudar: /guardrails resume"`.
4. Ticks siguientes: `dispatch_once` ve el flag y retorna sin spawnear. Workers en curso terminan solos (o los corta el `max_runtime` SIGTERM existente).
5. `/guardrails resume` → `clear_paused()`. `/guardrails status` → uso actual vs umbrales.
6. Siempre (aunque `budget.enabled: false`): cascada imposible — `max_spawn` ≤ 3, profundidad < 2, `auto_decompose_per_tick` ya capa a 3/tick.

---

## 3. G3 — Fallback de provider

### 3.1 Config (la cadena ya existe: `agent/chat_completion_helpers.py:1045`, leída en `agent/agent_init.py:926-947`)

```yaml
model:
  provider: "deepseek"
  default: "deepseek-chat"

fallback_providers:
  - provider: "anthropic"
    model: "claude-sonnet-4-5"   # verificar nombre exacto disponible
```

Requisito: `ANTHROPIC_API_KEY` en `~/.hermes/.env` (NO lo escribimos nosotros). La recuperación del primario ya es automática al inicio de cada turno (`agent/agent_runtime_helpers.py:908 restore_primary_runtime`).

### 3.2 Fix de caché contaminada

**`REPO/gateway/run.py:~14544`** — en la rama `if not final_response:`, antes del `return`: si `result.get("failed")` o `_looks_like_gateway_provider_error(error)` → `self._evict_cached_agent(session_key)` (helper ya existente, lo usa `/model`). Factorizar en `_maybe_evict_failed_agent(self, session_key, result)` para testearlo aislado. ~8 líneas.

### 3.3 Health-check en `/model`

**`REPO/gateway/slash_commands.py`** — helper `_validate_model_route()`: chat completion mínima (max_tokens=1, timeout 10s, en `asyncio.to_thread`) vía `resolve_provider_client`. Gateado por `guardrails.provider.model_healthcheck` (default `true`). Se invoca en los dos sitios de switch (picker inline ~:1044-1067 y comando de texto ~:1195-1257), después de `_switch_model(...)` y **antes** de mutar el agente cacheado y de persistir `_session_model_overrides`. Si falla: no se persiste nada; responder `"❌ El modelo '<m>' via <provider> no responde (<categoría, sin secrets>). Mantengo <modelo actual>."`. Con esto `/new` deja de heredar estado roto.

### 3.4 Log estructurado de failover

`try_activate_fallback` (~`chat_completion_helpers.py:1045`, donde ya se bufferea el 🔄): `logger.warning("provider_failover from=%s/%s to=%s/%s reason=%s session=%s", ...)` — solo nombres y categoría de error, nunca claves.

### 3.5 Flujo de runtime

1. DeepSeek falla N retries → `conversation_loop.py:2572` → `_try_activate_fallback`.
2. La cadena muta el agente a Anthropic in-place, resetea retries, el turno continúa → **el mensaje del usuario no se pierde**.
3. Usuario ve el 🔄 + log estructurado.
4. Turno siguiente: `restore_primary_runtime()` reintenta DeepSeek.
5. Si TODO falla: error sanitizado + caché invalidada (§3.2) → el siguiente mensaje arranca con agente limpio.

---

## 4. Esquema completo de `guardrails:`

Unión de §1.4 + §2.3 + `provider.model_healthcheck` (§3.3); `guardrails.enabled: false` apaga los tres. README del plugin documenta: qué se intercepta, cada umbral, y cómo desactivar cada guardrail (`confirmation.enabled`, `budget.enabled`, `provider.model_healthcheck`, borrar `fallback_providers`).

## 5. Plan de tests (pytest, sin APIs reales ni Telegram real)

`REPO/tests/test_guardrails_g1.py`, `_g2.py`, `_g3.py`. Correr: `venv/bin/python -m pytest tests/test_guardrails_*.py`.

**G1** (mocks: hook a mano o monkeypatch de `invoke_hook`; `notify_cb` falso; resolución desde `threading.Thread` con `resolve_gateway_approval`):
- `test_protected_tool_blocked_without_confirmation` **(criterio a)**: timeout 0 sin resolver → block.
- `test_protected_tool_blocked_non_interactive`: sin notify cb (worker/cron) → block con "no reintentes".
- `test_readonly_tool_passes` **(criterio b)**: tool no listada → `None`, notify NO llamado.
- `test_approval_unblocks_execution`: resuelve "once" → `None`; ELI5 contiene destinatario/asunto.
- `test_deny_and_timeout_block`.
- `test_wildcard_and_exempt_args`: `mcp_google_calendar_delete_event` matchea; `send_message(target="telegram:8076241384")` pasa.
- `test_yolo_does_not_bypass`.

**G2** (mocks: `tmp_path/state.db` con schema real + inserts sintéticos; kanban DB en memoria; `spawn_fn` stub; notificador falso):
- `test_budget_hard_cut_and_alert` **(criterio c)**: $4/h → hard + pausa + aviso; $1.5/h → alert sin pausa; dedupe.
- `test_dispatch_once_respects_pause_flag`.
- `test_decompose_depth_limit` **(criterio d, recursión)**: root→hijo→nieto, límite 2 → sin hijos, promovida a `todo`.
- `test_max_spawn_caps_cascade` **(criterio d, workers)**: 19 ready + max_spawn=3 → spawn ≤ 3 (reproduce el incidente).
- `test_resume_clears_flag`.
- `test_corrupt_flag_fails_safe`.

**G3** (mocks: provider stub; monkeypatch de `resolve_provider_client`):
- `test_failover_switches_provider` **(criterio e)**: cadena de 1 → muta agente; agotada → False.
- `test_restore_primary_next_turn`.
- `test_cache_evicted_on_provider_failure` (helper `_maybe_evict_failed_agent` aislado).
- `test_model_healthcheck_blocks_bad_override`.
- `test_get_fallback_chain_parsing` (precedente: `tests/test_empty_model_fallback.py`).

## 6. Orden de implementación y riesgo

| # | Pieza | Riesgo | Qué puede romper |
|---|---|---|---|
| 1 | G3 config (`fallback_providers`) | **Nulo** | Nada; reversible |
| 2 | G1 plugin + accessor/timeout en `approval.py` | **Bajo** | Cambios aditivos. Tool calls concurrentes protegidas encolan FIFO (aceptable) |
| 3 | G3 cache fix | **Bajo** | Eviction de más = reconstruir agente (sin pérdida de estado) |
| 4 | G2 budget + checks en watcher/`dispatch_once` | **Medio** | Corazón del dispatcher: todo fail-open salvo el flag (fail-safe); `paused` con default |
| 5 | G2 depth limit + defaults max_spawn | **Medio** | Cambia semántica de descomposición profunda (se ejecuta como hoja) |
| 6 | G3 health-check `/model` | **Medio-bajo** | Timeout corto + desactivable por config |

Tras tocar el core, guardar `git diff` para re-aplicar tras `hermes update` (documentar en README).

## 7. Decisiones que requieren OK del usuario

1. **¿Existe `ANTHROPIC_API_KEY` en `~/.hermes/.env`?** Sin ella, el failover a Anthropic fallará (alternativa: `openrouter`).
2. **Umbrales de presupuesto**: ¿valen $1/h alerta, $3/h corte, $5/día alerta, $10/día corte? (El incidente fue ~$50-100/24h; esto lo habría cortado ~20x antes.)
3. **`send_message` exenta hacia `telegram:8076241384`**: ¿confirmas que los mensajes de Hermes hacia tu propio Telegram NO piden confirmación?
