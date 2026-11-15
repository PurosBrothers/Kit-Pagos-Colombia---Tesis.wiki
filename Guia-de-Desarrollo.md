# Guía de Desarrollo

Esta página reúne las reglas para trabajar en el repositorio: cómo se escriben los commits, cómo se nombran las ramas, qué exige un pull request y qué comandos hay que correr antes de abrirlo. Está dirigida a quien va a modificar el código, no a quien solo va a consumir el SDK.

---

## 1. Convención de commits

El proyecto sigue [Conventional Commits](https://www.conventionalcommits.org/). **El mensaje se escribe en inglés**, sin importar el idioma de la documentación.

```text
<type>(<scope>): <short summary>

<cuerpo opcional>

<footer opcional>
```

- **type**: qué tipo de cambio es.
- **scope**: qué parte del repositorio afecta, entre paréntesis.
- **summary**: descripción breve en imperativo, en minúsculas, sin punto final, idealmente en menos de 72 caracteres.
- **body**: explica por qué se hizo el cambio; se recomienda ajustar las líneas a unos 100 caracteres y dejar una línea en blanco antes del cuerpo.
- **footer**: referencias a issues, cambios que rompen compatibilidad (`BREAKING CHANGE: ...`) o identificadores de ADR y ASR.

### Tabla 81: Tipos de commit

| Tipo | Para qué |
|---|---|
| `feat` | Funcionalidad o capacidad nueva |
| `fix` | Corrección de un error |
| `refactor` | Cambio que no corrige un error ni agrega funcionalidad, por ejemplo para alinearse con el SAD |
| `docs` | Cambios solo de documentación, incluidos comentarios de código como cambio principal |
| `test` | Agregar o corregir pruebas |
| `style` | Formato, espacios o nombres que no cambian el comportamiento |
| `perf` | Mejora de rendimiento |
| `build` | Herramientas de construcción, dependencias o configuración de paquetes |
| `ci` | Pipelines de integración o automatización |
| `chore` | Mantenimiento que no encaja en otro tipo |

### Tabla 82: Alcances permitidos

| Scope | Ruta |
|---|---|
| `sdk` | `sdk/` |
| `api` | `simulator-api/` |
| `docs` | `docs/` |
| `repo` | Configuración y archivos de nivel raíz |

Si un commit toca más de un scope, se elige el que mejor represente la intención principal; el scope se omite solo cuando el cambio es realmente transversal.

**Reglas adicionales:**

- Cada commit representa un solo cambio lógico; no se agrupan cambios no relacionados.
- No se incluyen atribuciones de herramientas, trailers de coautoría ni firmas generadas automáticamente. Todos los commits quedan atribuidos al desarrollador que revisó y aprobó el cambio.
- Cuando el cambio lo impulse un ASR o un ADR, se menciona su identificador en el cuerpo o el footer para conservar la trazabilidad.

**Ejemplos:**

```text
feat(sdk): add createPayment method to KitPagos facade
fix(api): correct HMAC-SHA256 signature check for Mercado Pago mocks
refactor(sdk): align domain structure with SAD section 15
docs(docs): update layers-and-components.md after domain refactor
test(sdk): add unit tests for Amount and Currency value objects
chore(repo): add commit message guidelines
```

---

## 2. Política de ramas

### Tabla 83: Ramas del repositorio

| Rama | Papel | Reglas |
|---|---|---|
| `main` | Rama protegida y siempre desplegable | Nadie hace push directo ni mergea una rama de trabajo aquí; solo recibe merges desde `devops` mediante un PR de cierre de iteración o hito |
| `devops` | Rama de integración permanente | Es donde vive el trabajo en curso; todas las ramas de trabajo nacen aquí y vuelven aquí por PR revisado |
| Ramas de trabajo | Cambio concreto | Nacen de `devops`, con prefijo del tipo de cambio, descripción corta en kebab-case y, si existe, el número del issue |

**Nombres de rama:**

```text
feature/12-create-payment-endpoint
fix/45-wompi-signature-mismatch
docs/update-sad-domain-model
refactor/align-domain-with-sad
test/6-simulator-api-test-framework
```

Una rama de trabajo vive el tiempo mínimo necesario. Cuando el PR se mergea a `devops`, se elimina en local y en el remoto. Si `devops` avanza mientras se trabaja en la rama, se actualiza con `git rebase devops`, o con `git merge devops` si la rama ya se compartió.

---

## 3. Issues y pull requests

**Antes de empezar:** el issue se asigna y se mueve a «En progreso». El trabajo se referencia en la descripción del PR con `Closes #N` o `Refs #N`.

**Cierre del issue.** GitHub solo cierra un issue automáticamente cuando el PR se mergea a la rama por defecto, y la mayoría de los PR se mergean a `devops`; en la práctica hay que cerrarlo a mano con un comentario que explique la solución y enlace el commit o el PR. Si el PR avanza el issue pero no lo resuelve, se usa `Refs #N` y se deja abierto con lo pendiente. Si el trabajo queda bloqueado, se comenta la razón en el issue en lugar de dejarlo en silencio.

**Contenido mínimo de la descripción de un PR:**

- **Summary:** qué cambia y por qué, en dos a cuatro líneas.
- **Changes:** lista de los cambios principales.
- **Related issues / ASR / ADR:** número de issue y, si aplica, el identificador del ASR o ADR.
- **Test plan:** cómo se verificó, con pruebas automatizadas, pasos manuales o ambos.

**Reglas de merge:** el título sigue el formato `type(scope): summary` en inglés; se exige al menos una revisión aprobada; no se mergea con CI en rojo ni con conflictos sin resolver; se prefiere squash merge para ramas con muchos commits intermedios.

---

## 4. Definition of Done

### Tabla 84: Las cinco condiciones del Definition of Done

| Condición | Qué exige |
|---|---|
| 1 | El pull request fue aprobado por al menos un integrante distinto al autor |
| 2 | Las pruebas automatizadas relevantes pasan en CI, con cobertura igual o superior al 80 % |
| 3 | El issue está cerrado, con un comentario que explica la solución y enlaza el cambio |
| 4 | WMC ≤ 20, CBO ≤ 5, RFC ≤ 20 y MAX_CC ≤ 10 en las clases modificadas |
| 5 | La matriz de trazabilidad se actualizó para reflejar el requisito como implementado |

**Un requisito solo se considera terminado cuando se cumplen las cinco a la vez.** La condición 5 obliga a que cualquier PR que implemente, modifique o cierre un requisito funcional actualice su fila en la matriz, con estado, issue, PR y pruebas. Sin esa fila, el requisito no se considera implementado.

---

## 5. Verificación antes del pull request

### Tabla 85: Comandos de verificación por paquete

| Paquete | Comandos | Qué comprueba |
|---|---|---|
| SDK | `npm test`, `npm run lint`, `npm run metrics`, `npm run build`, `npm run check:readme` | Pruebas, estilo, umbrales CK, compilación y que los bloques del README compilen contra `dist/` |
| SDK, contrato | `npm run test:sandbox` | Contrato contra los sandboxes reales; sin credenciales se omite |
| API de Simulación | `npm test`, `npm run lint`, `npm run build` | Rutas con `app.inject()`, estilo y compilación |
| API de Simulación, CK | `npm run metrics -- --root ../simulator-api/src --tsconfig ../simulator-api/tsconfig.json --exceptions ../simulator-api/ck-exceptions.json --mode guard` | Umbrales CK del simulador con su propio registro de excepciones |
| Ejemplos | `npm run typecheck` | Tipos publicados del SDK sin ejecutar el simulador |
| Ejemplos, contra el simulador | `npm run simulate:wompi`, `npm run simulate:interchangeability`, `npm run simulate:scenarios` | Comportamiento real del paquete publicado |
| Documentación | `latexmk` con la plantilla común | Compilación sin referencias indefinidas ni cajas desbordadas |

**Qué corre en CI y qué no.** El flujo de GitHub Actions ejecuta lint, pruebas con cobertura, métricas CK, build, `check:readme`, `npm pack --dry-run`, los ejemplos, el simulador, la landing, los prototipos, la paridad de esqueleto y la compilación de los cinco documentos finales. Fuera de CI quedan `npm run test:sandbox`, la ejecución de los ejemplos y la corrida de carga. Un PR puede estar verde en GitHub y romper igual un fragmento del README.

**El orden importa en local.** El paquete de ejemplos consume el SDK desde `dist/`, así que un `dist/` viejo hace que el `typecheck` pase contra una superficie que ya no existe. Si se cambió el SDK: `cd sdk && npm run build` antes de verificar los ejemplos.

**Si el cambio toca un adaptador**, además de las suites hay que correr el ejemplo correspondiente contra el simulador. Ejecutar contra el simulador y contra los sandboxes reales encontró defectos que las pruebas unitarias no veían.

---

## 6. Los prototipos

Los cuatro prototipos son proyectos independientes dentro de `prototypes/`. B y D son el par de medición del experimento; A y C demuestran alcances adicionales y no participan de la comparación formal con métricas CK.

### Tabla 86: Prototipos y qué demuestra cada uno

| Prototipo | Carpeta | Caso | Patrón | Papel |
|---|---|---|---|---|
| A | `prototypes/checkout-con-sdk-solo-back/` | Tienda «Austral Mate», con el SDK solo en el servidor y tokenización por `fetch` | P1 sin módulo de navegador | Demuestra OE-03 |
| B | `prototypes/checkout-con-sdk-front-back/` | Tienda de vinos «La Bodega de Chapinero» | P1, backend hacia SDK | Tratamiento del experimento; demuestra OE-03 y OE-06 |
| C | `prototypes/checkout-frontend-rest/` | El mismo cobro desde un navegador contra `/v1/api` | P2, frontend hacia REST hacia SDK | Demuestra OE-03 y OE-04 |
| D | `prototypes/checkout-sin-solucion/` | Tienda «La Candelaria Cómics», integración directa | Ninguno del framework; APIs nativas | Control del experimento; demuestra OE-06 |

**B y D comparten esqueleto a propósito.** Todo lo que no es integración de pagos es idéntico entre los dos, y el script `prototypes/check-skeleton-parity.sh` verifica que no haya diferencias en servidor, contrato, webhooks, configuración ni dependencias. Las vitrinas son una excepción declarada: cada tienda tiene su propio aspecto.

**Cómo se levantan.** B y D usan `npm run start:local` y quedan en `http://localtest.me:4000`; C queda en `http://localhost:4100`. El dominio `localtest.me` resuelve a `127.0.0.1` y permite que Mercado Pago devuelva al comprador a la máquina local al final de un PSE, porque esa pasarela no acepta volver a `localhost`.

**Un límite conocido.** Los prototipos no envían cabecera Content-Security-Policy: son demostraciones, no plantillas para producción. Tampoco participan de la prueba de carga, que se aísla para no salir de loopback.

---

## 7. Mapa de la documentación del repositorio

### Tabla 87: Documentos del repositorio y su propósito

| Documento | Propósito |
|---|---|
| `README.md` | Presentación del proyecto, instalación y cifras de referencia |
| `CONTRIBUTING.md` | Convención de commits, ramas, issues y pull requests |
| `docs/00-entorno-de-desarrollo.md` | Cómo se levanta y se verifica el repositorio |
| `docs/01-producto/` | Qué es una pasarela, por qué el kit y ficha de las cuatro pasarelas |
| `docs/02-arquitectura/` | Arquitectura hexagonal, componentes, API de simulación y despliegue |
| `docs/03-sdk/` | Recorrido de una llamada, guía de implementación y tokenización |
| `docs/04-metricas-y-pruebas/` | Métricas CK, pruebas del SDK, contrato y medición de prototipos |
| `docs/05-ejemplos/` | Ejemplos ejecutables e intercambiabilidad |
| `docs/06-landing/` | Alcance y contenido de la landing |
| `docs/architecture/architecture-log.md` | Registro de 128 decisiones, hallazgos y pendientes |
| `docs/evaluation/` | Informe comparativo y datos de las seis variables |
| `docs/final-doc/` | Memoria y anexos en LaTeX: SRS, SAD, SPMP, pruebas e informe |
| `docs/project-management/` | Metodología, objetivos, matriz de trazabilidad y plan de evaluación |
| `docs/testing-data/` | Datos de prueba por pasarela con nivel de evidencia |

**Si va a cambiar el comportamiento del SDK**, el orden de lectura recomendado es: arquitectura hexagonal, recorrido de una llamada, guía de implementación y, por último, el registro de arquitectura en las entradas relacionadas con el componente. **Si va a cambiar la API de Simulación**, empiece por el documento de la API y por las máquinas de estado.

---

**Anterior:** [Ambientes, Sandbox y Pruebas](Ambientes-Sandbox-y-Pruebas) | **Siguiente:** [Índice de Artefactos y Figuras](Indice-de-Artefactos-y-Figuras)
