# CODING_STANDARDS.md — Estándares de código

## Lenguajes y frameworks usados

| Lenguaje | Framework | Linting | Testing |
|---|---|---|---|
| Kotlin | Android/Wear OS | ktlint | JUnit + Espresso |
| JavaScript | Node.js/Express | ESLint | Jest |
| TypeScript | React/Next.js | ESLint + Prettier | Vitest |

---

## API REST — Convenciones

### Endpoints
- `GET /resource` — lista recursos
- `GET /resource/:id` — recurso específico
- `POST /resource` — crear recurso
- `PUT /resource/:id` — actualizar recurso completo
- `PATCH /resource/:id` — actualizar parcialmente
- `DELETE /resource/:id` — eliminar recurso

### Response format
```json
{
  "ok": true,
  "data": { },
  "error": null,
  "meta": { }
}
```

### HTTP Status codes
- `200` — OK
- `201` — Creado
- `400` — Bad request (validación falló)
- `401` — No autenticado
- `403` — No autorizado
- `404` — No encontrado
- `500` — Error interno

---

## Seguridad — Reglas absolutas

### ❌ NUNCA hacer esto
```javascript
// ❌ Hardcoded secrets
const API_KEY = "sk-123456789";

// ❌ SQL injection
db.query("SELECT * FROM users WHERE id = " + userId);

// ❌ Eval
eval(userInput);

// ❌ Trust user input
// Sin sanitización
```

### ✅ SIEMPRE hacer esto
```javascript
// ✅ Variables de entorno
const API_KEY = process.env.API_KEY;

// ✅ Parameterized queries
db.query("SELECT * FROM users WHERE id = ?", [userId]);

// ✅ Validate & sanitize
const schema = Joi.object({ id: Joi.string().required() });
```

---

## Documentación de código

### Funciones
```javascript
/**
 * Creates a new beacon log entry in Firestore.
 * 
 * @param {string} minerId - Unique identifier of the miner
 * @param {string} beaconUuid - UUID of the detected beacon
 * @param {number} rssi - Signal strength in dBm
 * @returns {Promise<{id: string, timestamp: number}>}
 * @throws {Error} If Firebase write fails
 */
async function createBeaconLog(minerId, beaconUuid, rssi) { }
```

### Clases
```kotlin
/**
 * Manages the lifecycle of beacon scanning on Wear OS devices.
 * Handles Bluetooth scanning, local storage, and network synchronization.
 * 
 * @constructor
 * @param {Context} context - Android application context
 * @param {BeaconDao} beaconDao - Data access layer for beacon records
 */
class BeaconScannerService : Service() { }
```

---

## Git Workflow

```
main (production)
  └── staging (pre-production)
       └── feature/XXX-description (desarrollo)
```

### Proceso
1. Crear branch desde `staging`
2. Desarrollo + commits
3. Pull request a `staging`
4. SR revisa + valida
5. Merge a `staging`
6. Deploy a staging → testing
7. Si OK → merge `staging` → `main`
8. Deploy a production

---

## DAST (Definition of Done)

Un feature está COMPLETO cuando:

- [ ] Código mergeado a staging
- [ ] Tests pasan en CI/CD
- [ ] QA approved
- [ ] Stakeholder approved (si aplica)
- [ ] Documentación actualizada
- [ ] Monitoring/alerting verificado