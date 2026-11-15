# Tokenización en el Navegador

Los datos de la tarjeta —número, CVC y vencimiento— **no deben llegar al servidor del comercio**: si llegan, ese servidor entra en el alcance de PCI DSS aunque los reenvíe de inmediato. Por eso el SDK de servidor no los acepta y la tarjeta se tokeniza en el navegador.

El paquete exporta un punto de entrada independiente para el frontend, `kit-pagos-colombia/browser`, sin dependencias de Node.js. Tokeniza con Wompi, Mercado Pago y Kushki. Rapyd no ofrece tokenización inline.

---

## 1. El modelo

### Diagrama 9: Recorrido de la tarjeta hasta el cobro

```mermaid
sequenceDiagram
    participant P as Pagador
    participant N as Navegador (pagina del comercio)
    participant G as Pasarela
    participant B as Backend del comercio
    P->>N: Escribe numero, CVC y vencimiento
    N->>G: KitPagosBrowser.tokenizeCard()
    G-->>N: Token opaco
    N->>B: Envia el token, nunca el numero
    B->>G: createPayment con PaymentMethod.card(token)
    G-->>B: Transaction normalizada
```

El número viaja solo entre el navegador del pagador y los servidores de la pasarela. El backend recibe un token opaco.

El módulo se instala con el mismo paquete; no hay un paquete aparte para el navegador:

```bash
npm install kit-pagos-colombia@0.7.0-rc.2
```

```typescript
import { KitPagosBrowser, Gateway } from "kit-pagos-colombia/browser";

const datosFormulario = {
  number: "4242424242424242",
  cvc: "123",
  expMonth: "12",
  expYear: "2030",
  cardHolder: "Juan Perez",
  docType: "CC",
  docNumber: "19119119100",
};

const resultado = await KitPagosBrowser.tokenizeCard({
  gateway: Gateway.WOMPI,
  publicKey: "pub_test_1234567890",
  environment: "sandbox",
  card: datosFormulario,
  timeoutMs: 15_000,
});

console.log(resultado.token, resultado.lastFour, resultado.brand);
```

El token resultante se envía al backend y se consume con `PaymentMethod.card(result.token, { installments })`.

---

## 2. Qué ofrece cada pasarela

### Tabla 30: Tokenización disponible por pasarela

| Pasarela | Mecanismo | Entrada | Salida | Soporte en `KitPagosBrowser` |
|---|---|---|---|---|
| Wompi | REST directo a `POST /v1/tokens/cards` con `Authorization: Bearer <llave pública>` | `number`, `cvc`, `exp_month`, `exp_year`, `card_holder` | `{ data: { id: "tok_staging_…" } }` | Sí |
| Mercado Pago | REST directo a `POST /v1/card_tokens?public_key=…` con CORS abierto | `number`, `cvc`, `expMonth`, `expYear`, `cardHolder`, `docType`, `docNumber` | `token.id`, cadena opaca de un solo uso | Sí |
| Kushki | REST directo a `POST /card/v1/tokens` con `Public-Merchant-Id` y el monto | Datos de tarjeta, `totalAmount` y `currency` | `{ token }`, atado al monto | Sí, desde la 0.6.0-rc.4 |
| Rapyd | Hosted Checkout Page; no hay tokenización inline sin certificación PCI Level 1 | No aplica | Una URL de redirección, no un token | No, lanza `UNSUPPORTED_OPERATION` |

### 2.1. Wompi

Es el caso más simple: la tokenización es una llamada REST estándar que cualquier cliente HTTP puede hacer, sin librería propietaria. El widget HTML es una alternativa con formulario visual, pero la tokenización pura no lo necesita.

`WompiTokenizer` usa la **tokenización simple**, que envía la tarjeta en el cuerpo JSON sobre HTTPS. La documentación oficial recomienda por defecto cifrar la información de la tarjeta, con la variante simple como alternativa para los casos que no soportan cifrado. La variante cifrada exige una llamada previa para obtener la llave de cifrado y generar un JWE; se descartó por las razones registradas en el punto 81 del registro de arquitectura.

