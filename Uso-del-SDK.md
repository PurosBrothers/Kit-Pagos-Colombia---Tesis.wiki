# Uso del SDK

**Kit Pagos Colombia** es un SDK unificado en TypeScript para integrar pasarelas de pago colombianas. Está construido con arquitectura hexagonal: el dominio no conoce HTTP ni pasarelas, y cada pasarela es un adaptador. Para el comercio, cambiar de pasarela es cambiar `gateway` y sus credenciales, y el código del cobro, de la consulta y del webhook queda igual.

```bash
npm install kit-pagos-colombia@0.7.0-rc.2
```

La superficie que describe esta página corresponde a la 0.7.0-rc.2. La etiqueta `latest` del registro apunta a la 0.6.0, así que instalar sin versión deja una API anterior. Los detalles de versiones están en [Instalación y Despliegue](Instalacion-y-Despliegue).

---

## 1. Superficie pública

### Tabla 25: Métodos públicos del SDK

| Método | Qué hace | Reintenta |
|---|---|---|
| `createPayment(request)` | Crea un cobro con tarjeta o PSE y devuelve una unión discriminada por `outcome` | No, nunca |
| `getPaymentStatus(id)` | Consulta el estado de una transacción en la pasarela que la creó | Sí, con retroceso exponencial |
| `getPseBanks()` | Lista los bancos habilitados para PSE en la pasarela activa | Sí, con retroceso exponencial |
| `validateWebhook(rawBody, headers, options?)` | Verifica la firma y la ventana anti-replay, y devuelve el evento normalizado | No |

La superficie se completa con los objetos de valor del dominio (`Amount`, `Currency`, `OrderReference`, `Payer`, `PaymentMethod`, `ReturnUrlConfig`, `TaxBreakdown`, `PseBankCode`), los enums (`Gateway`, `TransactionStatus`) y los errores (`KitPagosError`, `KitPagosErrorCode`).

---

## 2. Inicialización

```typescript
import { KitPagos, Gateway } from "kit-pagos-colombia";

const sdk = new KitPagos({
  gateway: Gateway.WOMPI,
  credentials: {
    [Gateway.WOMPI]: {
      publicKey: process.env.WOMPI_PUBLIC_KEY!,
      privateKey: process.env.WOMPI_PRIVATE_KEY!,
      integritySecret: process.env.WOMPI_INTEGRITY_SECRET,
      webhookSecret: process.env.WOMPI_EVENTS_SECRET,
    },
    [Gateway.MERCADOPAGO]: {
      publicKey: process.env.MERCADOPAGO_PUBLIC_KEY!,
      privateKey: process.env.MERCADOPAGO_ACCESS_TOKEN!,
      webhookSecret: process.env.MERCADOPAGO_WEBHOOK_SECRET,
    },
    [Gateway.KUSHKI]: {
      publicKey: process.env.KUSHKI_PUBLIC_MERCHANT_ID!,
      privateKey: process.env.KUSHKI_PRIVATE_MERCHANT_ID!,
      webhookSecret: process.env.KUSHKI_WEBHOOK_SECRET,
    },
    [Gateway.RAPYD]: {
      publicKey: process.env.RAPYD_API_ACCESS_KEY!,
      privateKey: process.env.RAPYD_API_SECRET_KEY!,
      // Rapyd firma sus webhooks con la misma llave de la API: no lleva webhookSecret.
      webhookUrl: "https://mitienda.com/webhooks/rapyd",
    },
  },
  maxRetries: 3,
  timeoutMs: 30_000,
  webhookToleranceSeconds: 300,
  environment: "sandbox",
});
```

### Tabla 26: Opciones de configuración de `KitPagos`

| Opción | Por omisión | Qué controla |
|---|---|---|
| `gateway` | Obligatoria | Pasarela activa para cobrar y consultar |
| `credentials` | Obligatoria | Credenciales por pasarela; las de pasarelas no activas sirven para verificar sus webhooks |
| `maxRetries` | `3` | Reintentos de `getPaymentStatus()` y `getPseBanks()` |
| `timeoutMs` | `30 000` | Límite por intento y por petición, incluida la lectura del cuerpo |
| `webhookToleranceSeconds` | `300` | Ventana anti-replay; `0` la desactiva |
| `environment` | `"simulator"` | Ambiente del catálogo cerrado de URLs |
| `baseUrl` | Sin valor | Anulación explícita de la URL, por pasarela si se pasa un mapa |

