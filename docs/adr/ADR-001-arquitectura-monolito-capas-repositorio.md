# Registro de decisión arquitectónica (ADR)

## ADR-001: Adoptar un monolito modular en tres capas con patrón Repositorio inyectado

- **Estado:** aceptada
- **Fecha:** 2026-12-16
- **Responsables:** Iker Cedeño (proyecto individual OrderVoice AI)
- **Iteración ADD relacionada:** [docs/add/iteracion-1.md](../add/iteracion-1.md)
- **Módulo(s) relacionado(s):** `src/presentation/http.js`, `src/application/monolith-service.js`, `src/application/domain.js`, `src/persistence/postgres.js`
- **Drivers relacionados:** `QA-04`, `QA-08`, `CU-01`, `CU-02`, `CU-03`, `CU-04`

## 1. Contexto

### Problema que requiere una decisión

En OrderVoice AI las rutas HTTP de Next.js (`src/app/api/**/route.ts`) atienden tanto la interfaz web como los endpoints propios de clientes, productos, sesiones y pedidos. Se requiere decidir cómo organizar el código del backend para que las reglas de negocio (`CU-01`–`CU-04`), la validación de entradas y el acceso a base de datos sean claros, mantenibles y comprobables sin depender siempre de un servidor PostgreSQL activo.

### Drivers y restricciones

- `QA-04` (Integridad y totales): las validaciones de cantidad, estado de sesión y cálculo de precios deben aplicarse de forma idéntica desde HTTP y desde el chat conversacional.
- `QA-08` (Sustituibilidad): permitir reemplazar la persistencia o probar la lógica de negocio de manera aislada.
- Restricción académica (Criterio 2): construir un monolito en capas con APIs REST propias, sin mezclar SQL en controladores y sin descomponer innecesariamente en microservicios.
- Supuesto: el proyecto es un prototipo académico individual de una sola aplicación Next.js con baja concurrencia.

### Consecuencia de no decidir

La lógica de negocio y el SQL terminarían dispersos en cada archivo `route.ts`, duplicando reglas entre endpoints y `/api/chat`, impidiendo pruebas unitarias rápidas y aumentando el riesgo de errores de totales o estados inconsistentes.

## 2. Alternativas consideradas

| Alternativa | Cómo funcionaría | Ventajas respecto a los drivers | Costos, riesgos o límites |
|---|---|---|---|
| A. Lógica y SQL directos en Route Handlers (`route.ts`) | Cada ruta valida el JSON, calcula precios y ejecuta consultas `pg` directamente | Menos archivos iniciales y desarrollo muy rápido para pocos endpoints | Duplica reglas entre API REST y `/api/chat`; incumple la separación de capas; exige PostgreSQL real para probar cualquier regla (`QA-04`/`QA-08` débiles) |
| B. Monolito modular en 3 capas con Repositorio inyectado | Presentación (`http.js`, `route.ts`) compone `createMonolithService(repository)`; Aplicación (`monolith-service.js`, `domain.js`) ejecuta reglas puras; Persistencia (`postgres.js`) concentra SQL | Cumple `QA-04` y `QA-08`: una sola fuente de reglas reutilizable por HTTP y chat, y pruebas unitarias instantáneas con repositorio doble en memoria | Añade indirección y más archivos que mantener (`http.js`, `domain.js`, `monolith-service.js`, `postgres.js`) |
| C. Microservicios separados (Catálogo, Carrito, Pedidos, Voz) | Servicios independientes desplegados por separado y comunicados por HTTP/colas | Aislamiento de despliegue y escalabilidad independiente a gran escala | Sobreingeniería para un proyecto individual; añade latencia de red, fallos parciales, transacciones distribuidas más complejas y mayor dificultad de ejecución local |

## 3. Decisión

**Se decide:** Adoptar la **Alternativa B**: un monolito modular en tres capas estrictas (Presentación → Aplicación → Persistencia) con inyección del contrato de repositorio en `createMonolithService(repository)`.

**Justificación:** Esta opción satisface directamente `QA-04` y `QA-08` sin el costo operativo ni la complejidad distribuida de los microservicios. Centraliza todas las reglas de `CU-01`–`CU-04` en `src/application/`, garantiza que ningún controlador escriba SQL y permite ejecutar pruebas deterministas sin base de datos mediante un doble en memoria. El trade-off de mayor estructura de carpetas y archivos se considera bajo y muy beneficioso para la claridad y mantenibilidad académica.

## 4. Consecuencias

### Positivas

- Reutilización exacta de reglas y validaciones entre la API REST (`/api/sesiones/**`) y la conversación (`/api/chat`), apoyando `QA-04`.
- Alta testabilidad: `tests/monolith.test.mjs` verifica los cuatro casos de uso y errores controlados en milisegundos sin PostgreSQL (`QA-08`).
- Separación clara de responsabilidades alineada con la regla de dependencia del proyecto.

### Costos o consecuencias negativas

- Mayor número de archivos pequeños y necesidad de mantener sincronizada la interfaz del repositorio entre `postgres.js` y el doble de pruebas.
- Requiere disciplina para no filtrar objetos HTTP (`NextRequest`/`NextResponse`) hacia la capa de aplicación ni SQL hacia los controladores.

### Riesgos y mitigaciones

| Riesgo | Mitigación / responsable |
|---|---|
| Un cambio en `postgres.js` diverge del repositorio en memoria de `tests/monolith.test.mjs` | Ejecutar siempre ambos niveles de prueba (`npm run test:monolith` y `npm run test:monolith:http`) antes de cada entrega |
| Desviación gradual importando `pg` en controladores | Revisar imports de `src/app/api/**` y documentar la regla en `docs/ARQUITECTURA_C2.md` |

## 5. Verificación y condiciones para revisar la decisión

- **Evidencia para comprobarla:** Ejecución exitosa de `npm run test:monolith` (10 casos con repositorio doble) e inspección de `src/app/api/**` confirmando cero consultas SQL fuera de `src/persistence/postgres.js`.
- **Resultado esperado:** `100 %` de las pruebas unitarias pasan sin variable `DATABASE_URL`; las rutas delegan exclusivamente a `service()`.
- **Se revisará esta ADR si:** El proyecto pasa de prototipo académico a plataforma multi-restaurante con equipos independientes, picos de tráfico desiguales por dominio o requisitos de despliegue aislado que justifiquen extraer servicios (por ejemplo, notificaciones o transcripción de voz).

## 6. Trazabilidad y referencias

- **Driver(s):** `QA-04`, `QA-08`, `CU-01`, `CU-02`, `CU-03`, `CU-04`
- **Sección de la iteración ADD:** [docs/add/iteracion-1.md](../add/iteracion-1.md) — Secciones 4 y 5
- **Archivos/código afectados o previstos:** `src/presentation/http.js`, `src/application/domain.js`, `src/application/monolith-service.js`, `src/persistence/postgres.js`, `tests/monolith.test.mjs`
- **Fuentes consultadas:** `docs/ARQUITECTURA_C2.md`, `docs/bitacora.md`, `docs/openapi.yaml`
