# Criterio 3 · Registro de la primera iteración ADD

## Datos del equipo

- **Proyecto:** OrderVoice AI (prototipo académico de toma de pedidos para una pizzería ficticia)
- **Integrantes:** Iker Cedeño (modalidad individual)
- **Repositorio y rama/commit:** `https://github.com/cedenoiker88-lang/OrderVoice-AI` · rama `main` (base de diseño: commit `fed0e8b`)
- **Fecha:** 2026-12-16
- **Iteración:** 1
- **Módulo o elemento seleccionado:** Servicio de Pedidos y Sesiones (`src/application/monolith-service.js` y su límite con `src/persistence/postgres.js`)

## 1. Propósito y alcance de esta iteración

Esta iteración refina el núcleo de negocio del monolito **OrderVoice AI** para garantizar que los pedidos, reemplazos, consultas de total y confirmaciones mantengan integridad estricta de datos y precios exactos en centavos. Quedan **dentro** de esta iteración el diseño del módulo de gestión transaccional de sesiones y pedidos, sus reglas de dominio, su contrato con el repositorio de persistencia y su flujo desde la capa de presentación. Quedan **fuera** de esta iteración la transcripción de audio externa (`/api/browser-transcribe`), la síntesis de voz de Microsoft Edge, la autenticación comercial multi-restaurante, los pagos reales y la integración con cocinas físicas.

## 2. Driver arquitectónico que guiará la iteración

- **ID y nombre del driver:** `QA-04` — Integridad y exactitud de totales, carritos y pedidos confirmados
- **Tipo:** Atributo de calidad (respaldado por los casos de uso primarios `CU-01`, `CU-02`, `CU-03`, `CU-04` y las reglas `R-01`, `R-02`, `R-06`)
- **Fuente:** Entrega del Criterio 1 (RdA 1) del proyecto integrador, bitácora del Criterio 2 (`docs/bitacora.md`) y documento de arquitectura (`docs/ARQUITECTURA_C2.md`)
- **Prioridad e importancia:** **Alta (prioridad 1 en el árbol de utilidad)**. Un sistema de toma de pedidos pierde toda validez si cobra mal, duplica pizzas al corregir una orden o permite confirmar dos veces la misma sesión.
- **Riesgo o incertidumbre:** Si los precios dependen del navegador, de la voz o de cálculos en punto flotante (`float`), o si las modificaciones ocurren sin transacciones ni bloqueo de sesión, pueden aparecer totales inconsistentes, carritos corruptos o pedidos duplicados.

### 2.1 Escenario de atributo de calidad (`QA-04`)

| Parte | Descripción del equipo |
|---|---|
| Fuente del estímulo | Cliente mediante la interfaz web (voz o texto) o consumidor HTTP local en `localhost:3000` |
| Estímulo | Solicitudes consecutivas o simultáneas de agregar (`CU-01`), reemplazar (`CU-02`), consultar total (`CU-03`), confirmar (`CU-04`) o intentos inválidos (precio manipulado, cantidad fuera de rango, doble confirmación) |
| Artefacto | Módulo de gestión de sesiones y pedidos, incluyendo el carrito (`sesion_items`), el catálogo de precios (`productos`) y el registro de pedidos (`pedidos` y `pedido_items`) |
| Entorno | Operación normal en entorno local de desarrollo/laboratorio (Next.js + PostgreSQL local) con una sesión abierta o recién confirmada |
| Respuesta | El sistema valida cantidades (1..20), ignora cualquier precio enviado por el cliente, recalcula totales en centavos usando únicamente el catálogo en servidor, ejecuta cambios dentro de transacciones ACID con bloqueo `FOR UPDATE`, congela precios históricos al confirmar y rechaza confirmaciones duplicadas o mutaciones en sesiones cerradas |
| Medida de respuesta | **100 %** de las operaciones válidas producen el total exacto en centavos (ejemplo: `CU-01` = `1400`, `CU-02` = `1000`, `CU-03` = `1000` sin mutar); **0** pedidos duplicados ante doble confirmación (`HTTP 409`); **100 %** de entradas inválidas rechazadas con código controlado (`HTTP 400`, `404`, `409` o `422`) sin alterar el estado persistido |

### 2.2 Requerimientos funcionales y restricciones relacionados

- **Casos de uso y reglas:** `CU-01` (añadir pepperoni familiar: USD 14,00), `CU-02` (cambiar por hawaiana mediana: USD 10,00), `CU-03` (consultar total sin mutar), `CU-04` (confirmar solo con `confirmar: true`). Reglas `R-01` (enteros en centavos), `R-02` (reemplazo atómico sin duplicados) y `R-06` (confirmación explícita e idempotente).
- **Condiciones de aceptación:** Las pruebas unitarias con repositorio doble (`npm run test:monolith`) y las pruebas HTTP reales contra PostgreSQL (`npm run test:monolith:http`) deben pasar todos los casos de éxito y error.
- **Impacto arquitectónico:** Obliga a centralizar todas las reglas de negocio en la capa de aplicación, desacoplar SQL mediante un contrato de repositorio inyectado y delegar la atomicidad y bloqueo de sesión a PostgreSQL.

