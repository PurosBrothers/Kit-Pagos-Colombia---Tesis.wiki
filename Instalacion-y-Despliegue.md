# Instalación y Despliegue

Esta página explica cómo levantar el proyecto completo en una máquina local, cómo se despliega la API de Simulación en la nube y cómo se verifica el servicio con la colección de Postman. Es el punto de partida operativo: no explica arquitectura ni lógica de negocio.

---

## 1. Requisitos

### Tabla 2: Requisitos del entorno de desarrollo

| Requisito | Versión o condición | Nota |
|---|---|---|
| Node.js | 20 o superior | El CI corre sobre Node 20 y es el piso garantizado; el SDK compila a ES2020 y declara compatibilidad desde Node 18 |
| npm | El del repositorio | No se usa yarn ni pnpm; el `package-lock.json` versionado es de npm |
| Git | Con la política de ramas del proyecto | Las ramas de trabajo salen de `devops`, no de `main` |
| Credenciales de pasarela | Solo para pruebas de contrato | Sin ellas, las suites de sandbox se saltan en silencio |

Cada paquete de código tiene su propio `package.json` y su propio `node_modules`. No hay workspaces de npm: se instala por carpeta.

---

## 2. Puesta en marcha en cuatro pasos

El orden importa: el paquete de ejemplos consume el SDK desde `dist/`, así que si el SDK no está compilado, los ejemplos no arrancan.

```bash
# 1. El SDK: instalar y compilar
cd sdk && npm install && npm run build

# 2. La API de Simulación: instalar y dejarla corriendo en su propia terminal
cd simulator-api && npm install && npm run dev
#    Queda escuchando en http://localhost:3000

# 3. Los ejemplos: instalar en otra terminal
cd examples && npm install

# 4. Correr cualquier ejemplo
npm run simulate:wompi
```

Dos advertencias que explican casi todos los errores de la primera vez:

- **`sdk/dist/` no está versionado.** Se genera con `npm run build`. Un `dist/` viejo hace que el `typecheck` de los ejemplos pase contra una API que ya no existe.
- **El paquete de ejemplos depende del SDK por ruta de archivo** (`"kit-pagos-colombia": "file:../sdk"`) y lo importa por su nombre público, nunca por rutas relativas hacia `sdk/src`. Así, cualquier tipo que falte en la superficie pública rompe la compilación de los ejemplos de inmediato.

Para confirmar que la API quedó viva:

```bash
curl http://localhost:3000/health
# {"status":"ok"}
```

---

## 3. Scripts disponibles

### Tabla 3: Comandos del SDK

| Comando | Qué hace |
|---|---|
| `npm test` | Pruebas unitarias con Jest; excluye las de sandbox. Umbral de cobertura del 80 % en ramas, funciones, líneas y sentencias |
| `npm run test:sandbox` | Pruebas de contrato contra los sandboxes reales. Sin credenciales se saltan solas |
| `npm run lint` | ESLint sobre todo el paquete |
| `npm run build` | Borra `dist/` y compila con `tsconfig.build.json`, que excluye las pruebas |
| `npm run metrics` | Métricas CK (WMC, CBO, RFC, MAX_CC) con `ts-morph`; sale con código 1 si alguna clase viola un umbral |
| `npm run check:readme` | Extrae los bloques TypeScript del `README.md` y los compila contra `dist/`. Requiere `build` previo |
| `npm run check:published` | Instala `kit-pagos-colombia` desde npm en un directorio temporal y compila un programa contra él. Necesita red |

### Tabla 4: Comandos de la API de Simulación

| Comando | Qué hace |
|---|---|
| `npm run dev` | Levanta el servidor con `ts-node-dev`, que reinicia solo al guardar |
| `npm test` | Pruebas de rutas con `app.inject()` de Fastify; no abre puerto |
| `npm run lint` | ESLint |
| `npm run build` y `npm start` | Compilar y correr la versión compilada, que es como se despliega |

### Tabla 5: Comandos del paquete de ejemplos

