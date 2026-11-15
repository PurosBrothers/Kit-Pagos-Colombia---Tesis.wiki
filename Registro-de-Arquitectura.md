# Registro de Arquitectura

El registro de arquitectura documenta las decisiones, las inconsistencias y los pendientes del proyecto con un número estable por entrada. Los números no cambiaron al reorganizar el archivo, para no romper las referencias que ya existen en comentarios de código, pruebas y diagramas.

El registro tiene **128 entradas numeradas**, organizadas en siete secciones:

- **Sección A:** responsables de corregir cada sección del SAD original.
- **Sección B:** discrepancias entre secciones y diagramas del SAD, y entre el SAD y el código.
- **Sección C:** decisiones técnicas de investigación, principalmente la migración de PayU a Rapyd.
- **Sección D:** seguimiento de diagramas obsoletos y regenerados.
- **Sección E:** deuda de documentación y configuración del repositorio.
- **Sección F:** decisiones sobre métricas CK y deuda de RFC y WMC.
- **Sección G:** referencia técnica sobre firmas, cambio de pasarela y extensibilidad.

Cada entrada indica su estado: **Resuelto** si ya se decidió y se aplicó en el código, o **Pendiente en el SAD** si la decisión está tomada pero falta trasladarla al documento.

---

## 1. Cómo leer el registro

El registro no es un diario cronológico: es un índice de hallazgos con número estable. Cada entrada responde a una pregunta concreta —qué se midió, qué se decidió, qué se corrigió y qué falta— y las entradas se referencian entre sí y desde el código.

Esta página ofrece el **índice completo** y una **síntesis temática**. El texto íntegro de cada entrada vive en `docs/architecture/architecture-log.md` del repositorio.

---

## 2. Índice de la Sección B

### Tabla 42: Entradas de la Sección B, discrepancias y decisiones del SAD

