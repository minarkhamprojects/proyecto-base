# Mapa 3/3 — Errores de provider y fallback (Hermes Agent v0.16.0)

> Exploración sobre el repo público en HEAD (= v0.16.0). Verificar líneas
> contra `~/.hermes/hermes-agent` antes de tocar código.

## HALLAZGO PRINCIPAL: el fallback YA EXISTE en el código, pero no está configurado

Hermes v0.16.0 trae una cadena de fallback completa que **no se activa porque
`config.yaml` no la define** (el example ni siquiera la menciona). Gran parte
del Guardrail 3 es **configuración + un fix puntual de estado roto**, no código
nuevo desde cero.

## El mensaje de error

- `gateway/run.py:300` — `_gateway_provider_error_reply()`: produce
  "⚠️ The model provider failed after retries..." como fallback genérico de
  `_sanitize_gateway_final_response()` (línea 343), que sanitiza errores de
  infraestructura antes de mandarlos a Telegram.

## Cadena de fallback existente

- **Activación:** `agent/conversation_loop.py:2572` — en el retry loop, si el
  error es clasificable, llama `agent._try_activate_fallback(reason=...)` y
  reinicia contadores de retry.
- **Implementación:** `agent/chat_completion_helpers.py:1045` —
  `try_activate_fallback()`: recorre `agent._fallback_chain` (índice
  `_fallback_index`), deduplica contra el modelo actual, resuelve cliente con
  `resolve_provider_client()`, muta el agente in-place (model/provider/
  base_url/api_mode), reconstruye el cliente y bufferea al usuario:
  "🔄 Primary model failed — switching to fallback: {model} via {provider}".
- **Configuración:** `agent/agent_init.py:926-947` lee `fallback_providers`
  (lista de dicts) o `fallback_model` (dict único, legacy) desde config.
  Helpers: `hermes_cli/fallback_config.py:51-72` (`get_fallback_chain()`),
  `hermes_cli/fallback_cmd.py` (CLI de gestión).
- **Recuperación del primario:** `agent/agent_runtime_helpers.py:908` —
  `restore_primary_runtime()` al inicio de cada turno (solo si
  `_fallback_activated=True`).

Config que falta en `~/.hermes/config.yaml` (esto solo ya resuelve gran parte):

```yaml
fallback_providers:
  - provider: "anthropic"
    model: "claude-sonnet-4-6"   # o el secundario que prefieras
```

## Por qué el gateway "queda muerto" (los bugs reales a arreglar)

1. **Caché contaminada:** `gateway/run.py:14060-14064` — el agente se cachea
   en `_agent_cache[session_key]` aunque haya quedado en estado inconsistente
   tras un `/model` fallido. El siguiente mensaje hereda el agente roto.
   No hay invalidación de caché en provider failure.
2. **`/model` sin validación:** `gateway/slash_commands.py:937+` — cambia el
   modelo de la sesión (`_session_model_overrides`) y llama
   `agent.switch_model()` sin health-check; si el nuevo modelo no existe o no
   autentica, el estado queda a medias.
3. **`/new` hereda lo roto:** limpia historial pero el siguiente agente carga
   el modelo de config/override — si ese modelo está roto, ciclo de error.
4. **`restore_primary_runtime()` no cubre este caso:** solo restaura cuando
   hubo fallback explícito, no cuando un switch dejó el agente mal.

## Pérdida de mensajes

El mensaje del usuario NO se pierde en el flujo normal: queda encolado antes de
`run_conversation()` (`gateway/run.py:6362` `_handle_message` →
`:7881` `_handle_message_with_agent` → `:14510` `run_conversation()`), y si el
provider falla se devuelve un error al usuario. El problema es el estado
persistente roto, no la cola.

## Providers disponibles

28 providers en `plugins/model-providers/` (anthropic, deepseek, openai-codex,
gemini, openrouter, bedrock, ollama-cloud, ...). Selección activa:
`agent/agent_init.py:218-1740` (init, snapshot en `_primary_runtime`),
`gateway/run.py:14000-14065` (por sesión vía `_session_model_overrides`).

## Diseño G3 propuesto (resumen)

1. **Config:** definir `fallback_providers` en `~/.hermes/config.yaml`
   (activa la cadena existente — cero código).
2. **Fix de caché:** invalidar `_agent_cache[session_key]` cuando el turno
   termina en provider failure con fallback agotado, para que el siguiente
   mensaje reconstruya el agente limpio.
3. **Health-check en `/model`:** validar el modelo nuevo (request mínimo o
   resolución de cliente) antes de persistir el override; si falla, revertir
   y avisar.
4. **Log de failovers:** ya existe el status message 🔄; añadir log
   estructurado (sin secrets) por cada activación.
