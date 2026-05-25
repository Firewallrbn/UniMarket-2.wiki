# 🔒 Seguridad

> **Módulo:** Diseño y Arquitectura de Software — UniMarket-2

---

## 1. Estrategia de Seguridad

UniMarket implementa seguridad en **dos niveles** complementarios:

| Nivel | Alcance | Herramientas |
|-------|---------|-------------|
| **Aplicación** | Autenticación y autorización de endpoints REST | Spring Security + JWT (HS256) |
| **Ciclo de vida (DevSecOps)** | Seguridad del código, dependencias, imágenes y clúster | Semgrep, OWASP ZAP, Trivy, Gitleaks, TruffleHog, K8s RBAC |

---

## 2. Seguridad a Nivel de Aplicación — JWT

### 2.1 Arquitectura de Autenticación

```mermaid
sequenceDiagram
    actor C as Cliente
    participant F as Frontend
    participant Auth as AuthController
    participant Jwt as JwtUtil
    participant Filter as JwtAuthenticationFilter
    participant V as VentasController

    C->>F: Ingresar usuario
    F->>Auth: GET /api/auth/token?username=juan
    Auth->>Jwt: generateToken("juan")
    Jwt-->>Auth: eyJhbGciOiJIUzI1NiJ9...
    Auth-->>F: { "jwt": "eyJ..." }
    F->>F: Almacenar token en memoria

    Note over F,V: Solicitud posterior protegida

    F->>Filter: POST /api/ventas/crear<br/>Authorization: Bearer eyJ...
    Filter->>Jwt: extractUsername(token)
    Filter->>Jwt: isTokenValid(token)
    
    alt ✅ Token válido
        Jwt-->>Filter: true
        Filter->>V: Continuar (request autenticada)
        V-->>F: 200 OK
    else ❌ Token inválido/expirado
        Jwt-->>Filter: false
        Filter-->>F: 401 Unauthorized
    end
```

### 2.2 Especificación Técnica

| Parámetro | Valor |
|-----------|-------|
| **Librería** | JJWT 0.13.0 (api + impl + jackson) |
| **Algoritmo de firma** | HMAC-SHA256 (simétrico) |
| **Longitud mínima de clave** | 256 bits (32 caracteres) — validado en `JwtUtil` |
| **Expiración del token** | 24 horas |
| **Sesión del servidor** | STATELESS (no se almacena estado en servidor) |
| **CSRF** | Deshabilitado (apropiado para APIs REST stateless) |
| **CORS** | Todos los orígenes (`*`), expone header `Authorization` |

### 2.3 Clasificación de Endpoints

| Acceso | Endpoints | Razón |
|--------|-----------|-------|
| 🔓 **Público** | `/api/auth/**`, `/api/productos/**`, `/api/resilience/**`, `/actuator/**` | Consulta de información no sensible y generación de tokens |
| 🔒 **Protegido** (JWT) | `/api/ventas/crear`, `/api/ventas/historial/**` | Operaciones transaccionales y datos personales |

### 2.4 Componentes de Seguridad

| Clase | Responsabilidad |
|-------|----------------|
| `SecurityConfig` | Define la cadena de filtros: desactiva CSRF, configura CORS, establece endpoints públicos/protegidos, registra el filtro JWT |
| `JwtUtil` | Genera tokens, extrae el username, valida firma y expiración. Rechaza claves menores a 32 caracteres |
| `JwtAuthenticationFilter` | `OncePerRequestFilter` que intercepta cada request, extrae el Bearer token, valida y establece el `SecurityContext` |
| `AuthController` | Endpoint público para generar tokens dado un username |

### 2.5 Validación con Pruebas

Las pruebas unitarias de `JwtUtilTest.java` (7 tests) verifican:

