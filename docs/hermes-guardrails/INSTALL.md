# Instalación en el Mac Mini — ~10 minutos

Todo está implementado y probado (46 tests en verde contra v0.16.0).
Esto es aplicar + verificar, no desarrollar.

## 1. Traer los archivos (2 min)

```bash
cd ~ && git clone -b claude/hermes-security-guardrails-w1fgma \
  https://github.com/minarkhamprojects/proyecto-base.git guardrails-delivery
cd ~/.hermes/hermes-agent
```

## 2. Aplicar el patch (1 min)

```bash
# Si tienes cambios locales propios en el clon, primero: git stash
git apply --check ~/guardrails-delivery/docs/hermes-guardrails/hermes-guardrails-v0.16.0.patch \
  && git apply ~/guardrails-delivery/docs/hermes-guardrails/hermes-guardrails-v0.16.0.patch \
  && echo OK
```

Si `--check` falla (p. ej. tu clon difiere del v0.16.0 público), NO fuerces:
abre Claude Code en el repo y pídele que aplique el patch resolviendo
conflictos (el patch es legible, son 6 archivos modificados + nuevos).

## 3. Correr los tests en TU máquina (2 min)

```bash
cd ~/.hermes/hermes-agent && venv/bin/pytest tests/test_guardrails_g*.py -q
# Esperado: 46 passed
```

(Si falta pytest en tu venv: `venv/bin/pip install pytest pytest-timeout`.)

## 4. Configurar (2 min)

Añade el contenido de `config-guardrails.yaml` (en esta carpeta) a
`~/.hermes/config.yaml`. Cuidado con las claves que ya existan (`plugins:`,
`model:`): fusiona, no dupliques.

Verifica que `ANTHROPIC_API_KEY` existe en `~/.hermes/.env` (para el fallback).

## 5. Reiniciar gateway y smoke test (3 min)

```bash
systemctl --user restart hermes-gateway   # o como lo gestiones
```

Tres pruebas de 1 minuto desde Telegram:

1. **G1:** "Envía un correo de prueba a tu-otro-email@gmail.com diciendo hola"
   → debe llegarte el mensaje ✋ CONFIRMACIÓN REQUERIDA con botones. Pulsa
   Deny → el correo NO sale. (Pídele que te mande un mensaje A TI por
   Telegram → debe salir sin pedir nada.)
2. **G2:** `/guardrails status` → debe mostrar tu gasto real de la última
   hora/día contra los umbrales.
3. **G3:** `/model` hacia un modelo inventado → debe responder "❌ ... no
   responde ... Mantengo <actual>" y la sesión sigue viva.

## Rollback total (si algo va mal)

```bash
cd ~/.hermes/hermes-agent && git apply -R \
  ~/guardrails-delivery/docs/hermes-guardrails/hermes-guardrails-v0.16.0.patch
# + quitar el bloque guardrails/fallback_providers/plugins.enabled de config.yaml
systemctl --user restart hermes-gateway
```
