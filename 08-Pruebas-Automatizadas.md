# :test_tube: Pruebas Automatizadas

> **Módulo:** Diseño y Arquitectura de Software — UniMarket-2 (Entrega 3)

---

## 1. Estrategia de Pruebas

UniMarket sigue la **pirámide de pruebas**, priorizando un alto número de tests unitarios rápidos, complementados con pruebas de integración, API, GUI y carga. El enfoque TDD guió el diseño de los patrones de diseño y la lógica de resiliencia.

```mermaid
graph TB
    subgraph "Pirámide de Pruebas — UniMarket"
        E2E["🖥️ GUI / E2E<br/>Cypress — 8 tests"]
        API["📮 API<br/>Postman + Newman — 18 tests"]
        LOAD["⚡ Carga<br/>k6 — 5 grupos"]
        INT["🔗 Integración<br/>WireMock — 6 tests"]
        UNIT["🧱 Unitarias<br/>JUnit 5 + Mockito — ~40 tests"]
    end

    style UNIT fill:#22c55e,color:#fff
    style INT fill:#3b82f6,color:#fff
    style LOAD fill:#f59e0b,color:#fff
    style API fill:#8b5cf6,color:#fff
    style E2E fill:#ef4444,color:#fff
```

---

## 2. Pruebas Unitarias (JUnit 5 + Mockito)

### 2.1 Microservicio de Ventas (`unimarket-ventas`)

| Clase de Test | Tests | Qué valida |
|---------------|-------|------------|
| **`CommissionStrategiesTest`** | 5 | Cada estrategia calcula correctamente: Standard=10%, Entrepreneur=5%, Scholarship=0%. Incluye casos con monto cero y montos grandes |
| **`CommissionContextTest`** | 6 | El contexto selecciona la estrategia correcta, lanza excepción sin estrategia, permite hot-swap de estrategia |
| **`MarketFactoryTest`** | 5 | TechFactory crea Laptop+EBook, SchoolSuppliesFactory crea Notebook+CoursePDF, validación de polimorfismo |
| **`JwtUtilTest`** | 7 | Generación de token, extracción de username, validación, token corrupto, token vacío, clave corta, múltiples usuarios |
| **`VentasControllerTest`** | 6 | Venta con perfil Entrepreneur/Scholarship/Standard (mock de UsuarioClientService), Circuit Breaker activo→503, perfil null→fallback, historial |

**Total ventas: \~29 tests unitarios**

### 2.2 Microservicio de Usuarios (`unimarket-usuarios`)

| Clase de Test | Tests | Qué valida |
|---------------|-------|------------|
| **`UsuarioControllerTest`** | 11 | Existencia de usuarios 101-103 (true), usuario 999 (false), perfiles STANDARD/ENTREPRENEUR/SCHOLARSHIP, usuario inexistente→UNKNOWN, usando MockMvc standalone |

**Total usuarios: 11 tests unitarios**

---

## 3. Pruebas de Integración (WireMock)

Las pruebas autónomas simulan el servicio de usuarios para validar la resiliencia **sin infraestructura real**:

| Test (`UsuarioClientServiceIT.java`) | Escenario simulado | Comportamiento esperado |
|--------------------------------------|--------------------|-------------------------|
| `testVerificarExistenciaExitoso` | WireMock responde 200 → `true` | Retorna `true` sin retry |
| `testVerificarExistenciaConFallback503` | WireMock responde 503 | Retry 3x → Fallback retorna `true` |
| `testVerificarExistenciaConFallback500` | WireMock responde 500 | Fallback retorna `true` |
| `testObtenerPerfilExitoso` | WireMock responde `"ENTREPRENEUR"` | Retorna `"ENTREPRENEUR"` |
| `testObtenerPerfilConFallback503` | WireMock responde 503 | Fallback retorna `"STANDARD"` |
| `testObtenerPerfilConFallback500` | WireMock responde 500 | Fallback retorna `"STANDARD"` |

**Tecnología:** `@SpringBootTest` + WireMock 3.9.1 embebido — levanta un servidor HTTP simulado en un puerto aleatorio.

---

## 4. Pruebas de API (Postman + Newman)

La colección `postman/UniMarket-API.postman_collection.json` contiene **18 pruebas automatizadas** que cubren todos los endpoints del sistema:

| Grupo | Endpoints testeados | Validaciones |
|-------|---------------------|--------------|
| **Autenticación** | `GET /api/auth/token` | Status 200, presencia de campo `jwt`, token no vacío |
| **Ventas** | `POST /api/ventas/crear` | Venta exitosa con JWT, cálculo correcto de comisión, rechazo sin token |
| **Catálogo** | `GET /api/productos/catalogo` | Retorna array, contiene productos de ambas fábricas |
| **Resiliencia** | `GET /api/resilience/status` | Estado del CB, presencia de métricas |
| **Usuarios** | `GET /api/usuarios/{id}/existe` | Respuesta boolean correcta por ID |