| N.º | Tema |
|---|---|
| 1 | Nombres de los tres métodos públicos de la fachada |
| 2 | Forma de la clase `SdkError` |
| 3 | Mutabilidad de `Transaction` y campo `authorizationCode` |
| 4 | Mayúsculas y minúsculas en el enum `Gateway` |
| 5 | Plataforma de despliegue de la API de Simulación: Railway frente a Render |
| 6 | Concepto `WebhookEvent` para satisfacer RF-04 |
| 14 | RF-03 usa nombres de estado en español, distintos del enum implementado |
| 20 | `KitPagos` no envuelve la llamada en `RetryHandler`, y la normalización vive en el adaptador |
| 21 | La superficie pública del paquete no alcanzaba para integrarlo desde afuera |
| 22 | Validación de firma de webhook en `KitPagos`, tiempo constante y política de no divulgación en logs |
| 23 | Renombrado de `SdkError` a `KitPagosError` y de `SdkErrorCode` a `KitPagosErrorCode` |
| 24 | Centralización del mapeo de excepciones en `ErrorHandler`, clasificación `RETRIABLE`/`FINAL` y sanitización |
| 25 | Reversión del tipo de `Amount`: de `number` a string decimal exacto, con exponente ISO 4217 |
| 26 | Conciliación de webhooks en dos pasos y normalización de notificaciones de Mercado Pago |
| 27 | Diagrama del proceso de ejecución y orquestación del facade |
| 28 | Recomendación de un apartado explicativo de la arquitectura hexagonal en el SAD |
| 29 | Directriz para el README y la documentación del SDK: orquestación de webhooks por el comercio |
| 30 | `PaymentGatewayPort` aguantó a Rapyd sin cambios; lo que no aguantó fue el ejemplo |
| 31 | La firma de requests salientes de Rapyd no quedó documentada |
| 32 | Estado en la API de Simulación y desacoplamiento del SDK sin estado |
| 35 | Política de reintentos con retroceso exponencial, idempotencia y origen de parámetros |
| 39 | `createPayment()` devolvía `Transaction`, que no puede expresar «falta redirigir» |
| 40 | El adaptador de Kushki entró escrito contra la firma anterior de `createPayment()` |
| 41 | El adaptador de Kushki perdía la referencia de la orden y el correo del pagador |
| 42 | La intercambiabilidad quedó verificada de forma ejecutable y dejó dos hallazgos |
| 43 | PSE en Wompi no es un flujo de una sola llamada, y su sandbox no puede validarlo |
| 44 | Pedir un método de pago no implementado cobraba con tarjeta, en silencio |
| 45 | PSE en Mercado Pago obliga a otra API, a más datos del pagador y a una URL de retorno |
| 46 | Cada pasarela traducía sus estados dos veces, y a la copia del webhook le faltaba un estado |
| 47 | PSE en las cuatro pasarelas: el puerto tuvo que crecer y la lista de bancos fue el argumento |
| 48 | Medir Kushki con credenciales reales encontró cuatro defectos que el simulador no mostraba |
| 49 | El alcance de métodos de pago queda en tarjeta y PSE, y `CASH` sale del dominio |
| 50 | Medir el cobro con tarjeta en las cuatro pasarelas: ninguna lo cobraba y el simulador decía que sí |
| 51 | Pruebas de contrato contra los sandboxes reales y el defecto de la primera corrida |
| 52 | Fusionar dos ramas que pasaban sus pruebas rompió la intercambiabilidad, y el `typecheck` no lo vio |
| 53 | Versión inicial del SDK en npm como `0.1.0` bajo SemVer |
| 54 | Los cuatro pendientes que bloqueaban publicar en npm |
| 55 | Cerrar los cuatro huecos de seguridad en paralelo |
| 56 | Directrices de producción: URLs reales y tokenización bajo PCI DSS |
| 57 | Soporte de `baseUrl` diferenciada por pasarela en `SDKOptions` |
| 58 | Soporte de autenticación 3DS y OTP con propagación de `REDIRECT_REQUIRED` |
| 59 | Decisión abierta: la API de Simulación, ¿sigue simulando o pasa a proxiar los sandboxes? |
| 60 | El desglose tributario de Kushki se resolvió reusando `TaxBreakdown` |
| 61 | La demo interactiva observa la red y aprende del SDK qué datos exige cada pasarela |
| 62 | `check:published`: verificar el paquete de npm sin apagar la detección de rupturas de CI |
| 63 | Resolución híbrida de credenciales y autenticación de la capa REST |
| 64 | Fundación del módulo REST `/v1/api`: errores del SDK en HTTP, CORS acotado y preflight |
| 65 | Exposición REST de creación de pagos: discriminador de outcome y escala decimal |
| 66 | `POST /v1/api/webhooks/:gateway`: el secreto que elegía el atacante y la prueba de cuerpo crudo |
| 67 | Las verificaciones de Rapyd y Wompi no aceptaban ningún webhook real |
| 68 | Los bancos de PSE tienen un código estándar, y el SDK pasó a exponerlo |
| 69 | La API prestaba las credenciales del servidor contra cualquier URL, incluida producción |
| 70 | Cierre de lo abierto en #104: estado sin firmar de Mercado Pago y advertencia del sandbox |
| 71 | Integración de `POST /v1/api/payments` con la regla de credenciales |
| 72 | El mismo cobro se leía distinto según la pasarela: el monto con los decimales de la divisa |
| 73 | La REST de lectura del #103: dos endpoints que solo traducen HTTP a la fachada |
| 74 | Los objetivos específicos de la tesis se escribieron en el repositorio |
| 75 | Las cifras del README se quedaron atrás y el punto 14 estaba repetido |
| 77 | Módulo de navegador y tokenización de tarjeta con Wompi |
| 78 | Tokenización de tarjeta de Mercado Pago en el módulo de navegador |
| 79 | Despliegue en Render, infraestructura como código y desacoplamiento de dependencias |
| 80 | El estado de un cobro en el simulador estaba repartido entre factorías y routers |
| 81 | `WompiTokenizer` usa la tokenización simple, no la cifrada recomendada |
| 82 | Declaración dinámica de ambiente y resolución de URLs mediante catálogo cerrado |
| 83 | Escenarios alcanzables desde el SDK: datos, montos, credenciales y webhooks firmados |
| 84 | Lo que el punto 83 dejó pendiente, corregido en el mismo PR |
| 85 | La 0.4.0 publicada, el simulador sobre ella y los requisitos que cierra |
| 86 | El simulador sigue simulando y verifica las firmas de Wompi y Rapyd |
| 87 | Métricas sobre un proyecto externo, redacción de errores y motivo de rechazo |
| 88 | Despliegue de la API en Render y colección Postman versionada |
| 89 | Las dos rutas de tokenización del simulador responden CORS |
| 90 | El esqueleto común de los prototipos B y D |
| 91 | El cliente de navegador contra `/v1/api` y el prototipo C |
| 92 | La API toma la IP del pagador y la página de pago de Rapyd responde HTML |
| 93 | Las páginas de banco del PSE son del simulador en las cuatro pasarelas |
| 94 | El cliente C corre contra Render y contra el sandbox, sin simulador local |
| 95 | Las credenciales «de sandbox» de Mercado Pago eran de producción |
| 96 | La tarjeta de Mercado Pago pasa a la Orders API y el SDK normaliza la IP |
| 97 | La API normaliza la IP, la vuelta de Kushki lleva el token y los nombres de variables coinciden |
| 98 | El puerto sale de un solo lugar y la ventana de Rapyd se prueba con reloj fijo |
| 99 | El cliente C lee sus llaves del `.env` y verifica la integridad del módulo |
| 100 | Mercado Pago no rechaza un cobro duplicado, el PSE sin URL es pendiente y el `423` se reintenta |
| 101 | Lo que la corrida contra los sandboxes reales encontró en el código |
| 102 | El sandbox de Rapyd solo cobra 9 de sus 50 bancos de PSE |
| 103 | El prototipo C se ve como una tienda, la traza va a la consola y la redirección se sigue sola |
| 104 | El prototipo C cobra por omisión en los sandboxes oficiales |
| 105 | Lo que cambió en la tienda después de probarla contra Render |
| 106 | La tarjeta con las cuatro pasarelas en el prototipo C |
| 107 | Las métricas CK de la API de Simulación, dentro de umbrales y verificadas en CI |
| 108 | La 0.6.0 sale de las candidatas y la prueba final antes de integrar |
| 109 | Los schemas de las rutas de simulación validan y documentan sin reescribir |
| 110 | El prototipo D se presenta como «La Candelaria Cómics» |
| 111 | Los prototipos B y D cobran por omisión en el sandbox oficial |
| 112 | La traza de los prototipos: lo que pasa por debajo, sin llaves ni cuerpos |
| 113 | El PSE de Mercado Pago falla por ventanas y se recupera solo |
| 114 | La página de la tarjeta y el monto son del comercio, no del SDK |
| 115 | El README del paquete, aterrizado a lo que hace la versión publicada |
| 116 | El prototipo B se presenta como «La Bodega de Chapinero» |
| 117 | Los prototipos B y D cubren las cuatro pasarelas |
| 118 | El webhook trae el estado nativo y la referencia de la orden |
| 119 | B y D cobran las cuatro pasarelas en sus sandboxes: lo medido |
| 120 | Las tiendas corren en `localtest.me` y los webhooks en vivo usan ngrok |
| 121 | Las notificaciones de Mercado Pago en sandbox las firma la aplicación del vendedor |
| 122 | Kushki rechaza la tarjeta con un `400`, y el SDK lo entregaba como fallo técnico |
| 123 | El prototipo A toma el aspecto de B y D y conserva su estructura |
| 124 | Las letras de los prototipos: A es el del SDK solo en el servidor y D el control |
| 125 | La API de Simulación tiene dos superficies REST y tres patrones de integración |
| 126 | El SRS, el SAD y el plan de pruebas comparten estilo LaTeX |
| 127 | El informe comparativo transcribe las seis variables y agrega el corte CK por clase |
| 128 | Render pasa a exigir el token de la API y `/docs` queda abierta |

