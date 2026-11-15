# Artefactos de Ingeniería

Esta página reúne los artefactos formales del proyecto: los objetivos de la tesis, los escenarios de atributos de calidad, los riesgos técnicos, los doce registros de decisión arquitectónica y la matriz de trazabilidad de requisitos. Son los documentos que permiten auditar el sistema sin leer el código.

Los documentos fuente viven en `docs/final-doc/` (memoria y anexos en LaTeX), `docs/project-management/` (gestión y trazabilidad) y `docs/architecture/` (registro de arquitectura). Esta página los integra en Markdown y conserva sus identificadores originales.

---

## 1. Objetivos de la tesis

El objetivo general es **desarrollar el Kit Pagos Colombia para simplificar la integración de múltiples pasarelas de pago en el contexto colombiano**. De él se derivan seis objetivos específicos, transcritos del SPMP, sección 1.2.3.

### Tabla 55: Objetivos específicos y evidencia en el repositorio

| ID | Objetivo específico | Estado | Evidencia principal | Requisitos que la sustentan |
|---|---|---|---|---|
| OE-01 | Analizar las características técnicas, mecanismos de integración y consideraciones de seguridad de las cuatro pasarelas seleccionadas | Implementado | Documento de las cuatro pasarelas, lenguaje ubicuo y datos de prueba medidos | RF-01, RF-02, RF-03, RF-11, RF-14, RF-18, RF-19 |
| OE-02 | Diseñar la arquitectura del framework aplicando arquitectura hexagonal y patrones GoF | Implementado | Documentos de arquitectura hexagonal, SAD y registro de arquitectura | RF-01 a RF-08, RF-16, RF-17 |
| OE-03 | Desarrollar un prototipo funcional del framework con interfaz unificada y mecanismos de comunicación segura | Implementado | SDK con fachada, fábrica, adaptadores, verificador de webhooks, reintentos y manejo de errores; ejemplos de integración | RF-01 a RF-08, RF-16 a RF-19 |
| OE-04 | Implementar la API de simulación | Implementado | Rutas de simulación de las cuatro pasarelas, almacenes, escenarios y capa REST `/v1/api` | RF-09, RF-10, RF-12, RF-13, RF-16, RF-19 |
| OE-05 | Consolidar los datos de prueba por pasarela para su documentación | Implementado | `docs/testing-data/` con un documento por pasarela y nivel de evidencia declarado por dato | RF-14, RF-15 |
| OE-06 | Evaluar el framework en proyectos prototípicos con las métricas WMC, CBO y RFC, frente a una integración directa con las APIs nativas | Implementado | Informe comparativo de la Fase 5, recolección de las seis variables, reportes CK y de conceptos nativos | Sin requisito funcional directo: lo exigen el hito H5 y la metodología |

`Implementado` significa que la evidencia existe en el repositorio y se puede verificar; no significa que el objetivo esté cerrado ante el director, lo que se dirime en la sustentación.

---

## 2. Escenarios de atributos de calidad

Los doce ASR fijan los atributos de calidad que el diseño debe satisfacer. Cada uno tiene un escenario verificable y una prioridad.

### Tabla 56: Escenarios de atributos de calidad ASR-01 a ASR-12

| ID | Título | Atributo y subatributo | Escenario | Prioridad |
|---|---|---|---|---|
| ASR-01 | Extensibilidad ante nuevas pasarelas | Mantenibilidad, capacidad de modificación | Un desarrollador incorpora una pasarela implementando solo un adaptador de `PaymentGatewayPort`, sin modificar dominio, fachada ni adaptadores existentes | Alta |
| ASR-02 | Cambio de pasarela sin modificar código cliente | Mantenibilidad, configurabilidad | El integrador cambia de Wompi a Rapyd modificando un parámetro del configurador, sin tocar su código de negocio ni recompilar el núcleo | Alta |
| ASR-03 | Normalización uniforme de respuestas | Compatibilidad, interoperabilidad | Una respuesta de Kushki con estado `APPROVAL` se traduce a `APPROVED` y llega como una `Transaction` consistente | Alta |
| ASR-04 | Validación de autenticidad de webhooks | Seguridad, autenticidad e integridad | Ante un webhook de Wompi, el verificador calcula la firma SHA-256 y descarta el evento si no coincide | Alta |
| ASR-05 | Recuperación ante fallas transitorias | Fiabilidad, tolerancia a fallos | Ante un timeout al consultar en Rapyd, se reintenta hasta tres veces con retroceso exponencial antes de reportar `MAX_RETRIES_EXCEEDED` | Alta |
| ASR-06 | Reproducción fiel de escenarios de prueba | Mantenibilidad, capacidad de prueba | Una petición con `x-simulator-scenario: DECLINED` al simulador de Wompi devuelve un payload con la estructura real y permite validar el normalizador sin red | Alta |
| ASR-07 | Protección de credenciales sensibles | Seguridad, confidencialidad | Un log de error no imprime ni serializa las credenciales configuradas, ni siquiera en modo detallado | Media |
| ASR-08 | Manejo uniforme de errores hacia el consumidor | Usabilidad, protección ante errores de uso | Todo error no recuperable se encapsula en `KitPagosError` con un código del catálogo, nunca como excepción nativa | Media |
| ASR-09 | Verificación de webhooks sin infraestructura pública | Mantenibilidad, capacidad de prueba | El trigger `POST /v1/sim/webhooks/trigger` firma y entrega un webhook al destino configurado, sin depender de un túnel | Media |
| ASR-10 | Bajo acoplamiento entre dominio y pasarelas | Mantenibilidad, modularidad y acoplamiento | El código que consume el SDK depende solo de entidades y puertos del dominio; el experimento mide el CBO de ambos enfoques sin afirmar el resultado de antemano | Media |
| ASR-11 | Disponibilidad continua del simulador durante la evaluación | Fiabilidad, disponibilidad | La API desplegada en Render permanece accesible por HTTPS durante el periodo de evaluación | Media |
| ASR-12 | Documentación autoexplorable de la API | Usabilidad, capacidad de aprendizaje | Un evaluador accede a `/docs` y encuentra la especificación OpenAPI 3.0 de las rutas que declaran esquema | Baja |