| Comando | Qué hace |
|---|---|
| `npm run typecheck` | `tsc --noEmit` contra los tipos publicados del SDK; no necesita el simulador |
| `npm run simulate:wompi` | Pago con tarjeta en Wompi; nace `PENDING` y se resuelve al consultar |
| `npm run simulate:wompi-pse` | PSE en Wompi; devuelve redirección pendiente |
| `npm run simulate:mercadopago` | Pago con tarjeta en Mercado Pago |
| `npm run simulate:mercadopago-pse` | PSE en Mercado Pago; exige más datos del pagador |
| `npm run simulate:rapyd` | Pago con tarjeta en Rapyd |
| `npm run simulate:rapyd-pse` | PSE en Rapyd; crea el cliente antes del pago |
| `npm run simulate:kushki` | Pago con tarjeta en Kushki, con desglose tributario |
| `npm run simulate:kushki-pse` | Transfer In de Kushki |
| `npm run simulate:pse-bancos` | Lista de bancos PSE de las cuatro pasarelas; no cobra |
| `npm run simulate:interchangeability` | El mismo pago por las cuatro pasarelas, verificado por código |
| `npm run simulate:scenarios` | Rechazos y errores provocados solo con datos, sin cabeceras de escenario |
| `npm run demo` | Demo interactiva que muestra la petición y la respuesta reales |

---

## 4. Cómo verificar un cambio antes del pull request

```bash
cd sdk && npx jest && npm run lint && npm run metrics && npm run build && npm run check:readme
cd sdk && npm run metrics -- --root ../simulator-api/src --tsconfig ../simulator-api/tsconfig.json --exceptions ../simulator-api/ck-exceptions.json --mode guard
cd simulator-api && npx jest && npm run lint
cd examples && npm run typecheck
```

Si el cambio toca un adaptador, además hay que correr el ejemplo correspondiente contra el simulador. Ejecutar contra el simulador y contra los sandboxes reales encontró defectos que las pruebas unitarias no veían.

**Qué corre en CI.** El flujo de GitHub Actions usa Node 20 y dos trabajos principales:

- **sdk:** `npm ci` → `lint` → `test -- --coverage` → `metrics` → `build` → `npm pack --dry-run`.
- **simulator-api:** `npm ci` → `lint` → `test -- --coverage` → `npm ci` en `sdk/` → `metrics` en modo guarda sobre `simulator-api/src`.

**Fuera de CI quedan tres cosas** que hay que correr a mano: `npm run check:readme`, `npm run test:sandbox` y la ejecución de los ejemplos. Un pull request puede estar verde en GitHub y romper igual un fragmento del README.

---

## 5. Variables de entorno

En la raíz hay un `.env.example` que se copia a `.env`, el cual está en `.gitignore`. Tiene tres secciones: credenciales de los paneles, llaves de sandbox de cada pasarela y variables de la API de Simulación.

### Tabla 6: Variables de entorno de la API de Simulación

| Variable | Para qué |
|---|---|
| `PORT`, `HOST` | Puerto e interfaz de escucha; sin valor son `3000` y `0.0.0.0` |
| `API_AUTH_TOKEN` | Token Bearer exigido en `/v1/api` y en el trigger de webhooks; sin él el servidor arranca en modo abierto |
| `SIMULATOR_SDK_BASE_URL` | URL base que usan las instancias del SDK creadas por la API; sin valor apunta al propio proceso |
| `SIMULATOR_PUBLIC_ORIGIN` | Origen canónico de las URL que el simulador entrega (páginas de banco, checkout, permalinks) |
| `SIMULATOR_TRUST_FORWARDED_FOR` | Toma la IP del pagador de `X-Forwarded-For` |
| `WEBHOOK_TOLERANCE_SECONDS` | Ventana contra reenvíos de `POST /v1/api/webhooks/:gateway`; por omisión 300, `0` la desactiva |
| `SIMULATOR_WEBHOOK_TARGET_URL` | Destino de los webhooks emitidos; sin destino no sale ninguno |
| `SIMULATOR_SLOW_RESPONSE_MS` | Espera del escenario `SLOW`; por omisión 35 000 ms |

