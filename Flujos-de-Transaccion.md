# Flujos de Transacción

Esta página describe el recorrido completo de un cobro: desde que el comercio llama a `createPayment()` hasta que el dinero se concilia. El punto central es que **el mismo flujo de negocio no produce el mismo número de llamadas ni el mismo orden en cada pasarela**, y que la redirección no desaparece.

---

## 1. Los dos flujos

### Tabla 49: Llamadas y redirección por pasarela y método

| Pasarela | Tarjeta | Redirección con tarjeta | PSE | Redirección con PSE |
|---|---|---|---|---|
| Wompi | 2 llamadas: token de aceptación y transacción | Solo si hay 3DS | 1 llamada más sondeo de la URL | Sí, siempre |
| Mercado Pago | 3 llamadas: marca, tipo y orden | No | 1 llamada a la Orders API | Sí, siempre |
| Kushki | 1 llamada síncrona | Solo si hay 3DS u OTP | 2 llamadas: token e `init` | Sí, siempre |
| Rapyd | 1 llamada al checkout alojado | Sí, siempre | 2 llamadas: cliente y pago | Sí, siempre |

El comercio escribe una sola vez la creación, la consulta y la validación del webhook. Lo que cambia es la configuración y, en algunos casos, la cantidad de datos del pagador.

---

## 2. Flujo con tarjeta

### Diagrama 13: Cobro con tarjeta de punta a punta

```mermaid
sequenceDiagram
    participant P as Pagador
    participant N as Navegador
    participant B as Backend del comercio
    participant S as SDK
    participant G as Pasarela

    P->>N: Escribe la tarjeta
    N->>G: tokenizeCard()
    G-->>N: Token opaco
    N->>B: Token y datos del pedido
    B->>B: Calcula el monto con su catalogo
    B->>S: createPayment(Amount, Payer, card(token))
    S->>G: Llamada o llamadas nativas
    G-->>S: Estado nativo
    S-->>B: PaymentResult
    alt outcome TRANSACTION
        B->>B: Registra la transaccion
    else outcome REDIRECT_REQUIRED
        B-->>P: Redirige a 3DS, OTP o pagina alojada
        P->>G: Autoriza
        G-->>B: Webhook o vuelta del pagador
    end
    B->>S: getPaymentStatus(id)
    S->>G: Consulta nativa
    G-->>S: Estado nativo
    S-->>B: Transaction normalizada
```

**El desenlace de un cobro con tarjeta nunca está garantizado en la respuesta de creación.** En Wompi, el cobro nace `PENDING` y se resuelve al consultar. En Rapyd, la creación devuelve una redirección y el pago nace cuando el pagador visita la página. En Kushki, el estado viene resuelto en la respuesta, pero un rechazo llega como `400` con el código del banco. En Mercado Pago, la orden nace resuelta y la consulta devuelve lo mismo.

---

## 3. Flujo con PSE

### Diagrama 14: Cobro con PSE de punta a punta

```mermaid
sequenceDiagram
    participant P as Pagador
    participant B as Backend del comercio
    participant S as SDK
    participant G as Pasarela
    participant BANCO as Portal del banco

    B->>S: getPseBanks()
    S->>G: Lista de bancos
    G-->>S: Bancos con su codigo
    S-->>B: Lista de la pasarela
    P->>B: Elige su banco
    B->>S: createPayment(pse(bankCode, payerKind))
    S->>G: Llamada o llamadas nativas
    G-->>S: Redireccion pendiente o transaccion
    S-->>B: PaymentResult
    B-->>P: Redirige a la URL del banco
    P->>BANCO: Autoriza la transferencia
    BANCO-->>B: Vuelta por la URL de retorno
    B->>S: getPaymentStatus(id)
    S->>G: Consulta nativa
    G-->>S: Estado nativo
    S-->>B: Transaction normalizada
```

**Los códigos de banco no son intercambiables.** El `code` que devuelve `getPseBanks()` solo vale en la pasarela que lo dio. El `achCode` es el código de compensación de ACH Colombia, que sí sirve en las cuatro, y `PseBankCode` lo traduce para Rapyd.

