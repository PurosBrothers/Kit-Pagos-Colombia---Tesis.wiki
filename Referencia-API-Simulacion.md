# Referencia de la API de Simulación

Un servidor Fastify que imita a las cuatro pasarelas. Esta página explica por qué existe, qué expone, hasta dónde llega su fidelidad y qué le falta para estar completo.

---

## 1. Por qué existe

Los sandboxes reales no permiten ejercitar los flujos completos. No es una suposición: está medido y registrado.

- **El sandbox de Wompi publica la URL de redirección de PSE en el mismo instante en que resuelve el pago.** No existe una ventana en la que redirigir tenga sentido; el flujo de PSE de Wompi no se puede ejercitar contra su sandbox.
- **La Orders API de Mercado Pago, la única con PSE, responde `401` con credenciales `TEST-` y exige un token `APP_USR-`.** Con las credenciales disponibles hasta el 14 de octubre de 2026, el PSE de Mercado Pago no se pudo probar en sandbox.
- **Ninguna de las cuatro pasarelas cobraba con tarjeta servidor a servidor como el mock afirmaba.** El simulador solo es tan fiel como lo que se midió; por eso existen además pruebas de contrato.

El simulador permite que las pruebas sean deterministas, corran en CI sin credenciales y cubran desenlaces que el sandbox no deja provocar.

---

## 2. Las rutas

Son 35 endpoints, contados contra `src/routes/*.ts` el 17 de octubre de 2026: 33 que imitan a las pasarelas, el trigger de webhooks y `/health`. Los 33 de pasarela viven bajo `/v1/sim/<pasarela>/` y replican la forma de la ruta nativa, para que apuntar el SDK al simulador sea cambiar `baseUrl` y nada más. Las cinco rutas de `/v1/api` son aparte y no entran en esta cuenta, ni tampoco los tres preflight `OPTIONS` de las rutas de tokenización.

### Tabla 17: Rutas de simulación por pasarela

| Pasarela | Rutas |
|---|---|
| Wompi (7) | `POST /transactions`, `GET /transactions/:id`, `GET /merchants/:publicKey`, `GET /pse/financial_institutions`, `POST /tokens/cards`, `GET /pse/redirect`, `GET /terms` |
| Mercado Pago (9) | `POST /payments`, `GET /payments/:id`, `POST /orders`, `GET /orders/:id`, `GET /payment_methods`, `POST /card_tokens`, `GET /card_tokens/:id`, `GET /payment_methods/search`, `GET /payments/:paymentId/bank_transfer` |
| Rapyd (9) | `POST /payments`, `GET /payments/:paymentId`, `POST /checkout`, `GET /checkout/:checkoutId`, `GET /checkout/:checkoutId/pay`, `GET /checkout/:checkoutId/pagar`, `POST /customers`, `GET /payment_methods/country`, `GET /complete-bank-payment` |
| Kushki (8) | `POST /card/v1/tokens`, `POST /card/v1/charges`, `GET /charges/:ticketNumber`, `GET /transfer/v1/bankList`, `POST /transfer/v1/tokens`, `POST /transfer/v1/init`, `GET /transfer/v1/status/:token`, `GET /transfer/v1/agent` |
| Webhooks (1) | `POST /v1/sim/webhooks/trigger` |
| Salud (1) | `GET /health` |

`POST /tokens/cards` de Wompi, `POST /card_tokens` de Mercado Pago y `POST /card/v1/tokens` de Kushki son las rutas de tokenización que llama `KitPagosBrowser` en ambiente `simulator`. Son el único lugar donde el simulador ve los datos de la tarjeta, y por eso es ahí donde se leen los datos de prueba.

La asimetría en el número de rutas no es descuido: refleja que cada pasarela necesita una cantidad distinta de llamadas para el mismo flujo. Rapyd tiene nueve porque su tarjeta va por checkout alojado y su PSE necesita crear un cliente primero.

**Las cuatro páginas de banco del PSE** son `GET /pse/redirect` (Wompi), `GET /payments/:paymentId/bank_transfer` (Mercado Pago), `GET /transfer/v1/agent` (Kushki) y `GET /complete-bank-payment` (Rapyd). Conservan la forma de ruta de la pasarela, pero su `redirectUrl` apunta al propio simulador: el identificador de un pago inventado no existe en el dominio real.

`GET /checkout/:checkoutId/pay` es la única ruta que no existe en ninguna pasarela real (la anterior, `/pagar`, responde `308` hacia ella): es el botón que simula al pagador completando el pago en la página alojada de Rapyd. Sin ella no habría forma de avanzar un checkout desde una prueba automatizada.