**`webhookSecret` no es la llave de API.** En Wompi, Mercado Pago y Kushki es un valor distinto que se saca de otra parte del panel. Si se omite, el SDK cae a `privateKey` por compatibilidad y la verificación de webhooks reales falla con un error de firma que parece un ataque y es configuración. En Wompi, `integritySecret` y `webhookSecret` son dos secretos distintos: el primero firma lo que se envía y el segundo verifica lo que llega.

**`timeoutMs` es por intento.** Una consulta que se reintenta puede tardar hasta `(maxRetries + 1) × timeoutMs`, más las pausas entre intentos. El valor debe ser un entero entre 1 y 2 147 483 647.

---

## 3. Crear un pago con tarjeta

```typescript
import { Amount, Currency, OrderReference, Payer, PaymentMethod } from "kit-pagos-colombia";

const result = await sdk.createPayment({
  amount: new Amount("75000"),
  currency: new Currency("COP"),
  orderReference: new OrderReference("ORD-2026-0901"),
  payer: new Payer({ email: "cliente@ejemplo.com", fullName: "Jaime Pavlich" }),
  paymentMethod: PaymentMethod.card("tok_test_card_12345", { installments: 1 }),
});

if (result.outcome === "REDIRECT_REQUIRED") {
  console.log(`Redirigir: ${result.redirect.redirectUrl}`);
  return;
}

const tx = result.transaction;
console.log(tx.getStatus(), tx.gatewayTransactionId.value);
```

Con tarjeta también se puede recibir `REDIRECT_REQUIRED`: Rapyd cobra en su página alojada, y Wompi y Kushki pueden pedir 3DS. Mercado Pago no redirige con tarjeta. Hay que tratar siempre las dos ramas.

El monto del cobro lo calcula el servidor del comercio con los precios de su catálogo, nunca el navegador: el SDK cobra lo que se le pide.

---

## 4. Crear un pago con PSE

```typescript
const result = await sdk.createPayment({
  amount: new Amount("150000"),
  currency: new Currency("COP"),
  orderReference: new OrderReference("ORD-PSE-8841"),
  payer: new Payer({
    email: "comprador@banco.com",
    fullName: "Jaime Pavlich",
    documentType: "CC",
    documentNumber: "1099888777",
  }),
  paymentMethod: PaymentMethod.pse({ bankCode: "1022", payerKind: "NATURAL" }),
  returnUrlConfig: new ReturnUrlConfig("https://mitienda.com/checkout/resultado"),
});

if (result.outcome === "REDIRECT_REQUIRED") {
  console.log(`Redirigir a: ${result.redirect.redirectUrl}`);
  console.log(`ID Pasarela: ${result.redirect.gatewayTransactionId.value}`);
}
```

Los `code` que devuelve `getPseBanks()` solo valen en la pasarela que los dio: cambiar de pasarela obliga a volver a pedir la lista. Si el banco ya se conoce, `PseBankCode` (el código de compensación de ACH Colombia) sirve en las cuatro y el SDK lo traduce para Rapyd. La excepción son los bancos ficticios de los sandboxes de Wompi y Kushki.

Un PSE también puede volver como `TRANSACTION` cuando el pago ya tiene desenlace al crearlo: en el sandbox de Wompi la URL del banco llega en la misma consulta que el estado, y Mercado Pago responde `402` cuando la orden se crea con el pago fallido. En Mercado Pago la orden también puede nacer `processing` sin URL del banco y resolverse unos segundos después como rechazo.

Mercado Pago exige además `ipAddress`, la IP del pagador. El SDK la normaliza: quita espacios, convierte `::ffff:a.b.c.d` en `a.b.c.d` y `::1` en `127.0.0.1`.

---

## 5. El resultado de un cobro

### Tabla 27: Estados canónicos y su significado

| Estado canónico | Significado | ¿Es final? |
|---|---|---|
| `APPROVED` | El cobro fue aprobado | Sí |
| `DECLINED` | El cobro fue rechazado; puede traer `rejectionReason` | Sí |
| `PENDING` | La pasarela todavía no resolvió | No |
| `VOIDED` | El cobro fue anulado o vencido | Sí |
| `EXPIRED` | El cobro venció | Sí |
| `ERROR` | La pasarela reportó un error de negocio | Sí |

`Transaction` expone `getStatus()`, `isApproved()`, `isPending()`, `isFinal()`, `gatewayTransactionId`, `orderReference`, `amount`, `currency`, `payer`, `rawStatus` y `rejectionReason`.

