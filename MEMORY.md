# MEMORY.md — Proyecto Template

## Reglas base de este proyecto

1. **Todas las decisiones van en DECISIONS.md** — nada se olvida
2. **Todo código pasa por quality gates antes de presentarse al SR**
3. **Si no está documentado, no existe**
4. **El SR valida NEGOCIO, los agentes validan TÉCNICO**

---

## Convenciones de código

### Naming
- Variables: `camelCase`
- Constantes: `UPPER_SNAKE_CASE`
- Funciones: `camelCase` (verbos: get, set, create, update, delete)
- Archivos: `kebab-case` o `camelCase` según el lenguaje
- Clases: `PascalCase`

### Estructura de archivos
```
src/
├── domain/          # Lógica de negocio pura
├── infrastructure/   # Conexiones externas (DB, API, etc.)
├── api/             # Rutas, controllers
└── shared/          # Utilidades, types, constants
```

### Git
- Commits en inglés, imperativo presente
- Formato: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`
- Ejemplo: `feat: add user login with JWT`

### Testing
- Mínimo 70% coverage en lógica de negocio
- Tests unitarios: por función/método
- Tests de integración: por endpoint
- Tests E2E: flujos críticos de usuario

---

## Checklist antes de presentar al SR

```markdown
## Quality Gate Checklist

### Código
- [ ] Compila / linting pasa
- [ ] Sin hardcoded secrets (API keys, passwords)
- [ ] Sin código comentado sin explicación
- [ ]命名 convenciones respetadas

### Lógica
- [ ] Manejo de errores implementado
- [ ] Edge cases considerados (null, empty, boundaries)
- [ ] Validación de inputs

### Seguridad
- [ ] No hay SQL injection patterns
- [ ] No hay eval() o similar
- [ ] Auth donde se requiere

### Documentación
- [ ] Funciones exportadas tienen JSDoc/comments
- [ ] README.md actualizado si es necesario
- [ ] DECISIONS.md actualizado si hay nuevas decisiones

### Tests
- [ ] Tests unitarios para lógica de negocio
- [ ] Tests de integración para endpoints
```

---

## Contactos del equipo

| Rol | Nombre | Responsabilidad |
|---|---|---|
| SR | [NOMBRE] | Arquitectura, decisiones, validación final |
| Test Lead | [NOMBRE] | Quality gates, testing, deployment |
| DevOps | [NOMBRE] | CI/CD, infraestructura, deploy |
| Product Owner | [NOMBRE] | Requerimientos, priorización |

---

## URLs y acceso

```markdown
- GitHub Repo: [URL]
- staging: [URL]
- production: [URL]
- Firebase Console: [URL]
- Monitoring: [URL]
```

---

## Notas importantes del negocio

> Agregar aquí context específico del negocio que el SR considera crítico