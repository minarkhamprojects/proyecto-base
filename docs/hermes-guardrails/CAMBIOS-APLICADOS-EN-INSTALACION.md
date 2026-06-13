# Cambios aplicados durante la instalación de los Guardrails — feedback para el autor del patch

**Fecha:** 2026-06-12
**Entorno:** Mac mini (macOS, Python 3.11.15), Hermes Agent v0.16.0, instalación en `~/.hermes/hermes-agent`.
**Patch de partida:** `hermes-guardrails-v0.16.0.patch` (branch `claude/hermes-security-guardrails-w1fgma`).
**Estado:** todo aplicado en el *working tree* (sin commit ni push, por petición del usuario). Suite de tests: **46 → 76 passed**.

> Resumen para ti (autor del patch): el patch aplicó limpio y los 46 tests pasaron, pero al ponerlo en marcha en un entorno real aparecieron **4 bugs** y **1 hueco de cobertura** que no se ven en los tests unitarios. Abajo va cada uno con causa, fix y archivos, para que los incorpores al patch canónico. También hay notas de entorno (macOS/launchd, multi-perfil) relevantes para futuras instalaciones.

---

## 0. Lo que SÍ funcionó del patch tal cual

- `git apply --check` limpio contra v0.16.0 público.
- 46 tests verdes.
- G1 (gate de confirmación) intercepta correctamente `send_message` y tools `mcp_*`.
- G2 anti-cascada (límites `max_spawn`/`max_in_progress`/profundidad) aplica al arrancar el dispatcher.
- G3 (failover + health-check de `/model`) operativo.

---

## 1. BUG — G2: `asyncio.get_event_loop()` en hilo worker (rompía la evaluación de presupuesto)

**Archivo:** `gateway/kanban_watchers.py` (notifier de G2).

**Síntoma:** en cada tick del dispatcher, log `ERROR ... budget evaluate_and_act failed` con
`RuntimeError: There is no current event loop in thread 'asyncio_N'`. El error se tragaba por el
fail-open, así que **la evaluación de presupuesto se saltaba por completo** (el corte por USD/tokens
nunca se evaluaba ni notificaba). Los tests no lo detectan porque llaman a `evaluate_and_act`
directamente con un `notify_fn` de prueba; no reproducen el contexto "hilo worker + Telegram".

**Causa:** `_make_budget_notify()` se ejecuta dentro de `asyncio.to_thread(_budget_tick)` (hilo sin
event loop). Ahí llamaba a `asyncio.get_event_loop()`, que en Python 3.11 lanza `RuntimeError`.

**Fix:** capturar el loop en el contexto async del dispatcher y cerrar sobre él.
```python
# antes del 'while self._running:' (contexto async):
_dispatcher_loop = asyncio.get_running_loop()
...
# dentro de _make_budget_notify(), en vez de asyncio.get_event_loop():
loop = _dispatcher_loop
if loop is None:
    return None
```

**Recomendación:** nunca llamar `get_event_loop()` desde código que corre en `to_thread`; capturar
`get_running_loop()` arriba y pasarlo por `run_coroutine_threadsafe`.

---

## 2. HUECO DE COBERTURA — G1 solo gateaba por NOMBRE de tool; el envío real va por `terminal`

**Archivos:** `plugins/guardrails/matcher.py`, `plugins/guardrails/gconfig.py`, los 3 `config.yaml`.

**Síntoma:** smoke test G1 — *"envía un correo a X"* — el correo **salió sin pedir confirmación**.

**Causa raíz:** en este entorno el correo/calendario NO se envían con `send_message` ni con tools
`mcp_*gmail*`. Se envían ejecutando la skill `google-workspace` (`scripts/google_api.py`) **a través
de la tool `terminal`** (arg `command`), y también es posible vía `execute_code` (arg `code`). El
matcher del patch solo compara el **nombre** de la tool contra `protected_tools`, así que un
`terminal` que corre `google_api.py gmail send ...` nunca matcheaba. (Confirmado en logs:
`Tool terminal ... google_api.py gmail send`.) Los 46 tests pasan porque prueban la lógica con tools
MCP, no la vía skill+terminal.