**Evidencia:** medida contra el sandbox el 27 de septiembre de 2026. Un `POST /v1/tokens/cards` con la clave pública devolvió un token `tok_staging_…` que se usó en un cobro exitoso de 5 000 COP.

### 2.2. Mercado Pago

Admite tokenización directa por REST con la clave pública enviada como parámetro de consulta. Aunque la documentación destaca Bricks y Core Methods, la API de `/v1/card_tokens` tiene soporte CORS completo, lo que permite tokenizar sin descargar scripts de terceros.

La API emite el token aunque se omita la identificación. Que el SDK exija `docType` y `docNumber` antes de la llamada es una decisión propia, no un requisito de la pasarela: un cobro con documento y otro sin él fueron rechazados por antifraude por igual.

**Evidencia:** medida contra el sandbox el 27 de septiembre de 2026, CORS medido el 30 de septiembre y validación de contrato el 4 de octubre.

### 2.3. Kushki

Kushki ofrece Hosted Fields, donde los campos de tarjeta viven en iframes alojados por la pasarela y el número nunca entra al DOM del comercio. Ese modelo reduce el alcance de PCI al mínimo, pero exige gestionar el ciclo de vida asíncrono de los iframes.

Medido el 17 de octubre de 2026, Kushki **también tokeniza por REST** desde el navegador: `POST /card/v1/tokens` con el merchant id público en `Public-Merchant-Id` acepta llamadas de otro origen y responde `201 { token }`. Pide el monto y la moneda del cobro y ata el token a ese monto: cobrarlo por otro responde `400 K220`.

Por eso `KushkiTokenizer` es una implementación real y no un stub, y usa la ruta REST, no los Hosted Fields.

### 2.4. Rapyd

No existe librería de navegador para tokenización de tarjeta. Su modelo es Hosted Checkout: el comercio crea un checkout por API de servidor y redirige al usuario a la URL que recibe. Por eso `cardToken` es opcional en el contrato del SDK: para Rapyd ese paso no existe.

Intentar envolver Rapyd en la misma abstracción implicaría exponer una operación diferente bajo la misma firma, lo que violaría el principio de que el puerto exprese el mínimo común denominador real.

**Evidencia:** medida el 27 de septiembre de 2026. Un intento de tokenización servidor a servidor con el número respondió `ERROR_CARD_NOT_AUTHENTICATED` en el sandbox.

---

## 3. El mínimo común denominador real

La operación «convertir datos de tarjeta en un token» no es universal en las cuatro pasarelas. Rapyd la excluye por diseño; las otras tres la ofrecen por REST. El mínimo común denominador real en el navegador es **iniciar el flujo de pago con tarjeta**, que en tres pasarelas produce un token y en una produce una URL de redirección.

Es el mismo asimétrico que ya existe en el servidor con `PaymentResult`: en lugar de asumir que el resultado es siempre una transacción, el tipo discrimina entre `TRANSACTION` y `REDIRECT_REQUIRED`.

---

## 4. Implicaciones de PCI DSS

Envolver las librerías de las pasarelas no amplía el alcance de PCI siempre que se cumplan dos condiciones.

### Tabla 31: Condiciones para no ampliar el alcance de PCI

| Condición | Qué significa |
|---|---|
| El SDK de navegador nunca toca el número de tarjeta | El SDK coordina la llamada; es la pasarela quien procesa los datos. No almacena ni transmite PANs |
| El SDK no expone una ruta para enviar el número al servidor del comercio | Si publicara esa función, el servidor entraría en el alcance aunque no almacenara nada |

Mientras el SDK actúe como coordinador de las librerías de las pasarelas, el alcance de PCI del comercio no cambia respecto a usar las librerías directamente. La excepción es Rapyd: la tokenización inline exigiría certificación PCI Level 1 independientemente del SDK.

