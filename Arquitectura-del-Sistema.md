# 🏗️ Arquitectura del Sistema

> **Módulo:** Diseño y Arquitectura de Software — UniMarket-2

---

## 1. Resumen

UniMarket evolucionó desde una aplicación monolítica de consola (`unimarket-legacy`, Java 17, persistencia CSV) hacia una **Arquitectura Orientada a Servicios (SOA)** compuesta por dos microservicios Spring Boot 4 y un frontend SPA. Esta evolución resolvió problemas críticos de acoplamiento, escalabilidad y mantenibilidad.

---

## 2. Arquitectura Legacy vs. Arquitectura Actual

| Aspecto | Legacy (Monolito) | Actual (SOA / Microservicios) |
|---------|-------------------|-------------------------------|
| **Estructura** | Una sola aplicación de consola | 3 componentes desplegables independientes |
| **Persistencia** | Archivos CSV locales | En memoria / preparado para PostgreSQL |
| **Comunicación** | Llamadas internas directas | APIs REST con JSON sobre HTTP |
| **Resiliencia** | Ninguna — fallo = crash total | Circuit Breaker + Retry + Fallback (Resilience4j) |
| **Seguridad** | Autenticación básica en consola | JWT (HS256) + Spring Security + filtro stateless |
| **Observabilidad** | `System.out.println` | Prometheus + Grafana + Jaeger + ELK Stack |
| **Despliegue** | `java -jar` manual | Docker multi-stage → Kubernetes con RBAC |
| **Pruebas** | Ninguna | ~46 tests (unitarios, integración, E2E, carga, API) |

---

## 3. Componentes del Sistema

### 3.1 Frontend (`unimarket-frontend`)
| Propiedad | Valor |
|-----------|-------|
| Tecnología | Vite 5.4 + JavaScript Vanilla + CSS |
| Puerto (dev) | 5173 |
| Puerto (prod/Nginx) | 80 |
| Dockerfile | Multi-stage: `node:20-alpine` (build) → `nginx:alpine` (runtime) |

Interfaz SPA que expone: dashboard con métricas, panel de autenticación JWT, catálogo de productos (Abstract Factory), simulación de ventas, y visualización del estado del Circuit Breaker en tiempo real.

### 3.2 Microservicio de Ventas (`unimarket-ventas`)
| Propiedad | Valor |
|-----------|-------|
| Tecnología | Spring Boot 4.0.4, Java 21, Maven |
| Puerto | 8081 |
| Rol SOA | **Consumidor** (consume datos de `unimarket-usuarios`) |
| Dependencias clave | JJWT 0.13, Resilience4j 2.4, Spring Security, OpenTelemetry |

Es el servicio con mayor lógica de negocio. Implementa:
- **Patrón Strategy:** `CommissionContext` selecciona la estrategia de comisión según el perfil del usuario — `StandardCommission` (10%), `EntrepreneurCommission` (5%), `ScholarshipCommission` (0%).
- **Patrón Abstract Factory:** `TechFactory` crea `Laptop` + `EBook`; `SchoolSuppliesFactory` crea `Notebook` + `CoursePDF`.
- **Resiliencia (Resilience4j):** `UsuarioClientService` envuelve llamadas HTTP al servicio de usuarios con Circuit Breaker (ventana deslizante de 5, umbral 50%, 10s de espera), Retry (3 intentos, 2s entre ellos) y Fallbacks.
- **Seguridad:** Filtro `JwtAuthenticationFilter` valida tokens HS256 en cada request. `AuthController` genera tokens. `SecurityConfig` define endpoints públicos vs. protegidos.

**Controladores REST:**

| Controlador | Endpoints | Protección |
|-------------|-----------|------------|
| `AuthController` | `GET/POST /api/auth/token` | 🔓 Público |
| `VentasController` | `POST /api/ventas/crear`, `GET /api/ventas/historial/{id}` | 🔒 JWT requerido |
| `ProductoController` | `GET /api/productos/catalogo` | 🔓 Público |
| `ResilienceController` | `GET /api/resilience/status` | 🔓 Público |

### 3.3 Microservicio de Usuarios (`unimarket-usuarios`)
| Propiedad | Valor |
|-----------|-------|
| Tecnología | Spring Boot 4.0.4, Java 21, Maven |
| Puerto | 8080 |
| Rol SOA | **Proveedor** (expone datos consumidos por `unimarket-ventas`) |