`rejectionReason` solo existe cuando el estado es `DECLINED`. `rejectionCode` es el código nativo de la pasarela: `status_detail` en Mercado Pago, `failure_code` en Rapyd y `responseCode` en Kushki. Wompi no envía un código de rechazo, así que allí queda vacío. `rejectionCategory` es una categoría normalizada solo cuando hay fuente para la correspondencia; en los demás casos es `UNKNOWN`.

---

## 6. Reintentos

`getPaymentStatus()` y `getPseBanks()` se reintentan solos ante fallos transitorios: `CONNECTION_FAILED`, `GATEWAY_TIMEOUT`, `GATEWAY_SERVER_ERROR`, `RATE_LIMIT_EXCEEDED` y `RESOURCE_LOCKED`. El retroceso es exponencial y el máximo es `maxRetries`.

### Diagrama 8: Decisión de reintento por operación

```mermaid
flowchart TD
    A["Operacion del SDK"] --> B{"Cual metodo"}
    B -->|"createPayment"| C["Sin reintento: podria cobrar dos veces"]
    B -->|"validateWebhook"| D["Sin reintento: es verificacion local"]
    B -->|"getPaymentStatus o getPseBanks"| E{"Error transitorio"}
    E -->|"no"| F["Se lanza con su propio codigo"]
    E -->|"si y quedan intentos"| G["Espera exponencial y reintenta"]
    G --> E
    E -->|"si y sin intentos"| H["MAX_RETRIES_EXCEEDED con cause"]
```

Un error no transitorio, como `RESOURCE_NOT_FOUND` o `INVALID_CREDENTIALS`, no se reintenta y llega con su propio código en el primer intento. Con `maxRetries: 0` tampoco hay reintentos y el error transitorio llega con su código original.

`createPayment()` no se reintenta ni siquiera ante `GATEWAY_TIMEOUT`: que la respuesta no haya llegado no prueba que la pasarela no haya creado el cobro. Antes de volver a cobrar, confirme el estado con `getPaymentStatus()` o espere el webhook. La pasarela tampoco evita el duplicado: medido en Mercado Pago, dos cobros con la misma `orderReference` crearon dos órdenes.

---

## 7. Webhooks

```typescript
app.post("/webhook", (req, res) => {
  const rawBody = req.rawBody; // Cadena exacta, sin re-serializar
  const headers = req.headers as Record<string, string>;

  try {
    const event = sdk.validateWebhook(rawBody, headers);
    console.log(event.eventType, event.gatewayTransactionId, event.newStatus);
    console.log(event.rawStatus ?? "sin estado firmado");
    console.log(event.orderReference ?? "sin referencia firmada");
    res.status(200).send("OK");
  } catch (error) {
    if (error instanceof KitPagosError &&
        error.code === KitPagosErrorCode.WEBHOOK_SIGNATURE_INVALID) {
      console.error("Firma inválida o posible replay");
    }
    res.status(400).send("Webhook verification failed");
  }
});
```

- **El cuerpo debe ser el crudo.** Reserializar el JSON rompe las firmas de Kushki y Rapyd.
- **Mercado Pago siempre reporta `PENDING`.** La firma no cubre el cuerpo, así que el SDK no confía en ningún estado que venga en él. Consulte con `getPaymentStatus()`.
- **`rawStatus` y `orderReference` son opcionales**, y solo aparecen cuando la firma cubre el dato del que salen. Hoy `orderReference` solo la trae Rapyd.
- **Webhooks de una pasarela que no es la activa.** Durante una migración se sigue recibiendo webhooks de la pasarela vieja. Basta con que esté en `credentials`: no hace falta que esté activa.

```typescript
const event = sdk.validateWebhook(rawBody, headers, { gateway: Gateway.WOMPI });
```

Si el reloj del servidor está desfasado, la protección anti-replay rechaza webhooks legítimos. Puede ampliar la ventana con `toleranceSeconds` o desactivarla con `0`, pero lo correcto es sincronizar el reloj.

---

## 8. Errores

### Tabla 28: Catálogo de `KitPagosErrorCode`

