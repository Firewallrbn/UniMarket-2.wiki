# 🚀 Infraestructura y Despliegue

> **Módulo:** Diseño y Arquitectura de Software — UniMarket-2 (Entrega 3)

---

## 1. Evolución de la Infraestructura

Durante el ciclo de vida del proyecto, la infraestructura de UniMarket evolucionó en tres fases arquitectónicas:

1. **Bare Metal (Corte 1):** Aplicación monolítica local ejecutada en la JVM del desarrollador.
2. **Orquestación Básica (Corte 2):** Despliegue de microservicios usando **Docker Compose**, lo que permitió estandarizar entornos pero no ofrecía alta disponibilidad ni auto-healing.
3. **Orquestación Cloud-Native (Corte 3):** Migración completa a **Kubernetes (K8s)**, habilitando resiliencia a nivel de contenedor, políticas de red, inyección segura de secretos y escalabilidad horizontal.

---

## 2. Empaquetado: Docker Multi-Stage

Los tres componentes del sistema (Frontend, Ventas, Usuarios) utilizan imágenes Docker optimizadas bajo el patrón de **Multi-stage builds**.

### Beneficios obtenidos:
- **Reducción drástica del tamaño:** Las imágenes finales no contienen herramientas de build (Maven/Node) ni código fuente.
- **Seguridad mejorada:** Menor superficie de ataque (reduce hallazgos en Trivy).
- **Ejecución no-root:** Se crea un usuario `appuser` (UID 1001) para correr los contenedores de Spring Boot, evitando permisos de superusuario.

*Ejemplo del pipeline Docker para Backend:*
1. **Stage `build`:** Usa `maven:3.9.6-eclipse-temurin-21` para compilar y generar el archivo `.jar`.
2. **Stage `runtime`:** Usa `eclipse-temurin:21-jre-alpine` (solo entorno de ejecución), copia el `.jar` compilado, crea el usuario no-root y expone el puerto.

---

## 3. Arquitectura en Kubernetes

Todo el ecosistema productivo se gestiona mediante **14 manifiestos YAML** ubicados en el directorio `/k8s`. 

### 3.1 Topología del Clúster

```mermaid
graph TD
    subgraph "Kubernetes Cluster"
        IngressController["Nginx Ingress Controller"]
        
        subgraph "Namespace: unimarket"
            Ingress["Ingress (unimarket-ingress)"]
            
            SvcFront["Service<br/>(ClusterIP: frontend)"]
            SvcVentas["Service<br/>(ClusterIP: ventas)"]
            SvcUsuarios["Service<br/>(ClusterIP: usuarios)"]
            
            PodF1["Pod: frontend"]
            PodF2["Pod: frontend"]
            
            PodV1["Pod: ventas"]
            PodV2["Pod: ventas"]
            
            PodU1["Pod: usuarios"]
            PodU2["Pod: usuarios"]
            
            Cfg["ConfigMap<br/>(unimarket-config)"]
            Sec["Secret<br/>(unimarket-secrets)"]
            
            SA["ServiceAccount<br/>(unimarket-sa)"]
            NP["NetworkPolicy<br/>(deny-all / allow-specific)"]
        end
    end
    
    Internet(("Internet")) -->|HTTPS| IngressController
    IngressController -->|/| Ingress
    Ingress -->|/| SvcFront
    Ingress -->|/api/ventas| SvcVentas
    
    SvcFront --> PodF1 & PodF2
    SvcVentas --> PodV1 & PodV2
    SvcUsuarios --> PodU1 & PodU2
    
    PodV1 -.->|Llamada REST interna| SvcUsuarios
    PodV2 -.->|Llamada REST interna| SvcUsuarios
    
    Cfg -.->|Inyecta ENV| PodV1 & PodU1
    Sec -.->|Inyecta Secretos| PodV1
```

