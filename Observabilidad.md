# 📊 Observabilidad

> **Módulo:** Diseño y Arquitectura de Software — UniMarket-2

---

## 1. Estrategia de Observabilidad

En una arquitectura de microservicios, los problemas se manifiestan de formas sutiles: latencia intermitente, errores parciales, degradación gradual. La observabilidad proporciona visibilidad del **estado interno** del sistema a través de tres pilares complementarios:

| Pilar | Pregunta que responde | Herramienta en UniMarket |
|-------|----------------------|--------------------------|
| **Métricas** | ¿Cuántas peticiones estamos recibiendo? ¿Qué latencia tienen? | Prometheus + Grafana |
| **Trazas** | ¿Qué ruta siguió esta petición específica a través de los servicios? | Jaeger (OpenTelemetry) |
| **Logs** | ¿Qué pasó exactamente en este instante? ¿Qué datos se procesaron? | ELK Stack (Elasticsearch + Logstash + Kibana) |

---

## 2. Stack Tecnológico

```mermaid
graph LR
    subgraph "Microservicios"
        V["unimarket-ventas<br/>:8081"]
        U["unimarket-usuarios<br/>:8080"]
    end

    subgraph "Métricas"
        P["Prometheus<br/>:9090<br/>Pull cada 3s"]
        G["Grafana<br/>:3000"]
    end

    subgraph "Trazas"
        J["Jaeger<br/>:16686<br/>OTLP :4318"]
    end

    subgraph "Logs"
        L["Logstash<br/>:5000 TCP"]
        E["Elasticsearch<br/>:9200"]
        K["Kibana<br/>:5601"]
    end

    V -->|"/actuator/prometheus"| P
    U -->|"/actuator/prometheus"| P
    P -->|"datasource"| G

    V -->|"OTLP HTTP"| J
    U -->|"OTLP HTTP"| J

    V -->|"JSON TCP"| L
    U -->|"JSON TCP"| L
    L --> E
    E --> K
```

### 2.1 Prometheus (Métricas)
- **Modelo:** Pull — Prometheus consulta `/actuator/prometheus` de cada microservicio cada **3 segundos**.
- **Métricas recolectadas:** Contadores HTTP (requests, status codes), histogramas de latencia, métricas de Resilience4j (circuit breaker state, failure rate, retry counts), métricas JVM (heap, GC, threads).

### 2.2 Grafana (Visualización)
- **Puerto:** 3000
- **Dashboard preconstruido:** `grafana-dashboard.json` — incluye 6 paneles:
  - **Circuit Breaker — Estado Actual:** Semáforo (CLOSED=verde, OPEN=rojo, HALF_OPEN=amarillo)
  - **Tasa de Fallos:** Gauge de 0% a 100%
  - **Llamadas por Tipo:** Contadores de exitosas, fallidas y no permitidas
  - **Rate de Llamadas al Servicio de Usuarios:** Gráfico temporal exitosas/min vs. fallidas/min
  - **Retry por Resultado:** Sin retry, con retry exitoso, con retry fallido
  - **Latencia HTTP:** Percentiles p50, p95, p99 del microservicio de ventas
<img width="800" height="354" alt="284a2488-6452-45bc-b11d-d235f09995ed" src="https://github.com/user-attachments/assets/fa798cd2-dab1-4c6a-bd14-0beb555f34d5" />

### 2.3 Jaeger (Trazas Distribuidas)
- **Puerto:** 16686 (UI), 4318 (receptor OTLP HTTP)
- **Protocolo:** OpenTelemetry (estándar moderno, reemplaza Sleuth/Zipkin)
- **Sampling:** 100% de las trazas se capturan (`management.tracing.sampling.probability=1.0`)
- **Visibilidad:** Muestra el **árbol de llamadas** cuando `ventas` → invoca → `usuarios`, con tiempos exactos de cada span.

### 2.4 ELK Stack (Logs Centralizados)
- **Elasticsearch 8.13.0** — Almacenamiento y búsqueda de logs
- **Logstash 8.13.0** — Pipeline de ingestión: recibe JSON por TCP en puerto 5000, lo indexa en Elasticsearch
- **Kibana 8.13.0** — Interfaz de visualización y búsqueda de logs

---

## 3. Implementación en Spring Boot

Las dependencias en los `pom.xml` de ambos microservicios:

| Dependencia | Función |
|-------------|---------|
| `spring-boot-starter-actuator` | Expone `/actuator/health`, `/actuator/prometheus`, `/actuator/metrics` |
| `micrometer-registry-prometheus` | Traduce métricas de Micrometer al formato texto de Prometheus |
| `spring-boot-starter-opentelemetry` | Instrumentación automática de trazas distribuidas vía OTLP |
| `logstash-logback-encoder` | Formatea logs de la aplicación en JSON estructurado para envío a Logstash |

Configuración en `application.properties`:

```properties
# Endpoints de Actuator expuestos
management.endpoints.web.exposure.include=health,info,prometheus,metrics,circuitbreakers,retries

# Trazas distribuidas — sampling al 100%
management.tracing.sampling.probability=1.0

# Exportación de trazas a Jaeger via OTLP HTTP
management.opentelemetry.tracing.export.otlp.endpoint=http://localhost:4318/v1/traces
```

---

## 4. Infraestructura (Docker Compose)

Todos los componentes de observabilidad se orquestan en `docker-compose.yml`:

| Servicio | Imagen | Puerto | Red |
|----------|--------|--------|-----|
| `prometheus` | `prom/prometheus:latest` | 9090 | `unimarket-network` |
| `grafana` | `grafana/grafana:latest` | 3000 | `unimarket-network` + `observability-net` |
| `jaeger` | `jaegertracing/all-in-one:latest` | 16686, 4317, 4318 | `unimarket-network` |
| `elasticsearch` | `elastic/elasticsearch:8.13.0` | 9200 | `observability-net` |
| `logstash` | `elastic/logstash:8.13.0` | 5000 (TCP), 9600 | `observability-net` |
| `kibana` | `elastic/kibana:8.13.0` | 5601 | `observability-net` |

> **Nota:** La red `observability-net` aísla el stack ELK del tráfico de la aplicación, siguiendo el principio de mínimo privilegio en redes.