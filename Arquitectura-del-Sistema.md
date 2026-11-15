# Arquitectura del Sistema

Kit Pagos Colombia se entrega como tres componentes que no conviven por casualidad: el SDK no se puede ejercitar sin un servidor al que llamar, y ni el SDK ni el simulador se pueden ejercitar sin saber qué tarjeta, qué banco y qué documento usar en cada pasarela.

La arquitectura del SDK sigue el estilo **hexagonal (puertos y adaptadores)**: el dominio no conoce HTTP ni pasarelas, y cada pasarela es un adaptador. La API de Simulación es un contenedor aparte, construido con Fastify, que imita a las cuatro pasarelas y expone además el SDK por REST.

---

## 1. Vista C4 de contenedores

### Diagrama 11: Contenedores y sus relaciones

```mermaid
flowchart TD
    Comercio["Aplicacion del comercio"]
    SDK["Contenedor 1: SDK kit-pagos-colombia"]
    SIM["Contenedor 2: API de Simulacion (Fastify)"]
    DATA["Contenedor 3: Documentacion de datos de prueba"]
    GW["Pasarelas reales: Wompi, Mercado Pago, Kushki, Rapyd"]
    NPM["Registro npm"]

    Comercio -->|"importa el paquete"| SDK
    Comercio -->|"HTTP /v1/api"| SIM
    SDK -->|"HTTP nativo por adaptador"| GW
    SDK -->|"HTTP en ambiente simulator"| SIM
    SIM -->|"reutiliza la fachada del SDK"| SDK
    NPM -->|"distribuye"| SDK
    DATA -.->|"tarjetas, bancos y documentos"| Comercio
```

### Tabla 36: Contenedores entregables

| Contenedor | Tecnología | Responsabilidad | Se entrega |
|---|---|---|---|
| SDK `kit-pagos-colombia` | TypeScript, CommonJS, una dependencia de producción (`big.js`) | Unificar cobro, consulta, bancos PSE y webhooks de las cuatro pasarelas | Componente 1 |
| API de Simulación | TypeScript, Fastify, Node 20 | Imitar las cuatro pasarelas y exponer el SDK por REST | Componente 2 |
| Documentación de datos de prueba | Markdown | Tarjetas, bancos, documentos y escenarios medidos por pasarela | Componente 3 |
| Ejemplos | Paquete npm independiente | Consumir el SDK como lo haría un comercio | Soporte |
| Documentación | Markdown y LaTeX | Memoria, anexos y documentación operativa | Soporte |

---

## 2. Arquitectura hexagonal del SDK

### Diagrama 12: Regla de dependencia entre capas

```mermaid
flowchart TD
    subgraph Infra["Infraestructura"]
        F["KitPagos (fachada)"]
        C["SDKConfigurator"]
        FA["GatewayFactory"]
        A["Adaptadores por pasarela"]
    end
    subgraph App["Aplicacion"]
        P["PaymentGatewayPort"]
        N["ResponseNormalizer"]
        R["RetryHandler"]
        E["ErrorHandler"]
    end
    subgraph Dom["Dominio"]
        T["Transaction"]
        V["Value Objects y enums"]
        W["WebhookVerifier"]
    end

    F --> P
    F --> FA
    FA --> A
    A --> P
    A --> N
    N --> T
    N --> V
    F --> R
    F --> E
    W --> V
    A -.->|"implementa"| P
```

La regla es de una sola dirección: infraestructura depende de aplicación, y aplicación depende de dominio. El dominio no importa nada de las otras dos capas.

### Tabla 37: Capas y responsabilidades

| Capa | Qué contiene | Qué no puede hacer |
|---|---|---|
| Dominio | `Transaction`, objetos de valor, enums, errores tipados, verificadores de webhook | Conocer HTTP, pasarelas o JSON nativo |
| Aplicación | Puerto `PaymentGatewayPort`, normalizadores, reintentos, manejo de errores | Conocer detalles de transporte |
| Infraestructura | Fachada, configuración, factoría y adaptadores por pasarela | Decidir reglas de negocio |

---

## 3. Componentes del SDK

### Tabla 38: Componentes del SDK y su responsabilidad

