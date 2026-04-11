**Descripción del Proyecto**

UniMarket es una plataforma digital orientada a estudiantes universitarios que permite la compra y venta de productos dentro de la comunidad académica. Su objetivo es centralizar el comercio interno de la universidad, facilitando la interacción entre usuarios y promoviendo el emprendimiento estudiantil.
En este segundo corte, el proyecto evoluciona desde una arquitectura básica hacia una arquitectura orientada a servicios, incorporando prácticas modernas utilizadas en entornos empresariales como la comunicación entre servicios, resiliencia, observabilidad y seguridad.

---

**Objetivo de la Evolución**

El objetivo principal de esta fase del proyecto es transformar el sistema existente en una arquitectura más robusta, escalable y mantenible, capaz de:
•	Permitir la comunicación estructurada entre servicios 
•	Manejar fallos de manera controlada (resiliencia) 
•	Monitorear el comportamiento del sistema en tiempo real (observabilidad) 
•	Proteger los endpoints relevantes (seguridad básica) 

---

**Arquitectura General del Sistema**
El sistema se encuentra compuesto por múltiples componentes desacoplados que interactúan entre sí:
- Frontend (Cliente Web)
Interfaz de usuario desarrollada para interactuar con los servicios del sistema. 
- Microservicio de Usuarios
Gestiona la información de los usuarios, incluyendo validación y perfiles. 
- Microservicio de Ventas
Maneja la lógica de negocio relacionada con la creación de ventas y cálculo de comisiones. 
- Comunicación entre servicios (REST)
El microservicio de ventas consume información del microservicio de usuarios mediante endpoints REST. 
- Infraestructura de Observabilidad
Integración con herramientas como Prometheus, Grafana y Jaeger para monitoreo y trazabilidad.

---

**Tecnologías Utilizadas**
Backend
•	Java + Spring Boot 
•	REST APIs 
•	Maven 
Frontend
•	JavaScript (Vite) 
Observabilidad
•	Prometheus (recolección de métricas) 
•	Grafana (visualización) 
•	Jaeger (tracing distribuido) 
Infraestructura
•	Docker & Docker Compose

---

**Enfoque del Proyecto**
Este proyecto no se centra en la creación de nuevas funcionalidades de negocio, sino en la evolución de la arquitectura del sistema, alineándose con prácticas modernas de desarrollo de software.
Se busca demostrar:
- Separación de responsabilidades mediante servicios 
- Interacción real entre componentes distribuidos 
- Implementación de mecanismos de tolerancia a fallos 
- Monitoreo del sistema en tiempo de ejecución 
- Protección de recursos críticos

---

**Contenido de la Documentación**

A continuación se presentan las secciones que documentan la evolución del sistema:
- [[Arquitectura del Sistema]] 
- [[Comunicación entre Servicios]] 
- [[Resiliencia del Sistema]] 
- [[Observabilidad]] 
- [[Seguridad]] 
- [[Evidencias]] 
- [[Diagramas Arquitectónicos]]
