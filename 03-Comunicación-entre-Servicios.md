# 🔗 Comunicación entre Servicios

> **Módulo:** Diseño y Arquitectura de Software — UniMarket-2

---

## 1. Modelo de Comunicación

UniMarket implementa comunicación **sincrónica punto a punto** entre sus microservicios, siguiendo el estilo SOA (Arquitectura Orientada a Servicios):

| Característica | Valor |
|----------------|-------|
| **Protocolo** | HTTP/1.1 |
| **Estilo** | REST (Representational State Transfer) |
| **Formato de datos** | JSON |
| **Cliente HTTP** | Spring `RestClient` (Spring Boot 4) |
| **Dirección** | Unidireccional: `ventas` → `usuarios` |
| **Resiliencia** | Resilience4j (Circuit Breaker + Retry + Fallback) |

---

## 2. Roles SOA

### Servicio Proveedor: `unimarket-usuarios` (`:8080`)

Expone información de usuarios como recurso REST. No tiene dependencias externas — es la **hoja** del grafo de servicios.

| Endpoint | Método | Descripción | Ejemplo de respuesta |
|----------|--------|-------------|---------------------|
| `/api/usuarios/{id}/existe` | GET | ¿El usuario existe? | `true` |
| `/api/usuarios/{id}/perfil` | GET | Tipo de perfil del usuario | `"ENTREPRENEUR"` |
| `/api/status` | GET | Health check básico | `"OK"` |

### Servicio Consumidor: `unimarket-ventas` (`:8081`)

Consume datos de usuarios para ejecutar su lógica de negocio. La clase `UsuarioClientService` centraliza estas llamadas y las protege con Resilience4j.

| Endpoint | Método | Descripción | Protección |
|----------|--------|-------------|------------|
| `/api/ventas/crear` | POST | Crea una venta (requiere JWT) | 🔒 JWT + Circuit Breaker |
| `/api/ventas/historial/{id}` | GET | Historial de ventas del usuario | 🔒 JWT |
| `/api/auth/token` | GET/POST | Genera token JWT | 🔓 Público |
| `/api/productos/catalogo` | GET | Catálogo de productos (Abstract Factory) | 🔓 Público |
| `/api/resilience/status` | GET | Estado del Circuit Breaker en vivo | 🔓 Público |

---

## 3. Flujo de Creación de Venta

El caso de uso principal del sistema involucra la siguiente secuencia de interacción:

```mermaid
sequenceDiagram
    actor U as 👤 Usuario
    participant F as Frontend
    participant V as unimarket-ventas
    participant CB as Circuit Breaker
    participant R as Retry
    participant US as unimarket-usuarios

    U->>F: Clic en "Simular Venta"
    F->>V: POST /api/ventas/crear<br/>Authorization: Bearer {jwt}<br/>Body: {usuarioId, montoBase}
    
    V->>V: ① Validar token JWT (JwtAuthenticationFilter)
    
    V->>CB: ② verificarExistencia(usuarioId)
    CB->>R: Intento 1
    R->>US: GET /api/usuarios/{id}/existe
    
    alt ✅ Servicio disponible
        US-->>R: 200 OK — true
        R-->>CB: true
        CB-->>V: true
    else ⚠️ Error transitorio (1er intento)
        US--xR: 503 / Timeout
        R->>US: Reintento (2s después)
        US-->>R: 200 OK — true
        R-->>CB: true
        CB-->>V: true
    else ❌ Servicio caído (todos los intentos)
        US--xR: 503 (3 intentos fallidos)
        R-->>CB: Exception
        CB-->>V: Fallback → true (asume existencia)
    end

    V->>CB: ③ obtenerPerfil(usuarioId)
    CB->>US: GET /api/usuarios/{id}/perfil
    US-->>CB: "ENTREPRENEUR"
    CB-->>V: "ENTREPRENEUR"
    
    V->>V: ④ CommissionContext.setStrategy(EntrepreneurCommission)
    V->>V: ⑤ Calcular: montoBase × 0.05 = comisión
    V->>V: ⑥ montoFinal = montoBase - comisión
    
    V-->>F: 200 OK {usuario, montoBase, comisión, montoFinal, perfil}
    F-->>U: Mostrar resultado de la venta
```

![Diagrama de Secuencia — Flujo de Creación de Venta](imagenes/diagrama-secuencia.png)

### Desglose paso a paso:

1. **Validación JWT** — El `JwtAuthenticationFilter` intercepta la petición, extrae el token del header `Authorization`, valida firma HMAC-SHA256 y expiración (24h).
2. **Verificar existencia** — `UsuarioClientService.verificarExistencia()` llama al servicio de usuarios protegido por Circuit Breaker y Retry.
3. **Obtener perfil** — Se consulta el tipo de usuario para seleccionar la estrategia de comisión adecuada.
4. **Selección de estrategia** — `CommissionContext` aplica el patrón Strategy: STANDARD → 10%, ENTREPRENEUR → 5%, SCHOLARSHIP → 0%.
5. **Cálculo** — Se computa el monto final descontando la comisión.
6. **Respuesta** — Se retorna un JSON con todos los detalles de la transacción.

---

## 4. Decisiones de Diseño

| Decisión | Justificación |
|----------|---------------|
| **REST sincrónico** (no colas/eventos) | El flujo de venta requiere respuesta inmediata; no es necesario desacoplamiento temporal para este MVP |
| **Spring RestClient** (no WebClient) | API bloqueante más simple, adecuada para un flujo request-response sin necesidad de programación reactiva |
| **Fallback permisivo** (`true` por defecto) | Prioriza disponibilidad sobre consistencia estricta — decisión documentada como trade-off aceptable en el contexto académico |
| **Comunicación directa** (no API Gateway) | Simplicidad; solo hay dos servicios. Un gateway añadiría complejidad sin beneficio proporcional |