**Un PSE también puede volver como `TRANSACTION`.** Ocurre cuando el pago ya tiene desenlace al crearlo: en el sandbox de Wompi la URL del banco llega en la misma consulta que el estado, y Mercado Pago responde `402` cuando la orden se crea con el pago fallido. Hay que tratar siempre las dos ramas.

---

## 4. Estados de Wompi

### Tabla 50: Transiciones de Wompi

| Desde | Hacia | Cuándo |
|---|---|---|
| Inicio | `PENDING` | `POST` con tarjeta o PSE |
| `PENDING` | `APPROVED` | Consulta de tarjeta aprobada |
| `PENDING` | `DECLINED` | Consulta de la tarjeta `4111` |
| `PENDING` | `DECLINED` | Primera consulta de PSE con banco `2` o rechazo, publica la URL |
| `PENDING` | `ERROR` | Primera consulta de PSE con banco `3` |
| `PENDING` | `PENDING` | Primera consulta de PSE con banco `1`, publica la URL |
| `PENDING` | `APPROVED` | Segunda consulta de PSE con banco `1` |
| Inicio | `DECLINED` | `POST` con tarjeta y escenario de rechazo |
| Inicio | `VOIDED` | `POST` con escenario `EXPIRED` |

El PSE aprobado necesita dos consultas y la tarjeta solo una. Lo medido es que el aprobado también publica la URL y resuelve en la misma consulta; separarlos es una decisión del simulador que deja una ventana para ejercitar la redirección.

**Consecuencia para el comercio:** un SDK que se detiene en cuanto ve la URL, sin mirar el estado, entrega una redirección hacia un pago ya rechazado. Desde la 0.4.0 solo se trata como redirección un `PENDING` con URL.

---

## 5. Estados de Rapyd

### Tabla 51: Transiciones de Rapyd

| Recurso | Desde | Hacia | Cuándo |
|---|---|---|---|
| Checkout | Inicio | `NEW` | `POST /checkout` con el pago en `null` |
| Checkout | `NEW` | `DON` | Visita a la página; nace el pago en `CLO` |
| Checkout | `NEW` | `DON` | Visita con rechazo registrado; nace el pago en `ERR` |
| Pago | Inicio | `ACT` | `POST /payments` con PSE y `pending_confirmation` |
| Pago | Inicio | `CLO` | `POST /payments` con tarjeta |
| Pago | Inicio | `ERR` | `POST /payments` con rechazo |
| Pago | Inicio | `EXP` | `POST /payments` con `EXPIRED` |
| Pago | `ACT` | `CLO` | Consulta tras completar el pago |

Que el movimiento del checkout lo dispense la visita y no la consulta evita un defecto importante: un comercio que consultara dos veces vería aparecer un pago que nadie hizo.

`CLO` significa «cerrado», no «pagado». El SDK solo lo traduce a `APPROVED` si la respuesta además trae `paid: true`.

---

## 6. Estados de Mercado Pago

### Tabla 52: Transiciones de Mercado Pago

| Recurso | Desde | Hacia | Cuándo |
|---|---|---|---|
| Orden PSE | Inicio | `action_required` | `POST /orders` |
| Orden PSE | Inicio | `failed` | `POST /orders` con rechazo (`402`) |
| Orden PSE | `action_required` | `processed` | Consulta tras autorizar |
| Orden PSE | `action_required` | `expired` | Consulta con expiración registrada |
| Orden tarjeta | Inicio | `processed` | `POST /orders` con tarjeta aprobada (`201`) |
| Orden tarjeta | Inicio | `processing` | `POST /orders` con `CONT` o pendiente (`201`) |
| Orden tarjeta | Inicio | `failed` | `POST /orders` con rechazo (`402`) |
| Orden tarjeta | Inicio | `expired` | `POST /orders` con `EXPIRED` (`201`) |

Una orden rechazada nace en `failed` y no se mueve. Una orden de tarjeta nace resuelta y ninguna consulta la cambia. `processing` no tiene salida medida: lo que lo saca de ahí es la revisión de Mercado Pago, y afirmar una transición hacia `approved` sería inventar un desenlace sin fuente.

