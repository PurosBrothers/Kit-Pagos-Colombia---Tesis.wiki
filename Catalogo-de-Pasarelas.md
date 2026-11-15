# Catálogo de Pasarelas

Wompi, Mercado Pago, Kushki y Rapyd resuelven el mismo problema de negocio y no se parecen en nada. Esta página es la ficha de cada una: cómo autentica, cómo expresa el monto, cuántas llamadas necesita cada flujo, cómo firma y qué trampas tiene.

Casi todo lo que sigue está **medido contra los sandboxes reales**, no leído de la documentación oficial. Cuando las dos fuentes no coincidieron —y pasó varias veces— manda la medición.

**Por qué estas cuatro.** Wompi, Mercado Pago y Kushki son tres de las pasarelas más usadas en Colombia. La cuarta era PayU, pero PayU fue adquirida en 2025 y su futuro como producto independiente quedó incierto, así que se reemplazó por Rapyd, que opera en Colombia con tarjeta y PSE.

---

## 1. Comparación de un vistazo

### Tabla 33: Matriz comparativa de las cuatro pasarelas

| Criterio | Wompi | Mercado Pago | Kushki | Rapyd |
|---|---|---|---|---|
| Autenticación | `Bearer` con llave pública | `Bearer` con access token | Header propio: `Private-Merchant-Id` o `Public-Merchant-Id` | Firma HMAC por petición, con `salt`, `timestamp` y `access_key` |
| Formato del monto | `amount_in_cents`, entero en centavos | `total_amount` en texto en una orden, `transaction_amount` en un pago; pesos | Objeto con desglose de IVA | `amount`, pesos |
| Llamadas para cobrar con tarjeta | 2 (token de aceptación + cobro) | 3 (marca, tipo y orden), desde la 0.6.0 | 1 | 1, y devuelve redirección |
| Llamadas para PSE | 1 más sondeo | 1 | 2 (token e `init`) | 2 (cliente y pago) |
| Consulta de estado | 1 ruta | 2 rutas, se elige por el formato del id | Hasta 3 tanteos | 2 rutas, se elige por el prefijo del id |
| Lista de bancos PSE | Endpoint dedicado | Se filtra de `payment_methods` | Endpoint dedicado | Se filtra de `payment_methods/country` |
| Estado de éxito | `APPROVED` | `processed` en una orden, `approved` en un pago | `APPROVAL` | `CLO` más `paid: true` |
| Firma de webhook | SHA-256 con secreto embebido | HMAC-SHA256 hex sobre manifiesto | HMAC-SHA256 hex sobre cuerpo más id | HMAC-SHA256 en base64 sobre hex |
| Secreto del webhook | Distinto de la llave de API | Distinto | Distinto | El mismo que la llave de API |
| Firma en lo que el comercio envía | Sí, obligatoria | No | No | Sí, en cada petición |
| Contenido del webhook | El pago completo | Solo un identificador | El pago | El pago |

La fila más reveladora es la de llamadas: el mismo cobro con tarjeta cuesta entre una y tres peticiones según la pasarela, y con PSE ninguna de las cuatro coincide con otra.

### Diagrama 10: Llamadas necesarias para el mismo cobro

```mermaid
flowchart LR
    subgraph Tarjeta["Cobro con tarjeta"]
        W1["Wompi: 2 llamadas"]
        M1["Mercado Pago: 3 llamadas"]
        K1["Kushki: 1 llamada"]
        R1["Rapyd: 1 llamada y redireccion"]
    end
    subgraph PSE["Cobro con PSE"]
        W2["Wompi: 1 mas sondeo"]
        M2["Mercado Pago: 1 en Orders API"]
        K2["Kushki: 2, token e init"]
        R2["Rapyd: 2, cliente y pago"]
    end
```

---

## 2. Wompi

**Host de pruebas:** `https://sandbox.wompi.co/v1`

**Autenticación.** El SDK autentica todas sus llamadas a Wompi con la llave **pública** (`pub_test_*`) como `Authorization: Bearer`: la llave privada nunca viaja por la red. Wompi expone además dos secretos que no son llaves de API: el de eventos, que firma los webhooks, y el de integridad, que firma lo que el comercio envía. Son cuatro valores distintos en un mismo panel, y confundirlos produce errores que parecen de otra cosa.