**Fix:** se añadió matching **por contenido de argumento** al matcher, vía un campo nuevo `match_args`:

- `_normalize_entry()` ahora reconoce `match_args: {arg_key: [globs]}`.
- Nuevo `_args_match_protect()`: matchea (case-insensitive) el valor de `args[arg_key]` contra los globs.
- `is_protected()`: si una entrada tiene `match_args`, el nombre **no basta**; debe matchear también un
  patrón del comando. Si no matchea, se **continúa** con la siguiente entrada (no protege). Retrocompatible:
  entradas sin `match_args` se comportan igual que antes.

Entradas añadidas a `protected_tools` (en `gconfig.py` defaults embebidos y en los 3 `config.yaml`):
```yaml
- name: terminal
  match_args:
    command:
    - "*google_api.py*gmail*send*"
    - "*google_api.py*gmail*reply*"
    - "*google_api.py*calendar*delete*"
    - "*google_api.py*calendar*create*"
    - "*google_api.py*drive*delete*"
    - "*google_api.py*drive*share*"
    - "*gmail*send*"
    - "*gmail*reply*"
    - "*calendar*delete*"
    - "*imsg*send*"
    - "*sendmail*"
    - "*msmtp*"
    - "* mail -s *"
- name: execute_code
  match_args:
    code:
    - "*google_api.py*gmail*send*"
    - "*gmail*send*"
    - "*smtplib*"
    - "*imsg*send*"
```
Comandos benignos (`ls`, `git`, `gmail search`, etc.) NO matchean → cero fricción.

**Recomendación:** incluir `match_args` en el patch canónico, o al menos documentar que cualquier
instalación que envíe/borre vía skills-por-shell necesita gatear `terminal`/`execute_code` por contenido.
**LIMITACIÓN honesta:** es defensa por patrones (best-effort), no un sandbox; comandos ofuscados o
muy distintos podrían evadirla.

---

## 3. BUG — G1 buscaba el canal de confirmación con la clave de sesión equivocada

**Archivo:** `plugins/guardrails/confirmation.py`.

**Síntoma:** una vez gateado `terminal`, en una sesión **interactiva real de Telegram** el gate
bloqueaba con *"esta sesión no tiene canal interactivo"* (hard-deny), aunque el usuario estaba ahí.
Es decir, sobre-bloqueo: ni siquiera se podía aprobar.

**Causa:** el hook resolvía la clave así:
```python
current_session = session_id or get_current_session_key(default="")
```
`session_id` es la id **interna** del agente (`20260609_211111_...`), pero el gateway registra el
`notify_cb` bajo la **clave del gateway** (`agent:main:telegram:dm:<chat_id>`), que es justo lo que
devuelve `tools.approval.get_current_session_key()`. Al priorizar `session_id`, `get_gateway_notify_cb()`
devolvía `None` → "sin canal" → bloqueo. (El flujo de aprobación nativo, `check_all_command_guards`,
usa `get_current_session_key()`.)

**Fix:** priorizar la clave del gateway, con `session_id` solo como respaldo:
```python
current_session = get_current_session_key(default="") or session_id or ""
notify_cb = get_gateway_notify_cb(current_session) if current_session else None
if notify_cb is None and session_id and session_id != current_session:
    alt_cb = get_gateway_notify_cb(session_id)
    if alt_cb is not None:
        current_session = session_id
        notify_cb = alt_cb
```

**Recomendación:** en el patch canónico, resolver la clave de sesión igual que el flujo de aprobación
nativo (`get_current_session_key()`), no con el `session_id` del agente. Este bug estaba **latente**
desde el inicio; no se veía porque el envío real nunca llegaba al gate (iba por `terminal`).

---

## 4. BUG — G2: el query de presupuesto sobre-estimaba (corte falso permanente)

**Archivo:** `hermes_cli/guardrails_budget.py` → `get_usage()`.

**Síntoma:** corte real en vivo: *"⛔ CORTE AUTOMÁTICO: $8.86/h ≥ $3.00/h"*. Pero el usuario no había
gastado eso en una hora. Y `/guardrails resume` no servía: al siguiente tick se re-pausaba.

