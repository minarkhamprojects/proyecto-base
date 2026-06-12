# [OBSOLETO — la implementación ya está hecha]

> **Actualización nocturna:** los 3 guardrails ya fueron implementados y
> probados (46 tests en verde). Ya NO necesitas este prompt de implementación.
> Sigue **INSTALL.md** (aplicar patch + config + smoke test, ~10 min).
> Este archivo se conserva solo como referencia por si el patch no aplicara
> limpio en tu clon y quisieras que un agente local re-implemente desde el plan.

# Prompt original (solo como plan B) — sesión en el Mac Mini

Abrir Claude Code dentro de `~/.hermes/hermes-agent` y pegar esto
(integra el patrón "Fable 5 planifica, subagentes Opus/Sonnet implementan"):

---

Use Fable 5 to plan this task but use opus or sonnet sub-agents for the implementation.

TAREA: Implementar 3 guardrails de seguridad en este repo (Hermes Agent v0.16.0).
La especificación completa está en `docs/hermes-guardrails/GOAL.md` del repo
`minarkhamprojects/proyecto-base` (branch `claude/hermes-security-guardrails-w1fgma`);
copia local en [RUTA LOCAL SI LA CLONASTE].

VENTAJA: la exploración del paso 1 YA ESTÁ HECHA. No re-explores desde cero;
parte de estos mapas (verifica las líneas contra este clon local):
- `docs/hermes-guardrails/01-mapa-tool-calls.md` — choke point en
  `agent/tool_executor.py:243/770`, hook bloqueante `pre_tool_call`
  (`hermes_cli/plugins.py:1852`), tools a proteger, carga de config.
- `docs/hermes-guardrails/02-mapa-dispatcher-workers.md` — dispatcher kanban,
  ThreadPoolExecutor, contabilidad de uso (.usage.json / hermes insights).
- `docs/hermes-guardrails/03-mapa-provider-errors.md` — origen de
  "model provider failed after retries", selección de provider, retries.
- `docs/hermes-guardrails/PLAN.md` — plan de integración propuesto.
- `docs/hermes-guardrails/drafts/` — borradores de código y tests pytest
  como punto de partida (adaptar, no copiar a ciegas).

ORDEN: 1) Valida el plan contra el repo local y preséntamelo con ajustes.
2) Espera mi OK. 3) Implementa G1 (confirmación humana dura) con tests; para.
4) G2 (tope de costo + límites de workers/recursión) con tests; para.
5) G3 (fallback de provider) con tests; para.

RESTRICCIONES CLAVE: guardrails solo en código (hooks/interceptores), nunca
prompts/skills; todo configurable en ~/.hermes/config.yaml con defaults seguros;
NO tocar ~/.hermes/.env ni loguear secrets; usar el venv existente
(~/.hermes/hermes-agent/venv); cambios mínimamente invasivos.

---

## Notas

- El placeholder `[RUTA LOCAL SI LA CLONASTE]`: si haces
  `git clone https://github.com/minarkhamprojects/proyecto-base ~/proyecto-base`
  en el Mac, la ruta es `~/proyecto-base/docs/hermes-guardrails/`.
  Alternativa: copiar la carpeta `docs/hermes-guardrails/` dentro de un
  directorio de notas y referenciarla.
- "Bypass permissions" (como en el reel) NO recomendado para esta tarea:
  toca envío de correos y OAuth reales. Mejor modo normal con confirmaciones.
- Si prefieres `/goal` en vez de prompt interactivo: usa la versión
  goal-condition (sin checkpoints) — pedírmela o derivarla de GOAL.md
  quitando el ORDEN DE TRABAJO y dejando solo ACEPTACIÓN.