### 2.3 ¿Por qué se toma este driver ahora?

`QA-04` es el driver de mayor impacto directo para el usuario y el profesor evaluador porque sostiene los cuatro casos de uso primarios (`CU-01`–`CU-04`). Atenderlo en la primera iteración reduce el riesgo estructural más alto —que la lógica de negocio quede acoplada a las rutas HTTP, al navegador o al proveedor de voz— y establece una base verificable sobre la cual refinar seguridad (`QA-05`) y sustituibilidad de voz (`QA-08`) en iteraciones posteriores.

## 3. Elemento que se va a descomponer

- **Elemento elegido:** Núcleo de negocio del monolito **OrderVoice AI** (entre las rutas HTTP de Next.js y la base PostgreSQL local)
- **Responsabilidad actual / situación inicial:** En prototipos iniciales el carrito vivía en estado del cliente o acoplado a la conversación, lo cual impedía garantizar persistencia real, atomicidad en reemplazos y separación entre HTTP, reglas y SQL.
- **Motivo para seleccionarlo en esta iteración:** Es el punto donde convergen los cuatro casos de uso, el cálculo de precios y las transiciones de estado (`abierta` → `confirmada`), concentrando el riesgo de `QA-04` y `R-01`/`R-02`/`R-06`.
- **Drivers asociados a este elemento:** `QA-04` (integridad y totales), `QA-05` (validación de entradas y secretos), `QA-08` (sustituibilidad del repositorio y del proveedor de voz), `CU-01`, `CU-02`, `CU-03`, `CU-04`.

## 4. Concepto de diseño seleccionado

- **Patrón, táctica o principio que proponen:** **Arquitectura en capas con patrón Repositorio inyectado** + **táctica de transacciones ACID con bloqueo pesimista (`SELECT ... FOR UPDATE`) y precios autoritativos en servidor**.
- **Cómo responde al driver:**
  - *Inyección de repositorio:* separa la lógica de dominio y casos de uso de SQL, permitiendo verificar `QA-04` en pruebas unitarias sin depender de la red ni de PostgreSQL real.
  - *Precios autoritativos en centavos:* elimina errores de redondeo (`float`) y anula cualquier manipulación de precios enviada desde el cliente.
  - *Transacción con bloqueo `FOR UPDATE`:* garantiza que un reemplazo (`CU-02`) o una confirmación (`CU-04`) sea todo-o-nada (COMMIT o ROLLBACK) y evita que dos confirmaciones simultáneas creen pedidos duplicados.
- **Alternativa de diseño considerada:** Concentrar validación, cálculo de precios y consultas SQL directamente dentro de cada `route.ts` de Next.js (descartada porque duplica reglas, dificulta pruebas unitarias y favorece inconsistencias).
- **Compromiso o costo aceptado:** Mayor cantidad de archivos y boilerplate (controlador → servicio → dominio → repositorio) y una ligera sobrecarga de bloqueo por fila en PostgreSQL durante transacciones de una misma sesión. En un sistema académico de baja concurrencia este costo es totalmente razonable frente a la integridad obtenida.

## 5. Diseño propuesto del módulo

- **Nombre del módulo:** Módulo de Gestión Transaccional de Sesiones y Pedidos (`monolith-service` + `domain` + contrato de repositorio)
- **Responsabilidad principal (una frase):** Validar y ejecutar los casos de uso de catálogo, clientes, carritos por sesión y confirmación de pedidos garantizando integridad transaccional y totales exactos en centavos.
- **Qué no es responsabilidad del módulo:**
  - No parsea peticiones HTTP ni construye códigos de respuesta `NextResponse` (eso pertenece a `src/presentation/http.js` y `src/app/api/**/route.ts`).
  - No conoce SQL, tablas de PostgreSQL ni credenciales de base de datos (eso pertenece a `src/persistence/postgres.js`).
  - No transcribe audio ni invoca APIs externas como OpenAI (eso pertenece a `/api/browser-transcribe`).
  - No gestiona pagos reales, envío a cocinas ni autenticación multi-tenant.
- **Información o decisiones internas que oculta:** Algoritmo de cálculo de subtotales/totales en centavos, reglas de transición de estado (`abierta` → `confirmada`), validación de rangos (cantidad 1..20) y sincronización atómica del carrito. En el repositorio concreto oculta el esquema SQL, el pool de conexiones `pg` y el bloqueo `FOR UPDATE`.
- **Elementos internos que propone:**