### 3.2 Resiliencia de Contenedores (Probes)
A diferencia de Docker Compose, Kubernetes verifica activamente la salud de la aplicación. En UniMarket se configuran tres tipos de sondas que apuntan al endpoint de Actuator (`/actuator/health`):
- **`startupProbe`:** Espera pacientemente a que Spring Boot inicie.
- **`readinessProbe`:** Detiene el tráfico al Pod si el servicio se satura, hasta que se recupere.
- **`livenessProbe`:** Reinicia automáticamente el Pod si la JVM entra en deadlock o deja de responder.

---

## 4. Manifiestos Clave Implementados

| Archivo YAML | Propósito Arquitectónico |
|--------------|--------------------------|
| `namespace.yaml` | Crea el entorno aislado `unimarket` para aislar lógicamente los recursos. |
| `configmap.yaml` | Desacopla la configuración (URLs, perfiles Spring, niveles de log) de la imagen Docker. |
| `secret.yaml` | Almacena claves sensibles (como el JWT Secret de 256 bits) en formato Base64. |
| `deployment-*.yaml` | Declaran el estado deseado (réplicas, imagen Docker, requests/limits de CPU y Memoria, sondas Liveness/Readiness). |
| `service-*.yaml` | Balanceadores de carga internos (`ClusterIP`). Proveen una IP estable para los Pods efímeros. |
| `ingress.yaml` | Reglas de enrutamiento HTTP. `/` va al Frontend, `/api/ventas` y `/api/auth` van al microservicio de Ventas. |
| `networkpolicy.yaml` | Firewall nativo. Deniega todo tráfico por defecto y solo permite a `ventas` llamar a `usuarios`. Protege a `usuarios` de acceso externo. |
| `rbac/*.yaml` | (`serviceaccount`, `role`, `rolebinding`). Implementan el Principio de Menor Privilegio para los contenedores. |

---

## 5. Procedimiento de Despliegue Automatizado

El despliegue a Kubernetes está integrado en el **Stage 8 (`deploy`)** del pipeline de GitLab CI/CD.

```bash
# 1. Aplicación de configuraciones base y seguridad
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/serviceaccount.yaml
kubectl apply -f k8s/role.yaml
kubectl apply -f k8s/rolebinding.yaml

# 2. Despliegue de los servicios backend
kubectl apply -f k8s/deployment-usuarios.yaml
kubectl apply -f k8s/service-usuarios.yaml
kubectl apply -f k8s/deployment-ventas.yaml
kubectl apply -f k8s/service-ventas.yaml

# 3. Despliegue del frontend
kubectl apply -f k8s/deployment-frontend.yaml
kubectl apply -f k8s/service-frontend.yaml

# 4. Enrutamiento y Firewall interno
kubectl apply -f k8s/networkpolicy.yaml
kubectl apply -f k8s/ingress.yaml

# 5. Reinicio para forzar la toma de la última imagen Docker (Zero-Downtime Rollout)
kubectl rollout restart deployment unimarket-ventas -n unimarket
kubectl rollout restart deployment unimarket-usuarios -n unimarket
kubectl rollout restart deployment unimarket-frontend -n unimarket
```

<img width="800" height="312" alt="c2c08343-4328-49e3-acac-b7adc0d73263" src="https://github.com/user-attachments/assets/bac01804-cc79-49d1-89a9-80711d4f49db" />

![Pods creados por GitLab Runner durante el deploy](imagenes/podscreadosgitlabrunerdepploy.png)

![Pipeline ampliado — Dos opciones de deploy](imagenes/pipelineampliadosepuedeverlasdosopcionesdedeploy.png)

> **Nota sobre Alta Disponibilidad:** Los comandos `rollout restart` de K8s garantizan **Zero-Downtime Deployments**. Los Pods nuevos se inician y deben pasar el `readinessProbe` antes de que Kubernetes comience a destruir los Pods viejos, garantizando que los usuarios no experimenten cortes de servicio durante las actualizaciones.