**Causa:** el query
```sql
... FROM sessions WHERE COALESCE(ended_at, strftime('%s','now')) >= ?
```
incluye **toda sesión abierta** (ended_at NULL → ahora ≥ ventana) y suma su **costo de vida completo**.
En este entorno había **728 sesiones abiertas** (sesiones DM de Telegram que viven días); su costo
acumulado se atribuía a "esta última hora" → $8.86/h permanente. El comentario del código asumía que
sobre-estimar es "conservador/correcto", pero con sesiones de larga vida vuelve el corte inservible.

**Fix:** medir lo **iniciado en la ventana**:
```sql
... FROM sessions WHERE started_at >= ?
```
Capta cascadas (los workers nuevos tienen `started_at` reciente) e ignora sesiones viejas de larga vida.

**Datos de validación (perfil default):**
- Método viejo (lifetime de sesiones abiertas): **$8.87/h** (728 sesiones).
- Método corregido (`started_at` última hora): **$0.00**; 24h: **$0.55** (101 sesiones).

**Nota importante para una corrección más fina:** la tabla `messages` tiene `token_count` **pero está
TODO en NULL** en este esquema, así que NO se puede medir tokens por-mensaje en la ventana; por eso los
tokens también salen de `sessions.started_at`. **LIMITACIÓN:** una única sesión interactiva muy cara
*dentro* de la ventana se sub-cuenta (su `started_at` es viejo); los límites estructurales de
workers/profundidad quedan como guardia principal. Si se quiere precisión real de gasto por ventana,
hace falta una fuente de costo por-turno con timestamp (no existe hoy en `state.db`).

---

## 5. UX — ELI5 mostraba el comando crudo en vez de la acción legible

**Archivo:** `plugins/guardrails/eli5.py`.

**Síntoma:** cuando el gate disparaba para un `terminal` (gmail send / calendar create), el prompt de
confirmación mostraba el comando shell crudo y truncado, no la acción real.

**Fix:** `_eli5_terminal` ahora parsea (shlex) el comando y enruta a plantillas legibles:
- `gmail send/reply` → `→ Para / Asunto / Cuerpo`.
- `imsg send` → `→ Para / Texto`.
- `calendar create/update` → `→ Resumen / Inicio / Fin (+ Lugar / Invitados)`.
- `calendar delete` → `→ Evento (ID) / Calendario`.
- otros comandos sensibles (drive delete, etc.) → muestran el comando.

Helpers añadidos: `_shell_tokens`, `_extract_flags`, `_eli5_gmail_send`, `_eli5_imsg_send`, `_eli5_calendar`.

**Recomendación:** incluir plantillas ELI5 para la vía terminal en el patch canónico; el prompt legible
es clave para que el usuario entienda qué aprueba.

---

## 6. DECISIÓN DE POLÍTICA — crear eventos: interactivo vs subagente

**Contexto investigado (para tu conocimiento):**
- **Workers de kanban** y **cron** corren en proceso aparte / contexto limpiado → **no-interactivos** →
  `notify_cb is None` → **hard-block** (correcto: un pendiente autónomo no crea/borra solo).
- **Subagentes delegados dentro de un turno de Telegram** **heredan** la clave de sesión y el `notify_cb`
  del padre (corren en un `ThreadPoolExecutor` que hereda los contextvars) → para el gate **parecen
  interactivos**. Por tanto una política "bloquea si no-interactivo" **NO** distingue al subagente-en-turno
  del usuario.

**Decisión del usuario:** mantener `calendar create` **gateado para que pregunte al usuario** (1 toque).
Esto, además, hace que un intento de creación por subagente-en-turno **le aparezca al usuario** para
aprobar/denegar. kanban/cron siguen bloqueados. Borrar/enviar correo siempre piden confirmación.

**Señal disponible para el futuro:** si se quiere "cero fricción para el usuario + bloquear subagentes
en turno", existe `agent._delegate_depth` / `agent._subagent_id`, y un callback de aprobación por-hilo
de subagente (`terminal_tool.set_approval_callback`, default `_subagent_auto_deny`). No se cableó al
guardrail en esta instalación.

---

## 7. Archivos tocados (sobre el patch base)