| Elemento interno | Responsabilidad | Colabora con / depende de |
|---|---|---|
| `createMonolithService(repository)` (`src/application/monolith-service.js`) | Orquesta los casos de uso (`addItem`, `replaceItem`, `removeItem`, `syncCart`, `confirmSession`, CRUD de productos/clientes) | `domain.js` y la interfaz inyectada `repository` |
| `domain.js` (`src/application/domain.js`) | Define `DomainError` y validadores puros (`requireQuantity`, `requirePrice`, `requireUUID`, `calculateCart`, `ensureOpen`, `ensureProduct`) | Ninguna dependencia externa (JavaScript puro) |
| `processConversation(...)` (`src/application/conversation.ts`) | Traduce texto transcrito/escrito mediante el motor local (`src/lib/*`) a llamadas válidas sobre `monolith-service` | `monolith-service` y utilidades locales de `src/lib/*` |
| Contrato de repositorio (`withSession`, `getProduct`, `getItems`, `setQuantity`, `createOrder`) | Abstrae la persistencia transaccional y el bloqueo de sesión | Implementado por `src/persistence/postgres.js` (producción local) o doble en memoria (`tests/monolith.test.mjs`) |

### 5.1 Interfaz y colaboración

- **Operaciones o eventos que expone:**
  - `listProducts()`, `createProduct(raw)`, `updateProduct(id, raw)`
  - `listCustomers()`, `createCustomer(raw)`
  - `createSession(raw)`, `getSession(sessionId)`
  - `addItem(sessionId, { productId, quantity })` (`CU-01`)
  - `replaceItem(sessionId, { fromProductId, toProductId, quantity })` (`CU-02`)
  - `removeItem(sessionId, { productId, quantity })`
  - `syncCart(sessionId, proposedItems)` (usado por `conversation.ts`)
  - `confirmSession(sessionId, { confirmar: true })` (`CU-04`)
  - `listOrders()`, `getOrder(id)`
- **Datos de entrada y salida:** Entradas validadas como objetos con IDs de texto/UUID, cantidades enteras `1..20`, `precioCentavos` entero `>= 0` solo en catálogo y bandera booleana `confirmar: true`. Salidas con vistas tipadas (`Producto`, `Cliente`, `Sesion` con `items[]` y `totalCents`, `Pedido` con líneas históricas congeladas). Sin datos personales reales.
- **Dependencias permitidas:** `src/presentation/*` → `src/application/*` → contrato de repositorio ← `src/persistence/postgres.js`. `conversation.ts` puede invocar `src/lib/*` (motor local puro).
- **Dependencias que deben evitarse:** Ningún archivo de `src/app/api/*` escribe SQL ni importa `pg`. Ningún archivo de `src/application/*` importa `next/server`, `pg` ni SDKs de OpenAI.
- **Flujo principal de colaboración (`CU-02` + `CU-04` como ejemplo):**
  1. El cliente envía `PATCH /api/sesiones/{id}/items` (o texto a `POST /api/chat`).
  2. La capa de presentación (`assertLocal`, `jsonBody`) valida origen `localhost` y JSON válido, y compone `service()`.
  3. `monolith-service.replaceItem` valida UUID, identificadores, cantidad y que origen y destino sean distintos usando `domain.js`.
  4. El servicio ejecuta `repository.withSession(id, tx => ...)`, donde `postgres.js` abre `BEGIN` y bloquea la fila con `SELECT ... FOR UPDATE`.
  5. Dentro de la transacción, se verifica sesión abierta, producto destino activo y existencia de la cantidad original; se actualizan ambas líneas y se retorna la sesión recalculada desde PostgreSQL.
  6. `postgres.js` ejecuta `COMMIT` (o `ROLLBACK` ante cualquier `DomainError` o fallo SQL).
  7. Al confirmar (`CU-04`), `confirmSession` exige `confirmar === true`, inserta `pedidos` y `pedido_items` congelando `precio_unitario_centavos`, marca `sesiones.estado = 'confirmada'` y devuelve `HTTP 201`. Un segundo intento recibe `HTTP 409`.

### 5.2 Representación de dependencias

```text
Presentación (src/app/api/**/route.ts + src/presentation/http.js)
        │  invoca casos de uso
        ▼
Aplicación (src/application/monolith-service.js + conversation.ts + domain.js)
        │  depende de interfaz abstracta (repository)
        ▼
Contrato de Repositorio  ◄────  Persistencia (src/persistence/postgres.js)
                                        │  SQL parametrizado / ACID
                                        ▼
                                  PostgreSQL local
```

*Significado de las flechas: `A → B` indica que `A` depende de o invoca a `B`. `Persistencia` implementa el contrato requerido por `Aplicación` (inversión de dependencia básica mediante inyección).*

