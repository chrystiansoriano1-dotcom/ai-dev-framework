# VALIDATION_METRICS.md — Métricas de quality gates

## Qué trackear

Por cada proyecto, registrar:

| Métrica | Descripción |
|---|---|
| `gate1_fails` | Veces que falló linting/compilación |
| `gate2_fails` | Veces que se encontró secret hardcoded |
| `gate3_fails` | Funciones sin documentación |
| `gate4_fails` | Veces que el reviewer encontró issues |
| `total_tokens` | Tokens consumidos |
| `total_cost_usd` | Costo estimado en USD |
| `time_senior_min` | Tiempo que el SR dedicó a revisión |
| `time_agents_min` | Tiempo que los agentes tardaron |

---

## Meta por equipo

| Métrica | Meta | Rojo si... |
|---|---|---|
| Gate 1 fails/projecto | 0-2 | > 5 |
| Gate 2 fails/proyecto | 0 | > 0 |
| Gate 3 fails/proyecto | 1-3 | > 8 |
| Gate 4 fails/proyecto | 1-4 | > 10 |
| Tiempo SR/proyecto | < 2 horas | > 5 horas |
| Costo tokens/proyecto | < $5 | > $20 |

---

## Tabla de tracking

```markdown
| Proyecto | Sem | G1 | G2 | G3 | G4 | Tokens | Costo | SR min |
|----------|-----|----|----|----|----|--------|-------|--------|
| minero-tracker | 1 | 3 | 0 | 1 | 2 | 150k | $0.18 | 45min |
| proyecto-b | 1 | 1 | 1 | 0 | 0 | 80k | $0.09 | 30min |
```

---

## Análisis mensual

```python
# Al final del mes:
total_proyectos = 12
total_gate2_fails = 0  # Debe ser 0
avg_sr_time = 2.5  # horas
avg_cost = $3.50  # por proyecto

# Si Gate 2 fails > 0 → entrenar al equipo en secrets
# Si SR time > 5h → los agents necesitan mejor contexto
# Si cost > $20/proyecto → optimizar prompts
```

---

## Acciones basadas en métricas

| Si observas... | Significa... | Acción... |
|---|---|---|
| Gate 2 fails > 0 | Equipo no sabe detectar secrets | Training + linting más estricto |
| Gate 4 fails > 10 | Prompts no específicos enough | Mejorar templates |
| SR time > 5h/proyecto | Contexto incompleto | Más tiempo en spec antes de agentes |
| Cost > $20/proyecto | Agentes repiten trabajo | Agregar memoria de proyecto |

---

## Para iniciar tracking

Agregar al final de cada sesión de proyecto:

```markdown
## Métricas de cierre

- Gate failures: G1:X, G2:X, G3:X, G4:X
- Tiempo SR: X min
- Tokens: X
- Costo tokens: $X.XX
- Observaciones: [breve nota]
```