| Código | Significado |
|---|---|
| `INVALID_CREDENTIALS` | Fallo de autenticación HTTP 401 o 403 |
| `CONNECTION_FAILED` | No se pudo conectar con el servidor de la pasarela |
| `GATEWAY_TIMEOUT` | La pasarela no respondió dentro de `timeoutMs`, o respondió 408 |
| `RATE_LIMIT_EXCEEDED` | Límite de tasa superado (429) |
| `INVALID_REQUEST` | Parámetros malformados o rechazados por validación (400, 409 o 422) |
| `RESOURCE_NOT_FOUND` | Transacción u orden no encontrada (404) |
| `RESOURCE_LOCKED` | La pasarela procesa otra petición con la misma llave (423) |
| `GATEWAY_SERVER_ERROR` | Error interno de la pasarela (5xx) |
| `MALFORMED_RESPONSE` | Respuesta o webhook no interpretable como JSON válido |
| `WEBHOOK_SIGNATURE_INVALID` | Firma inválida o marca de tiempo caducada |
| `UNSUPPORTED_OPERATION` | Método o flujo no soportado por la pasarela |
| `MAX_RETRIES_EXCEEDED` | Un fallo transitorio persistió en todos los intentos |
| `UNKNOWN_ERROR` | Error genérico no tipificado |

Todos los fallos técnicos se transforman en `KitPagosError` con códigos homogéneos. Las credenciales, los tokens `Bearer` y los secretos se borran del mensaje y del cuerpo del error, para que no terminen en los registros.

Desde la 0.6.0-rc.5, el mensaje de un error HTTP trae el código y el motivo de la pasarela, por ejemplo `Kushki gateway returned an HTTP error status 400 (K220: ...)`. Para decidir, use `error.code`, que sigue siendo el normalizado; el mensaje es para leerlo. El cuerpo completo está en `originalPayload`.

---

## 9. Ambientes y URLs

### Tabla 29: Catálogo cerrado de URLs por ambiente

| Pasarela | Sandbox | Producción |
|---|---|---|
| Wompi | `https://sandbox.wompi.co/v1` | `https://production.wompi.co/v1` |
| Mercado Pago | `https://api.mercadopago.com/v1` | `https://api.mercadopago.com/v1` |
| Kushki | `https://api-uat.kushkipagos.com` | `https://api.kushkipagos.com` |
| Rapyd | `https://sandboxapi.rapyd.net/v1` | `https://api.rapyd.net/v1` |

El ambiente por omisión es `simulator` y apunta a `http://localhost:3000/v1/sim/{gateway}`, para que ninguna petición salga de la máquina sin pedirlo. Para usar el simulador desplegado se pasa `baseUrl`, por ejemplo `https://kit-pagos-colombia.onrender.com/v1/sim`.

**El simulador de Render verifica las firmas de Wompi y Rapyd con los secretos del equipo**, así que desde código externo solo cobran Mercado Pago y Kushki con llaves de demostración. Para Wompi y Rapyd conviene usar el simulador local o la API REST `/v1/api` de ese despliegue, que firma en el servidor.

---

## 10. Lo que el SDK no hace

- **Los tokens de tarjeta no son portables.** Se emiten contra la pasarela que va a cobrar, así que cambiar de pasarela cambia también la tokenización del navegador.
- **Cada pasarela pide sus datos y el SDK no los inventa.** Mercado Pago exige para PSE nombre y apellido separados, teléfono con indicativo, dirección e IP. Si falta un dato, el SDK lo dice antes de salir a la red.
- **La redirección no desaparece.** Con PSE redirigen las cuatro; con tarjeta, Rapyd cobra en su página y Wompi y Kushki pueden pedir 3DS.
- **Solo tarjeta y PSE.** No hay efectivo, Nequi, suscripciones ni reembolsos.
- **No protege la página de pago ni decide el monto.** La cabecera Content-Security-Policy la manda el servidor del comercio, y el monto lo calcula su catálogo.
- **Kushki no permite consultar un cobro con tarjeta.** La única consulta que publica es la de su flujo asíncrono; el SDK lanza `UNSUPPORTED_OPERATION` explicándolo. El estado ya viene resuelto en `createPayment()` y los cambios llegan por webhook.

---

## 11. Producción en tres reglas

1. **La tarjeta no llega al servidor.** Se tokeniza en el navegador; el backend recibe un token opaco.
2. **La página de pago queda en el alcance.** Con `KitPagosBrowser` el formulario es del comercio y el nivel es SAQ A-EP. Una `Content-Security-Policy` con `connect-src` limitado a la API propia y al host de tokenización es lo que lo limita.
3. **El monto lo decide el servidor.** Antes de despachar, compare la transacción aprobada con la orden: `transaction.amount.equals(...)`, `currency` y `orderReference`.

---

**Anterior:** [Referencia de la API de Simulación](Referencia-API-Simulacion) | **Siguiente:** [Tokenización en el Navegador](Tokenizacion-en-el-Navegador)
