# 📁 Evidencias (Entrega 3)

> **Módulo:** Diseño y Arquitectura de Software — UniMarket-2

Para la **Fase 3: Construcción de Software**, el equipo de UniMarket entrega las siguientes evidencias técnicas, documentales y visuales que respaldan el cumplimiento de los requerimientos de la rúbrica.

---

## 1. Evidencias de Pruebas (Testing)

### Pruebas Unitarias y Cobertura (JaCoCo)
- **Código Fuente:** `unimarket-ventas/src/test/java/...` y `unimarket-usuarios/src/test/java/...`
- **Artefactos del Pipeline:**
  - `target/site/jacoco/index.html` — Reporte visual comprobando >80% de cobertura.
  - Logs del stage `test` en GitLab CI demostrando la ejecución exitosa de los ~40 tests.

### Pruebas de Integración y Resiliencia (WireMock)
- **Código Fuente:** `UsuarioClientServiceIT.java` (Valida estados CLOSED, OPEN y HALF_OPEN del Circuit Breaker simulando respuestas 503/500).

### Pruebas de API (Newman)
- **Colección:** `postman/UniMarket-API.postman_collection.json`
- **Artefactos:** `newman-report.html` — Reporte HTML exportado por el stage `integration` mostrando los 18 casos de prueba ejecutados contra la API (Autenticación, Catálogo, Creación de Venta).

### Pruebas End-to-End (Cypress)
- **Script:** `cypress/e2e/unimarket.cy.js`
- **Artefactos:**
  - `cypress/screenshots/` y `cypress/videos/` — Grabaciones del flujo de un usuario interactuando con el frontend SPA en el pipeline.

### Pruebas de Carga (k6)
- **Script:** `k6/k6-load-test.js`
- **Artefactos:** `k6-results.json` y salida estándar mostrando el cumplimiento de los SLOs (p95 < 2000ms para Ventas) bajo carga de 50 VUs.

---

## 2. Evidencias DevSecOps

El pipeline de 8 stages almacena reportes específicos para cada herramienta de seguridad implementada:

| Práctica | Herramienta | Evidencia (Artefacto en GitLab) |
|----------|-------------|---------------------------------|
| **Calidad / Deuda Técnica** | SonarQube / SonarCloud | Logs del job `quality:sonarqube`, URL de SonarCloud. |
| **SAST (Código)** | Semgrep | `semgrep-report.json` |
| **SCA (Dependencias)** | OWASP Dependency-Check | `target/dependency-check-report/dependency-check-report.html` |
| **Secretos** | Gitleaks / TruffleHog | `gitleaks-report.json`, `trufflehog-report.json` |
| **Container Scanning** | Trivy | `trivy-usuarios.json`, `trivy-ventas.json`, `trivy-frontend.json` |
| **DAST (Dinámico)** | OWASP ZAP | `zap-report.html` |

---

## 3. Evidencias de Infraestructura y Kubernetes

- **Manifiestos:** Carpeta `k8s/*.yaml` con la definición de los 14 recursos.
- **Dockerfile:** Patrón multi-stage en la raíz de cada microservicio.
- **Pipeline:** Archivo `.gitlab-ci.yml` configurado con jobs paralelos.
- **Capturas requeridas para el informe:**
  - Ejecución de `kubectl get pods -n unimarket` (Pods en estado *Running*).
  - Ejecución de `kubectl get services -n unimarket` (IPs internas asignadas).
  - Ejecución de `kubectl get networkpolicies -n unimarket` (Aislamiento de red activo).

---

## 4. Evidencias de Observabilidad

- **Configuración:** `docker-compose.yml` (stack Prometheus, Grafana, Jaeger, ELK).
- **Capturas requeridas para el informe:**
  - **Grafana:** Dashboard mostrando el semáforo del Circuit Breaker y la latencia p95 bajo tráfico k6.
  - **Jaeger:** Trazas distribuidas visualizando la llamada del frontend → ventas → usuarios.
  - **Kibana:** Búsqueda en los logs de un evento de "Circuit Breaker Fallback".
  
---

## 5. Documentación Arquitectónica

Los siguientes modelos están redactados en formato Markdown (con diagramas Mermaid) y listos para exportarse al **Informe Técnico Final (PDF)**:

| Documento / Vista | Archivo en Repositorio |
|-------------------|------------------------|
| **Modelo 4+1** | `docs/modelo-4+1.md` |
| **Modelo C4 (Nivel 1 Contexto)** | `docs/c4-context.md` |
| **Modelo C4 (Nivel 2 Contenedores)** | `docs/c4-containers.md` |
| **Modelo C4 (Nivel 3 Componentes)** | `docs/c4-components.md` |
| **Diagramas UML Adicionales** | Dispersos en esta Wiki (`Home`, `Arquitectura`, `Seguridad`). |

> [!TIP]
> Todos los diagramas en esta Wiki están escritos usando código **Mermaid**, lo que permite su renderizado nativo tanto en GitLab como en GitHub. Si necesitas incluirlos en un PDF (Word/Docs), puedes pegarlos en [Mermaid Live Editor](https://mermaid.live/) para exportarlos como imágenes PNG/SVG de alta resolución.
