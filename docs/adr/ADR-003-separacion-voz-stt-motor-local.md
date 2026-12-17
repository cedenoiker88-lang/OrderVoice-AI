# Registro de decisión arquitectónica (ADR)

## ADR-003: Limitar OpenAI exclusivamente a transcripción de voz (STT) y ejecutar la lógica de pedidos con un motor local

- **Estado:** aceptada
- **Fecha:** 2026-12-16
- **Responsables:** Iker Cedeño (proyecto individual OrderVoice AI)
- **Iteración ADD relacionada:** [docs/add/iteracion-1.md](../add/iteracion-1.md)
- **Módulo(s) relacionado(s):** `src/app/api/browser-transcribe/route.ts`, `src/application/conversation.ts`, `src/lib/fast-intents.ts`, `src/lib/order-engine.ts`, `src/lib/pizza-dialogue.ts`
- **Drivers relacionados:** `QA-08`, `QA-04`, `QA-05`, `CU-01`, `CU-02`, `CU-03`, `CU-04`

## 1. Contexto

### Problema que requiere una decisión

OrderVoice AI permite tomar pedidos por voz en el navegador. Se debe decidir qué responsabilidad delegar a un proveedor externo de inteligencia artificial (como OpenAI) y qué responsabilidad mantener dentro del monolito propio, evitando que errores de interpretación generativa, latencia de red o falta de créditos comprometan la exactitud del carrito, los precios o la seguridad de las claves.

### Drivers y restricciones

- `QA-08` (Sustituibilidad): separar el proveedor de voz/STT del núcleo de reglas de negocio y persistencia.
- `QA-04` (Integridad): ningún modelo externo debe decidir precios ni ejecutar mutaciones destructivas (confirmar/vaciar) ante negaciones o frases ambiguas.
- `QA-05` (Seguridad): proteger claves API en el servidor, restringir endpoints a `localhost` y no enviar datos innecesarios a terceros.
- Restricción de costos y alcance: en el Criterio 2 no se permite depender de una API externa de razonamiento para la lógica de pedidos.

### Consecuencia de no decidir

Delegar todo el flujo conversacional a un LLM externo acopla el proyecto a costos por token, latencia impredecible y posibles alucinaciones (productos inexistentes, precios inventados o confirmaciones accidentales ante frases como *"No, con eso estaría todo"*).

## 2. Alternativas consideradas

| Alternativa | Cómo funcionaría | Ventajas respecto a los drivers | Costos, riesgos o límites |
|---|---|---|---|
| A. Delegar transcripción, interpretación y cálculo de pedido a un LLM externo | El audio y el estado del carrito se envían a OpenAI para que devuelva el pedido actualizado y el total | Maneja frases libres y lenguaje natural complejo sin escribir reglas manuales | Alto acoplamiento a proveedor (`QA-08` bajo); riesgo de alucinaciones en precios/confirmaciones (`QA-04`); costo por solicitud, latencia y dependencia constante de internet |
| B. Solo Web Speech API nativa del navegador (sin STT servidor ni motor validado) | El navegador transcribe directamente y pasa texto sin normalización específica | Cero costo de API y sin configuración de claves | Calidad inconsistente entre navegadores/acentos y errores frecuentes con términos como *pepperoni* o *hawaiana* sin normalización controlada |
| C. Híbrido desacoplado: OpenAI solo para STT (`/api/browser-transcribe`) + motor determinista local (`src/lib/*` + `conversation.ts`) + TTS de Edge | El navegador detecta actividad de voz (VAD local) y envía solo fragmentos con habla a `/api/browser-transcribe`; el texto resultante se procesa localmente y las mutaciones pasan por `monolith-service` y PostgreSQL | Cumple `QA-08`, `QA-04` y `QA-05`: la API externa es opcional y reemplazable; precios y confirmaciones son 100 % deterministas; funciona por texto incluso sin clave API ni internet | El motor local solo comprende el menú semilla de 7 productos y patrones de frase acotados; no conversa como un modelo generativo abierto |

## 3. Decisión

