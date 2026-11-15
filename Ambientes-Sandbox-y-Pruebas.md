# Ambientes, Sandbox y Pruebas

Esta página explica dónde corre cada prueba, qué se puede concluir de su resultado y qué cifras dejó la ejecución del 11 de noviembre de 2026. El principio que ordena todo es la **separación de ambientes**: una prueba que depende de un sandbox real no puede afirmar un desenlace concreto; una que corre contra el simulador sí, y por eso el simulador es la base de los casos funcionales y el único ambiente de la carga.

---

## 1. Los ambientes

### Tabla 60: Ambientes de ejecución y su uso

| Ambiente | Qué incluye | Uso en el plan |
|---|---|---|
| Local sin red | Node.js 20, dependencias instaladas, sin `.env` en la raíz | Suites del SDK y de la API de Simulación |
| Simulador local | `simulator-api` en `http://localhost:3000`, SDK compilado; las llaves del `.env`, si existen, solo viajan a ese proceso | Casos CP-01 a CP-07, escenarios e intercambiabilidad |
| Carga aislada | La app en el mismo proceso del script, en `127.0.0.1` con puerto efímero, credenciales ficticias y guardián de red | Pruebas de carga y rendimiento |
| Sandboxes reales | APIs oficiales de las cuatro pasarelas, credenciales de prueba en el `.env`, Internet | Solo pruebas de contrato; nunca carga |
| Render | `https://kit-pagos-colombia.onrender.com`, desplegado desde `devops`; plan gratuito, puede tardar en despertar | Postman y humo de `/health`, `/v1/api` y `/docs`; nunca carga |
| Prototipos locales | `http://localtest.me:4000` para B y `http://localhost:4100` para C, con `npm run start:local` | CP-04, CP-05, CP-06 y aceptación del flujo de comercio; nunca carga |
| Integración continua | `ubuntu-latest`, Node.js 20, servicios locales del job | Repetición automática de suites, paridad y compilación de documentos |

**Por qué `localtest.me`.** Mercado Pago no acepta volver a `localhost` al final de un PSE, y ese dominio público, que resuelve a `127.0.0.1`, deja que el banco devuelva al comprador a la misma máquina sin un túnel. Si la red no lo resuelve, se agrega `127.0.0.1 localtest.me` al archivo de hosts.

**Un límite del simulador desplegado.** En Render la tarjeta del prototipo B no tokeniza, porque el catálogo de hosts de `KitPagosBrowser` es cerrado y en el ambiente `simulator` apunta a `localhost:3000`. Por eso CP-05 se ejecuta con `npm run start:local` y no contra Render.

---

## 2. Tipos de prueba

### Tabla 61: Los once tipos de comprobación y su criterio de completitud

| Tipo | Herramienta | Ambiente | Criterio |
|---|---|---|---|
| Suite del SDK | Jest con `ts-jest`; `npm test` | Node 20, sin red ni credenciales | 58 suites y 1088 pruebas en verde; cobertura mínima del 80 % en cada dimensión |
| Suite de la API de Simulación | Jest con `app.inject()` de Fastify | Node 20, sin `.env` en la raíz | 54 suites y 1301 pruebas en verde; cobertura mínima del 80 % |
| Contrato contra sandboxes | Jest con `jest.sandbox.config.js`, serial y 60 s por prueba | Sandboxes reales con credenciales e Internet | 25 pruebas ejecutadas y aprobadas, o cada omisión justificada por falta de credencial |
| Escenarios del simulador | Jest y el ejemplo `simulate:scenarios` | Simulador local y SDK compilado | Código de salida 0 y cada línea con `OK` |
| Intercambiabilidad | Ejemplo `simulate:interchangeability` | Simulador local en el puerto 3000 | Las cuatro pasarelas devuelven el mismo estado normalizado, monto y referencia |
| Prototipos y paridad | Jest en A, B y D; Vitest en C; `typecheck` y script de paridad | Node 20, local o CI | Suites en verde, `typecheck` sin errores y paridad sin diferencias en el esqueleto |
| Postman local y Render | Postman o Newman con la colección versionada | Dos ambientes: local y Render | 42 peticiones y 47 aserciones en local; 40 y 45 en Render, solo en `simulator` |
| OpenAPI | Jest y revisión de `/docs`, `/docs/json` y `/docs/yaml` | Simulador local y navegador | El documento describe las rutas reales y las tres rutas responden |
| Carga y rendimiento | Autocannon como biblioteca desde `scripts/carga.ts` | Instancia en el mismo proceso, con guardián de red | 30 corridas con 0 errores, 0 respuestas no 2xx y contador del guardián en 0 |
| Integración continua | GitHub Actions: `ci.yml` y `final-doc.yml` | `ubuntu-latest`, Node 20 | Todos los trabajos en verde; un job rojo bloquea la integración |
| Documentación | `latexmk` con la plantilla común | Contenedor TeX Live o local | El PDF compila sin errores, sin referencias indefinidas y sin cajas desbordadas |