---

## 3. Índice de la Sección C: migración de PayU a Rapyd

### Tabla 43: Entradas de la Sección C

| N.º | Tema |
|---|---|
| 15 | Migración Rapyd / PayU GPO: cambio de algoritmo de firma y renombrado del enum |
| 16 | `WebhookVerifier.parse()` para Rapyd usaba el formato de notificación de PayU |
| 18 | Investigación del comportamiento de errores y estados finales de Rapyd |
| 19 | PSE Colombia en Rapyd no es un único `payment_method_type`, sino uno por banco |

La cuarta pasarela era PayU. Cuando PayU fue adquirida en 2025 y su futuro como producto independiente quedó incierto, se reemplazó por Rapyd. La migración no fue solo de nombre: cambió el algoritmo de firma, el modelo de PSE y el formato de las notificaciones.

---

## 4. Índice de la Sección D: diagramas

### Tabla 44: Entradas de la Sección D

| N.º | Tema |
|---|---|
| 7 | Diagramas obsoletos: capa de Use Cases y Controller |
| 17 | Auditoría posterior: los diagramas de la API de Simulación seguían citando a PayU |

---

## 5. Índice de la Sección E: deuda de documentación

### Tabla 45: Entradas de la Sección E

| N.º | Tema |
|---|---|
| 8 | `setup-and-structure.md` desactualizado |
| 9 | Archivo de imagen suelto dentro del código fuente |
| 10 | Sin framework de pruebas en la API de Simulación |
| 11 | `ubiquitous-language.md` desalineado con la reestructuración del dominio |
| 12 | `sdk/package.json` sin scripts reales y con licencia incorrecta |
| 13 | Falta el modelo de dominio de la API de Simulación |
| 76 | Reorganización de la documentación en un camino de lectura por concepto |

---

## 6. Índice de la Sección F: métricas CK

### Tabla 46: Entradas de la Sección F

| N.º | Tema |
|---|---|
| 33 | RFC excedido en `Amount`, `TaxBreakdown` y `RapydAdapter`: seams reales |
| 34 | WMC medido como conteo de métodos: la métrica no veía complejidad |

Las dos entradas explican por qué algunas clases superan un umbral y por qué la solución no fue fragmentarlas artificialmente, sino introducir puntos de extensión reales.

---

## 7. Índice de la Sección G: referencia técnica

### Tabla 47: Entradas de la Sección G

