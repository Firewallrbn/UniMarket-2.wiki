# UniMarket – Evolución Arquitectónica del Sistema

---

## Descripción del Proyecto
**UniMarket** es una plataforma digital orientada a estudiantes universitarios que facilita la compra y venta de productos dentro de la comunidad académica. Su propósito es centralizar el comercio interno de la universidad, promoviendo la interacción entre usuarios y fomentando el emprendimiento estudiantil.

En este segundo corte, el proyecto evoluciona desde una arquitectura básica hacia una **arquitectura orientada a servicios (SOA)**, incorporando prácticas modernas utilizadas en entornos empresariales como la comunicación entre servicios, resiliencia, observabilidad y seguridad.

---

## Objetivo de la Evolución
El objetivo de esta fase es transformar el sistema en una solución más robusta, escalable y mantenible, capaz de:

- Permitir la comunicación estructurada entre servicios  
- Manejar fallos de manera controlada (resiliencia)  
- Monitorear el comportamiento del sistema en tiempo real (observabilidad)  
- Proteger los endpoints críticos (seguridad básica)  

---

## Arquitectura General del Sistema
El sistema está compuesto por múltiples componentes desacoplados que interactúan entre sí:

### Frontend (Cliente Web)
Interfaz de usuario que permite la interacción con los servicios del sistema.

![Frontend UniMarket](imagenes/front.jpeg)

### Microservicio de Usuarios
Encargado de gestionar la información de los usuarios, incluyendo validación y perfiles.

### Microservicio de Ventas
Responsable de la lógica de negocio relacionada con la creación de ventas y el cálculo de comisiones.

### Comunicación entre Servicios (REST)
El microservicio de ventas consume información del microservicio de usuarios mediante endpoints REST, evidenciando una arquitectura orientada a servicios.

### Infraestructura de Observabilidad
Integración con herramientas como Prometheus, Grafana y Jaeger para monitoreo, métricas y trazabilidad del sistema.

---

## Tecnologías Utilizadas

### Backend
- Java + Spring Boot  
- APIs REST  
- Maven  

### Frontend
- JavaScript (Vite)  

### Observabilidad
- Prometheus (recolección de métricas)  
- Grafana (visualización de datos)  
- Jaeger (tracing distribuido)  

### Infraestructura
- Docker & Docker Compose  

---

## Enfoque del Proyecto
Este proyecto no se centra en la creación de nuevas funcionalidades de negocio, sino en la evolución arquitectónica del sistema, alineándose con estándares modernos de desarrollo de software.

Se busca demostrar:

- Separación de responsabilidades mediante servicios  
- Interacción real entre componentes distribuidos  
- Implementación de mecanismos de tolerancia a fallos  
- Monitoreo del sistema en tiempo de ejecución  
- Protección de recursos críticos  

---

## Contenido de la Documentación
A continuación se presentan las secciones que documentan la evolución del sistema:

- [[Arquitectura del Sistema]]  
- [[Comunicación entre Servicios]]  
- [[Resiliencia del Sistema]]  
- [[Observabilidad]]  
- [[Seguridad]]  
- [[Evidencias]]  
- [[Diagramas Arquitectónicos]]  

---

## Resultado Esperado
Al finalizar esta fase, UniMarket evoluciona hacia una arquitectura más cercana a entornos reales, capaz de:

- Comunicar servicios de forma eficiente  
- Manejar fallos sin afectar la experiencia del usuario  
- Proporcionar visibilidad del sistema en tiempo real  
- Proteger funcionalidades críticas  
- Escalar de forma modular y mantenible  