**Unitarias e integración se distinguen por un criterio comprobable.** Una suite es unitaria si prueba un módulo sin red ni puertos: sustituye `fetch`, inyecta el reloj o prueba funciones puras. Es de integración si construye la app con `buildApp()` y la recorre con `app.inject()`, o si abre un servidor en `127.0.0.1` con puerto asignado por el sistema operativo. En el simulador basta buscar `buildApp` en los archivos de prueba para separar los dos grupos.

---

## 3. Cifras de la corrida

La ejecución de referencia es del **11 de noviembre de 2026**, con el SDK 0.7.0-rc.2, la API de Simulación 0.1.0 y Node.js 22.23.4 en la máquina de la corrida.

### Tabla 62: Suites, pruebas y cobertura

| Suite | Resultado | Cobertura y métricas |
|---|---|---|
| SDK | 58 de 58 suites y 1088 de 1088 pruebas | 97,95 % sentencias, 91,80 % ramas, 98,19 % funciones, 98,50 % líneas |
| API de Simulación | 54 de 54 suites y 1301 de 1301 pruebas | 97,25 % sentencias, 89,16 % ramas, 99,08 % funciones, 97,52 % líneas; lint, `tsc` y CK en verde |
| Contrato | 4 de 4 suites y 25 de 25 pruebas, en serie | 67 s; sin pruebas omitidas |
| Ejemplos y escenarios | Intercambiabilidad, PSE de Wompi y escenarios con código 0 | Escenarios con 61 de 61 en `OK` |
| Prototipo A | 5 suites y 60 pruebas | 90,03 % sentencias, 74,11 % ramas |
| Prototipo B | 6 suites y 165 pruebas | 99,07 % sentencias, 92,33 % ramas |
| Prototipo C | 6 suites y 139 pruebas | 95,64 % sentencias, 97,43 % ramas |
| Prototipo D | 10 suites y 239 pruebas | 93,04 % sentencias, 83,11 % ramas |
| Postman local | 42 peticiones, 47 aserciones, 0 fallas | Se omite la del webhook firmado si el simulador corre sin secreto de eventos |
| Postman Render | 40 peticiones, 45 aserciones, 0 fallas | Solo ambiente `simulator`, sin la carpeta de webhooks |

**Desglose del SDK:** 56 suites unitarias con 1052 pruebas y 2 suites de integración con 36 pruebas. **Desglose del simulador:** 13 suites unitarias con 200 pruebas y 41 de integración con 1101. Once suites del simulador abren puertos efímeros: nueve para que el SDK de `/v1/api` cobre contra la misma app por `/v1/sim`, y dos para enviar y recibir webhooks por HTTP. Ninguna sale de la máquina.

---

## 4. Casos de aceptación

### Tabla 63: Casos de aceptación CP-01 a CP-07