---

## 3. Autenticación y resolución de credenciales

### Tabla 18: Regla de credenciales según el ambiente declarado

| Ambiente (`x-kit-pagos-environment`) | Sin credenciales propias completas |
|---|---|
| `simulator` (omisión segura) | Usa el perfil del servidor conectándose a `SIMULATOR_SDK_BASE_URL` o al propio proceso, sin advertencias |
| `sandbox` | Usa el perfil del servidor contra el sandbox oficial y lo advierte en `x-kit-pagos-warning` y en `warnings`, con el código `SERVER_SANDBOX_CREDENTIALS_USED` |
| `production` | Lanza `ClientCredentialsRequiredError` (`401`) sin llamar a la red |

`CredentialResolver` inspecciona primero las cabeceras `x-gateway-public-key`, `x-gateway-private-key` y `x-gateway-integrity-secret`. El `webhookSecret` nunca se acepta desde el cliente HTTP.

`authHook` protege las rutas REST con token Bearer y comparación en tiempo constante. Las rutas públicas —`/health`, `/docs` y `/v1/sim/*`— están exentas por prefijo, con una excepción: `/v1/sim/webhooks` exige el token cuando está configurado, porque el trigger devuelve un webhook firmado con los secretos del servidor.

---

## 4. Cómo se elige el escenario

Las rutas de creación leen dos cabeceras equivalentes, `x-simulator-scenario` y `x-simulate-scenario`, y por defecto el escenario es `APPROVED`. Las dos existen porque la primera se eligió tarde; reconocer ambas evita que un cliente reciba un `APPROVED` silencioso.

El SDK no envía esas cabeceras, así que el escenario también se elige con lo que el comercio sí controla: los datos de prueba, el monto y la credencial.

### Diagrama 6: Precedencia de la resolución de escenario

```mermaid
flowchart TD
    A["Peticion de creacion"] --> B{"Cabecera de escenario"}
    B -->|"presente"| C["Se aplica el escenario pedido"]
    B -->|"ausente"| D{"Marca en la credencial"}
    D -->|"invalid, inexistente o not_found"| E["Respuesta de credencial invalida medida"]
    D -->|"sin marca"| F{"Dato de prueba de la pasarela"}
    F -->|"coincide"| G["Desenlace propio del dato"]
    F -->|"no coincide"| H{"Monto reservado"}
    H -->|"coincide"| I["Desenlace del monto"]
    H -->|"no coincide"| J["APPROVED"]
```

Frente a las validaciones del cuerpo, cada ruta sigue lo medido en su pasarela: Wompi valida el cuerpo antes que la llave y Kushki tarjeta valida la llave antes. En Mercado Pago la ruta revisa la llave de idempotencia, después la credencial y después el cuerpo.

### Tabla 19: Montos reservados del simulador

| Monto (COP) | Escenario | Lo que responde el simulador | Con el SDK 0.7.0-rc.2 |
|---|---|---|---|
| 10 100 | `DECLINED` | El rechazo nativo de la pasarela | `DECLINED` en tarjetas de Wompi, Mercado Pago y Kushki |
| 10 101 | `PENDING` | El pendiente nativo | `PENDING`, al crear o al consultar |
| 10 102 | `EXPIRED` | La expiración nativa | `VOIDED` en Wompi tarjeta; `EXPIRED` en Mercado Pago tarjeta |
| 10 409 | `DUPLICATE_PAYMENT` | El primer cobro se crea; el segundo con la misma referencia recibe el `409` nativo | `INVALID_REQUEST` en el segundo; en Mercado Pago se crean dos órdenes |
| 10 429 | `RATE_LIMIT` | `429` | `RATE_LIMIT_EXCEEDED` |
| 10 500, 10 502, 10 503 | `SERVER_ERROR`, `BAD_GATEWAY`, `SERVICE_UNAVAILABLE` | `500`, `502`, `503` con el cuerpo nativo | `GATEWAY_SERVER_ERROR` |
| 10 504 | `TIMEOUT` | `504` inmediato | `GATEWAY_SERVER_ERROR` |
| 10 001 | `NETWORK_ERROR` | Cierra el socket | `CONNECTION_FAILED` |
| 10 002 | `FLAPPING` | Dos `503` y, al tercer intento, crea el cobro | `GATEWAY_SERVER_ERROR`; `createPayment()` no reintenta |
| 10 003 | `SLOW` | Espera `SIMULATOR_SLOW_RESPONSE_MS` y responde el `504` nativo | `GATEWAY_TIMEOUT` a los 30 s |
| 10 004 | `MALFORMED_JSON` | `200` con un cuerpo que no es JSON | `MALFORMED_RESPONSE` |
| 10 005 | `MALFORMED_BODY` | `200` con la forma nativa sin los campos necesarios | `MALFORMED_RESPONSE` |
| 10 006 | `HTML_ERROR` | `502` con `text/html` | `GATEWAY_SERVER_ERROR` |
| 10 600 | Consulta con `500` | Falla en cada consulta | `MAX_RETRIES_EXCEEDED` |
| 10 602 | Consulta con dos `503` y luego éxito | La tercera consulta devuelve la transacción | Termina con la transacción |
| 10 604 | Consulta con `SLOW` | Espera en cada consulta | `MAX_RETRIES_EXCEEDED` |