| Componente | Patrón | Responsabilidad |
|---|---|---|
| `KitPagos` | GoF Facade | Punto de entrada único; expone `createPayment`, `getPaymentStatus`, `getPseBanks` y `validateWebhook` |
| `SDKConfigurator` | Configuración | Pasarela activa, credenciales, ambiente y parámetros de reintento |
| `GatewayFactory` | GoF Factory | Recibe el enum `Gateway` y devuelve el adaptador correspondiente |
| `PaymentGatewayPort` | Puerto hexagonal | Contrato de cuatro operaciones sin conocimiento de proveedor |
| `WompiAdapter` | GoF Adapter | Traduce el puerto a las convenciones de Wompi; usa la llave pública como Bearer |
| `RapydAdapter` | GoF Adapter | Firma HMAC cada petición y usa checkout alojado para tarjeta |
| `MercadoPagoAdapter` | GoF Adapter | Dos APIs y dos rutas de estado; deduce la ruta por el formato del id |
| `KushkiAdapter` | GoF Adapter | Headers por llave, desglose tributario y tanteo de rutas de estado |
| `ResponseNormalizer` | Despachador | Convierte la respuesta nativa en `Transaction`, conservando `rawStatus` |
| `WebhookVerifier` | Despachador | Verifica la firma y devuelve un `WebhookEvent` normalizado |
| `Transaction` | Entidad | Única entidad con identidad propia; expone estado, montos y motivo de rechazo |
| `ReturnUrlConfig` | Objeto de valor | Resuelve la URL de retorno según el estado |
| `RetryHandler` | Servicio | Retroceso exponencial con jitter para consultas y listas |
| `ErrorHandler` | Servicio | Clasifica y sanea errores; borra credenciales del mensaje y del cuerpo |

El SDK no usa ningún framework: no administra rutas, no levanta un servidor y no tiene ciclo de vida propio. Cada dependencia que arrastra es una dependencia que le impone al comercio, y por eso solo tiene una de producción.

---

## 4. Componentes de la API de Simulación

### Tabla 39: Componentes de la API de Simulación

| Componente | Archivo | Responsabilidad |
|---|---|---|
| Servidor y aplicación | `server.ts`, `app.ts` | `buildApp()` construye Fastify sin abrir puerto; solo `server.ts` llama a `listen()` |
| Routers por pasarela | `src/routes/*.ts` | 33 rutas que replican la forma nativa de cada pasarela |
| Capa REST | `src/kit-pagos-api/` | Plugin montado en `/v1/api`; traduce HTTP a llamadas de la fachada |
| Motor de escenarios | `src/scenarios/` | Precedencia, montos reservados, marcas de credencial y fallas técnicas |
| Factorías de mock | `src/gateways/<pasarela>/` | Construyen respuestas con la forma nativa; no guardan ni mueven estados |
| Máquinas de estado | `src/state/` | Transiciones declarativas por pasarela; el motor no persiste |
| Almacenes | `src/store/` | Estado en memoria, efímero a propósito, con `resetSimulatorState()` |
| Webhooks salientes | `src/webhooks/` | Generación de cuerpo y firma, envío y emisión automática opcional |
| Autenticación | `src/auth/` | Resolución híbrida de credenciales y hook de token Bearer |
| OpenAPI | `src/kit-pagos-api/openapi/` | OpenAPI 3.0.3 y Swagger UI en `/docs` |

**`app.ts` está separado de `server.ts` a propósito.** Así las suites de prueba usan `app.inject()` sobre la misma aplicación que corre en producción, sin abrir un socket: no se quedan colgadas esperando la red ni chocan por el puerto ocupado.

**Las factorías solo construyen.** No guardan, no mueven estados y no leen cabeceras. Que una respuesta exista en el almacén es responsabilidad de la ruta, y que un cobro pase de un estado a otro es responsabilidad de la tabla de transiciones. Antes, las reglas del flujo de Wompi estaban en tres sitios y dos de ellos ya discrepaban.

---

## 5. Decisiones arquitectónicas relevantes

### Tabla 40: Decisiones DA-01 a DA-04

| ID | Decisión | Alternativa | Justificación | Consecuencia |
|---|---|---|---|---|
| DA-01 | Arquitectura hexagonal con comunicación exclusiva por `PaymentGatewayPort` | Capas tradicionales con acoplamiento directo | Garantiza núcleo independiente del proveedor y simulador intercambiable sin tocar el núcleo | Más archivos y mayor complejidad inicial; extensibilidad verificable con métricas CK |
| DA-02 | Fastify en lugar de Express para la API de Simulación | Express.js | OpenAPI 3.0 con `@fastify/swagger`, arquitectura de plugins y rendimiento | Curva de aprendizaje; la cobertura OpenAPI de `/v1/sim` sigue pendiente |
| DA-03 | Disparo manual de webhooks, con emisión automática opcional | Worker de despacho automático | Los prototipos corren sin URL pública; el destino lo fija el servidor | Por omisión el flujo no es automático; `SIMULATOR_WEBHOOK_AUTO` y destino lo habilitan |
| DA-04 | Distribución como paquete npm bajo Apache 2.0 | Repositorio sin publicar, o licencia MIT | npm es el canal estándar del ecosistema; Apache 2.0 incluye cláusula de patentes | Mantener metadatos y proceso de publicación; aviso de copyright en derivados |

---

## 6. Trazabilidad entre requisitos y componentes