**Las dos condiciones cuidan al SDK, no a la página.** Con `KitPagosBrowser` el formulario es del comercio. Un script malicioso que corra en esa página puede leer la tarjeta antes de que se tokenice, y por eso el alcance es **SAQ A-EP** y no SAQ A.

### 4.1. La defensa: Content-Security-Policy

Lo que limita ese riesgo es una cabecera `Content-Security-Policy` que manda el servidor del comercio, con `connect-src` limitado a su API y al host de tokenización de cada pasarela:

- Wompi: `sandbox.wompi.co` o `production.wompi.co`.
- Mercado Pago: `api.mercadopago.com`.
- Kushki: `api-uat.kushkipagos.com` o `api.kushkipagos.com`.

Medido el 19 de octubre de 2026 en Chrome 148 con la 0.6.0 desde jsDelivr: con esa política, las tres tokenizaron y un envío a otro dominio quedó bloqueado.

Si el módulo se carga con integridad desde un import map, la CSP debe llevar el hash de ese import map. Sin él, el navegador bloquea el mapa y carga el módulo sin verificar su integridad, sin ningún error en la página.

Los prototipos del proyecto no mandan esa cabecera: es un límite declarado, porque son demostraciones y no plantillas para producción.

---

## 5. Decisiones de arquitectura del módulo

El SDK de servidor es Node.js en CommonJS; el navegador necesita ESM y un bundle sin dependencias de Node. El `package.json` no tenía campo `exports`, lo que impedía exponer un punto de entrada adicional sin reestructurar el build.

### Tabla 32: Opciones evaluadas para el módulo de navegador

| Opción | Ventajas | Desventajas |
|---|---|---|
| Subpaquete en el mismo repositorio exportado como `kit-pagos-colombia/browser` | Comparte tipos de dominio sin duplicar | Requiere `exports`, un segundo `tsconfig` y un bundler para navegador |
| Paquete separado `kit-pagos-colombia-browser` | Build independiente | Duplica tipos o crea dependencia entre paquetes |
| Solo guías y helpers de inicialización | Cero complejidad de build | No unifica la experiencia |

Se eligió la primera opción, empaquetada como ESM independiente con `esbuild`, y se incrementó la versión menor a `0.2.0` para reflejar el campo `exports`.

**Alcance implementado:**

1. `WompiTokenizer`: REST directo contra `POST /v1/tokens/cards` con la clave pública Bearer. Sin librerías propietarias. Soporta `sandbox`, `production` y `simulator`.
2. `MercadoPagoTokenizer`: REST directo contra `POST /v1/card_tokens` con `fetch` nativo. Exige `docType` y `docNumber` antes de la petición, con `INVALID_REQUEST` si faltan.
3. `KushkiTokenizer`: REST directo contra `POST /card/v1/tokens` con `Public-Merchant-Id` y el monto del cobro.
4. `KitPagosBrowser`: fachada que expone `tokenizeCard()` con la misma semántica y devuelve un `CardTokenResult` con `{ token, gateway, lastFour, brand }`.
5. Rapyd no se provee: la fachada rechaza `Gateway.RAPYD` con `UNSUPPORTED_OPERATION` sin abrir conexiones.

---

## 6. Límites del módulo

- **El token no es portable.** Se emite contra la pasarela que va a cobrar, así que cambiar de pasarela cambia también la tokenización.
- **Kushki ata el token al monto.** Cobre exactamente el monto con el que tokenizó.
- **Rapyd no tokeniza.** Cree el pago con tarjeta y sin token, y siga la redirección.
- **El módulo no protege la página.** Una CSP bien configurada es responsabilidad del comercio.
- **No decide el monto ni valida el catálogo.** Eso es del servidor.
- **Fuera del navegador** requiere Node 20.19 o superior: en Node 20.18 falla con `SyntaxError`.

---

**Anterior:** [Uso del SDK](Uso-del-SDK) | **Siguiente:** [Catálogo de Pasarelas](Catalogo-de-Pasarelas)