Los montos están en pesos enteros porque el PSE de Mercado Pago no admite centavos, y cada ruta normaliza su monto antes de buscarlo. Un monto con centavos distintos de cero no es un monto reservado.

### 4.1. Escenario fijado al crear

1. **El escenario de negocio se aplica en la creación.** El cobro nace con el estado que pidió la prueba.
2. **Las consultas no leen un escenario de negocio.** Responden el estado que ya tiene el registro. Lo único que una consulta aplica es la falla técnica registrada al crear y la respuesta de credencial inválida donde está medida.

Si una consulta aceptara el escenario, el mismo cobro sería aprobado y declinado según quién preguntara, y no habría forma de conciliar.

### 4.2. Lo que responde 501, a propósito

### Tabla 20: Combinaciones que responden 501

| Ruta | Escenario | Por qué |
|---|---|---|
| Rapyd tarjeta, `POST /checkout` | `PENDING` por cabecera, `EXPIRED` y `DUPLICATE_PAYMENT` | Un checkout pendiente es el que nadie visitó; de una página vencida no hay medición |
| Rapyd, `POST /payments` con tarjeta | `PENDING` | Ese pago nace cerrado |
| Kushki PSE, `POST /transfer/v1/tokens` | `EXPIRED` y `DUPLICATE_PAYMENT` | `expiredTransaction` solo aplica a México y no hay medición de un duplicado en Transfer In |

Un `501` es una decisión, no una omisión: es mucho mejor que un `APPROVED` falso. Si el motor respondiera «aprobado» a una petición que pidió `REJECTED`, una prueba de manejo de rechazos pasaría sin haber probado nada.

### 4.3. Las fallas técnicas no crean ni mutan estado

Un `TIMEOUT`, un `NETWORK_ERROR` o un `SERVER_ERROR` se resuelven antes de construir nada y devuelven el error nativo sin tocar ningún almacén. Un error de transporte no es un cobro en estado de error: si el solicitante reintenta después de un `504`, tiene que poder hacerlo sin chocar con un registro fantasma.

### 4.4. Idempotencia de las órdenes de Mercado Pago

La llave es la pareja de credencial (`Authorization`) y `X-Idempotency-Key`, y se revisa después de la credencial y antes del cuerpo.

- **Llave nueva:** crea la orden como siempre.
- **Misma llave y mismo cuerpo:** devuelve la respuesta original byte a byte, sin crear otra orden ni refrescar su estado.
- **Misma llave y otro cuerpo:** responde `409 idempotency_key_already_used`.
- **Misma llave con la primera petición en curso:** responde `423 resource_locked`.
- **Misma referencia y otra llave:** crea otra orden; Mercado Pago no rechaza el duplicado.

El SDK manda una llave nueva en cada cobro, así que por `/v1/api` estas respuestas no aparecen: sirven para quien llama al simulador directamente.

---

## 5. Las máquinas de estado

Cada pasarela tiene sus estados en una tabla declarativa en `src/state/`. Ninguna ruta decide un estado: la tabla dice qué transición existe, cuándo aplica y a dónde lleva. Los estados son los nativos de cada pasarela, no un vocabulario común inventado.

### Tabla 21: Máquinas de estado por flujo