**Cobertura declarada de ASR-12.** Siete de las cuarenta y tres operaciones no declaran esquema: las cinco páginas que lee una persona, la ruta de tokenización de Kushki y el trigger de webhooks. La cobertura parcial es una limitación registrada, no una omisión silenciosa.

---

## 3. Riesgos técnicos

### Tabla 57: Riesgos técnicos, mitigación y contingencia

| Riesgo | Probabilidad | Impacto | Prioridad | Mitigación | Contingencia |
|---|---|---|---|---|---|
| Desfase entre los mocks del simulador y las respuestas reales de las pasarelas: si un proveedor cambia su formato y la fábrica no se actualiza, las pruebas siguen verdes aunque el SDK ya no sea compatible | Media | Alto | Alta | Congelar y documentar la versión y fecha de la API de referencia; revisar la documentación oficial antes de la entrega | Documentar el desfase como limitación conocida e indicar el campo afectado |
| Arranque en frío o caída de la API de Simulación por el plan gratuito de Render, que duerme la instancia tras inactividad | Alta | Alto | Alta | Ping periódico que mantenga la instancia activa en los periodos críticos; medir los tiempos de arranque en frío | Despliegue alterno en Render o instancia local que el evaluador pueda levantar en minutos |
| Falla en la clasificación de errores transitorios frente a definitivos: un código no contemplado podría reintentar una operación que no debía o fallar sin reintentar una que sí | Media | Alto | Alta | Tabla explícita de códigos transitorios por pasarela y pruebas unitarias por adaptador | Fallar de forma segura, sin reintentar, y exponer el error tipado en vez de fallar en silencio |
| Actualización manual de la fábrica de adaptadores al agregar una pasarela, punto único de cambio y de error humano | Baja | Bajo | Baja | Pruebas unitarias que verifiquen la resolución correcta para cada valor del enumerado | Es un cambio acotado a un archivo, de corrección inmediata |
| Mantenimiento manual de la tabla de equivalencias de estados; un error clasificaría mal las transacciones | Media | Alto | Alta | Pruebas que verifiquen el mapeo de cada estado nativo documentado, incluidos los casos límite | Corrección acotada al normalizador, sin afectar otros componentes |
| Latencia acumulada por reintentos cuando el reintento no tendrá éxito | Baja | Medio | Alta | Reintentos e intervalos configurables según la tolerancia del consumidor | Documentar el peor caso: unos siete segundos más hasta 0,6 segundos de variación |
| Cobertura desigual de la verificación de firmas: los cuatro manejadores existen, pero Kushki solo se probó con el simulador y ninguna pasarela publica un vector completo | Alta | Medio | Alta | Mantener los vectores medidos y las pruebas de contrato; contrastar cada algoritmo con una notificación real antes de declarar producción | Documentar la limitación y advertir que la verificación de Kushki es de referencia hasta contar con una notificación UAT |
| Cambio de condiciones comerciales de un proveedor externo durante el desarrollo, como ocurrió con la migración de PayU a Rapyd | Baja | Medio | Media | Aislar autenticación y firma en cada adaptador; documentar la investigación de campo aparte del código | Marcar el adaptador como no funcional y priorizar la demostración con las pasarelas restantes |

**El riesgo que más importa es el primero.** El simulador solo es tan fiel como lo que se midió; por eso existen las pruebas de contrato contra los sandboxes reales, que son las que detectan cuándo el simulador se volvió optimista.

---

## 4. Registros de decisión arquitectónica

Los doce ADR son decisiones cerradas. Cada uno se presenta como una tabla con su ASR asociado, el problema, la solución y las consecuencias, conservando el texto del SAD.

### Tabla 58: ADR-01, arquitectura hexagonal para el núcleo del SDK