| N.º | Tema |
|---|---|
| 36 | Seguridad de firmas y hashes: qué garantiza cada pasarela, qué garantiza el SDK y qué falta |
| 37 | Cambio de pasarela: exactamente qué línea de código cambia y qué no |
| 38 | Extensibilidad hacia pasarelas nuevas: procedimiento, costo medido y límites reales |

---

## 8. Síntesis temática

### 8.1. El dominio se corrigió varias veces antes de estabilizarse

Las primeras entradas registran discrepancias de nombres y tipos: la fachada tenía tres métodos con nombres distintos a los del SAD, `SdkError` se renombró a `KitPagosError`, `Transaction` era mutable y `Amount` se guardaba como `number`. La entrada 25 es la más relevante: el monto pasó de `number` a string decimal exacto, porque la firma de Rapyd se calcula sobre el cuerpo serializado y `"19.90"` y `"19.9"` producen firmas distintas. Ese cambio atravesó todo el SDK y obligó a introducir aritmética decimal con `big.js` y exponentes ISO 4217.

### 8.2. La forma del flujo obligó a crecer el puerto

`createPayment()` devolvía `Transaction`, y una transacción no puede expresar «falta redirigir». La entrada 39 introdujo `PaymentResult` como unión discriminada. Después, PSE obligó a agregar `getPseBanks()`: el pagador elige su banco de una lista viva antes de que exista el pago. El puerto no expresa cuántas llamadas HTTP hacen falta antes de redirigir, a propósito: esa secuencia queda escondida en cada adaptador.

### 8.3. Medir contra los sandboxes encontró lo que las pruebas unitarias no veían

Las entradas 43 a 52 documentan una seguidilla de defectos descubiertos al ejecutar contra las pasarelas reales: PSE de Wompi sin ventana de redirección, métodos de pago no implementados que cobraban con tarjeta en silencio, estados traducidos dos veces, y un mock que afirmaba que las cuatro pasarelas cobraban con tarjeta servidor a servidor cuando ninguna lo hacía. La lección quedó escrita: el simulador solo es tan fiel como lo que se midió.

### 8.4. La seguridad se cerró en dos frentes

La entrada 55 cierra cuatro huecos de seguridad en paralelo, y la 69 corrige que la API prestaba las credenciales del servidor contra cualquier URL, incluida producción. La 66 documenta un problema especialmente delicado: el secreto de webhook lo elegía quien enviaba la notificación. La solución fue aceptarlo solo del perfil del servidor y responder un único `401` para todo rechazo.

### 8.5. El simulador dejó de ser un mock y pasó a ser un componente medido

Las entradas 79 a 89 cubren el despliegue en Render, la colección Postman, la verificación de firmas de Wompi y Rapyd, y las máquinas de estado. La entrada 80 es arquitectónicamente importante: el estado de un cobro estaba repartido entre factorías y routers, con reglas duplicadas que ya discrepaban. Se movió a tablas declarativas.

### 8.6. La tokenización llegó después, y con límites declarados

Las entradas 77, 78, 81, 89 y 106 documentan el módulo de navegador. Wompi y Mercado Pago se implementaron primero; Kushki se agregó cuando se midió que su ruta REST acepta el navegador. Rapyd sigue fuera porque no ofrece tokenización inline sin certificación PCI Level 1. La entrada 81 declara que Wompi usa la tokenización simple y no la cifrada recomendada.

### 8.7. La decisión abierta

La entrada 59 sigue abierta: ¿la API de Simulación sigue replicando el comportamiento medido o pasa a proxiar los sandboxes reales? El registro plantea que el SDK ya habla con los sandboxes sin pasar por el simulador, así que la pregunta real es qué gana el simulador siendo proxy que no se consiga apuntando el SDK al sandbox.

---

## 9. Estado del registro

### Tabla 48: Distribución de entradas por sección

| Sección | Entradas | Propósito |
|---|---|---|
| A | Sin numerar | Responsables por sección del SAD |
| B | 110 | Discrepancias y decisiones del SAD |
| C | 4 | Migración de PayU a Rapyd |
| D | 2 | Seguimiento de diagramas |
| E | 7 | Deuda de documentación y configuración |
| F | 2 | Métricas CK |
| G | 3 | Referencia técnica de firmas, cambio y extensibilidad |
| Total numerado | 128 | Entradas 1 a 128 |

El registro convive con los 12 ADR formales, que son decisiones cerradas con ASR asociado y viven en [Artefactos de Ingeniería](Artefactos-de-Ingenieria). El registro es más granular y más informal: incluye hallazgos, correcciones y deudas que no llegaron a ser una decisión arquitectónica formal.

---

**Anterior:** [Arquitectura del Sistema](Arquitectura-del-Sistema) | **Siguiente:** [Flujos de Transacción](Flujos-de-Transaccion)