**Monto.** `amount_in_cents`, entero en centavos. Es la única de las cuatro que pide unidad menor.

**Cobrar con tarjeta — 2 llamadas:**

1. `GET /merchants/{llave_pública}` para obtener el token de aceptación de términos y condiciones. Es de un solo uso: hay que pedir uno nuevo por transacción.
2. `POST /transactions` con el token de la tarjeta, el token de aceptación y la firma de integridad: `SHA256_hex(reference + amount_in_cents + currency + secreto_de_integridad)`. Sin esa firma la API responde `422 "Firma de integridad requerida no enviada"` y no crea nada.

**PSE — 1 llamada más un sondeo.** `POST /transactions` con el método PSE devuelve una transacción `PENDING` sin URL. La URL aparece después en `transaction.extra.async_payment_url`, así que hay que consultar hasta que llegue.

**La trampa más importante de Wompi:** en el sandbox, esa URL aparece en el mismo instante en que el pago se resuelve. No hay ventana en la que redirigir tenga sentido, porque cuando la URL existe el pago ya terminó. Contra ese sandbox, el flujo de PSE no se puede ejercitar de punta a punta.

**Bancos PSE.** `GET /pse/financial_institutions`. En sandbox la lista no son bancos: son tres entidades llamadas «Banco que aprueba», «Banco que declina» y «Banco que simula un error», con códigos `1`, `2` y `3`. El SDK las pasa tal cual, para que el comercio vea contra qué entorno apunta.

**Estado.** `GET /transactions/{id}`. Una sola ruta, el caso simple.

**Webhook.** Header `x-event-checksum`, con un SHA-256 sin llave que lleva el secreto dentro del texto: `SHA256_hex(concat(valores de signature.properties) + timestamp + secreto_de_eventos)`. Las propiedades las declara el propio webhook como rutas con puntos, así que el verificador las resuelve dinámicamente. Trae el pago completo, así que verificar la firma alcanza para conciliar.

**Alcance.** Wompi documenta nueve métodos de pago; el SDK implementa dos: tarjeta y PSE.

---

## 3. Mercado Pago

**Host de pruebas:** `https://api.mercadopago.com`

**Autenticación.** Un access token como `Authorization: Bearer`. Un `TEST-*` sirve para la Payments API, pero la Orders API pide el `APP_USR-*` de un vendedor de prueba. Es la única que además exige un header por operación: **`X-Idempotency-Key`**. Sin él la Payments API responde `400 "Header X-Idempotency-Key can't be null"` y la Orders API `400 "Missing HTTP header: X-Idempotency-Key."`. No es opcional: el SDK genera un UUID por petición.

**Monto.** En pesos enteros: `transaction_amount` en la Payments API y `total_amount` en la Orders API.

**Cobrar con tarjeta — 3 llamadas desde la 0.6.0.** Hasta la 0.5.0 era una, `POST /v1/payments`, la más directa de las cuatro. Con las credenciales del vendedor de prueba esa API responde `401 "Unauthorized use of live credentials"`, así que la 0.6.0 cobra la tarjeta por la Orders API. La orden exige la marca y el tipo de la tarjeta, y el SDK los consulta antes: `GET /v1/card_tokens/{token}` da los seis primeros dígitos y `GET /v1/payment_methods/search` la marca y el tipo.

**PSE — 1 llamada, pero a otra API.** PSE vive en la Orders API: `POST /v1/orders`, con un cuerpo más exigente. Pide tipo y número de documento, nombre y apellido, teléfono con indicativo separado, dirección, IP del pagador y una URL de retorno obligatoria.

**El bloqueo:** la Orders API responde `401` con credenciales `TEST-`. Las que sirven son las de «Pruebas > Credenciales de prueba» de una aplicación de Checkout API vía Orders, cuya cuenta es un vendedor de prueba; empiezan por `APP_USR-`. Con ellas la orden llega a «Banco Prueba PSE», el simulador de bancos de Mercado Pago.

**Estado — dos rutas, y hay que elegir.** Los pagos de la Payments API se consultan en `/v1/payments/{id}` con un id numérico; las órdenes en `/v1/orders/{id}` con un ULID prefijado `ORD`. El adaptador deduce la ruta del formato del identificador: consultar el recurso equivocado da un 404 que parece «el pago no existe».