## 6. Verificación del driver y refinamiento

- **¿Cómo comprobarían que el diseño responde al driver?**
  1. Pruebas unitarias sin base de datos (`npm run test:monolith`, archivo `tests/monolith.test.mjs`) usando un repositorio en memoria para validar casos de uso y errores controlados.
  2. Prueba de integración HTTP real (`npm run test:monolith:http`, archivo `scripts/smoke-monolith.mjs`) contra Next.js y PostgreSQL local, más inspección de filas en pgAdmin.
  3. Verificación estática de tipos (`npm run typecheck`) y pruebas del motor local (`npm test`).
- **Medida o evidencia esperada:**
  - `10/10` pruebas de `tests/monolith.test.mjs` aprobadas (incluyendo `precioCentavos` enviado por cliente ignorado, cantidades inválidas rechazadas con `422` y doble confirmación con `409`).
  - `smoke-monolith.mjs` confirma `CU-01` (`1400`), `CU-02` (`1000`), `CU-03` (`1000`), `CU-04` (`201` y luego `409`), además de limpieza del producto temporal.
- **Restricciones convertidas en reglas para el módulo:** Precios solo en centavos enteros; cantidades `1..20`; prohibido confiar en precios del cliente; prohibido SQL fuera de `src/persistence/postgres.js`; endpoints limitados a `localhost`; confirmación siempre explícita (`confirmar: true`).
- **Riesgos o preguntas que quedan abiertos:**
  - El intérprete de voz/texto (`src/lib/*`) solo reconoce los 7 productos semilla; productos nuevos creados vía `POST /api/productos` no se integran automáticamente al parser de lenguaje libre.
  - No existe autenticación/autorización ni rate limiting para despliegue comercial.
  - El flujo en vivo de micrófono → OpenAI STT → Edge TTS requiere prueba manual con red y micrófono reales (no se cubre en CI).
- **¿Qué elemento requiere otra iteración y por qué?:** El módulo de **adaptador de voz e interpretación de catálogo dinámico** (para `QA-08`), de modo que los productos creados en PostgreSQL también sean reconocibles por el motor conversacional sin duplicar el menú en `src/lib/menu.ts`.

## 7. Resumen de la iteración

En esta primera iteración ADD de **OrderVoice AI** se seleccionó como driver principal el atributo de calidad `QA-04` (integridad y exactitud de totales, carritos y pedidos), alineado con los casos de uso primarios `CU-01` a `CU-04` y las reglas `R-01`, `R-02` y `R-06`, por representar el mayor riesgo funcional y técnico del prototipo. Para atenderlo se descompuso el núcleo de negocio del monolito entre las rutas HTTP de Next.js y PostgreSQL, aplicando una arquitectura en capas con patrón Repositorio inyectado y transacciones ACID con bloqueo pesimista (`FOR UPDATE`). Como resultado se detalló el módulo de Gestión Transaccional de Sesiones y Pedidos (`monolith-service.js`, `domain.js` y `conversation.ts`), con límites claros que impiden mezclar HTTP, SQL y llamadas externas de IA, y que ocultan los detalles de persistencia y cálculo en centavos. El diseño se verifica mediante pruebas unitarias aisladas (`tests/monolith.test.mjs`) y pruebas HTTP reales sobre PostgreSQL (`scripts/smoke-monolith.mjs`).

## 8. Trazabilidad

| Driver (ID) | Decisión de diseño | Módulo / interfaz afectada | ADR que la registra | Evidencia de verificación |
|---|---|---|---|---|
| `QA-04`, `QA-08`, `CU-01`–`CU-04` | Monolito en 3 capas con repositorio inyectado | `monolith-service.js`, `domain.js`, `http.js` | [ADR-001](../adr/ADR-001-arquitectura-monolito-capas-repositorio.md) | `npm run test:monolith` (10 pruebas aisladas sin PostgreSQL) |
| `QA-04`, `R-01`, `R-02`, `R-06`, `CU-04` | Persistencia transaccional ACID en PostgreSQL con `FOR UPDATE` y precios en centavos | `src/persistence/postgres.js`, `sql/001_monolito.sql` | [ADR-002](../adr/ADR-002-persistencia-transaccional-postgresql.md) | `npm run test:monolith:http` (`200`, `201`, `422`, `409`) y consulta en pgAdmin |
| `QA-08`, `QA-04`, `QA-05` | Separación de voz externa (solo STT) respecto al motor local de pedidos | `/api/browser-transcribe`, `src/application/conversation.ts`, `src/lib/*` | [ADR-003](../adr/ADR-003-separacion-voz-stt-motor-local.md) | `npm test` (`test:orders`, `test:dialogue`, `test:fast`, `test:browser:voice`) |