### Tabla 41: Requisitos funcionales y componentes que los implementan

| Requisito | Componente del SDK | Componente de la API de Simulación |
|---|---|---|
| RF-01 Crear intención de pago | `KitPagos` → `GatewayFactory` → adaptador | Router → motor de escenarios → factoría de mock |
| RF-02 Respuesta normalizada | `ResponseNormalizer` → `Transaction` | Factoría de mock (payload de referencia) |
| RF-03 Consultar estado | `KitPagos` → adaptador → `ResponseNormalizer` | Factoría de mock y máquina de estados |
| RF-04 Validar webhook y evento normalizado | `WebhookVerifier` → `WebhookEvent` | `SignatureGenerator` → trigger |
| RF-05 Excepciones tipadas | `ErrorHandler` | `technicalFailure()` con montos y marcas |
| RF-06 Cambiar pasarela sin modificar código | `SDKConfigurator` + `GatewayFactory` | No aplica |
| RF-07 Reintentos con retroceso exponencial | `RetryHandler` | Montos de consulta 10 600, 10 602 y 10 604 |
| RF-08 Credenciales no expuestas en logs | `SDKConfigurator` + `ErrorHandler` | Redactor de logs |
| RF-09 Endpoints REST por pasarela | No aplica | Routers de `/v1/sim/{pasarela}/*` |
| RF-10 Escenarios controlados | El SDK no envía cabeceras; el escenario sale de los datos | `resolveScenario()` → motor o ruta |
| RF-11 Estructura de error nativa | `ResponseNormalizer` con `rawStatus` | Factoría de mock con payload nativo |
| RF-12 Webhook sintético y emisión automática | `WebhookVerifier` | Trigger → `SignatureGenerator` → despachador |
| RF-13 OpenAPI 3.0 en `/docs` | No aplica | `openapi/register.ts` y `schemas.ts` |
| RF-14 Documentación de datos de prueba | No aplica | `docs/testing-data/` |
| RF-15 Comportamiento por dato de prueba | `ResponseNormalizer` | Factoría de mock |
| RF-16 Exponer el SDK por REST | `KitPagos`, consumida por los routers | `kit-pagos-api/` |
| RF-17 Tokenizar la tarjeta en el navegador | `KitPagosBrowser` y tokenizadores | Rutas de tokenización con CORS |
| RF-18 Motivo de rechazo con código y categoría | `RejectionReason` | Payload nativo de rechazo |
| RF-19 Listar bancos PSE y traducir código ACH | `getPseBanks()`, `PseBankCode` | `GET /v1/api/pse-banks` y catálogo de bancos |

Esta tabla es la **vista de arquitectura** de la trazabilidad: dice qué componente implementa cada requisito. La **vista de proceso** —estado, issue, PR y pruebas— vive en [Artefactos de Ingeniería](Artefactos-de-Ingenieria).

---

## 7. Estructura de directorios

```text
Kit-Pagos-Colombia---Tesis/
├── sdk/src/
│   ├── domain/            entidades, objetos de valor, errores, verificadores
│   ├── application/       puerto, normalizadores, reintentos, errores
│   └── infrastructure/    fachada, configuración, factoría, adaptadores
├── simulator-api/src/
│   ├── routes/            mocks por pasarela y trigger de webhooks
│   ├── kit-pagos-api/     capa REST /v1/api y OpenAPI
│   ├── scenarios/         precedencia, montos, credenciales y fallas
│   ├── webhooks/          firmas, envío y emisión automática
│   ├── state/             máquinas de estado por pasarela
│   └── store/             almacenes en memoria
├── docs/testing-data/     datos de prueba por pasarela
├── examples/              paquete que consume el SDK publicado por ruta
└── docs/                  documentación, memoria y anexos
```

---

## 8. Por qué esta arquitectura

El problema central es la fragmentación de cuatro pasarelas con convenciones incompatibles en autenticación, escala y desglose del monto, nomenclatura de estados y algoritmos de firma. Si el SDK acoplara su lógica a las estructuras de cada proveedor, cualquier ajuste en una API externa o la incorporación de una quinta pasarela obligaría a modificar el núcleo, con riesgo de regresiones en pasarelas que ya funcionaban.

La arquitectura hexagonal garantiza que el núcleo sea independiente de cualquier proveedor, que agregar una pasarela requiera solo un adaptador nuevo, y que el simulador pueda reemplazar a las pasarelas reales sin modificar el núcleo. El costo es un mayor número de archivos y una estructura inicial más compleja; el beneficio es una extensibilidad demostrable y una separación de responsabilidades verificable con métricas CK.

---

**Anterior:** [Catálogo de Pasarelas](Catalogo-de-Pasarelas) | **Siguiente:** [Registro de Arquitectura](Registro-de-Arquitectura)
