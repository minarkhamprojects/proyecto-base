Guardrails de seguridad para Hermes Agent (NousResearch/hermes-agent)

CONTEXTO: Hermes Agent v0.16.0 en macOS. Repo: ~/.hermes/hermes-agent (venv propio, Python 3.11). Config: ~/.hermes/config.yaml; secrets: ~/.hermes/.env. Gateway de un solo proceso sirviendo Telegram (usuario único: Min, ID 8076241384). Dispatcher de kanban en modo Auto spawnea hasta 8 workers concurrentes (ThreadPoolExecutor).

FALLAS REALES A PREVENIR:
1. Un worker envió un email REAL desde el Gmail del usuario sin permiso; el agente también revocó un token OAuth de Google sin preguntar. Las reglas de "pedir OK" viven solo en texto de skills y el modelo puede ignorarlas.
2. Importar 19 tareas con el dispatcher en Auto disparó una cascada de 37+ workers auto-descomponiéndose → ~43M tokens en 24h (~$50-100 USD) sin freno ni alerta.
3. Tras cambios de modelo y /new, el gateway muere con "model provider failed after retries" sin fallback.

OBJETIVO: 3 guardrails implementados en CÓDIGO (interceptores/hooks en el path de ejecución de tools y de orquestación), fuera del control del modelo. Nada de prompts ni skills.

G1 — Confirmación humana dura: interceptar ANTES de ejecutar toda tool call irreversible (enviar email, revocar/modificar tokens OAuth, borrar/cancelar eventos de calendario, borrado masivo de correos, escrituras destructivas). Requiere confirmación explícita del usuario por Telegram con resumen ELI5 de lo que se va a hacer. Sin confirmación → no se ejecuta. El gate vive en el path de ejecución y el modelo no puede saltárselo. Lista de tools protegidas configurable; acciones de solo lectura pasan sin fricción.

G2 — Tope de costo/tokens con corte automático: contar uso real (~/.hermes/skills/.usage.json y `hermes insights`) por turno, por hora y por día. Umbral de alerta → aviso por Telegram. Umbral duro → PAUSAR dispatcher/workers automáticamente + aviso. Además, límites duros de workers concurrentes y de profundidad de auto-descomposición (recursión) para impedir cascadas.

G3 — Fallback de provider: al detectar "model provider failed after retries", failover automático a un provider/modelo secundario configurable (ej. DeepSeek → Claude o viceversa). Loguear cada failover. No perder el mensaje del usuario en el proceso.

RESTRICCIONES: guardrails solo en código, nunca vía prompts/skills. Cambios mínimamente invasivos: preferir hooks/interceptores y configuración sobre reescribir core. Todo configurable en config.yaml con defaults seguros. NO tocar ~/.env ni imprimir secrets en logs. Trabajar dentro del venv existente; no instalar global ni usar --break-system-packages.

ACEPTACIÓN: tests pytest que demuestren: (a) tool protegida BLOQUEADA sin confirmación; (b) acción de solo lectura pasa sin fricción; (c) el tope de costo corta y avisa al rebasar umbral; (d) el límite de workers/recursión impide la cascada; (e) fallo simulado de provider hace failover sin caer. README corto: qué se intercepta, cómo configurar cada umbral, cómo desactivar cada guardrail. Resumen de archivos tocados y por qué.

ORDEN DE TRABAJO: 1) Explorar el repo y reportar dónde se ejecutan las tool calls, dónde vive el dispatcher/workers y dónde el manejo de errores de provider; proponer plan de integración SIN escribir código. 2) Esperar mi OK al plan. 3) Implementar G1 con tests; parar. 4) G2 con tests; parar. 5) G3 con tests; parar.

Empieza por el paso 1: explora y dame el plan. No implementes nada todavía.
