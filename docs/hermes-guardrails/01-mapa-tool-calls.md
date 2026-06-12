# Mapa 1/3 — Path de ejecución de tool calls (Hermes Agent v0.16.0)

> Exploración hecha sobre el repo público NousResearch/hermes-agent en HEAD
> (pyproject.toml declara `version = "0.16.0"`, igual que la instalación del Mac Mini).
> Verificar líneas exactas contra el clon local `~/.hermes/hermes-agent` antes de tocar código.

## Choke point (el punto que el modelo NO puede saltarse)

Toda tool call pasa por estas dos funciones antes de ejecutarse:

- `agent/tool_executor.py:243` — `execute_tool_calls_concurrent()`
- `agent/tool_executor.py:770` — `execute_tool_calls_sequential()`

Flujo completo:

```
agent.run_conversation()
  → run_agent.py:5129-5137 (forwarders)
    → agent/tool_executor.py (concurrent/sequential)
      → _apply_tool_request_middleware_for_agent()   [líneas 316 / 821]
        → get_pre_tool_call_block_message()          [líneas 346 / 837]  ← HOOK BLOQUEANTE
          → agent._invoke_tool()                     [run_agent.py:5085 → agent/agent_runtime_helpers.py]
            → handle_function_call()                 [model_tools.py:876]
              → registry.dispatch()                  [tools/registry.py]
```

Ambas funciones son síncronas (las tools async corren vía `_run_async()` dentro del dispatcher).

## Infraestructura existente reutilizable para el Guardrail 1

1. **Hook `pre_tool_call` de plugins** — `hermes_cli/plugins.py:1852`,
   `get_pre_tool_call_block_message()`. Un plugin puede devolver
   `{"action": "block", "message": "razón"}` y la tool NO se ejecuta.
   Se invoca en `agent/tool_executor.py:346-351` (concurrente), `:837-849`
   (secuencial) y `model_tools.py:1031-1064` (dispatcher).
   → **Este es el punto de integración recomendado: gate en código, fuera del
   control del modelo, sin reescribir core.**

2. **Middleware de request** — `hermes_cli/middleware.py:120`,
   `apply_tool_request_middleware()`. Reescribe argumentos antes de ejecutar.

3. **Sistema de approval existente** — `tools/approval.py` (líneas 77+).
   Hoy solo gatea patrones regex de comandos peligrosos de terminal
   (rm -rf, etc.), NO tools por nombre. Tiene ContextVars de
   session/turn/tool_call reutilizables.

4. **Tool loop guardrails** — `agent/tool_guardrails.py`, configurable vía
   `tool_loop_guardrails:` en config.yaml (precedente de guardrail configurable).

5. **Hooks shell en config.yaml** — sección `hooks:` con `event: pre_tool_call`
   y `command:` (alternativa sin plugin, pero menos control).

## Tools a proteger (nombres reales en el registry)

- `send_message` — `tools/send_message_tool.py:166`. Cubre Telegram, Discord,
  Slack, Signal, **Email**, SMS, WhatsApp, Matrix, etc. (El correo del incidente
  salió por aquí o por una tool Gmail/MCP equivalente — confirmar en el Mac
  qué tool concreta se usó.)
- `mcp_oauth_manager` — `tools/mcp_oauth_manager.py`. Gestiona/revoca tokens
  OAuth (el incidente del token de Google).
- `terminal` — `tools/terminal_tool.py`. Comandos arbitrarios.
- `write_file`, `patch` — `tools/file_tools.py`.
- Tools MCP dinámicas — `tools/mcp_tool.py` (calendario/Gmail vía MCP entran
  por aquí; la lista protegida debe soportar wildcards tipo `mcp_*calendar*delete*`).

## Config

- Carga: `hermes_cli/config.py:5223` `load_config()` (lee `~/.hermes/config.yaml`,
  cacheado por mtime). Acceso: `cfg_get(cfg, "a", "b", default=...)` (línea 5138).
- Una sección nueva `guardrails:` es accesible sin tocar el loader.

## Hablar con el usuario por Telegram a mitad de ejecución

No hay primitiva "preguntar y esperar" built-in, pero sí piezas:
- `gateway/platforms/telegram.py:336` — `TelegramAdapter` (envío directo).
- `tools/send_message_tool.py` — envío saliente a `telegram:<user_id>`.
- `tools/approval.py` — infraestructura de aprobación asíncrona con session keys.

Diseño G1: al interceptar una tool protegida → enviar resumen ELI5 por Telegram
al ID configurado → bloquear con mensaje "pendiente de confirmación" → el usuario
responde sí/no → se libera o se cancela. (Detalle de espera síncrona vs. cola
pendiente: decidir en el plan.)
