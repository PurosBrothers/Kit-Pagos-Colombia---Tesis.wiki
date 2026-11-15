# Inicio Rápido

Un cobro completo, de la nada al resultado, en unos diez minutos. Al final tendrá un pago aprobado, uno rechazado y uno con redirección a un banco, todo sin credenciales de ninguna pasarela y sin salir de su máquina.

No hace falta entender por qué funciona. Para eso están [Uso del SDK](Uso-del-SDK) y [Referencia de la API de Simulación](Referencia-API-Simulacion).

---

## 1. Lo que necesita

- Node.js 20.19 o superior.
- El repositorio clonado.

```bash
node --version   # v20.19.0 o superior
```

---

## 2. Levantar el simulador

El simulador consume el SDK ya compilado, así que primero se compila el SDK:

```bash
cd sdk && npm install && npm run build
```

Después, en otra terminal:

```bash
cd simulator-api && npm install && npm run dev
```

Debe quedar escuchando en `http://localhost:3000`. Compruébelo:

```bash
curl http://localhost:3000/health
# {"status":"ok"}
```

Deje esa terminal abierta: todo lo que sigue habla con ese servidor.

---

## 3. Crear un proyecto aparte

```bash
mkdir mi-primer-pago && cd mi-primer-pago
npm init -y
npm install kit-pagos-colombia@0.7.0-rc.2 ts-node typescript
```

La versión se fija a propósito: la última estable publicada es la 0.6.0, pero los ejemplos de esta página usan la superficie de la 0.7.0-rc.2, que es la que el repositorio prueba. Con `npm install kit-pagos-colombia` se instala la 0.6.0.

---

## 4. El primer cobro: uno aprobado

```typescript
import {
  Amount,
  Currency,
  Gateway,
  KitPagos,
  OrderReference,
  Payer,
  PaymentMethod,
} from "kit-pagos-colombia";

// `environment: "simulator"` es el valor por omisión: apunta al simulador local.
// Las credenciales son de mentira: el simulador no las valida contra nadie.
const sdk = new KitPagos({
  gateway: Gateway.WOMPI,
  credentials: {
    [Gateway.WOMPI]: {
      publicKey: "pub_test_demo",
      privateKey: "prv_test_demo",
      integritySecret: "test_integrity_kit_pagos_simulator",
    },
  },
});

async function primerPago() {
  const result = await sdk.createPayment({
    amount: new Amount("75000"),
    currency: new Currency("COP"),
    orderReference: new OrderReference("ORD-2026-0001"),
    payer: new Payer({ email: "cliente@ejemplo.com", fullName: "Jaime Pavlich" }),
    paymentMethod: PaymentMethod.card("tok_test_card_12345", { installments: 1 }),
  });

  if (result.outcome === "REDIRECT_REQUIRED") {
    console.log("Hay que redirigir al pagador:", result.redirect?.redirectUrl);
    return;
  }

  const id = result.transaction.gatewayTransactionId.value;
  console.log("Estado al crear:", result.transaction.getStatus());

  // En Wompi, el cobro con tarjeta nace PENDING: el desenlace se lee consultando.
  const consultada = await sdk.getPaymentStatus(id);
  console.log("Estado al consultar:", consultada.getStatus());
}

primerPago();
```

Ejecútelo:

```bash
npx ts-node pago.ts
# Estado al crear: PENDING
# Estado al consultar: APPROVED
```

**Ya cobró.** El monto `75000` no es un monto reservado, así que el simulador aprueba. La creación devuelve `PENDING` porque en Wompi el cobro con tarjeta nace pendiente y el desenlace se lee al consultar. Un comercio que tomara el estado de la creación como final dejaría pagos aprobados sin registrar.

### Diagrama 4: Ciclo mínimo de un cobro

```mermaid
sequenceDiagram
    participant C as Comercio
    participant S as SDK
    participant G as Pasarela o simulador
    C->>S: createPayment(Amount, Payer, PaymentMethod)
    S->>G: POST de creacion
    G-->>S: PENDING o REDIRECT_REQUIRED
    S-->>C: PaymentResult
    C->>S: getPaymentStatus(id)
    S->>G: GET de estado
    G-->>S: estado nativo
    S-->>C: Transaction normalizada (APPROVED o DECLINED)
```

---

## 5. Consultar el estado después

El id que devolvió el cobro sirve para consultarlo cuando el pagador no vuelve de la pasarela:

```typescript
async function consultar(id: string) {
  const transaction = await sdk.getPaymentStatus(id);
  console.log(transaction.getStatus(), transaction.isApproved());
}
```

---

## 6. Provocar un rechazo

Lo útil del simulador es que **el mismo código, cambiando el monto**, produce un desenlace distinto.

```typescript
const result = await sdk.createPayment({
  amount: new Amount("10100"),
  currency: new Currency("COP"),
  orderReference: new OrderReference("ORD-2026-0002"),
  payer: new Payer({ email: "cliente@ejemplo.com" }),
  paymentMethod: PaymentMethod.card("tok_test_card_12345", { installments: 1 }),
});

if (result.outcome === "TRANSACTION") {
  console.log("Estado:", result.transaction.getStatus());
  console.log("Motivo:", result.transaction.rejectionReason);
}
```

Salida esperada:

```text
Estado: DECLINED
Motivo: undefined
```

`10100` es el monto reservado del simulador para `DECLINED`. Nada más cambió. El motivo queda vacío porque Wompi no envía un código de rechazo estable, solo un mensaje; Mercado Pago, Kushki y Rapyd sí lo traen.

Si integrara con una pasarela real, el rechazo llegaría con una tarjeta de prueba, no con un monto. Los montos reservados son una convención del simulador; las tarjetas de rechazo son datos de prueba reales y funcionan en los dos lados.

---

## 7. Un PSE, que redirige

PSE siempre redirige: el pagador tiene que autorizar en el portal de su banco.

```typescript
const result = await sdk.createPayment({
  amount: new Amount("150000"),
  currency: new Currency("COP"),
  orderReference: new OrderReference("ORD-2026-0003"),
  payer: new Payer({
    email: "comprador@banco.com",
    fullName: "Jaime Pavlich",
    documentType: "CC",
    documentNumber: "1099888777",
  }),
  paymentMethod: PaymentMethod.pse({ bankCode: "1", payerKind: "NATURAL" }),
});

if (result.outcome === "REDIRECT_REQUIRED") {
  console.log("Abra esta URL en el navegador:", result.redirect?.redirectUrl);
  console.log("Guarde este id:", result.redirect?.gatewayTransactionId.value);
}
```

Abra la URL que imprime: es una página del propio simulador que avisa que la redirección es simulada y ofrece «Volver al comercio». No es la página de un banco real.

El banco `1` es el que aprueba en el sandbox de Wompi; `2` rechaza y `3` da error.

---

## 8. El mismo cobro por HTTP

Si prefiere no instalar el paquete, la API REST expone el SDK en `/v1/api`. Con el servidor local y el token de desarrollo:

```bash
curl -X POST http://localhost:3000/v1/api/payments \
  -H "Authorization: Bearer $API_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-kit-pagos-environment: simulator" \
  -d '{
    "gateway": "WOMPI",
    "amount": "75000",
    "currency": "COP",
    "orderReference": "ORD-2026-0001",
    "payer": { "email": "cliente@ejemplo.com", "fullName": "Jaime Pavlich" },
    "paymentMethod": { "type": "CARD", "token": "tok_test_card_12345", "installments": 1 }
  }'
```

La respuesta `201` trae `outcome: "TRANSACTION"`, la transacción normalizada y el `rawStatus` nativo. Si `API_AUTH_TOKEN` no está definido, el servidor arranca en modo abierto y la cabecera `Authorization` no es necesaria. El contrato completo está en [Referencia de la API REST](Referencia-API-REST).

---

## 9. Elegir el desenlace sin cabeceras

Un comercio que integra con el SDK no puede enviar cabeceras de escenario, así que el simulador también decide por los datos que el comercio sí controla. El orden de precedencia es: cabecera de escenario, marca en la credencial, dato de prueba de la pasarela, monto reservado y, por omisión, `APPROVED`.

### Tabla 9: Datos de prueba que deciden el desenlace