| Aspecto | Contenido |
|---|---|
| ASR asociado | ASR-01, extensibilidad ante nuevas pasarelas. |
| Problema | Cuatro pasarelas que operan en Colombia exponen contratos incompatibles en autenticación, escala y desglose del monto, nomenclatura de estados y algoritmos de firma. Si el SDK acoplara su lógica a las estructuras de cada proveedor, cualquier ajuste externo o la incorporación de una quinta pasarela obligaría a modificar el núcleo, con riesgo de regresiones en pasarelas que ya funcionaban. |
| Solución | Se organizó el SDK con arquitectura hexagonal, separando el código en tres capas con dependencias dirigidas hacia adentro: `domain/`, `application/` e `infrastructure/`. El dominio concentra la entidad inmutable `Transaction`, la excepción `KitPagosError`, los objetos de valor (`Amount`, `Currency`, `TaxBreakdown`, `OrderReference`, `Payer`, `PaymentMethod`, `PaymentResult`, `PendingRedirect`, `PseBank`, `WebhookEvent`, `RejectionReason`) y el verificador `WebhookVerifier`, sin importar nada de las capas exteriores. La comunicación con las pasarelas ocurre por el puerto de salida `PaymentGatewayPort` (`createPayment`, `getStatus`, `getPseBanks`, `verifySignature`), definido en aplicación e implementado en infraestructura por cuatro adaptadores independientes: `WompiAdapter`, `MercadoPagoAdapter`, `RapydAdapter` y `KushkiAdapter`. |
| Consecuencias | El código del comercio depende solo de los tipos del dominio y de la fachada `KitPagos`; cuánto reduce eso su acoplamiento lo mide el experimento de la Fase 5. A cambio, la separación en tres capas y módulos auxiliares incrementa la cantidad de archivos frente a un cliente HTTP monolítico. |

### Tabla 59: ADR-02, configuración centralizada y fábrica de adaptadores

| Aspecto | Contenido |
|---|---|
| ASR asociado | ASR-02, cambio de pasarela activa sin modificar código cliente. |
| Problema | Un comercio necesita conmutar de pasarela sin reescribir sus controladores de cobro ni instanciar manualmente el adaptador de cada proveedor. Si la selección del adaptador o de sus credenciales quedara dispersa en el código consumidor, el cambio de pasarela dejaría de ser una operación de configuración. |
| Solución | Se centralizó el estado de configuración en `SDKConfigurator`, que recibe el contrato `SDKOptions` (`gateway`, `credentials`, `environment`, `baseUrl`, `maxRetries`, `webhookToleranceSeconds`, `timeoutMs`). A partir de los valores validados, `GatewayFactory.create()` instancia el adaptador correspondiente y lo envuelve con `withCredentialRedaction()`. La fachada `KitPagos` consulta al configurador y delega en la fábrica en su método privado `resolveAdapter()` antes de ejecutar cualquier operación de red. |
| Consecuencias | Conmutar entre las cuatro pasarelas se reduce a cambiar el campo `gateway` en las opciones de inicialización, conservando intacto el código de creación y consulta. Como contrapartida, la fábrica mantiene dependencia directa hacia las cuatro clases concretas y debe registrar una rama adicional cuando se incorpore un proveedor al enumerado. |

### Tabla 60: ADR-03, normalización de respuestas y estados

| Aspecto | Contenido |
|---|---|
| ASR asociado | ASR-03, normalización uniforme de respuestas entre pasarelas. |
| Problema | Cada pasarela devuelve el resultado con su propio vocabulario y estructura. Wompi responde `APPROVED`, `DECLINED`, `PENDING`, `VOIDED` o `ERROR` dentro de `data`; Rapyd devuelve `CLO`, `ACT` o `ERR` y exige leer el booleano `paid` y el objeto `next_action`; Mercado Pago usa estados en minúsculas (`processed`, `approved`, `rejected`, `in_process`, `action_required`); Kushki emplea `APPROVAL`, `INITIALIZED` o códigos numéricos de rechazo. Si el comercio tuviera que interpretar esos valores, su lógica quedaría atada a cada proveedor. |
| Solución | Se definió `ResponseNormalizer` en aplicación junto con la tabla canónica `native-status.ts`, que traduce los estados nativos a los seis valores de `TransactionStatus`: `APPROVED`, `DECLINED`, `PENDING`, `EXPIRED`, `VOIDED` y `ERROR` (`cancelled` pasa a `VOIDED` y un estado desconocido a `ERROR`). El normalizador construye una `Transaction` inmutable que conserva el estado original en `rawStatus`, categoriza los rechazos en `RejectionReason` y expone `isApproved()`, `isPending()` e `isFinal()`. Cuando la operación exige que el comprador visite una URL externa, el adaptador devuelve la variante `REDIRECT_REQUIRED` de `PaymentResult` con un `PendingRedirect` (`redirectUrl`, `gatewayTransactionId`, `rawStatus`). |
| Consecuencias | El comercio razona siempre sobre seis estados canónicos y sobre una unión tipada, y el compilador impide olvidar el manejo de una redirección pendiente. Como costo, cualquier estado nativo nuevo debe incorporarse en la tabla y en el normalizador correspondiente. |

### Tabla 61: ADR-04, verificación criptográfica de firmas de webhook