### Diagrama 15: Webhook de Mercado Pago en dos pasos

```mermaid
sequenceDiagram
    participant MP as Mercado Pago
    participant B as Backend del comercio
    participant S as SDK
    MP->>B: Notificacion con data.id y firma
    B->>S: validateWebhook(cuerpo crudo, cabeceras)
    S-->>B: WebhookEvent con newStatus PENDING
    Note over S,B: La firma no cubre el cuerpo, asi que el estado no se confia
    B->>S: getPaymentStatus(data.id)
    S->>MP: Consulta nativa
    MP-->>S: Estado real
    S-->>B: Transaction normalizada
```

Mercado Pago es la única que obliga a este patrón: su webhook trae solo un identificador, sin estado ni monto.

---

## 7. Estados de Kushki

### Tabla 53: Transiciones de Kushki

| Recurso | Desde | Hacia | Cuándo |
|---|---|---|---|
| Tarjeta | Inicio | `APPROVAL` | `POST /card/v1/charges` |
| Tarjeta | Inicio | `DECLINED` | Cobro con rechazo o con `EXPIRED` |
| Tarjeta | Inicio | `INITIALIZED` | Cobro con pendiente |
| Transferencia | Inicio | `requestedToken` | `POST /transfer/v1/tokens` |
| Transferencia | `requestedToken` | `initializedTransaction` | `POST /transfer/v1/init` |
| Transferencia | `initializedTransaction` | `approvedTransaction` | Consulta |
| Transferencia | `initializedTransaction` | `declinedTransaction` | Consulta con rechazo registrado |

Kushki responde `200` —o `201` al crear— incluso cuando el cobro está declinado: la decisión vive en el cuerpo, en `details.transactionStatus`. Un adaptador que decidiera mirando `response.ok` reportaría todos los rechazos como aprobados.

`initializedTransaction` es el estado real entre el `init` y la primera consulta: la respuesta medida del `init` no trae campo de estado, así que ese estado no se ve por la API.

---

## 8. Reglas de conciliación

### Tabla 54: Reglas que el comercio debe cumplir en los cuatro flujos

| Regla | Por qué |
|---|---|
| Tratar siempre las dos ramas de `PaymentResult` | Un PSE puede volver como transacción y un cobro con tarjeta puede exigir redirección |
| Guardar el `gatewayTransactionId` antes de redirigir | Es el único dato con el que se consulta si el pagador no vuelve |
| Consultar el estado después de la redirección | La vuelta del pagador no prueba que el pago se haya resuelto |
| Comparar monto, divisa y referencia antes de despachar | El SDK cobra lo que se le pide y no conoce el catálogo del comercio |
| No reintentar `createPayment()` | Un timeout no prueba que la pasarela no haya creado el cobro |
| Verificar la firma antes de confiar en el evento | Un webhook sin firma válida es solo una petición HTTP |
| Reserializar nunca el cuerpo del webhook | Las firmas de Kushki y Rapyd se calculan sobre los bytes exactos |
| Sincronizar el reloj del servidor | La ventana anti-replay depende de él |

---

## 9. Lo que el SDK absorbe y lo que no

**Absorbe:** la forma de pedir el pago, la de leer el resultado, la cantidad de llamadas internas, la autenticación de cada pasarela, el formato del monto, la firma de las peticiones y la traducción de estados.

**No absorbe:** la cantidad de datos que hay que reunir antes de cobrar, la redirección, la tokenización de la tarjeta, el monto del pedido, la decisión de conciliar ni la protección de la página de pago.

Un comercio que migra de Wompi a Mercado Pago no reescribe su integración, pero sí tiene que empezar a recolectar la dirección del pagador. Esa es la diferencia entre unificar la interfaz y unificar el negocio.

---

**Anterior:** [Registro de Arquitectura](Registro-de-Arquitectura) | **Siguiente:** [Artefactos de Ingeniería](Artefactos-de-Ingenieria)