| Pasarela y método | Dato que decide | Desenlace |
|---|---|---|
| Wompi, tarjeta | Número tokenizado `4111 1111 1111 1111` | Nace `PENDING` y la primera consulta la resuelve `DECLINED` |
| Wompi, PSE | Banco `1`, `2` o `3` | `APPROVED`, `DECLINED` o `ERROR` |
| Mercado Pago, tarjeta | Nombre del titular en el token, por prefijo: `APRO`, `CONT`, `OTHE`, `CALL`, `FUND`, `SECU`, `EXPI`, `FORM` | Aprueba, queda en proceso o se rechaza con el código correspondiente |
| Kushki, PSE | Documento del pagador: `123456789`, `999999990`, `100000002` | Aprobada, pendiente o declinada |
| Kushki, tarjeta | Número tokenizado de la tabla de rechazo | `400` con el código y el motivo del banco |
| Rapyd y PSE de Mercado Pago | Ninguno: decide la página del banco o de la pasarela | Se usan los montos reservados |

### Tabla 10: Montos reservados más usados

| Monto (COP) | Escenario | Con el SDK |
|---|---|---|
| 10 100 | `DECLINED` | `DECLINED` en tarjetas de Wompi, Mercado Pago y Kushki |
| 10 101 | `PENDING` | `PENDING`, al crear o al consultar |
| 10 102 | `EXPIRED` | `VOIDED` en Wompi tarjeta; `EXPIRED` en Mercado Pago tarjeta |
| 10 409 | `DUPLICATE_PAYMENT` | El segundo cobro con la misma referencia recibe `INVALID_REQUEST` |
| 10 429 | `RATE_LIMIT` | `RATE_LIMIT_EXCEEDED` |
| 10 500, 10 502, 10 503 | Errores de servidor | `GATEWAY_SERVER_ERROR` |
| 10 504 | `TIMEOUT` | `GATEWAY_SERVER_ERROR` |
| 10 001 | `NETWORK_ERROR` | `CONNECTION_FAILED` |
| 10 002 | `FLAPPING` | `GATEWAY_SERVER_ERROR`; `createPayment()` no reintenta |
| 10 003 | `SLOW` | `GATEWAY_TIMEOUT` a los 30 s |
| 10 004, 10 005 | Cuerpo malformado | `MALFORMED_RESPONSE` |
| 10 600 | Consulta con `500` siempre | `MAX_RETRIES_EXCEEDED` |
| 10 602 | Consulta con dos `503` y luego éxito | Termina con la transacción |
| 10 604 | Consulta con `SLOW` siempre | `MAX_RETRIES_EXCEEDED` |

Los montos reservados están en pesos enteros porque el PSE de Mercado Pago no admite centavos. Un monto con centavos distintos de cero no es un monto reservado y se comporta de forma normal.

---

## 10. Los ejemplos incluidos

- `npm run simulate:wompi`: tarjeta en Wompi, con creación `PENDING` y consulta `APPROVED`.
- `npm run simulate:wompi-pse`: PSE con redirección al banco.
- `npm run simulate:mercadopago`: tarjeta en Mercado Pago, con estado nativo `processed`.
- `npm run simulate:mercadopago-pse`: PSE con los datos adicionales que exige Mercado Pago.
- `npm run simulate:rapyd`: tarjeta en Rapyd, con firma HMAC por petición.
- `npm run simulate:rapyd-pse`: PSE con creación previa del cliente.
- `npm run simulate:kushki`: tarjeta con desglose tributario.
- `npm run simulate:kushki-pse`: Transfer In de Kushki.
- `npm run simulate:pse-bancos`: las cuatro listas de bancos y su falta de interoperabilidad.
- `npm run simulate:interchangeability`: el mismo pago por las cuatro pasarelas, verificado por código.
- `npm run simulate:scenarios`: rechazos y errores solo con datos.
- `npm run demo`: demo interactiva con la petición y la respuesta reales.

---

## 11. Si algo falla

- **`CONNECTION_FAILED`:** el simulador no está corriendo; ejecute `cd simulator-api && npm run dev`.
- **El cobro sale `APPROVED` y se esperaba un rechazo:** el monto no es exactamente el reservado; use pesos enteros y el monto de la Tabla 10.
- **Error de tipos al compilar:** `sdk/dist` viejo; ejecute `cd sdk && npm run build`.
- **El PSE de Mercado Pago pide más datos:** es su contrato real; envíe nombre, apellido, teléfono, dirección e IP.
- **Un banco funciona en una pasarela y en otra no:** los códigos no son intercambiables; pida la lista con `getPseBanks()` por pasarela.

---

**Anterior:** [Instalación y Despliegue](Instalacion-y-Despliegue) | **Siguiente:** [Referencia de la API REST](Referencia-API-REST)