| Aspecto | Contenido |
|---|---|
| ASR asociado | ASR-04, verificación criptográfica de firmas en webhooks entrantes. |
| Problema | Las notificaciones asíncronas llegan como peticiones HTTP a un endpoint público. Sin verificar autenticidad y frescura, un atacante podría inyectar un evento falso que marque como pagada una orden no cobrada o reenviar una notificación antigua. Además, cada proveedor firma con una construcción distinta y tres de los cuatro usan un secreto de eventos diferente de la llave privada de API. |
| Solución | Se implementó `WebhookVerifier` en el núcleo del dominio con dos métodos públicos: `verify(webhook, context, gateway, options?)` y `parse(webhook, gateway)`, invocados en secuencia por `KitPagos.validateWebhook()`. El contexto toma `credentials.webhookSecret`, con respaldo a `privateKey` en Rapyd, y `credentials.webhookUrl`, obligatorio en Rapyd para atar la firma al endpoint receptor. Todas las comparaciones se hacen en tiempo constante con `safeCompare()` y se valida una ventana temporal de 300 segundos por omisión. Solo tras superar `verify()`, `parse()` construye el `WebhookEvent` e incluye `rawStatus` y `orderReference` cuando la firma cubre esos campos. |
| Consecuencias | El comercio valida y traduce los webhooks de las cuatro pasarelas con una sola llamada, protegido contra falsificación, ataques de temporización y repetición. Para que funcione debe conservar el cuerpo HTTP crudo sin reserializar y configurar `webhookSecret`, más `webhookUrl` en Rapyd, según las reglas de cada proveedor. |

### Tabla 62: ADR-05, reintentos con retroceso exponencial y jitter

| Aspecto | Contenido |
|---|---|
| ASR asociado | ASR-05, recuperación ante fallas transitorias de red. |
| Problema | Las llamadas externas están sujetas a cortes de red, tiempos agotados, bloqueos temporales (`423`), límites de tasa (`429`) y errores de servidor. Propagar de inmediato una falla transitoria en una consulta degradaría la tasa de éxito percibida. Sin embargo, reintentar a ciegas una creación de pago cuando el socket se corta después del `POST` provocaría cobros duplicados en pasarelas que no comparten una llave de idempotencia transversal. |
| Solución | Se implementó `RetryHandler` con retroceso exponencial acotado y jitter: `min(maxDelayMs, baseDelayMs × 2^k) + aleatorio(0, jitterMs)`, con `maxRetries = 3`, `baseDelayMs = 1000` ms, `maxDelayMs = 4000` ms y `jitterMs = 200` ms. El manejador envuelve las dos operaciones idempotentes (`getPaymentStatus()` y `getPseBanks()`) y se excluye deliberadamente de `createPayment()`. Antes de reintentar consulta `isRetriable(error)`, que clasifica como `RETRIABLE` los códigos `CONNECTION_FAILED`, `GATEWAY_TIMEOUT`, `GATEWAY_SERVER_ERROR`, `RATE_LIMIT_EXCEEDED` y `RESOURCE_LOCKED`, y relanza sin demora los de familia `FINAL`. Si el fallo persiste, lanza `MAX_RETRIES_EXCEEDED` conservando el error original en `cause`. |
| Consecuencias | Las consultas absorben caídas breves sin riesgo de doble cobro, y el comercio distingue un fallo único de uno que agotó la política. El costo aparece en una caída prolongada: tres reintentos acumulan pausas y tiempos límite antes de reportar el fallo definitivo. |

### Tabla 63: ADR-06, motor de escenarios controlados

| Aspecto | Contenido |
|---|---|
| ASR asociado | ASR-06, reproducción fiel de escenarios de prueba en el simulador. |
| Problema | Validar el comportamiento frente a aprobaciones, rechazos, fondos insuficientes, tarjetas vencidas, timeouts o caídas requeriría provocar esas condiciones en los sandboxes externos, que presentan caídas, límites y restricciones para forzar errores `5xx`. Sin un entorno local controlado no habría forma repetible de ejercitar las ramas de `ResponseNormalizer`, `ErrorHandler` y `RetryHandler`. |
| Solución | Se construyó la API de Simulación sobre Fastify y TypeScript con dos superficies: `/v1/sim/{pasarela}`, que emula el protocolo nativo, y `/v1/api`, que expone el SDK como servicio REST. El motor `resolveScenario()` selecciona el desenlace por precedencia: cabecera `x-simulator-scenario`, dato de prueba nativo (tarjeta, banco PSE, titular o documento), monto reservado y, por omisión, `APPROVED`. Las fábricas por proveedor construyen respuestas y webhooks firmados que reproducen la estructura medida. |
| Consecuencias | Se puede ejercitar de forma repetible cada camino de éxito, rechazo y error, desde pruebas con cabeceras y desde prototipos que solo envían datos de pago. La desventaja es que la validez de las pruebas depende de mantener los contratos alineados con la evidencia de los sandboxes reales. |

### Tabla 64: ADR-07, estrategia por pasarela y límites de extensibilidad