| Flujo | Estado inicial | Estados finales | Particularidad |
|---|---|---|---|
| Wompi tarjeta y PSE | `PENDING` | `APPROVED`, `DECLINED`, `ERROR`, `VOIDED` | El PSE aprobado necesita dos consultas en el simulador; la tarjeta, una |
| Rapyd checkout | `NEW` | `DON` | El movimiento lo dispone la visita a la página, no la consulta |
| Rapyd pago | `ACT` (PSE), `CLO` (tarjeta) | `CLO`, `ERR`, `EXP` | Un pago creado como declinado se consulta como declinado |
| Mercado Pago Payments API | `approved`, `rejected`, `in_process`, `cancelled` | Los mismos | Ninguna consulta mueve un pago con tarjeta |
| Mercado Pago orden PSE | `action_required` | `processed`, `expired`, `failed` | Una orden rechazada nace en `failed` y no se mueve |
| Mercado Pago orden tarjeta | `processed`, `processing`, `failed`, `expired` | Los mismos | La orden nace resuelta y la consulta devuelve lo mismo |
| Kushki tarjeta | `APPROVAL`, `DECLINED`, `INITIALIZED` | `APPROVAL`, `DECLINED` | Kushki responde `200` incluso cuando el cobro está declinado |
| Kushki Transfer In | `requestedToken` | `approvedTransaction`, `declinedTransaction` | Tres llamadas reales y una consulta |

Que el movimiento de Rapyd lo dispense `pay` y no `query` evita un defecto importante: un comercio que consultara dos veces vería aparecer un pago que nadie hizo.

---

## 6. Webhooks salientes

`POST /v1/sim/webhooks/trigger` arma el webhook nativo de una transacción que el simulador tiene, lo firma y lo envía al comercio.

La petición lleva `{ "gateway": "<pasarela>", "transactionId": "<id nativo>" }` y nada más. Cualquier otra clave responde `400`. Antes de firmar, la transacción avanza como en una consulta y queda guardada.

### Tabla 22: Fórmulas de firma de webhook

| Pasarela | Firma | Cabeceras |
|---|---|---|
| Wompi | SHA-256 de los valores de `signature.properties`, el `timestamp` y el secreto de eventos | `x-event-checksum`, también en `signature.checksum` |
| Mercado Pago | HMAC-SHA256 hexadecimal del manifiesto `id:<data.id>;request-id:<x-request-id>;ts:<ts>;` | `x-signature: ts=…,v1=…` y `x-request-id` |
| Kushki | HMAC-SHA256 hexadecimal de `<cuerpo>.<x-kushki-id>` | `x-kushki-id` y `x-kushki-signature` |
| Rapyd | Base64 del HMAC-SHA256 hexadecimal de la URL registrada, `salt`, `timestamp`, `access_key`, secreto y cuerpo | `salt`, `timestamp` y `signature` |

**El destino** sale solo de `SIMULATOR_WEBHOOK_TARGET_URL`, que admite el marcador `{gateway}`. Un destino elegido por quien llama convertiría al simulador en un proxy hacia cualquier host. El envío no sigue redirecciones, corta a los `SIMULATOR_WEBHOOK_TIMEOUT_MS` y no lee el cuerpo del receptor.

### Diagrama 7: Emisión y verificación de un webhook

```mermaid
sequenceDiagram
    participant T as Trigger / emision automatica
    participant S as SignatureGenerator
    participant R as Receptor del comercio
    participant A as POST /v1/api/webhooks/:gateway
    T->>T: Avanza la transaccion como en una consulta
    T->>S: gateway, transaccion y secreto del servidor
    S-->>T: cuerpo nativo y firma
    T->>R: Envio con timeout y sin redirecciones
    R->>A: Reenvio byte a byte con cabeceras y query
    A-->>R: Evento normalizado o 401 uniforme
```

### Tabla 23: Respuestas del trigger de webhooks

| HTTP | Código | Cuándo |
|---|---|---|
| `200` | — | Se entregó: `{ delivered: true, receiverStatus, webhook }` |
| `409` | `WEBHOOK_TARGET_NOT_CONFIGURED` | No hay destino configurado; la respuesta trae el webhook firmado para reenviarlo a mano |
| `409` | `WEBHOOK_SECRET_NOT_CONFIGURED` | El perfil del servidor no tiene secreto de webhook para esa pasarela |
| `409` | `WEBHOOK_EVENT_NOT_DOCUMENTED` | La pasarela no documenta el cuerpo de ese evento |
| `502` | `WEBHOOK_DELIVERY_FAILED` | El destino no respondió a tiempo o rechazó la conexión |
| `404` | `RESOURCE_NOT_FOUND` | El simulador no tiene esa transacción en esa pasarela |
| `400` | `INVALID_REQUEST` | El cuerpo no es válido o la pasarela no existe |

**Lo que no se emite.** Un evento sin cuerpo documentado responde `409 WEBHOOK_EVENT_NOT_DOCUMENTED` en vez de inventar un cuerpo: una transferencia de Kushki no iniciada, un cobro de Kushki todavía `INITIALIZED`, una orden de Mercado Pago que no está `processed`, un checkout de Rapyd sin pago o un pago de Rapyd fuera de sus tres eventos.