| Test | Verificación |
|------|-------------|
| Generación de token | El token no es nulo y contiene el username |
| Extracción de username | El username extraído coincide con el original |
| Validación positiva | Un token recién generado es válido |
| Token corrupto | Un token alterado es rechazado |
| Token vacío | Una cadena vacía no se acepta como token |
| Clave corta | Se lanza excepción si la clave JWT tiene menos de 32 caracteres |
| Diferentes usuarios | Tokens de distintos usuarios contienen usernames distintos |

---

## 3. Seguridad en el Ciclo de Vida — DevSecOps

Para la Entrega 3, la seguridad se "desplaza a la izquierda" (*Shift-Left*) integrándose directamente en el pipeline CI/CD:

```mermaid
graph LR
    subgraph "Pipeline CI/CD"
        A["📝 Código"] --> B["🔍 SAST<br/>Semgrep"]
        A --> C["📦 SCA<br/>Dependency-Check"]
        A --> D["🔑 Secrets<br/>Gitleaks + TruffleHog"]
        B --> E["🐳 Build Docker"]
        C --> E
        D --> E
        E --> F["🛡️ Scan Imagen<br/>Trivy"]
        F --> G["🕷️ DAST<br/>OWASP ZAP"]
        G --> H["🚀 Deploy"]
    end
```

| Técnica | Herramienta | Qué busca | Stage del pipeline |
|---------|-------------|-----------|-------------------|
| **SAST** | Semgrep | Vulnerabilidades en código fuente (OWASP Top 10 para Java) | `analysis` |
| **SCA** | OWASP Dependency-Check | CVEs en dependencias de Maven (falla con CVSS ≥ 9) | `analysis` |
| **Secrets Scanning** | Gitleaks + TruffleHog | Tokens, contraseñas, claves API hardcodeadas en el código | `analysis` |
| **Container Scanning** | Trivy | Vulnerabilidades HIGH/CRITICAL en capas de imágenes Docker | `scan` |
| **DAST** | OWASP ZAP | Baseline scan contra la app en ejecución — cabeceras, inyección, CORS | `appscan` |

---

## 4. Seguridad en Kubernetes

El despliegue en Kubernetes implementa **defensa en profundidad**:

### 4.1 Network Policies (Aislamiento de Red)
```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Frontend   │────▶│    Ventas    │────▶│   Usuarios   │
│   :80        │     │    :8081     │     │    :8080     │
└──────────────┘     └──────────────┘     └──────────────┘
      ▲                                        ▲
      │                                        │
  Recibe tráfico                          SOLO recibe
  del Ingress                             tráfico de Ventas
```

- **Default Deny:** Todo el tráfico ingress al namespace `unimarket` se bloquea por defecto.
- **Allow específico:** Solo se permite el flujo `Frontend → Ventas → Usuarios`.
- **Usuarios aislado:** El microservicio de usuarios **no es accesible** directamente desde fuera del clúster ni desde el frontend — solo desde ventas.

### 4.2 RBAC y Service Accounts
- Se crearon **3 ServiceAccounts** dedicadas (una por servicio) con `automountServiceAccountToken: false` para evitar que los pods accedan a la API de Kubernetes por defecto.
- Un **Role** (`unimarket-config-reader`) otorga permisos de solo lectura a ConfigMaps y Secrets.
- Los **RoleBindings** vinculan este role a cada ServiceAccount.

### 4.3 Gestión de Secretos
- Las credenciales sensibles (JWT secret, contraseña DB, URL DB) se inyectan como **Kubernetes Secrets** (codificados en Base64) y se montan como variables de entorno en los pods.
- Las configuraciones no sensibles (URLs de servicios, perfiles, niveles de log) se gestionan via **ConfigMap**.

### 4.4 Seguridad en Contenedores
- **Multi-stage build:** Solo el JAR compilado y el JRE se incluyen en la imagen final (no hay código fuente ni herramientas de compilación).
- **Usuario no root:** Los contenedores ejecutan como `appuser` (UID 1001), no como root.
- **Healthchecks:** Definidos a nivel de Dockerfile y de Kubernetes (readinessProbe, livenessProbe, startupProbe).