| Aspecto | Contenido |
|---|---|
| ASR asociado | ASR-01, extensibilidad, y cumplimiento de umbrales CK (WMC ≤ 20, CBO ≤ 5, RFC ≤ 20, MAX_CC ≤ 10). |
| Problema | En la primera iteración, aunque la comunicación HTTP estaba separada por adaptador, tanto `ResponseNormalizer.normalize()` como `WebhookVerifier.verify()` y `parse()` concentraban la lógica de las cuatro pasarelas en bloques `switch` monolíticos. El normalizador llegó a 360 líneas con complejidad ciclomática 62 y el verificador a un WMC de 47, ambos fuera de umbral. Agregar una pasarela obligaba a editar métodos compartidos con riesgo de romper las existentes. |
| Solución | Se aplicó el patrón Strategy en ambos servicios para alinear su eje de variación con el de los adaptadores.<br>1. **Despachadores de una línea por caso.** `ResponseNormalizer` delega en implementaciones de `GatewayResponseNormalizer` por pasarela, apoyadas en `payload-utils.ts` y `native-status.ts`; `WebhookVerifier` delega en un mapa exhaustivo de `GatewayWebhookHandler`, apoyado en `signature-utils.ts`. `ErrorHandler` no se dividió por pasarela sino por la forma del fallo, porque los errores de red y protocolo son transversales.<br>2. **Procedimiento acotado para una quinta pasarela.** Requiere tres clases nuevas (su manejador de webhook, su normalizador y su adaptador implementando el puerto) y cuatro líneas modificadas: una en el enumerado `Gateway` y una en cada uno de los tres despachadores.<br>3. **Costo medido.** En una medición con tres pasarelas, antes de PSE, cada proveedor requirió entre 315 y 414 líneas nuevas y cero líneas modificadas en adaptadores, normalizadores, manejadores o dominio existentes. La estructura absorbe ocho ejes de variación: escala del monto, envoltorio de la respuesta, vocabulario de estados, estados ambiguos que exigen leer campos secundarios, señal de rechazo sobre códigos HTTP de error, autenticación saliente, algoritmo de firma y forma de la notificación. |
| Consecuencias | El diseño cumple el principio abierto/cerrado sobre el eje de la pasarela y mantiene las clases dentro de los umbrales CK, salvo las excepciones documentadas: `Transaction` por CBO, `Amount` por WMC y los cuatro adaptadores más la fachada por CBO, a causa del tipo `PseBank` que devuelve `getPseBanks()`. Persisten cuatro límites reales.<br>- **Operación frente a pasarela.** El SDK es abierto a nuevas pasarelas pero cerrado a nuevas operaciones: reembolsos, anulaciones, capturas diferidas o suscripciones exigen ensanchar el puerto o segregar puertos opcionales.<br>- **Protocolos multipaso con estado en servidor.** Una pasarela que requiera más pasos que la creación del cobro y la redirección no encaja en los cuatro métodos sin estado del puerto.<br>- **Política de reintento global.** `maxRetries` se configura una sola vez para todo el SDK, no por pasarela; no se interpreta `Retry-After` ni existe un plazo total acumulado.<br>- **Asimetría de tipado.** El verificador tipa su tabla como `Record<Gateway, GatewayWebhookHandler>` y el compilador obliga a registrar la pasarela nueva; el normalizador conserva `Partial<Record<...>>`, lo que posterga la detección de un normalizador omitido al tiempo de ejecución. |

### Tabla 65: ADR-08, catálogo cerrado de URLs por ambiente

| Aspecto | Contenido |
|---|---|
| ASR asociado | ASR-02, cambio de pasarela activa sin modificar código cliente. |
| Problema | Antes del catálogo cerrado, el SDK solo conocía la URL por `baseUrl`, con `localhost:3000` por omisión, y la API REST fijaba las rutas con variables de entorno globales. El esquema tenía tres fallas: el integrador debía conocer y escribir la URL de cada proveedor; un mismo despliegue no podía atender `simulator` y `sandbox` sin reiniciar; y permitir que el cliente enviara la URL destino abría una vulnerabilidad de SSRF con fuga de secretos, porque con credenciales de respaldo un atacante podría apuntar la petición a un host propio. |
| Solución | Se incorporó el objeto de valor `Environment` (`simulator`, `sandbox`, `production`) y el catálogo cerrado `GATEWAY_URL_CATALOG` con `resolveGatewayCatalogUrl()`.<br>1. **Resolución en el SDK.** `SDKConfigurator` acepta `environment`, con `SIMULATOR` por omisión apuntando a `http://localhost:3000/v1/sim/{pasarela}` para que ninguna llamada sin configuración salga de la máquina. El configurador traduce las doce combinaciones de cuatro pasarelas por tres ambientes a los dominios oficiales. `baseUrl` se conserva con precedencia sobre `environment`.<br>2. **Selección por petición y regla de credenciales en `/v1/api`.** El cliente declara el ambiente con `x-kit-pagos-environment`; cualquier otro valor o el intento de enviar una URL responde `400 INVALID_REQUEST` sin abrir conexiones. Con `simulator` se permiten credenciales del servidor sin advertencia; con `sandbox` se permiten y se advierte con `SERVER_SANDBOX_CREDENTIALS_USED`; con `production` se exigen las cabeceras del cliente y se responde `401` si faltan. El endpoint de webhooks queda excluido de la cabecera de ambiente para que el emisor no elija contra qué secreto se verifica su firma. |
| Consecuencias | El consumidor conmuta entre pasarelas y ambientes sin conocer URLs de proveedores. Un mismo despliegue atiende los tres ambientes por petición, cacheando instancias por la clave `{gateway}:{target}`, y queda bloqueada por diseño cualquier inyección SSRF. Como particularidad, Mercado Pago usa la misma URL base en sandbox y producción, porque allí el ambiente lo determina la cuenta del token y no el dominio. |

### Tabla 66: ADR-09, módulo de navegador para tokenización de tarjetas