| Caso | Qué demuestra | Ambiente | Resultado |
|---|---|---|---|
| CP-01 | Un mismo pago de tarjeta por las cuatro pasarelas | Simulador local | Aprobado tras corregir DEF-01 |
| CP-02 | PSE de Wompi con redirección y consulta de estado | Simulador local | Aprobado |
| CP-03 | Motivo de rechazo normalizado en Kushki y Mercado Pago | En memoria | Aprobado |
| CP-04 | Un webhook firmado actualiza el historial de la orden | Simulador local y prototipo B | Aprobado tras corregir DEF-02 |
| CP-05 | Tokenización de la tarjeta en el navegador | Simulador local, prototipo B y navegador | Aprobado |
| CP-06 | API REST `/v1/api` de extremo a extremo | Simulador local, prototipo C y Render | Aprobado |
| CP-07 | Reintentos con retroceso exponencial | En memoria y simulador local | Aprobado |

Los siete quedaron aprobados, ninguno bloqueado ni omitido. Los casos se ejecutaron con los puertos 4817, 4827 y 4837 porque los habituales estaban reservados; en las peticiones solo cambió el puerto. La corrida se hizo en un worktree sin `.env`, y las credenciales que algún caso necesitaba se pasaron por variables de entorno con valores ficticios.

### 4.1. Los dos defectos

### Tabla 64: Registro de defectos

| ID | Caso | Severidad | Descripción | Componente | Estado |
|---|---|---|---|---|---|
| DEF-01 | CP-01 | Baja | Mercado Pago devuelve el estado nativo `processed`, no `approved`, como decían el paso 2, el ejemplo de intercambiabilidad, el README y la documentación de ejemplos. El SDK lo normalizaba bien | Documentación y ejemplo | Corregido; CP-01 pasó en la nueva corrida |
| DEF-02 | CP-04 | Baja | La precondición pedía `WOMPI_EVENTS_SECRET`, pero el simulador solo arma ese secreto con el perfil completo de Wompi, que exige también `WOMPI_PUBLIC_KEY` y `WOMPI_PRIVATE_KEY`; sin ellas el trigger responde `409 WEBHOOK_SECRET_NOT_CONFIGURED` | Plan de pruebas | Corregido; CP-04 pasó en la nueva corrida |

Ningún defecto de severidad alta quedó abierto. Un defecto se cierra cuando la prueba que lo detectó vuelve a pasar y la evidencia queda enlazada en su fila.

---

## 5. Carga y rendimiento

La carga mide cómo responde la API bajo concurrencia y comprueba que no falla. No fija umbrales de latencia, porque el SRS no los define; las latencias se informan y no deciden el resultado.

**Cómo se aísla.** El script construye la app con `buildApp()` y credenciales ficticias, la pone a escuchar en `127.0.0.1` con puerto efímero y apunta el SDK interno a esa misma instancia. Aborta si encuentra un `.env` en la raíz o variables de pasarela en el proceso, rechaza cualquier escenario que declare `sandbox` o `production` y envuelve `fetch` con un guardián que bloquea todo host que no sea de loopback. Antes de cargar, el guardián se autoprueba contra `example.invalid`; si no la bloquea, la corrida no vale.

**Perfil.** Por escenario hay 5 s de calentamiento descartados y 30 s de medición, con 10 y 50 conexiones, sin pipelining, y tres repeticiones por combinación: 30 corridas, unos 18 minutos.

### Tabla 65: Resultados de carga, mediana de tres repeticiones de 30 s

| Escenario | Conexiones | Peticiones/s | p50 (ms) | p95 (ms) | p99 (ms, mín.–máx.) |
|---|---|---|---|---|---|
| E1 `GET /health` | 10 | 18 477 | 0,45 | 0,83 | 1,35 (1,23–1,68) |
| E1 `GET /health` | 50 | 12 687 | 2,65 | 8,11 | 13,18 (8,26–17,71) |
| E2 `GET /v1/api/gateways` | 10 | 18 017 | 0,51 | 0,75 | 1,18 (1,06–1,58) |
| E2 `GET /v1/api/gateways` | 50 | 17 484 | 2,70 | 3,57 | 4,70 (4,40–6,08) |
| E3 bancos PSE | 10 | 3 992 | 2,09 | 4,61 | 7,58 (6,74–7,70) |
| E3 bancos PSE | 50 | 3 769 | 11,63 | 22,97 | 33,23 (32,26–44,63) |
| E4 consulta de un cobro | 10 | 4 487 | 1,55 | 4,84 | 8,28 (5,00–11,67) |
| E4 consulta de un cobro | 50 | 5 772 | 7,84 | 10,79 | 20,01 (14,63–22,00) |
| E5 `POST /v1/api/payments` | 10 | 2 660 | 3,28 | 5,77 | 7,38 (7,30–18,09) |
| E5 `POST /v1/api/payments` | 50 | 2 371 | 19,87 | 26,91 | 46,12 (43,57–54,95) |

