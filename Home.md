# 🏛️ UniMarket — Wiki del Proyecto

> **Curso:** Diseño y Arquitectura de Software  
> **Profesor:** César Augusto Vega Fernández  
> **Equipo:** unimarket-equipo  
> **Repositorio:** [UniMarket-2](https://gitlab.com/unimarket-equipo/UniMarket-2)

---

## 📌 Descripción del Proyecto

**UniMarket** es una plataforma de comercio electrónico diseñada para la comunidad universitaria, donde estudiantes y profesores pueden comprar y vender productos académicos — desde laptops y e-books hasta cuadernos y material de cursos. El sistema calcula comisiones diferenciadas según el perfil del usuario (Estándar, Emprendedor, Becado), fomentando el emprendimiento estudiantil.

El proyecto ha evolucionado a lo largo de **tres entregas**, transitando desde una aplicación monolítica de consola hasta un ecosistema de microservicios desplegado en Kubernetes con CI/CD y DevSecOps integrados.

---

## 🧭 Evolución del Sistema

| Entrega | Enfoque | Resultado |
|---------|---------|-----------|
| **Corte 1** | Diseño inicial — Aplicación monolítica (`unimarket-legacy`) | Patrones GoF (Strategy, Abstract Factory), arquitectura en capas, CSV como persistencia |
| **Corte 2** | Migración a SOA/Microservicios | Dos microservicios Spring Boot 4 + Frontend Vite, comunicación REST, resiliencia (Resilience4j), observabilidad (Prometheus/Grafana/Jaeger), seguridad JWT |
| **Corte 3** | Construcción con Pruebas, CI/CD y DevSecOps | ~46 tests automatizados (JUnit, Mockito, WireMock, Cypress, Newman, k6), pipeline GitLab de 8 stages, Kubernetes con RBAC y NetworkPolicies, análisis SAST/DAST/SCA |

---

## 🏗️ Arquitectura Actual

El sistema se compone de **tres componentes desplegables** comunicados vía REST:

```
┌─────────────┐       ┌─────────────────────┐       ┌──────────────────────┐
│   Frontend  │──────▶│ unimarket-ventas    │──────▶│ unimarket-usuarios   │
│  Vite + JS  │       │ Spring Boot 4 :8081 │  CB   │ Spring Boot 4 :8080  │
│  Nginx :80  │       │ JWT, Strategy,      │ Retry │ Perfiles, Validación │
└─────────────┘       │ Factory, Resilience │ Fall- │                      │
                      └─────────────────────┘ back  └──────────────────────┘
```

**Stack tecnológico:**
- **Backend:** Java 21, Spring Boot 4.0.4, Maven, Resilience4j 2.4, JJWT 0.13
- **Frontend:** Vite 5.4, JavaScript Vanilla, CSS
- **Observabilidad:** Prometheus, Grafana, Jaeger (OpenTelemetry), ELK Stack (Elasticsearch 8.13 + Logstash + Kibana)
- **Infraestructura:** Docker (multi-stage), Kubernetes, GitLab CI/CD
- **Seguridad:** Spring Security + JWT (HS256), Semgrep, OWASP ZAP, Trivy, Gitleaks

---

## 📚 Tabla de Contenidos

### Arquitectura y Diseño
| Página | Descripción |
|--------|-------------|
| [[Arquitectura del Sistema]] | Evolución de monolito a SOA, componentes, principios SOLID y patrones aplicados |
| [[Comunicación entre Servicios]] | Protocolo REST, flujo de interacción entre ventas ↔ usuarios, endpoints |
| [[Resiliencia del Sistema]] | Circuit Breaker, Retry, Fallback con Resilience4j — configuración y comportamiento |
| [[Observabilidad]] | Estrategia de monitoreo: Prometheus, Grafana, Jaeger, ELK Stack |
| [[Seguridad]] | Autenticación JWT, Spring Security, DevSecOps y seguridad en Kubernetes |

### Construcción y Calidad (Entrega 3)
| Página | Descripción |
|--------|-------------|
| [[Pruebas Automatizadas]] | Estrategia TDD, pruebas unitarias, integración (WireMock), API (Newman), carga (k6), GUI (Cypress), cobertura JaCoCo |
| [[Pipeline CI-CD]] | Pipeline de 8 stages en GitLab CI, paralelismo, artefactos y despliegue automatizado |
| [[DevSecOps]] | SAST (Semgrep), DAST (OWASP ZAP), SCA (Dependency-Check), secrets scanning, Trivy |
| [[Infraestructura y Despliegue]] | Docker multi-stage, Kubernetes (Deployments, Services, Ingress, NetworkPolicies, RBAC) |

### Modelos Arquitectónicos
| Página | Descripción |
|--------|-------------|
| [[Modelo 4+1]] | Vistas: Lógica, Desarrollo, Procesos, Física, Escenarios — con diagramas Mermaid |
| [[Modelo C4]] | Niveles 1 (Contexto), 2 (Contenedores), 3 (Componentes) — con diagramas Mermaid |

### Retos y Evidencias
| Página | Descripción |
|--------|-------------|
| [[Retos Técnicos y Decisiones]] | Problemas enfrentados, decisiones de diseño tomadas y lecciones aprendidas |
| [[Evidencias]] | Referencias a reportes, capturas y artefactos que demuestran el cumplimiento |