| Aspecto | Contenido |
|---|---|
| ASR asociado | Ninguno de la sección 5; responde a la protección de datos de tarjeta que exige PCI DSS v4.0.1. |
| Problema | Para cobrar con tarjeta en Wompi, Mercado Pago y Kushki, el adaptador de servidor requiere un token de un solo uso emitido por la pasarela. Si el número de tarjeta y el CVC viajaran del navegador al backend para tokenizarse allí, tanto la aplicación del comercio como el framework entrarían en el alcance completo de PCI DSS. Por otra parte, obligar al comercio a integrar por separado los scripts propietarios de cada proveedor trasladaría al navegador el acoplamiento multipasarela que el SDK resuelve en el servidor. |
| Solución | Se construyó el subpaquete independiente `kit-pagos-colombia/browser`, compilado con `esbuild` como módulo ES sin dependencias de Node.js.<br>1. **Fachada y tokenizadores.** `KitPagosBrowser.tokenizeCard()` delega en `WompiTokenizer`, `MercadoPagoTokenizer` y `KushkiTokenizer`. Invocado con `Gateway.RAPYD` lanza `UNSUPPORTED_OPERATION`, porque Rapyd cobra mediante redirección a su página alojada sin token previo.<br>2. **Contrato unificado y validación local.** La interfaz `CardData` unifica los campos del formulario. `TokenizeCardParams` incluye `amount` y `currency` para Kushki, cuyo endpoint ata el token al monto.<br>3. **Catálogo cerrado sin anulación de URL e identidad de errores.** Los tokenizadores resuelven el host desde `base-url-catalog.ts` según el ambiente y no aceptan `baseUrl`, lo que impide desviar el PAN a un servidor externo. `KitPagosError` se marca con `Symbol.for(...)` y sobrecarga `Symbol.hasInstance` para que el manejo de errores sea uniforme entre paquetes. |
| Consecuencias | El PAN y el CVC viajan del navegador al endpoint de tokenización de la pasarela con la llave pública del comercio, y el backend recibe solo el token efímero. Como los campos residen en el DOM de la tienda y no en un iframe aislado, la integración se ubica en **PCI DSS v4.0.1 SAQ A-EP**, no SAQ A. La protección de la página con Content-Security-Policy e integridad de subrecursos es responsabilidad del comercio. |

### Tabla 67: ADR-10, comparación de montos por valor

| Aspecto | Contenido |
|---|---|
| ASR asociado | ASR-03, normalización uniforme de respuestas entre pasarelas. |
| Problema | `Amount` envuelve una cadena decimal canónica. Dos instancias pueden representar el mismo monto con escalas distintas (`"19.9"` y `"19.90"`) o haberse construido en momentos diferentes. En TypeScript, `===` compara referencias de objeto, así que dos montos numéricamente iguales pero instanciados por separado nunca serían iguales. Una validación de seguridad basada en `===` podría aceptar o rechazar pagos por la representación textual y no por el valor. |
| Solución | `Amount.equals(other)` delega en `bigEquals()` de `big-arithmetic.ts`, que compara el valor numérico y no la cadena. La suma y la resta usan `widestScale()` para conservar la mayor escala de ambos operandos, y la multiplicación y la división exigen una escala explícita para no producir precisión indefinida. La igualdad de los demás objetos de valor sigue el mismo criterio: exponen `equals()` en lugar de depender de la identidad de referencia. |
| Consecuencias | El comercio y el SDK comparan montos por valor con una API explícita, y la representación textual queda como detalle de serialización. Como contrapartida, el código debe recordar usar `equals()`; el compilador no impide comparar dos `Amount` por referencia, así que la convención se sostiene con revisión y pruebas. |

### Tabla 68: ADR-11, módulos de funciones puras como costura

| Aspecto | Contenido |
|---|---|
| ASR asociado | ASR-01, extensibilidad y cumplimiento de los umbrales CK. |
| Problema | Varias responsabilidades dependen de una librería de terceros o de un algoritmo con especificación externa. Al vivir dentro de clases de dominio o de adaptadores elevaban su RFC y su complejidad sin que esa complejidad perteneciera al concepto. `Amount` importaba `big.js` en seis métodos, `TaxBreakdown` acumulaba cuatro métodos estáticos privados y `RapydAdapter` concentraba la firma HMAC, la generación del salt y la construcción de cabeceras. Cambiar la librería decimal o probar la firma exigía instanciar la clase completa. |
| Solución | Se extrajeron módulos de funciones puras donde la transformación tiene valor de diseño por sí misma. `big-arithmetic.ts` es el único punto que importa `big.js` y expone operaciones sobre `string`, nunca sobre el tipo `Big`; `minor-units.ts` concentra el desplazamiento entre unidad mayor y menor; `rapyd-signature.ts` contiene la firma de las peticiones salientes y `buildRapydHeaders()` recibe las credenciales como argumento en lugar de leerlas de la instancia. Los cuatro métodos estáticos privados de `TaxBreakdown` y las funciones de saneamiento de `ErrorHandler` siguieron el mismo criterio. No se envolvieron llamadas nativas triviales: solo se extrajo lo que tenía valor de diseño con independencia del umbral. |
| Consecuencias | La lógica extraída se prueba en aislamiento y sin red, la API pública de las clases no cambió y el SDK cumple los umbrales sin excepciones artificiales. A cambio, el paquete gana archivos y el lector debe saber que parte del comportamiento vive en funciones de módulo y no en métodos de clase. |