Las 30 corridas terminaron con 0 errores, 0 respuestas que no fueran 2xx y el contador del guardián en 0; se midieron 8 181 054 peticiones. Autocannon y la API corrieron en el mismo proceso, en un Apple M4 de 10 núcleos, así que las cifras son de esa máquina y no se comparan con otras. El RSS llegó a 524 MB en E5, porque cada corrida crea decenas de miles de cobros en memoria que se vacían antes de la siguiente.

---

## 6. Métricas CK

Las cuatro métricas de Chidamber y Kemerer se calculan en cada revisión y son la variable 3 del experimento. `npm run metrics` sale con código 1 si una clase viola un umbral sin excepción documentada, y desde el issue #153 corre en CI.

### Tabla 66: Umbrales y resultado de las métricas CK

| Métrica | Qué mide | Umbral | Resultado |
|---|---|---|---|
| WMC | Suma de la complejidad ciclomática de todos los métodos y constructores | ≤ 20 | SDK: 35 clases, todas dentro salvo `Amount` (23, excepción) |
| MAX_CC | La complejidad más alta entre los métodos | ≤ 10 | SDK: máximo 10 en `KitPagos` y `RapydResponseNormalizer`, dentro del umbral |
| CBO | Clases externas distintas en las firmas | ≤ 5 | `Transaction` en 7 y cinco clases en 6, todas con excepción; simulador: `KitPagosProvider` en 7 |
| RFC | Métodos propios más nombres de método distintos invocados | ≤ 20 | SDK: máximo 18 en `Amount`, dentro del umbral |

**Las excepciones son cuatro y cada una enlaza al punto del registro que la justifica.** `Amount` por WMC: veintitrés es la suma de doce métodos cuya complejidad máxima es 4; no hay un método complejo, hay muchas operaciones pequeñas, y la señal que aplica es MAX_CC. `Transaction` por CBO: es la única entidad y se construye con siete tipos del dominio. Los cuatro adaptadores y la fachada por CBO 6: al agregar `getPseBanks()` al puerto, las cinco clases que nombran `PseBank` subieron de 5 a 6 de golpe. `KitPagosProvider` del simulador por CBO 7: cinco de sus siete tipos son datos sin comportamiento.

**La historia que importa.** Durante un tiempo el script calculó WMC como conteo de métodos. Con esa fórmula, una clase con un único método de 360 líneas y cuatro `switch` anidados puntuaba WMC 1, el mejor valor del SDK: la métrica era ciega a la complejidad y premiaba concentrar código. La corrección a la definición canónica hizo visible la violación y forzó a dividir el normalizador en una implementación por pasarela. **Una métrica mal definida es peor que ninguna**, porque da falsa sensación de control.

---

## 7. Las seis variables del experimento

El experimento compara el prototipo B, que usa el SDK, con el prototipo D, que integra las cuatro pasarelas a mano. Se midieron sobre el commit `eabba18`.

### Tabla 67: Seis variables medidas en los prototipos B y D

