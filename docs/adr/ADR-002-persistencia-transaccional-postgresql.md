# Registro de decisión arquitectónica (ADR)

## ADR-002: Persistir carritos y pedidos en PostgreSQL con transacciones ACID, bloqueo `FOR UPDATE` y precios en centavos

- **Estado:** aceptada
- **Fecha:** 2026-12-16
- **Responsables:** Iker Cedeño (proyecto individual OrderVoice AI)
- **Iteración ADD relacionada:** [docs/add/iteracion-1.md](../add/iteracion-1.md)
- **Módulo(s) relacionado(s):** `src/persistence/postgres.js`, `sql/001_monolito.sql`, `src/application/monolith-service.js`
- **Drivers relacionados:** `QA-04`, `R-01`, `R-02`, `R-06`, `CU-01`, `CU-02`, `CU-03`, `CU-04`

## 1. Contexto

### Problema que requiere una decisión

Un prototipo de pedidos que guarda el carrito únicamente en el navegador pierde los datos al recargar y no puede garantizar atomicidad ni evitar confirmaciones duplicadas. Se debe decidir qué mecanismo de almacenamiento y qué modelo de integridad usar para que `CU-01`–`CU-04` sean persistentes, exactos y verificables.

### Drivers y restricciones

- `QA-04` y `R-01`: exactitud de subtotales y totales monetarios (sin errores de redondeo en punto flotante) y precios autoritativos desde servidor.
- `R-02`: un reemplazo de pizza (`CU-02`) debe quitar el producto anterior y agregar el nuevo como una única operación atómica sin duplicados.
- `R-06`: la confirmación (`CU-04`) debe ser explícita e idempotente (no permitir confirmar la misma sesión dos veces ni alterar un pedido ya confirmado).
- Restricción de alcance: entorno académico ejecutable localmente sin pagos reales ni servicios cloud obligatorios de pago.

### Consecuencia de no decidir

Si se persiste en `localStorage` o en archivos JSON sin bloqueo, las fallas intermedias dejarían carritos corruptos, los precios podrían ser alterados desde el cliente y dos solicitudes simultáneas podrían duplicar pedidos.

## 2. Alternativas consideradas

| Alternativa | Cómo funcionaría | Ventajas respecto a los drivers | Costos, riesgos o límites |
|---|---|---|---|
| A. Estado en memoria / `localStorage` del navegador | El frontend guarda carrito y pedidos en el navegador | Cero configuración de base de datos; respuesta inmediata en cliente | Se pierde al cambiar de dispositivo o limpiar navegador; no hay integridad transaccional ni fuente única de precios (`QA-04`/`R-06` fallan) |
| B. Archivo JSON o SQLite local | Se escriben objetos en disco o en una base embebida sin servidor separado | Fácil de portar sin instalar PostgreSQL | Mayor riesgo de bloqueos concurrentes en JSON; SQLite no ofrece el mismo rigor relacional y de restricciones/bloqueos de fila que exige el curso para PostgreSQL |
| C. PostgreSQL local con transacciones ACID, `FOR UPDATE` y precios enteros en centavos | Tablas normalizadas (`clientes`, `productos`, `sesiones`, `sesion_items`, `pedidos`, `pedido_items`); montos en `integer` (centavos); `BEGIN/COMMIT/ROLLBACK` y `SELECT ... FOR UPDATE`; `UNIQUE (sesion_id)` en `pedidos` | Garantiza `QA-04`, `R-01`, `R-02` y `R-06` a nivel de motor de base de datos; congela precios históricos en `pedido_items`; consultas SQL parametrizadas | Exige instalar/ejecutar PostgreSQL local y configurar `DATABASE_URL` privada en `.env.local` antes de correr `npm run db:init` |

## 3. Decisión

**Se decide:** Adoptar la **Alternativa C**: PostgreSQL local como única fuente de verdad para catálogo, carritos y pedidos, usando precios enteros en centavos (`integer`), transacciones ACID con bloqueo `FOR UPDATE` en `withSession` y restricción `UNIQUE` sobre `pedidos.sesion_id`.

**Justificación:** Esta decisión resuelve en la raíz los riesgos de `QA-04`, `R-01`, `R-02` y `R-06`: el navegador deja de ser fuente de verdad, el cálculo en centavos evita errores de `float` y la combinación de `FOR UPDATE` + `UNIQUE(sesion_id)` hace imposible confirmar dos veces la misma sesión. Aunque exige configurar PostgreSQL localmente, es un estándar de la asignatura y resulta totalmente reproducible mediante `sql/001_monolito.sql` y `scripts/db-init.mjs`.

## 4. Consecuencias

### Positivas

- Integridad garantizada incluso ante fallos intermedios (`ROLLBACK` automático).
- Precios históricos congelados en `pedido_items`: cambios futuros en el catálogo no alteran pedidos ya confirmados (`QA-04`).
- Respuestas HTTP controladas ante duplicidad o conflicto (`409 Conflict`) y violaciones de restricciones (`422`).

### Costos o consecuencias negativas

- Dependencia de PostgreSQL local y variable de entorno `DATABASE_URL` para ejecución completa y pruebas HTTP.
- Bloqueo por fila durante `withSession`, aceptable en un prototipo académico pero que debe vigilarse si se agregan operaciones lentas dentro de la transacción.

### Riesgos y mitigaciones

| Riesgo | Mitigación / responsable |
|---|---|
| Exposición accidental de credenciales `DATABASE_URL` en GitHub | Mantener `.env.local` en `.gitignore` y publicar solo `.env.local.example` sin secretos |
| Base de datos sin migrar al clonar el repo | Proveer `npm run db:init` idempotente (`CREATE TABLE IF NOT EXISTS` y `ON CONFLICT DO NOTHING`) y documentarlo en `README.md` |

## 5. Verificación y condiciones para revisar la decisión

- **Evidencia para comprobarla:** Ejecutar `npm run db:init`, iniciar Next.js y correr `npm run test:monolith:http` (`scripts/smoke-monolith.mjs`); verificar filas resultantes en `pedidos` y `pedido_items` desde pgAdmin.
- **Resultado esperado:** `CU-01` persiste `1400` centavos, `CU-02` reemplaza atómicamente a `1000`, `CU-03` consulta `1000` sin mutar, `CU-04` crea el pedido (`201`) y repetir la confirmación devuelve `409`.
- **Se revisará esta ADR si:** El proyecto requiere despliegue serverless/cloud donde no exista PostgreSQL local, alta concurrencia multi-tenant que exija particionamiento o réplicas de lectura, o cambios regulatorios de retención de datos personales.

## 6. Trazabilidad y referencias

- **Driver(s):** `QA-04`, `R-01`, `R-02`, `R-06`, `CU-01`, `CU-02`, `CU-03`, `CU-04`
- **Sección de la iteración ADD:** [docs/add/iteracion-1.md](../add/iteracion-1.md) — Secciones 2.1, 4 y 5
- **Archivos/código afectados o previstos:** `sql/001_monolito.sql`, `scripts/db-init.mjs`, `src/persistence/postgres.js`, `scripts/smoke-monolith.mjs`
- **Fuentes consultadas:** `docs/ARQUITECTURA_C2.md`, `docs/openapi.yaml`, `docs/bitacora.md`