### Tabla 69: ADR-12, dos superficies REST y tres patrones de integración

| Aspecto | Contenido |
|---|---|
| ASR asociado | ASR-06, reproducción fiel de escenarios, y ASR-10, bajo acoplamiento entre dominio y pasarelas. |
| Problema | El simulador nació como un servicio que imita las APIs nativas bajo `/v1/sim`. Cuando se quiso ofrecer las operaciones por HTTP para que un frontend cobrara sin instalar el SDK, surgieron dos alternativas: crear un servicio o paquete separado que dependiera del SDK, o extender el proceso existente. La primera duplicaba despliegue, configuración y observabilidad; la segunda añadía una segunda responsabilidad a un proceso que ya simulaba. Además era necesario distinguir los patrones de integración soportados de los solo explorados, para no presentar como disponible un flujo que no lo está. |
| Solución | Se extendió el proceso con una segunda superficie, `/v1/api`, registrada como plugin Fastify con prefijo desde `app.ts`, y se conservó una frontera de módulos explícita: `kit-pagos-api/` traduce HTTP a llamadas de la fachada, mientras `routes/` mantiene las rutas que imitan las pasarelas bajo `/v1/sim`. Ambas superficies comparten proceso, puerto y despliegue, y CORS se registra dentro del plugin REST para no alterar las respuestas de simulación. Cuando `/v1/api` usa el SDK en modo simulación, el SDK vuelve a entrar al mismo proceso por HTTP hacia `/v1/sim`; no hay ciclo entre paquetes porque el SDK no importa nada del simulador. Sobre esa base se documentaron tres patrones: P1 (backend hacia SDK), P2 (frontend hacia `/v1/api` hacia SDK) y P3 (frontend hacia un SDK unificado de pasarelas), este último implementado en parte, porque `KitPagosBrowser` solo tokeniza y el cobro sigue requiriendo el backend. |
| Consecuencias | Un mismo despliegue permite probar el flujo completo por HTTP sin credenciales reales y sin instalar el SDK en el frontend, y la separación de módulos impide mezclar las rutas de simulación con las de producto. Como contrapartida, el proceso tiene dos responsabilidades y hay que vigilar que la superficie REST no replique reglas de negocio del SDK; además, P3 no cubre Rapyd ni sustituye el cobro desde el backend. |

## 5. Trazabilidad de requisitos funcionales

La matriz responde **si un requisito está hecho**; la vista de arquitectura responde **con qué se hace**. Todos los requisitos están implementados y ninguno queda parcial desde la revisión del 4 de noviembre de 2026.

### Tabla 70: Matriz de trazabilidad de requisitos funcionales

| RF | Requisito | Componentes principales | Estado | Evidencia de proceso y pruebas |
|---|---|---|---|---|
| RF-01 | Crear intención de pago | Fachada, fábrica, adaptador; en el simulador, router, motor de escenarios y fábrica de mock | Implementado | Issues #27, #29, #52, #53, #56, #64, #109, #124; PR #39, #40, #77, #78, #85, #86, #139; pruebas de adaptadores, suites del simulador y contrato |
| RF-02 | Respuesta normalizada con `Transaction` | `ResponseNormalizer` y `Transaction`; payload de referencia del simulador | Implementado | Issues #29, #52, #53, #56; PR #40, #77, #78, #86; pruebas de normalizadores |
| RF-03 | Consultar estado de transacción | Fachada, adaptador y normalizador; almacén y máquinas de estado del simulador | Implementado | Issues #55, #109, #124; PR #79, #139; pruebas de consulta, tablas de estado y PSE de punta a punta |
| RF-04 | Validar firma de webhook y evento normalizado | `WebhookVerifier` y `WebhookEvent`; generador de firmas y trigger | Implementado | Issues #11, #17, #23, #54; PR #22, #32, #61; pruebas unitarias y de contrato |
| RF-05 | Excepciones tipadas | `ErrorHandler` y `KitPagosErrorCode` | Implementado | Issues #16, #51, #62; PR #25, #75; pruebas de la jerarquía de errores |
| RF-06 | Cambiar pasarela sin modificar código | `SDKConfigurator` y `GatewayFactory` | Implementado | Issues #30, #58; PR #34, #87; pruebas del configurador y ejemplo de intercambiabilidad |
| RF-07 | Reintentos con retroceso exponencial | `RetryHandler` | Implementado | Issue #57; PR #82; pruebas unitarias del manejador |
| RF-08 | Credenciales no expuestas en logs | Configurador y manejador de errores; redactor de logs del simulador | Implementado | Issues #30, #51; PR #34, #75; pruebas de sanitización |
| RF-09 | Endpoints REST por pasarela | 33 rutas de pasarela bajo `/v1/sim` | Implementado | Issues #27, #52, #53, #55, #56, #109; PR #39, #77 a #79, #86; suites por pasarela y colección Postman |
| RF-10 | Escenarios controlados configurables | Cabecera de escenario, precedencia por datos, montos y credenciales; máquinas de estado | Implementado | Issues #65, #122, #124; PR #97, #139, #143; suites de resiliencia y escenarios por dato |
| RF-11 | Estructura de error nativa por pasarela | Normalizador con `rawStatus`; fábricas de error nativas | Implementado | Issues #52, #53, #56; PR #77, #78, #86; pruebas de normalizadores |
| RF-12 | Webhook sintético hacia URL destino | Trigger, generador de firmas, despachador y emisión automática opcional | Implementado | Issue #130; PR #143; suites de trigger, autenticación, emisión y firmas |
| RF-13 | Especificación OpenAPI 3.0 en `/docs` | Registro de OpenAPI, schemas de `/v1/api` y de `/v1/sim` | Implementado | Issues #105, #106, #107; PR #137, #146, #183; pruebas de OpenAPI y de correspondencia entre schemas y respuestas |
| RF-14 | Documentación de datos de prueba | `docs/testing-data/` | Implementado | Issues #14, #84; verificación documental de los cuatro documentos |
| RF-15 | Comportamiento esperado por dato de prueba | Normalizador, fábrica de mock y documentación | Implementado | Issues #14, #109, #122; PR #143; pruebas por dato y límites declarados para Rapyd y PSE de Mercado Pago |
| RF-16 | Exponer Kit Pagos por REST | Plugin `kit-pagos-api` sobre `/v1/api` | Implementado | Issues #100 a #104, #108; PR #117 a #120, #155; suites de la capa REST y prototipo C |
| RF-17 | Tokenizar la tarjeta en el navegador | `src-browser/` con fachada y tres tokenizadores | Implementado | Issues #110, #126, #127, #130; PR #128, #159; pruebas de tokenizadores, CORS y paquete publicado |
| RF-18 | Motivo de rechazo con código y categoría | `RejectionReason` y tablas por pasarela | Implementado | Issues #122, #130, #151; PR #145, #162; pruebas de rechazo y del adaptador de Kushki |
| RF-19 | Listar bancos PSE y traducir código ACH | `getPseBanks()`, `PseBankCode` y `GET /v1/api/pse-banks` | Implementado | Issues #64, #68, #103; PR #120, #145; pruebas por adaptador y PSE de punta a punta |