| Variable | Prototipo D (control) | Prototipo B (tratamiento) | Efecto |
|---|---|---|---|
| Líneas de código de integración | 1 308 LOC (1 191 TS, 117 JS) | 310 LOC (298 TS, 12 JS) | −76,30 %, 998 líneas menos |
| Costo de agregar cada pasarela | +1 042 líneas en `src/payments` para tres pasarelas | +67 líneas para las mismas tres | −93,57 % de líneas añadidas |
| Métricas CK por archivo | WMC total 375, máximo 94; MAX_CC 19; RFC total 217 | WMC total 66, máximo 47; MAX_CC 10; RFC total 44 | −82,40 % en WMC y −47,37 % en MAX_CC; el CBO promedio sube de 5,67 a 7,0 |
| Conceptos nativos expuestos | 10 identificadores distintos y 18 ocurrencias en código | 0 identificadores y 0 ocurrencias | Ninguno de los 14 identificadores del catálogo aparece en el código de pagos de B |
| Pasarelas alcanzables | 4 de 4, con tarjeta y PSE | 4 de 4, con tarjeta y PSE | Paridad funcional completa |
| Cobertura de pruebas | 90,03 % sentencias, 81,08 % ramas | 100 % sentencias, 97,59 % ramas | +9,97 y +16,51 puntos porcentuales |

**Cómo se leen estas cifras.** El CBO promedio de B es mayor porque su código de pagos habla con más tipos del SDK por archivo, no porque esté peor diseñado; la comparación de acoplamiento que importa es la del consumidor frente a los tipos nativos, y esa la mide la variable 4. Las cifras de líneas son de `cloc` sobre `src/payments`; las del costo de agregar son líneas de diff (`git show --numstat`), incluidas comentarios y líneas en blanco, y no deben confundirse con las anteriores. La cobertura de B es mayor con menos pruebas porque su código de integración es mucho menor. La única diferencia funcional declarada es el PSE de Kushki: UAT lo deja en `initializedTransaction` y el simulador lo aprueba con un webhook firmado.

---

## 8. Dónde está la evidencia

### Tabla 68: Rutas de evidencia de la ejecución

| Carpeta | Qué contiene |
|---|---|
| `evidencias/cp-01` a `evidencias/cp-07` | Salida de consola, código de salida y capturas de interfaz cuando aplica; en CP-01 y CP-04 quedan la corrida fallida y la nueva, con prefijo `reejecucion` |
| `evidencias/contrato` | Salida de la corrida única de contrato, con nombre y estado de cada prueba, sin llaves, cabeceras ni cuerpos |
| `evidencias/suites` | Resumen de suites con cobertura, paridad y `typecheck` de prototipos y ejemplos, y rutas de OpenAPI |
| `evidencias/postman` | Reporte de la colección completa en local y de la corrida contra Render, que registra qué secretos usó sin sus valores |
| `evidencias/carga` | Un JSON por corrida, la tabla de medianas, la salida de consola y las mutaciones de las guardas |

Cada archivo lleva en su nombre la fecha de la corrida, `2026-11-11`. No hay credenciales reales, tokens de pasarela ni datos personales: las credenciales que aparecen son ficticias, la salida de contrato no incluye las llaves con que corrió, las tarjetas son las de prueba y los datos del pagador son inventados.

---

## 9. Cómo reproducir

```bash
# Suites sin red
cd sdk && npm test
cd simulator-api && npm test

# Contrato contra sandboxes (requiere .env; sin él se omiten)
cd sdk && npm run test:sandbox

# Escenarios e intercambiabilidad (requiere el simulador en el puerto 3000)
cd examples && npm run simulate:scenarios
cd examples && npm run simulate:interchangeability

# Carga aislada (requiere un checkout sin .env)
cd simulator-api && npx ts-node --transpile-only scripts/carga.ts

# Métricas CK del SDK y del simulador
cd sdk && npm run metrics
cd sdk && npm run metrics -- --root ../simulator-api/src --tsconfig ../simulator-api/tsconfig.json --exceptions ../simulator-api/ck-exceptions.json --mode guard
```

**Criterio de salida del plan.** El plan se considera ejecutado cuando los siete casos tienen resultado registrado, las suites de la corrida están en verde, las pruebas de contrato se ejecutaron o se justificó su omisión, la carga cumplió su criterio de completitud y no queda ningún defecto de severidad alta sin decisión.

---

**Anterior:** [Artefactos de Ingeniería](Artefactos-de-Ingenieria) | **Siguiente:** [Guía de Desarrollo](Guia-de-Desarrollo)
