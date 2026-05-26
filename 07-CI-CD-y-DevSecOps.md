# 🔄 Pipeline CI/CD y DevSecOps

> **Módulo:** Diseño y Arquitectura de Software — UniMarket-2 (Entrega 3)

---

## 1. Topología del Pipeline

UniMarket implementa un pipeline de Integración y Entrega Continua (CI/CD) altamente optimizado en GitLab CI, compuesto por **8 stages** que maximizan la ejecución en paralelo.

```mermaid
graph LR
    subgraph "GitLab CI/CD"
        direction LR
        
        build[🔨 build]
        test[🧪 test]
        analysis[🔬 analysis]
        package[📦 package]
        scan[🛡️ scan]
        integration[📮 integration]
        appscan[🕷️ appscan]
        deploy[🚀 deploy]
        
        build --> test
        test --> analysis
        analysis --> package
        package --> scan
        scan --> integration
        integration --> appscan
        appscan --> deploy
        
        style build fill:#3b82f6,color:#fff
        style test fill:#22c55e,color:#fff
        style analysis fill:#8b5cf6,color:#fff
        style package fill:#f59e0b,color:#fff
        style scan fill:#ef4444,color:#fff
        style integration fill:#06b6d4,color:#fff
        style appscan fill:#f97316,color:#fff
        style deploy fill:#14b8a6,color:#fff
    end
```

![Pipeline CI/CD en GitHub](imagenes/pipelinegithub.png)

---

## 2. Detalle de los Stages (Los 8 Pasos)

### Stage 1: `build` (Paralelo)
- **Jobs:** `build:usuarios`, `build:ventas`
- **Acción:** Compila el código fuente de los microservicios Spring Boot usando Maven (`./mvnw clean compile`).
- **Optimización:** Ejecución en paralelo y uso de caché global (`.m2/repository`) para evitar descargas redundantes.
- **Artefactos:** Carpetas `target/classes/`.

### Stage 2: `test` (Paralelo)
- **Jobs:** `test:usuarios`, `test:ventas`
- **Acción:** Ejecuta pruebas unitarias y de integración autónomas con JUnit 5, Mockito y WireMock. Genera reportes de cobertura.
- **Quality Gate:** El build falla si la cobertura de JaCoCo es < 80%.
- **Artefactos:** Reportes JUnit XML y reportes HTML/XML de JaCoCo.

![SonarQube — Reliability Rating del servicio ventas](imagenes/SonarReliabilityRatingventas.png)

### Stage 3: `analysis` (DevSecOps - Paralelo)
Ejecuta 5 herramientas simultáneamente para asegurar la calidad y seguridad del código estático:
1. **`quality:sonarqube`:** Análisis estático completo (deuda técnica, code smells, bugs) enviado a SonarCloud.
2. **`security:sast-semgrep`:** SAST (Static Application Security Testing) buscando vulnerabilidades del OWASP Top 10 en código Java.
3. **`security:dependency-check`:** SCA (Software Composition Analysis) detectando CVEs en librerías Maven (falla si CVSS ≥ 9).
4. **`security:secrets-gitleaks`:** Escaneo rápido buscando secretos hardcodeados en el historial git.
5. **`security:secrets-trufflehog`:** Escaneo profundo del file system buscando tokens y passwords.

![Escaneo Gitleaks Exitoso](imagenes/GitleakEscaneoExitoso.png)

### Stage 4: `package` (Paralelo)
- **Jobs:** `package:usuarios`, `package:ventas`, `package:frontend`
- **Regla:** Solo se ejecuta en `main`.
- **Acción:** Construye las imágenes Docker optimizadas usando `docker:26-dind` (Docker-in-Docker) y las publica en el Container Registry de GitLab. Etiqueta con el commit SHA y `latest`.

![Empaquetado Exitoso — Imagen publicada al registro](imagenes/EmpaquetadoExitosoimagenpublicadaventas.png)

### Stage 5: `scan` (DevSecOps - Paralelo)
- **Jobs:** `scan:usuarios`, `scan:ventas`, `scan:frontend`
- **Regla:** Solo en `main`.
- **Acción:** Container Scanning. Ejecuta **Trivy** sobre las tres imágenes recién creadas buscando vulnerabilidades `HIGH` y `CRITICAL` a nivel de SO y librerías del contenedor.

![Escaneo Trivy Exitoso](imagenes/trivyEscaneoExitoso.png)

### Stage 6: `integration` (Paralelo)
Ejecuta pruebas automatizadas de caja negra sobre el sistema:
1. **`api-test:newman`:** Ejecuta 18 pruebas de API usando Postman CLI.
2. **`load-test:k6`:** Inyecta tráfico simulando ramp-up/down hasta 50 usuarios concurrentes, validando SLAs de latencia (p95 < 2s).
3. **`gui-test:cypress`:** Corre 8 tests E2E sobre el frontend levantado localmente.

### Stage 7: `appscan` (DevSecOps)
- **Job:** `appscan:zap-baseline`
- **Regla:** Solo en `main` y `develop`.
- **Acción:** DAST (Dynamic Application Security Testing). OWASP ZAP ejecuta un escaneo dinámico contra el contenedor de ventas buscando problemas de inyección, cabeceras faltantes o configuraciones HTTP inseguras.

### Stage 8: `deploy` (Manual)
- **Jobs:** `deploy:production:kubernetes` (Recomendado), `deploy:production:docker` (Legacy)
- **Regla:** Solo en `main` y gatillado **manualmente**.
- **Acción:** Aplica 14 manifiestos de Kubernetes al clúster productivo usando `kubectl`, configurando Deployments, Services, ConfigMaps, Secrets, NetworkPolicies y el Ingress controller.

---

## 3. Matriz DevSecOps

El pipeline de UniMarket implementa la seguridad de forma holística:

| Fase del Pipeline | Tipo | Herramienta | Objetivo Principal | Falla el build si... |
|-------------------|------|-------------|--------------------|----------------------|
| **`analysis`** | SAST | Semgrep | Código Java (SQLi, XSS) | Errores críticos |
| **`analysis`** | SCA | OWASP Dependency-Check | Vulnerabilidades en `pom.xml` | CVE puntaje ≥ 9 |
| **`analysis`** | Secrets | Gitleaks / TruffleHog | Passwords, Tokens JWT en código | Encuentra secretos |
| **`scan`** | Container | Trivy | CVEs en SO Alpine/Node | Opcional (solo advertencia) |
| **`appscan`** | DAST | OWASP ZAP | Fallos de seguridad dinámica | Opcional (solo advertencia) |

---

## 4. Gestión de Artefactos

El pipeline genera y archiva múltiples evidencias comprobables durante 30 días:

- `jacoco-report-*/`: Cobertura de código fuente.
- `semgrep-report.json`: Hallazgos SAST.
- `target/dependency-check-report/`: Reporte HTML de vulnerabilidades en librerías.
- `gitleaks-report.json` / `trufflehog-report.json`: Reportes de escaneo de secretos.
- `trivy-*.json`: Vulnerabilidades de contenedores Docker.
- `newman-report.html`: Reporte visual de pruebas de API.
- `k6-results.json` / `k6/summary.json`: Métricas de rendimiento.
- `cypress/videos/` / `cypress/screenshots/`: Evidencia visual de las pruebas E2E.
- `zap-report.html`: Hallazgos de seguridad dinámica.
