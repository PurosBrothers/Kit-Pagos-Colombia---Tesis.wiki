# Kit Pagos Colombia

**SDK unificado en TypeScript para integrar pasarelas de pago colombianas.** El proyecto unifica el cobro, la consulta de estado, la lista de bancos PSE y la verificación de webhooks de **Wompi**, **Mercado Pago**, **Kushki** y **Rapyd** detrás de una sola interfaz, sin que el código del comercio conozca la pasarela que hay debajo.

Este wiki es la documentación operativa del repositorio [PurosBrothers/Kit-Pagos-Colombia---Tesis](https://github.com/PurosBrothers/Kit-Pagos-Colombia---Tesis). Está organizado como un recorrido de lectura: primero se instala y se cobra, después se integra, luego se entiende la arquitectura y finalmente se auditan los artefactos de ingeniería.

---

## 1. Qué se entrega

El proyecto es un monorepo con tres componentes y dos carpetas de soporte. Los tres componentes no conviven por casualidad: el SDK necesita un servidor al que llamar, y ni el SDK ni el servidor se pueden ejercitar sin saber qué tarjeta, qué banco y qué documento usar en cada pasarela.

### Tabla 1: Componentes y carpetas del repositorio

| Carpeta | Qué es | Papel |
|---|---|---|
| `sdk/` | Librería TypeScript publicada en npm como `kit-pagos-colombia` | Componente 1 |
| `simulator-api/` | Servidor Fastify que imita a las cuatro pasarelas y expone el SDK por HTTP | Componente 2 |
| `docs/testing-data/` | Documentación de datos de prueba de cada pasarela | Componente 3 |
| `examples/` | Paquete npm independiente que consume el SDK como lo haría un comercio | Soporte |
| `docs/` | Documentación del proyecto, incluida la memoria y sus anexos | Soporte |

---

## 2. Cifras de referencia

- **Pasarelas unificadas:** 4 (Wompi, Mercado Pago, Kushki, Rapyd).
- **Métodos de pago soportados:** tarjeta y PSE.
- **Endpoints de la API REST de producto (`/v1/api`):** 5.
- **Rutas de simulación (`/v1/sim`):** 35, incluida `/health`.
- **Solicitudes en la colección Postman:** 42, con 47 aserciones.
- **Suites de prueba del SDK:** 58 suites y 1088 pruebas.
- **Suites de prueba de la API de Simulación:** 54 suites y 1301 pruebas.
- **Casos de aceptación aprobados:** 7 (CP-01 a CP-07).
- **Registros de decisión arquitectónica:** 12 (ADR-01 a ADR-12).
- **Entradas del registro de arquitectura:** 128.
- **Licencia:** Apache-2.0.

---

## 3. Mapa de la documentación

### Diagrama 1: Recorrido de lectura del wiki

```mermaid
flowchart TD
    H["Inicio"] --> P1["Primeros Pasos"]
    H --> P2["Guía de Integración"]
    H --> P3["Arquitectura y Artefactos"]
    H --> P4["Pruebas e Índices"]

    P1 --> I["Instalación y Despliegue"]
    P1 --> Q["Inicio Rápido"]

    P2 --> R1["Referencia de la API REST"]
    P2 --> R2["Referencia de la API de Simulación"]
    P2 --> S["Uso del SDK"]
    P2 --> T["Tokenización en el Navegador"]
    P2 --> C["Catálogo de Pasarelas"]

    P3 --> A["Arquitectura del Sistema"]
    P3 --> L["Registro de Arquitectura"]
    P3 --> F["Flujos de Transacción"]
    P3 --> E["Artefactos de Ingeniería"]

    P4 --> B["Ambientes, Sandbox y Pruebas"]
    P4 --> D["Guía de Desarrollo"]
    P4 --> X["Índice de Artefactos y Figuras"]
```

---

## 4. Por dónde empezar

- **Ejecutar el proyecto en su máquina:** [Instalación y Despliegue](Instalacion-y-Despliegue).
- **Ver un cobro funcionando en diez minutos:** [Inicio Rápido](Inicio-Rapido).
- **Integrar el SDK desde TypeScript:** [Uso del SDK](Uso-del-SDK).
- **Cobrar por HTTP sin instalar el paquete:** [Referencia de la API REST](Referencia-API-REST).
- **Probar escenarios de fallo y webhooks:** [Referencia de la API de Simulación](Referencia-API-Simulacion).
- **Tokenizar tarjetas en el navegador:** [Tokenización en el Navegador](Tokenizacion-en-el-Navegador).
- **Elegir o comparar una pasarela:** [Catálogo de Pasarelas](Catalogo-de-Pasarelas).
- **Entender las decisiones de diseño:** [Arquitectura del Sistema](Arquitectura-del-Sistema) y [Registro de Arquitectura](Registro-de-Arquitectura).
- **Auditar requisitos, ADR, ASR y riesgos:** [Artefactos de Ingeniería](Artefactos-de-Ingenieria).
- **Buscar una tabla, figura o artefacto por número:** [Índice de Artefactos y Figuras](Indice-de-Artefactos-y-Figuras).

---

## 5. Alcance y límites

El producto cubre **tarjeta y PSE** en las cuatro pasarelas. No cubre efectivo, billeteras ni pagos recurrentes: esa exclusión es una decisión registrada (ADR y punto 49 del registro de arquitectura), no una omisión. La tokenización de tarjeta ocurre en el navegador, de modo que el número de tarjeta nunca pasa por el servidor del comercio.

Los datos de prueba, los montos reservados del simulador y las credenciales de sandbox son convenciones documentadas y verificadas; los límites de fidelidad del simulador se explican en [Referencia de la API de Simulación](Referencia-API-Simulacion).

---

**Siguiente:** [Instalación y Despliegue](Instalacion-y-Despliegue)