**Núcleo:**
- `gateway/kanban_watchers.py` — fix event-loop (§1).
- `hermes_cli/guardrails_budget.py` — fix query `get_usage` (§4).

**Plugin G1:**
- `plugins/guardrails/matcher.py` — `match_args` (§2).
- `plugins/guardrails/gconfig.py` — defaults con `terminal`/`execute_code` (§2).
- `plugins/guardrails/confirmation.py` — clave de sesión (§3).
- `plugins/guardrails/eli5.py` — plantillas legibles terminal/calendar (§5).

**Config (los 3 perfiles):**
- `~/.hermes/config.yaml`, `~/.hermes/profiles/emma/config.yaml`, `~/.hermes/profiles/rox/config.yaml`
  — sección `guardrails`, `fallback_providers`, `plugins.enabled: [guardrails]`, y entradas
  `terminal`/`execute_code` en `protected_tools`.

**Tests (46 → 76):**
- `tests/test_guardrails_g1_terminal.py` (nuevo) — matching por contenido + ELI5 terminal/calendar.
- `tests/test_guardrails_g1.py` — `TestSessionKeyMismatch` (§3).
- `tests/test_guardrails_g2.py` — `test_old_long_lived_session_not_counted_in_window` (§4).

---

## 8. Notas de entorno (relevantes para el patch/instalador)

1. **macOS usa launchd, no systemctl.** El `INSTALL.md` dice `systemctl --user restart hermes-gateway`,
   que no existe en macOS. Aquí los gateways son LaunchAgents: `ai.hermes.gateway`, `ai.hermes.gateway-emma`,
   `ai.hermes.gateway-rox`. Reinicio: `launchctl kickstart -k gui/$(id -u)/<label>`.
   Sugerencia: detectar el SO en el INSTALL y dar el comando correcto.

2. **Multi-perfil: los perfiles NO heredan la config global.** Cada perfil
   (`HERMES_HOME=~/.hermes/profiles/<n>`) carga **solo su propio** `config.yaml` fusionado sobre los
   defaults del core; la `~/.hermes/config.yaml` global **no** los alcanza. Hubo que añadir la config de
   guardrails a los 3. Sugerencia: documentarlo en el INSTALL (o proveer un script que la replique por perfil).

3. **`plugins.enabled` es allow-list estricta y debe ser una lista YAML real.** Un perfil tenía
   `plugins.enabled: '[]'` como **string** (malformado) → el loader lo trata como `None` → el plugin no
   carga. Hubo que convertirlo a lista real `[guardrails]`.

4. **Modelo de fallback:** el bloque trae `claude-sonnet-4-5`; el usuario confirmó que existe en su cuenta.
   (El comentario del config sugiere verificar con `/model`.)

---

## 9. Validación end-to-end (en vivo, Telegram)

- **G1 correo:** intercepta `terminal gmail send` → prompt legible → **Deny detuvo el envío** ✅.
- **G1 calendario:** lectura libre; `calendar create` → prompt legible (Resumen/Inicio/Fin) ✅.
- **G1 worker:** simulación determinística con la config real → crear/borrar/enviar **bloqueados**
  ("no reintentes"); comando normal pasa ✅.
- **G2:** corte real disparado y notificado por Telegram (valida también el fix §1); tras el fix §4,
  dispatchers reanudados y **sin re-pausa** ✅.
- **G3:** activo (tests) ✅.

---

## 10. TL;DR de recomendaciones para el patch canónico

1. `kanban_watchers.py`: `get_running_loop()` capturado, nunca `get_event_loop()` en hilo (§1).
2. `confirmation.py`: resolver la clave con `get_current_session_key()` (§3).
3. `guardrails_budget.py`: `get_usage` por `started_at` (o fuente de costo por-ventana real) (§4).
4. `matcher.py` + config: gatear `terminal`/`execute_code` por contenido (`match_args`) para instalaciones
   que envían/borran vía skills-por-shell (§2).
5. `eli5.py`: plantillas legibles para la vía terminal (§5).
6. INSTALL: launchd en macOS + replicación de config por perfil + `plugins.enabled` como lista real (§8).

*(Todos los cambios viven en el working tree local; reaplicar tras un `hermes update`.)*