La resolución de ambiente se declara por petición con la cabecera `x-kit-pagos-environment` (`simulator`, `sandbox` o `production`). Las variables `<PASARELA>_BASE_URL` fueron eliminadas: la API resuelve la URL desde un catálogo cerrado embebido en el SDK. Contra `simulator` usa las credenciales del servidor; contra `sandbox` permite el respaldo del servidor advirtiendo en `x-kit-pagos-warning`; contra `production` exige credenciales del cliente en `x-gateway-*` y responde `401` si faltan.

Si el `.env` no tiene llaves de una pasarela, sus pruebas de contrato se saltan en silencio en lugar de fallar. Una suite que se salta entera se ve igual de verde que una que pasa, así que conviene leer la salida y confirmar que corrió.

---

## 6. Despliegue en Render

El despliegue está formalizado como Infraestructura como Código mediante el Blueprint `render.yaml` en la raíz del repositorio. No existe `Dockerfile` ni `docker-compose`: el servicio corre como web service nativo de Node.

### Diagrama 2: Arquitectura de despliegue en Render

```mermaid
flowchart TD
    subgraph GitHub["Repositorio GitHub"]
        DEV["Rama devops"] --> HOOK["Deploy Hook / Auto Deploy"]
    end

    subgraph Render["Render (region Oregon)"]
        PROXY["Proxy inverso y terminacion TLS"]
        CONTAINER["Contenedor Fastify (Node 20) puerto 10000"]
        SECRETS["Secret File /etc/secrets/.env"]
        PROXY -- "HTTP interno :10000" --> CONTAINER
        SECRETS -. "Montaje seguro" .-> CONTAINER
    end

    subgraph Clientes["Consumidores"]
        POSTMAN["Postman / Newman"]
        SDK["SDK Kit Pagos y comercios"]
        LANDING["Landing y jurado"]
    end

    POSTMAN --> PROXY
    SDK --> PROXY
    LANDING --> PROXY
```

### Tabla 7: Parámetros del servicio en Render

| Parámetro | Valor |
|---|---|
| Servicio | Web Service (`type: web`) |
| Nombre | `kit-pagos-colombia` |
| URL pública | `https://kit-pagos-colombia.onrender.com` |
| Documentación OpenAPI | `https://kit-pagos-colombia.onrender.com/docs` |
| Healthcheck | `/health`, con HTTP 200 y `{"status":"ok"}` |
| Rama de despliegue | `devops` |
| Runtime | Node.js 20.x |
| Directorio raíz | `simulator-api` |
| Comando de construcción | `npm ci && npm run build` |
| Comando de arranque | `npm start` |
| Región | Oregon |
| Plan | Free |

### 6.1. Gestión de secretos

- Todos los archivos `.env` locales están ignorados en `.gitignore`.
- En `render.yaml`, las credenciales sensibles están marcadas con `sync: false`.
- Render permite un Secret File que, en tiempo de ejecución, queda en `/etc/secrets/.env`.

`CredentialResolver.loadServerEnv()` no usa `dotenv`: recorre cuatro rutas en orden y lee todas las que existen. De cada clave se queda con el primer valor que encuentra, y al final el entorno del proceso gana sobre todos los archivos. En Render, una variable de la sección «Environment» gana sobre el Secret File.

Desde el 11 de noviembre de 2026, Render tiene `API_AUTH_TOKEN` en el Secret File, y `/v1/api` y el trigger de webhooks exigen `Authorization: Bearer <token>`. Permanecen abiertos `/health`, la documentación de `/docs` y `/v1/sim`, salvo el trigger.

### 6.2. Terminación TLS y URLs públicas

Render termina el cifrado TLS en el borde y reenvía la petición al contenedor en `http://`. Para que las URLs generadas por el simulador no salgan con el protocolo interno, `SIMULATOR_PUBLIC_ORIGIN` fija el prefijo canónico. Al arrancar, `parsePublicOrigin()` valida que sea una URL HTTP/HTTPS válida, sin credenciales incrustadas y sin ruta.