**La emisión automática** está apagada por omisión. Con `SIMULATOR_WEBHOOK_AUTO=true` y un destino configurado, el simulador emite un webhook en cada transición que cambia el estado de un cobro. El simulador no tiene reloj: las transiciones las dispara una consulta o la visita a la página de pago.

**Sin vectores publicados.** Ninguna de las cuatro pasarelas publica un vector completo con entradas, secreto y firma resultante. Las pruebas comprueban la fórmula documentada y rotulan el resultado como calculado, no publicado.

---

## 7. Los límites de fidelidad, declarados

Un simulador que no declare en qué se aparta de la realidad es una trampa. Estos son los apartamientos conocidos:

- **El mock de Rapyd no verificaba la firma de las peticiones.** Desde el punto 86, las rutas verifican `access_key`, `salt`, `timestamp` y `signature` con la ventana y los códigos medidos.
- **`GET /charges/:ticketNumber` de Kushki no existe en Kushki real.** Responde `403` para cualquier identificador. El simulador la implementa para mostrar el ciclo de vida completo en un ejemplo ejecutable.
- **El simulador no exigía la firma de integridad de Wompi.** Ese defecto vivió en el SDK sin que nadie lo notara justamente porque el mock no la pedía.
- **El simulador no exigía `X-Idempotency-Key` en Mercado Pago.** Mercado Pago real responde `400`.
- **Los montos reservados y las marcas en la credencial son convención del simulador**, no datos de ninguna pasarela.
- **Wompi documenta que cualquier otra tarjeta termina `ERROR`, y el simulador la aprueba.** Solo la `4111` cambia el desenlace.
- **Kushki documenta que cualquier otro documento termina `Failed`, y el simulador no lo imita.** Solo tres documentos eligen el desenlace.
- **El PSE aprobado de Wompi necesita dos consultas**, aunque el sandbox publica la URL y el desenlace juntos.
- **Los webhooks omiten lo que el simulador no conoce**, como `user_id` y `application_id` de Mercado Pago o `merchant_id` de Kushki.

La lección común es la más importante del proyecto: **el simulador solo es tan fiel como lo que se midió.** Por eso existen además pruebas de contrato contra los sandboxes reales: son las que detectan cuándo el simulador se volvió optimista.

---

## 8. Lo que la API de Simulación no hace

- No cobra dinero real: sus transacciones viven en memoria y se pierden al reiniciar.
- No reemplaza la verificación de una pasarela real: las firmas se calculan con la fórmula documentada, no con un vector publicado.
- No autentica al pagador: las páginas de banco y checkout son del simulador y solo ofrecen «Volver al comercio».
- No concilia ni persiste: el comercio debe guardar sus propias órdenes y compararlas.

---

## 9. Cómo se levanta

```bash
cd simulator-api && npm install && npm run dev
# Escucha en http://localhost:3000
curl http://localhost:3000/health
```

Las suites de prueba corren con `npm test` y no necesitan el servidor levantado, porque usan `app.inject()`.

### Tabla 24: Variables que cambian el comportamiento del simulador

| Variable | Por omisión | Qué hace |
|---|---|---|
| `SIMULATOR_SLOW_RESPONSE_MS` | `35000` | Cuánto espera `SLOW` antes del `504` |
| `SIMULATOR_PUBLIC_ORIGIN` | Sin valor | Origen público de las URL que el simulador entrega |
| `SIMULATOR_TRUST_FORWARDED_FOR` | Apagada | Toma la IP del pagador de `X-Forwarded-For` |
| `SIMULATOR_WEBHOOK_TARGET_URL` | Sin valor | Único destino de los webhooks; admite `{gateway}` |
| `SIMULATOR_WEBHOOK_AUTO` | Apagada | Emite un webhook en cada cambio de estado |
| `SIMULATOR_WEBHOOK_TIMEOUT_MS` | `5000` | Cuánto espera el envío de un webhook |
| `API_AUTH_TOKEN` | Sin valor | Protege `/v1/api` y el trigger de webhooks |

Para usar el simulador remoto desde una aplicación:

```typescript
const sdk = new KitPagos({
  gateway: Gateway.WOMPI,
  credentials: { /* ... */ },
  baseUrl: "https://kit-pagos-colombia.onrender.com/v1/sim",
});
```

---

**Anterior:** [Referencia de la API REST](Referencia-API-REST) | **Siguiente:** [Uso del SDK](Uso-del-SDK)
