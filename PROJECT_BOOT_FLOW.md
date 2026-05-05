# PROJECT_BOOT_FLOW.md — Cómo iniciar un proyecto nuevo

## Flujo paso a paso

### Día 0 — Kickoff

```
SR entrega:
├── Requerimiento en texto claro
├── URLs de referencia (si hay)
├── Prioridad (MoSCoW)
└── Deadline (si existe)

Yo creo:
├── Proyecto en /projects/NOMBRE/
├── MEMORY.md del proyecto
├── DECISIONS.md vacío
└── STATUS.md con fase "0 - Descubrimiento"
```

---

### Fase 0 — Descubrimiento (1-2 horas con agentes)

**Día 1:**

```
1. SR me pasa el requerimiento
2. Yo lanzo 5 agentes en paralelo:
   ├─ Product PM → PRD + User Stories + KPIs
   ├─ Solution Architect → Arquitectura + tradeoff decisions
   ├─ Backend Developer → Backend spec + endpoints
   ├─ Mobile/Web Developer → Frontend spec + components
   └─ QA Security → Security risks + testing strategy

3. Agentes entregan en 30-60 min
4. SR revisa en 30 min
5. Decisiones registradas en DECISIONS.md
```

**Día 2:**

```
1. SR approves arquitectura
2. Yo actualizo MEMORY.md con:
   - Stack tecnológico decidido
   - Convenciones del proyecto
   - Contactos del equipo
3. Fase 1: Prototyping
```

---

### Fase 1 — Prototipo (2-4 horas con agentes)

```
1. Agentes generan código BASE:
   ├─ backend-dev → scaffolding + endpoints básicos
   ├─ mobile-dev → pantalla principal + navegación
   └─ QA → smoke tests

2. SR valida en 1-2 horas
3. Si OK → continuar
4. Si no OK → ajustes y re-generar
```

---

### Fase 2 — Desarrollo (cíclico)

```
CADA SPRINT (1 semana):

Día 1 (Lunes):
1. SR prioriza features de la semana
2. Yo lanzo agentes por feature
3. Código generado en 2-4 horas
4. SR revisa + approve
5. Merge a staging

Día 2-4:
- Testing (QA team)
- Fixes si encuentra bugs
- SR hace code review final

Día 5:
- Deploy a staging
- Demo al negocio
- Retrospectiva
```

---

## Cómo lanzo los agentes

### Prompt estándar:

```
CONTEXTO:
[Descripción del proyecto + links]

TU TAREA:
[Qué necesita hacer este agente]

ENTREGABLES:
1. [Archivo/código 1]
2. [Archivo/código 2]

FORMATOS:
[Cómo debe presentar el output]

CARPETA DESTINO:
/projects/NOMBRE/delproyecto/

SELF-RATING:
rating: [1-5]
rationale: [por qué]
```

---

## Roles del equipo (humano)

| Día | SR | Test Lead | DevOps |
|---|---|---|---|
| Kickoff | ✅ Valida requerimiento | | |
| Fase 0 | ✅ Aprueba arquitectura | | |
| Fase 1 | ✅ Valida prototipo | | ✅ Deploy staging |
| Fase 2 | ✅ Code review | ✅ Testing | ✅ Deploy prod |
| Mantenimiento | ✅ Decisiones | ✅ Regression tests | ✅ Monitoring |

---

## Estimación de tiempo

| Fase | Tiempo agentes | Tiempo SR | Total real |
|---|---|---|---|
| Kickoff | 1 hora | 30 min | 2 horas |
| Descubrimiento | 2 horas | 1 hora | 4 horas |
| Prototipo | 4 horas | 2 horas | 1 día |
| Feature completo | 4-8 horas | 2 horas | 2 días |
| Proyecto completo (10 features) | 2-3 semanas | 1 semana | 3 semanas |

**vs tradicional:**
- Tradicional: 3 meses (equipo de 5)
- Con AI: 3 semanas (equipo de 1 SR + agentes)

---

## Checklist de calidad — Antes de llamar "listo"

```markdown
## Proyecto Checklist

### Código
- [ ] Todo pasa linting
- [ ] Todo pasa tests
- [ ] No hardcoded secrets
- [ ] Documentación completa

### Negocio
- [ ] SR approved
- [ ] Feature funciona como esperado
- [ ] Edge cases manejados
- [ ] UI/UX aceptable

### Deploy
- [ ] Staging deployed
- [ ] QA signed off
- [ ] Performance aceptable
- [ ] Monitoring en place
```