### Diagrama 3: Flujo de integración y despliegue continuo

```mermaid
flowchart LR
    F["Rama feat/ o docs/"] --> PR["Pull Request hacia devops"]
    PR --> CI["GitHub Actions: lint, test, metrics, build"]
    CI -->|"verde y aprobado"| MERGE["Merge a devops"]
    MERGE --> RENDER["Render detecta el commit"]
    RENDER --> BUILD["npm ci && npm run build"]
    BUILD --> START["npm start y healthcheck /health"]
    START --> LIVE["Servicio publicado"]
```

---

## 7. Colección de Postman

La colección vive en `simulator-api/postman/` y cubre la totalidad de los endpoints expuestos por la API de Simulación.

### Tabla 8: Carpetas de la colección Postman

| Carpeta | Contenido |
|---|---|
| 00. Diagnóstico | `GET /health` |
| 01. Capa REST Kit Pagos (`/v1/api`) | Listado de pasarelas, creación y consulta de pagos, bancos PSE |
| 02. Wompi (`/v1/sim/wompi`) | Merchant, términos, instituciones PSE, redirección, tokens, transacciones |
| 03. Mercado Pago (`/v1/sim/mercadopago`) | Medios de pago, tokens de tarjeta, pagos y órdenes de tarjeta y PSE |
| 04. Rapyd (`/v1/sim/rapyd`) | Métodos por país, clientes, pagos, checkout y página de banco |
| 05. Kushki (`/v1/sim/kushki`) | Lista de bancos, token, inicio y estado de transferencia, tarjeta y cargos |
| 06. Webhooks | Trigger de webhook sintético y verificación por la API REST |

La colección tiene **42 peticiones y 47 aserciones**. Encadena identificadores de forma dinámica entre solicitudes y calcula firmas criptográficas en los pre-request: SHA-256 para Wompi y HMAC-SHA256 en Base64 para Rapyd.

```bash
# Contra el simulador local
npx newman run simulator-api/postman/kit-pagos-simulator.postman_collection.json \
  -e simulator-api/postman/local.postman_environment.json

# Contra Render, con el token en línea y sin escribirlo en disco
npx newman run simulator-api/postman/kit-pagos-simulator.postman_collection.json \
  -e simulator-api/postman/render.postman_environment.json \
  --env-var "apiAuthToken=<token de Render>"
```

La corrida más reciente contra Render, del 11 de noviembre de 2026, dio 40 de 40 peticiones y 45 de 45 aserciones, solo en el ambiente `simulator` y sin la carpeta de webhooks.

---

## 8. Solución de problemas

- **La primera petición tarda entre 30 y 50 segundos.** El plan gratuito de Render duerme la instancia tras 15 minutos de inactividad. Espere el arranque en frío; luego las respuestas rondan 180–250 ms.
- **Los ejemplos fallan con `CONNECTION_FAILED`.** La API de Simulación no está corriendo. Ejecute `cd simulator-api && npm run dev`.
- **El `typecheck` de ejemplos falla tras cambiar el SDK.** `dist/` está viejo. Ejecute `cd sdk && npm run build`.
- **`/v1/api` responde `401`.** Falta el token Bearer o está mal configurado. Envíe `Authorization: Bearer <token>` o revise `API_AUTH_TOKEN`.
- **Las pruebas de sandbox salen verdes sin correr.** Faltan credenciales y se saltan en silencio. Revise la salida y confirme que las suites se ejecutaron.
- **`403` o `402` inesperado al cobrar.** Se usó una credencial o un dato de prueba de otra pasarela. Consulte [Catálogo de Pasarelas](Catalogo-de-Pasarelas) y [Ambientes, Sandbox y Pruebas](Ambientes-Sandbox-y-Pruebas).

---

**Anterior:** [Inicio](Home) | **Siguiente:** [Inicio Rápido](Inicio-Rapido)