**Bancos PSE.** No hay endpoint dedicado: se pide `GET /v1/payment_methods` y se filtra el método `pse`, de donde salen 47 entidades financieras. Bancolombia es `1007`, Davivienda `1051` y el banco de prueba del sandbox es `1013`.

**Webhook — el caso liviano.** Header `x-signature: "ts=<timestamp>,v1=<hash>"`, con `manifiesto = "id:<data.id en minúsculas>;request-id:<x-request-id>;ts:<timestamp>;"` y `v1 = HMAC_SHA256_hex(secreto, manifiesto)`. El cuerpo trae solo un identificador, sin estado ni monto. Es la única que obliga al patrón de dos pasos: verificar la firma y después consultar el estado. El SDK devuelve `PENDING` en ese caso.

---

## 4. Kushki

**Host de pruebas:** `https://api-uat.kushkipagos.com`

**Autenticación.** No usa `Authorization`. Usa headers propios y distintos según la llave: `Public-Merchant-Id` para las operaciones públicas y `Private-Merchant-Id` para las privadas. Cada ruta acepta una sola de las dos, así que el adaptador tiene que saber, ruta por ruta, cuál corresponde. Equivocarse da `401`.

**Monto.** Pide un objeto con el desglose de impuestos: subtotal gravado, subtotal exento, IVA y divisa. El SDK lo modela con `TaxBreakdown`, que por defecto declara el monto como exento y verifica que las partes sumen el total.

**Cobrar con tarjeta — 1 llamada.** `POST /card/v1/charges`, síncrona, con la llave privada y `fullResponse: true` para que la respuesta traiga el estado resuelto.

**PSE — 2 llamadas, y con llaves distintas:**

1. `POST /transfer/v1/tokens` con la llave pública: devuelve un token.
2. `POST /transfer/v1/init` con la llave privada: devuelve la URL del banco.

El monto va en los dos pasos, porque Kushki lo exige en ambos.

**Estado — hasta tres tanteos.** Kushki tiene una ruta de consulta por método y no publica ningún discriminador entre sus identificadores. El adaptador pregunta: intenta una ruta y, solo si Kushki responde que no conoce el identificador, pasa a la siguiente. El orden salió de medir.

### Tabla 34: Orden de tanteo de estado en Kushki

| Ruta | Con llave privada | Por qué en esa posición |
|---|---|---|
| `/transfer/v1/status/{id}` | `200` si lo conoce, `400 T001` si no | Primera: es la única que emite un «no existe» del que se puede encadenar |
| `/card-async/v1/status/{id}` | `400 CAS004 "No existe la transacción"` | Segunda: la ruta existe, pero es el flujo asíncrono de tarjeta, disponible solo en Chile |
| `/charges/{id}` | `403` para cualquier id | Última: responde igual que una ruta inventada, así que nunca discrimina |

**Bancos PSE.** `GET /transfer/v1/bankList` con la llave pública. Trae una entrada de encabezado con código `0` y texto de instrucción, que el SDK descarta porque no es un banco.

**Webhook.** `x-kushki-signature` más `x-kushki-id`, con `firma = HMAC_SHA256_hex(secreto, cuerpo_crudo + "." + x-kushki-id)`.

**Dos vocabularios de estado.** Con tarjeta dice `approval`, `declined`, `initialized`. Con transferencia dice `approvedTransaction`, `declinedTransaction`, `expiredTransaction`, `requestedToken`, `initializedTransaction`. Son tablas separadas, y los estados intermedios de transferencia no estaban en la tabla original del SDK, así que una transferencia en curso se reportaba como error.

**Alcance.** La documentación de datos de prueba de Kushki trae material de 3DS, OTP, efectivo, suscripciones y dispersión de fondos, todo fuera del alcance del proyecto.

---

## 5. Rapyd

**Host de pruebas:** `https://sandboxapi.rapyd.net/v1`

**Autenticación — la más laboriosa.** No hay un header fijo: cada petición se firma, y la firma depende del método HTTP, de la ruta, de un valor aleatorio, del reloj y del cuerpo:

```text
texto = método_en_minúsculas + ruta + salt + timestamp + access_key + secreto + cuerpo
firma = base64( HMAC_SHA256_hex( secreto, texto ) )
```

Van cuatro headers: `access_key`, `salt`, `timestamp` y `signature`. Tres detalles arruinan la firma si se pasan por alto: el digest se serializa a hexadecimal y ese texto es lo que se codifica en base64; el secreto entra dos veces, como llave y dentro del texto; y el cuerpo firmado tiene que ser exactamente la cadena que se envía.