**Ejecución en CI:** `newman run` con reporters `cli`, `htmlextra` y `junit`.

---

## 5. Pruebas de Carga (k6)

El script `k6/k6-load-test.js` simula tráfico realista con el siguiente perfil:

```
VUs (usuarios virtuales)
 50 ┤                    ╭────╮
    │                   ╱    ╲
 20 ┤         ╭────────╯      ╲
    │        ╱                  ╲
 10 ┤       ╱                    ╲
    │      ╱                      ╲
  0 ┤─────╱                        ╲────
    └─────┬──────┬──────┬──────┬──────┬──
         0s    30s    1m30   2m     2m30  3m
         Ramp   Sostenido  Pico  Ramp   Cool
         up                      down   down
```

### Grupos de prueba por iteración:

| \# | Grupo | Endpoint | Validación |
|----|-------|----------|------------|
| 1 | Autenticación JWT | `GET /api/auth/token` | Status 200, token presente |
| 2 | Crear Venta (JWT) | `POST /api/ventas/crear` | Status 200, `montoFinal` presente |
| 3 | Catálogo | `GET /api/productos/catalogo` | Status 200, retorna array |
| 4 | Circuit Breaker | `GET /api/resilience/status` | Status 200, campo `circuitBreakers` |
| 5 | Verificar Usuario | `GET /api/usuarios/101/existe` | Status 200, retorna `true` |

### SLOs (Umbrales de aceptación):

| Métrica | Umbral | Significado |
|---------|--------|-------------|
| `http_req_duration` | p95 \< 2000ms | El 95% de las peticiones responden en menos de 2s |
| `errors` | rate \< 0.1 | Menos del 10% de peticiones fallan |
| `auth_duration` | p95 \< 1000ms | Autenticación rápida |
| `venta_duration` | p95 \< 2000ms | Creación de venta aceptable |
| `catalogo_duration` | p95 \< 1500ms | Consulta de catálogo ágil |

---

## 6. Pruebas End-to-End / GUI (Cypress)

El archivo `cypress/e2e/unimarket.cy.js` contiene **8 casos de prueba** que simulan la interacción de un usuario real con el frontend:

| \# | Caso de prueba | Qué verifica |
|----|----------------|--------------|
| 1 | Carga del dashboard | El título y elementos principales se renderizan |
| 2 | Panel de autenticación | El formulario JWT es visible e interactivo |
| 3 | Catálogo de productos | Se muestran productos del Abstract Factory |
| 4 | Simulación de venta | El flujo completo de compra funciona |
| 5 | Estado de resiliencia | El panel del Circuit Breaker muestra datos |
| 6 | Navegación sidebar | Los enlaces del menú lateral funcionan |
| 7 | Responsividad | La interfaz se adapta a viewport 1280×720 |
| 8 | Integración con backend | Las llamadas API al backend SOA responden |

**Configuración:** Viewport 1280×720, video activado, screenshots en fallo, timeouts de 10–15s.

---

## 7. Cobertura de Código (JaCoCo)

| Servicio | Plugin | Umbral | Fase Maven |
|----------|--------|--------|------------|
| `unimarket-ventas` | JaCoCo 0.8.12 | ≥ 70% líneas | `test` → `jacoco-check` |
| `unimarket-usuarios` | JaCoCo 0.8.12 | ≥ 90% líneas | `test` → `jacoco-check` |

Si la cobertura cae por debajo del 80%, **el build de Maven falla** — esto actúa como quality gate antes de que el código llegue a los stages posteriores del pipeline. ![7c90b1ac-0683-46e0-9de1-78036bd1cd20](https://github.com/user-attachments/assets/760a8085-8d04-460e-938e-87c0dbbadc32){width="800" height="109"}  ![JaCoCo - Cobertura exitosa 80%](imagenes/jacocoExito80porciento.png)

Los reportes HTML de JaCoCo se almacenan como artefactos del pipeline en `target/site/jacoco/`.

---

## 8. Resumen Cuantitativo

| Tipo de prueba | Herramienta | Cantidad | Integrada en CI |
|----------------|-------------|----------|-----------------|
| Unitarias | JUnit 5 + Mockito | \~40 | :white_check_mark: Stage `test` |
| Integración | WireMock + SpringBootTest | 6 | :white_check_mark: Stage `test` |
| API | Postman + Newman | 18 | :white_check_mark: Stage `integration` |
| Carga | k6 | 5 grupos | :white_check_mark: Stage `integration` |
| E2E / GUI | Cypress 13.6 | 8 | :white_check_mark: Stage `integration` |
| Cobertura | JaCoCo | ≥80% | :white_check_mark: Stage `test` |
| **Total** |  | **\~77 validaciones** |  |