Servicio liviano que valida existencia y retorna perfiles de usuario.

**Controladores REST:**

| Controlador | Endpoints | Respuesta |
|-------------|-----------|-----------|
| `UsuarioController` | `GET /api/usuarios/{id}/existe` | `true` / `false` |
| `UsuarioController` | `GET /api/usuarios/{id}/perfil` | `STANDARD`, `ENTREPRENEUR`, `SCHOLARSHIP`, `CASUAL`, `UNKNOWN` |
| `TestController` | `GET /api/status` | Health check básico |

---

## 4. Patrones de Diseño Implementados

```mermaid
classDiagram
    direction LR

    class CommissionStrategy {
        <<interface>>
        +calculateCommission(double amount) double
    }
    class StandardCommission {
        +calculateCommission(double amount) double
        Note: 10% comisión
    }
    class EntrepreneurCommission {
        +calculateCommission(double amount) double
        Note: 5% comisión
    }
    class ScholarshipCommission {
        +calculateCommission(double amount) double
        Note: 0% comisión
    }
    class CommissionContext {
        -CommissionStrategy strategy
        +setStrategy(strategy)
        +executeStrategy(amount) double
    }

    CommissionStrategy <|.. StandardCommission
    CommissionStrategy <|.. EntrepreneurCommission
    CommissionStrategy <|.. ScholarshipCommission
    CommissionContext o--> CommissionStrategy : usa

    class IMarketFactory {
        <<interface>>
        +createPhysicalProduct(name, price) Product
        +createDigitalProduct(name, price) Product
    }
    class TechFactory {
        +createPhysicalProduct() Laptop
        +createDigitalProduct() EBook
    }
    class SchoolSuppliesFactory {
        +createPhysicalProduct() Notebook
        +createDigitalProduct() CoursePDF
    }

    IMarketFactory <|.. TechFactory
    IMarketFactory <|.. SchoolSuppliesFactory
```

| Patrón | Ubicación | Propósito |
|--------|-----------|-----------|
| **Strategy** | `strategy/` en `unimarket-ventas` | Calcular comisiones diferenciadas sin usar `if/else` — respeta Open/Closed Principle |
| **Abstract Factory** | `factory/` en `unimarket-ventas` | Crear familias de productos (Tech vs. Escolares) sin acoplar el cliente a clases concretas |
| **Circuit Breaker** | `UsuarioClientService` | Proteger la comunicación inter-servicio con estados CLOSED→OPEN→HALF_OPEN |
| **Retry** | `UsuarioClientService` | Reintentar operaciones ante fallos transitorios de red |
| **Fallback** | `UsuarioClientService` | Respuestas degradadas cuando el servicio de usuarios no está disponible |

---

## 5. Principios Aplicados

- **SOLID** — Cada servicio tiene una responsabilidad única; las interfaces (Strategy, Factory) permiten extensión sin modificación.
- **Arquitectura Limpia** — Separación clara entre controladores (capa de presentación), servicios (lógica de negocio), y modelos (dominio).
- **Twelve-Factor App** — Configuración vía variables de entorno, procesos stateless, logs como flujos de eventos, dependencias explícitas en `pom.xml`.

---

## 6. Diagrama de Arquitectura

```mermaid
graph TB
    Cliente((👤 Usuario))
    
    subgraph "Capa de Presentación"
        FE["🖥️ Frontend<br/>Vite + Nginx<br/>:80"]
    end
    
    subgraph "Capa de Servicios"
        VE["⚙️ unimarket-ventas<br/>Spring Boot 4<br/>:8081"]
        US["👥 unimarket-usuarios<br/>Spring Boot 4<br/>:8080"]
    end
    
    subgraph "Capa de Observabilidad"
        PR["📊 Prometheus<br/>:9090"]
        GR["📈 Grafana<br/>:3000"]
        JA["🔍 Jaeger<br/>:16686"]
        ELK["📋 ELK Stack<br/>ES:9200 / Kibana:5601"]
    end

    Cliente -->|HTTPS| FE
    FE -->|"REST + JWT"| VE
    VE -->|"REST + Circuit Breaker"| US
    
    VE -.->|métricas| PR
    US -.->|métricas| PR
    PR -.->|datasource| GR
    VE -.->|trazas OTLP| JA
    US -.->|trazas OTLP| JA
    VE -.->|logs JSON| ELK
    US -.->|logs JSON| ELK
```