**Cómo se verifica la matriz:** cada requisito implementado tiene al menos un issue cerrado; el PR figura como mergeado en GitHub; las pruebas citadas se pueden ejecutar con `npx jest` en el SDK y en el simulador, con `npm run test:sandbox` para el contrato y con `npm run typecheck` en los ejemplos. Un enlace roto o una fila sin los tres elementos no se considera implementado.

---

## 6. Inventario de artefactos

### Tabla 71: Artefactos de ingeniería y su ubicación

| Artefacto | Contenido | Ubicación |
|---|---|---|
| SRS | Especificación de requisitos, 19 requisitos funcionales | `docs/final-doc/srs/` |
| SAD | Documento de arquitectura, vistas C4, ASR, ADR y anexos | `docs/final-doc/sad/` |
| SPMP | Plan de gestión del proyecto, objetivos y metodología | `docs/final-doc/spmp/` |
| Plan de pruebas | Estrategia, casos CP-01 a CP-07 y resultados | `docs/final-doc/pruebas/` |
| Informe final | Memoria integrada de la tesis | `docs/final-doc/` |
| ADR-01 a ADR-12 | Decisiones arquitectónicas cerradas | `docs/final-doc/sad/sections/13-decisiones-arquitectonicas.tex` |
| ASR-01 a ASR-12 | Escenarios de atributos de calidad | `docs/final-doc/sad/anexos/ASR.csv` |
| Riesgos técnicos | Ocho riesgos con mitigación y contingencia | `docs/final-doc/sad/anexos/riesgos-tecnicos.csv` |
| Matriz de trazabilidad | 19 requisitos con issue, PR y pruebas | `docs/project-management/traceability-matrix.md` |
| Objetivos de la tesis | Seis objetivos específicos y prototipos | `docs/project-management/thesis-objectives.md` |
| Registro de arquitectura | 128 entradas numeradas en siete secciones | `docs/architecture/architecture-log.md` |
| Métricas CK | Umbrales, resultados y excepciones documentadas | `docs/04-metricas-y-pruebas/1-metricas-ck.md` |
| Evaluación comparativa | Seis variables medidas sobre los prototipos B y D | `docs/evaluation/informe-comparativo-fase-5.md` |
| Datos de prueba | Un documento por pasarela con nivel de evidencia | `docs/testing-data/` |
| Evidencias de prueba | Salidas, códigos y capturas de la corrida del 11/11/2026 | `docs/final-doc/pruebas/evidencias/` |
| Colección Postman | 42 peticiones y 47 aserciones en siete carpetas | `simulator-api/postman/` |

La matriz de trazabilidad es un artefacto del Definition of Done: cualquier PR que implemente o modifique un requisito funcional debe actualizar su fila en el mismo PR. Los objetivos de la tesis se mantienen en un documento aparte y se referencian desde la matriz, porque un objetivo no tiene issue ni PR por fila.

---

**Anterior:** [Flujos de Transacción](Flujos-de-Transaccion) | **Siguiente:** [Ambientes, Sandbox y Pruebas](Ambientes-Sandbox-y-Pruebas)