**Se decide:** Adoptar la **Alternativa C**: usar OpenAI únicamente como proveedor opcional de voz a texto en `/api/browser-transcribe` (habilitado por opt-in con `ORDERVOICE_BROWSER_STT_PROVIDER=openai` y limitado a `localhost`) y mantener toda la interpretación, protección de acciones destructivas, cálculo de precios y persistencia en módulos locales propios.

**Justificación:** Satisfacer `QA-08` y `QA-04` exige que el dominio de pedidos no dependa de un modelo generativo externo. Con este diseño, el prototipo protege al usuario frente a cierres ambiguos (*"No quiero pedir nada más"* no confirma por accidente), mantiene los precios bajo control exclusivo de PostgreSQL y permite evaluar todas las pruebas automatizadas sin gastar créditos ni exponer `OPENAI_API_KEY`. El trade-off de menor flexibilidad lingüística es adecuado para un menú de demostración acotado.

## 4. Consecuencias

### Positivas

- Sustituibilidad real (`QA-08`): cambiar de proveedor STT solo afecta a `/api/browser-transcribe` sin tocar el motor ni PostgreSQL.
- Exactitud y determinismo (`QA-04`): barrera `guardDestructiveIntent` bloquea negaciones o preguntas hipotéticas antes de confirmar o vaciar.
- Seguridad y control de costos (`QA-05`): clave solo en servidor, límite de 8 MB y timeout de 25 s por audio, y VAD local que evita transcribir silencio.

### Costos o consecuencias negativas

- Los nuevos productos añadidos vía `POST /api/productos` aparecen en el catálogo pero no se reconocen automáticamente en frases libres del motor de voz.
- Frases muy complejas o fuera del dominio de pizzería requieren aclaración manual del usuario.

### Riesgos y mitigaciones

| Riesgo | Mitigación / responsable |
|---|---|
| Transcripciones inexactas del reconocedor (ej. *"peperoni"*, *"piza"*) | Normalización conservadora en `src/lib/voice-vocabulary.ts` antes del parser, con regresiones en `scripts/test-browser-voice.cjs` |
| Cierre conversacional mal interpretado como confirmación | Reglas explícitas en `src/lib/fast-intents.ts` que exigen *"Confirmo mi pedido"*; verificado en `scripts/test-fast-intents.cjs` |
| Fuga de `OPENAI_API_KEY` o abuso desde fuera de `localhost` | Validar `hostname` local, `Origin`, tamaño de archivo y opt-in en `.env.local` |

## 5. Verificación y condiciones para revisar la decisión

- **Evidencia para comprobarla:** Ejecutar `npm test` (que corre `test:orders`, `test:dialogue`, `test:fast`, `test:browser:voice`, `test:handsfree` y `test:voice:currency` sin internet ni claves API) y `npm run test:monolith:http` verificando que `/api/chat` responda `mode: "local"`.
- **Resultado esperado:** Todos los scripts de prueba imprimen `OK`, sin llamadas externas; los cierres naturales mantienen intacto el carrito y nunca confirman sin orden explícita.
- **Se revisará esta ADR si:** El negocio incorpora un catálogo dinámico amplio (decenas de productos/modificadores) donde las reglas locales dejen de escalar, o si se requiere soporte multicanal real (telefonía/WhatsApp) con modelos de lenguaje validados mediante *function calling* estricto.

## 6. Trazabilidad y referencias

- **Driver(s):** `QA-08`, `QA-04`, `QA-05`, `CU-01`, `CU-02`, `CU-03`, `CU-04`
- **Sección de la iteración ADD:** [docs/add/iteracion-1.md](../add/iteracion-1.md) — Secciones 1, 4 y 6
- **Archivos/código afectados o previstos:** `src/app/api/browser-transcribe/route.ts`, `src/application/conversation.ts`, `src/lib/fast-intents.ts`, `src/lib/order-engine.ts`, `src/lib/pizza-dialogue.ts`, `src/lib/voice-vocabulary.ts`
- **Fuentes consultadas:** `docs/ARQUITECTURA_C2.md`, `docs/bitacora.md`, `scripts/test-fast-intents.cjs`, `scripts/test-browser-voice.cjs`
