# Estrategia de Observabilidad - UniMarket

## 1. Descripción de la Estrategia
La observabilidad en la arquitectura de microservicios de UniMarket es un pilar fundamental implementado para obtener visibilidad profunda del estado interno del sistema a partir de sus salidas externas (métricas y trazas). Dado que nuestro proyecto expone flujos de negocio clave (como el registro de ventas y la consulta de catálogo) divididos en múltiples servicios, la observabilidad nos permite diagnosticar problemas, rastrear el ciclo de vida de cada petición y monitorear el consumo de recursos en tiempo real, garantizando así un sistema resiliente y de alta disponibilidad.

![Topología de Observabilidad](imagenes/topologia-observabilidad.png)

## 2. Stack Tecnológico
Para orquestar nuestro ecosistema de observabilidad, utilizamos un stack basado en contenedores Docker (definido en nuestro `docker-compose.yml`), compuesto por:
* **Prometheus:** Actúa como nuestra base de datos de series temporales. Utiliza un modelo *pull*, conectándose cada 5 segundos a los microservicios (a través del host interno de Docker) para recolectar métricas expuestas.
* **Grafana:** Herramienta de visualización (expuesta en el puerto `3000`) conectada a Prometheus. Permite transformar la data cruda en *dashboards* interactivos para medir tiempos de respuesta y tasas de error.
  
  ![Dashboard de Grafana](imagenes/grafana.jpeg)
* **Jaeger (All-in-One):** Plataforma de *Distributed Tracing* (expuesta en el puerto `16686`). Actúa como el "GPS" de las configuraciones, dibujando el grafo de dependencias y el árbol de llamadas escalonado cuando un microservicio se comunica con otro.
  
  ![Traza en Jaeger](imagenes/jaeger.jpeg)

## 3. Implementación en Spring Boot
La implementación técnica de observabilidad en nuestros microservicios (por ejemplo, `unimarket-ventas` y `unimarket-usuarios`) hace uso del estándar moderno para Spring Boot 4 a través de las siguientes dependencias en los `pom.xml`:
* `spring-boot-starter-actuator`: Expone los endpoints internos para monitoreo (`health`, `info`).
* `micrometer-registry-prometheus`: Traduce las métricas internas de Actuator a un formato de texto plano comprensible para Prometheus.
* `spring-boot-starter-opentelemetry`: Implementa el framework de instrumentación OpenTelemetry, reemplazando antiguos estándares (como Sleuth/Zipkin) para enviar telemetría nativa directamente a Jaeger.

A nivel de configuración (`application.properties`), habilitamos los *endpoints* e inyectamos las etiquetas necesarias para el rastreo y recolección:
```properties
# Exposición de la ruta /actuator/prometheus para que funcione el scrape_config de Prometheus
management.endpoints.web.exposure.include=health,info,prometheus

# Permite recolectar el 100% de las trazas (obligatorio en entorno de desarrollo/auditoría)
management.tracing.sampling.probability=1.0

# Exportación directa de trazas Distributed Tracing hacia Jaeger mediante protocolo OTLP sobre HTTP
management.opentelemetry.tracing.export.otlp.endpoint=http://localhost:4318/v1/traces
```