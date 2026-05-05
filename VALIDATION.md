# VALIDATION.md — Quality Gates automatizados

## Filosofia

**El código que llega al SR YA pasó un filtro técnico.**
El SR solo valida NEGOCIO, no sintaxis ni best practices.

---

## Quality Gate 1 — Código (automático, siempre)

```bash
# SIEMPRE antes de entregar código:

## KOTIN/Android
- ktlint ./src/
- ./gradlew test
- ./gradlew lint

## JAVASCRIPT/Node
- eslint ./src/
- npm test

## TYPESCRIPT
- tsc --noEmit
- eslint ./src/
- npm test
```

**Si falla** → El agente original debe corregir ANTES de entregar.

---

## Quality Gate 2 — Seguridad (automático)

```bash
# Hardcoded secrets
git secrets --scan
# o
gitleaks detect --source . --verbose

# SQL injection patterns
grep -r "SELECT.*\+ " src/ || echo "No SQL injection found"
grep -r "eval(" src/ || echo "No eval() found"
```

**Si encuentra secrets** → ERROR CRÍTICO, no se entrega.

---

## Quality Gate 3 — Documentación

```markdown
## Checklist de revisión (el agente hace esto)

- [ ] Las funciones exportadas tienen JSDoc/KDoc
- [ ] El README.md está actualizado
- [ ] Los cambios se reflejarn en DECISIONS.md si corresponde
- [ ] No hay TODOs sin explicación
```

---

## Quality Gate 4 — Validación de output (agente reviewer)

Este es el ÚLTIMO gate antes del SR. Un agente `reviewer`lee el output y verifica:

### Para código:
- ✅ Compila sin errores
- ✅ Estructura coherente con el resto del proyecto
- ✅ No duplica lógica existente (verificar en MEMORY.md)
- ✅ Tests incluidos

### Para documentos:
- ✅ Formato legible
- ✅ No contradice decisiones previas (verificar DECISIONS.md)
- ✅ Accionable (no solo teoría)

### Para arquitectura:
- ✅ Respeta constraints del proyecto
- ✅ Tradeoffs documentados
- ✅ Riesgos identificados

---

## Flujo completo de validación

```
AGENTE GENERA OUTPUT
         │
         ▼
┌─────────────────────┐
│  GATE 1: Código     │── falla ──→ AGENTE CORRIGE
│  (lint, compile)    │                │
└─────────────────────┘                │
         │                              │
         ▼ pasa                         │
┌─────────────────────┐                  │
│  GATE 2: Seguridad │── falla ──→ STOP + ALERTA SR
│  (secrets scan)     │                │
└─────────────────────┘                │
         │                              │
         ▼ pasa                         │
┌─────────────────────┐                  │
│  GATE 3: Docs       │── falta ───→ AGENTE AGREGA DOCS
│  (JSDoc, README)    │                │
└─────────────────────┘                │
         │                              │
         ▼ pasa                         │
┌─────────────────────┐                  │
│  GATE 4: Review     │── falta ──→ AGENTE CORRIGE
│  (agente reviewer)   │                │
└─────────────────────┘                │
         │                              │
         ▼ pasa                         │
┌─────────────────────┐
│  PRESENTADO AL SR   │── SR valida negocio
│  (output final)     │
└─────────────────────┘
```

---

## Reglas de severidad

| Issue | Severidad | Acción |
|---|---|---|
| Hardcoded API key | 🔴 CRÍTICO | No se entrega, alerte SR |
| SQL injection | 🔴 CRÍTICO | No se entrega, alerte SR |
| No compila | 🔴 CRÍTICO | Corregir antes de continuar |
| Falta tests | 🟠 ALTO | Corregir o documentar por qué no |
| Naming inconsistente | 🟡 MEDIO | Corregir o waiver del SR |
| Documentación faltante | 🟡 MEDIO | Corregir |
| TODOs sin explicación | 🟡 MEDIO | Justificar o resolver |

---

## Costo estimado de quality gates

| Gate | Tiempo | Costo tokens |
|---|---|---|
| Gate 1 (lint/compile) | 1-2 min | ~$0.001 |
| Gate 2 (security scan) | 30 seg | ~$0.0005 |
| Gate 3 (docs check) | 1 min | ~$0.001 |
| Gate 4 (review agent) | 2-3 min | ~$0.005 |
| **TOTAL** | **5-7 min** | **~$0.0075** |

**Costo por feature:** $0.01-0.02 en validación adicional

---

## Override del SR

El SR puede hacer override de cualquier gate con:

```markdown
## SR Override
- Gate: GATE_2
- Razón: "Este es un proyecto interno, no production"
- Fecha: 2026-05-05
- SR: [NOMBRE]
```

Esto se registra para auditoria.

---

## Métricas a trackear

```markdown
## VALIDATION_METRICS

| Proyecto | Gate1 fails | Gate2 fails | Gate3 fails | Gate4 fails | Tiempo total |
|---|---|---|---|---|---|
| minero-tracker | 3 | 0 | 1 | 2 | 45 min |
| proyecto-b | 1 | 1 | 0 | 0 | 30 min |
```

**Meta:** Gate2 y Gate3 con 0 failures (equipo sabe lo que hace)

---

## Para el Test Lead

El Test Lead recibe output que YA pasó Gates 1-4. Su job:

1. **Smoke tests** — Verificar que el feature "funciona"
2. **Edge cases** — Probar lo que nadie probó
3. **Integración** — Verificar que conecta con el resto
4. **Performance** — No hay regresiones de velocidad

El Test Lead NO hace:
- Code review de sintaxis (ya lo hizo Gate 1)
- Validación de seguridad (ya lo hizo Gate 2)
- Checking de documentacion (ya lo hizo Gate 3)

**Su trabajo es ser el ÚLTIMO filtro humano antes de producción.**