**Monto.** `amount` en pesos. Es la razón de fondo por la que el monto en el SDK se guarda como texto: como la firma se calcula sobre el cuerpo serializado, `"19.90"` y `"19.9"` producen firmas distintas y solo una es válida.

**Cobrar con tarjeta — 1 llamada, y devuelve una redirección.** `POST /checkout` crea una página de pago alojada por Rapyd y devuelve su URL. El único camino directo que funciona exige el número de la tarjeta en la petición, lo que metería el servidor del comercio en el alcance de PCI DSS.

**PSE — 2 llamadas:**

1. `POST /customers` para crear el cliente con sus datos de identificación.
2. `POST /payments` con el método PSE y el id del cliente.

La URL del banco viene en la respuesta de creación, sin sondeo: se midió `status: "ACT"` y `next_action: "pending_confirmation"` con la URL ya presente.

**Estado — dos recursos.** Un id de checkout no se consulta en `/payments/{id}`: son recursos distintos. El adaptador elige según el prefijo del identificador.

**Bancos PSE.** `GET /payment_methods/country?country=CO`, del que se filtran los métodos PSE. Los códigos son cadenas descriptivas como `co_pse_bancolombia_bank`, no números; eran 47 en septiembre y 50 el 17 de octubre de 2026. El sandbox solo cobra con 9: con los otros el pago responde `400 ERROR_GET_GATEWAY`, y el catálogo no dice cuáles son.

**Estado de éxito — el más engañoso.** `CLO` significa «cerrado», no «pagado». Un checkout que se cerró sin pagar también queda en `CLO`. Traducirlo a `APPROVED` solo es correcto si la respuesta además trae `paid: true`, y el SDK verifica las dos cosas.

**Webhook.** Header `signature`, con la misma construcción en base64, y una particularidad: el texto firmado incluye la URL del webhook configurada en el panel de Rapyd, que no se puede derivar de la petición entrante. Por eso el SDK la recibe como configuración. Es la única que usa la misma llave para la API y para los webhooks.

---

## 6. Estados nativos y su traducción

### Tabla 35: Estados nativos por pasarela

| Pasarela | Éxito | Rechazo | Pendiente | Otros |
|---|---|---|---|---|
| Wompi | `APPROVED` | `DECLINED` | `PENDING` | `VOIDED`, `ERROR` |
| Mercado Pago (orden) | `processed` | `failed` | `action_required`, `processing` | `expired` |
| Mercado Pago (pago) | `approved` | `rejected` | `in_process` | `cancelled` |
| Kushki tarjeta | `APPROVAL` | `DECLINED` | `INITIALIZED` | — |
| Kushki transferencia | `approvedTransaction` | `declinedTransaction` | `initializedTransaction` | `expiredTransaction` |
| Rapyd | `CLO` con `paid: true` | `ERR` | `ACT` | `EXP` |

El SDK normaliza estos vocabularios a `APPROVED`, `DECLINED`, `PENDING`, `VOIDED`, `EXPIRED` y `ERROR`, y conserva el valor nativo en `rawStatus` para auditoría.

---

## 7. Qué se lleva uno de todo esto

1. **La diferencia no está en los detalles, está en la forma del flujo.** No es que una pasarela llame `amount` a lo que otra llama `amount_in_cents`: es que cobrar con tarjeta cuesta una llamada en Kushki, dos en Wompi, tres en Mercado Pago y en Rapyd devuelve una redirección. Un diccionario de nombres de campo no alcanza para unificarlas.
2. **La documentación oficial no alcanza.** Cada trampa de esta página se descubrió ejecutando código contra el sandbox, y varias contradicen lo que estaba escrito.
3. **Los sandboxes tampoco alcanzan.** El de Wompi no tiene página de banco en PSE; el de Mercado Pago deja de entregar la URL sin causa conocida; el de Kushki no registra los cobros síncronos; el de Rapyd solo cobra con 9 de sus 50 bancos. De ahí sale el segundo componente del proyecto.

---

**Anterior:** [Tokenización en el Navegador](Tokenizacion-en-el-Navegador) | **Siguiente:** [Arquitectura del Sistema](Arquitectura-del-Sistema)
