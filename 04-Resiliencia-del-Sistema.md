# 🛡️ Resiliencia del Sistema

> **Módulo:** Diseño y Arquitectura de Software — UniMarket-2

---

## 1. El Problema

En la arquitectura SOA de UniMarket, el microservicio de ventas **depende** del microservicio de usuarios para completar cada venta. Si el servicio de usuarios falla, se cae o responde lento, sin protección el servicio de ventas propagaría excepciones directamente al usuario final — generando errores HTTP 500, timeouts y una experiencia degradada.

**Escenarios de fallo reales:**
- El servicio de usuarios se reinicia (rolling update en Kubernetes)
- Un pico de tráfico genera latencia excesiva
- Un error de red transitorio interrumpe la conexión
- El contenedor del servicio de usuarios se queda sin memoria

---

## 2. Solución: Resilience4j

Se implementaron **tres patrones de resiliencia** sobre la clase `UsuarioClientService` del microservicio de ventas, usando la librería **Resilience4j 2.4**:

```mermaid
stateDiagram-v2
    [*] --> CLOSED : Estado inicial
    CLOSED --> OPEN : Tasa de fallos ≥ 50%
    OPEN --> HALF_OPEN : Después de 10 segundos
    HALF_OPEN --> CLOSED : 3 llamadas exitosas
    HALF_OPEN --> OPEN : Fallo en prueba
    
    note right of CLOSED : Llamadas pasan normalmente.\nSe evalúan en ventana de 5.
    note right of OPEN : Todas las llamadas van\ndirecto al Fallback.\nNo se contacta al servicio.
    note right of HALF_OPEN : Se permiten 3 llamadas\nde prueba para evaluar\nsi el servicio se recuperó.
```

---

## 3. Configuración Exacta

Los valores están definidos en `application.properties` de `unimarket-ventas`:

### Circuit Breaker

| Parámetro | Valor | Explicación |
|-----------|-------|-------------|
| `slidingWindowType` | `COUNT_BASED` | Evalúa las últimas N llamadas (no por tiempo) |
| `slidingWindowSize` | `5` | Evalúa las últimas 5 llamadas |
| `failureRateThreshold` | `50` | Si ≥50% fallan → se abre el circuito |
| `waitDurationInOpenState` | `10s` | Tiempo de espera antes de pasar a HALF_OPEN |
| `permittedNumberOfCallsInHalfOpenState` | `3` | Llamadas de prueba antes de cerrar el circuito |
| `registerHealthIndicator` | `true` | Expone estado en Actuator |

### Retry

| Parámetro | Valor | Explicación |
|-----------|-------|-------------|
| `maxAttempts` | `3` | Máximo 3 intentos por operación |
| `waitDuration` | `2s` | 2 segundos de espera entre reintentos |

---

## 4. Funcionalidades Protegidas

Se protegieron las **dos operaciones críticas** de comunicación inter-servicio:

### 4.1 Verificación de existencia del usuario
```
GET /api/usuarios/{id}/existe → boolean
```
- **Fallback:** Si el servicio no responde → retorna `true` (se asume que el usuario existe para no bloquear el flujo).
- **Justificación:** Un falso positivo temporal es preferible a bloquear completamente las ventas. El registro de métricas permite detectar cuándo se está usando el fallback.

### 4.2 Obtención del perfil del usuario
```
GET /api/usuarios/{id}/perfil → String (tipo de perfil)
```
- **Fallback:** Si el servicio no responde → retorna `"STANDARD"` (comisión del 10%).
- **Justificación:** El perfil STANDARD aplica la comisión más alta, lo cual es conservador financieramente — se cobra de más en lugar de menos.

---

## 5. Flujo ante Diferentes Escenarios

| Escenario | Retry | Circuit Breaker | Resultado para el usuario |
|-----------|-------|-----------------|--------------------------|
| Servicio OK | No se activa | CLOSED | ✅ Venta exitosa con comisión real |
| Error transitorio (1 de 3) | Reintenta y funciona | CLOSED | ✅ Venta exitosa (con ligera latencia) |
| Servicio caído (3/3 fallan) | 3 intentos fallidos | Registra fallos | ⚠️ Venta con perfil STANDARD (fallback) |
| Servicio caído (≥50% ventana) | No se intenta | OPEN → Fallback directo | ⚠️ Venta con perfil STANDARD (rápido, sin esperar) |
| Servicio se recupera | No se activa | HALF_OPEN → CLOSED | ✅ Venta exitosa con comisión real |

---

## 6. Monitoreo de Resiliencia

El estado del Circuit Breaker se expone en **tres canales**:

1. **Endpoint REST:** `GET /api/resilience/status` — devuelve el estado actual (CLOSED/OPEN/HALF_OPEN), tasa de fallos y conteos de llamadas.
2. **Prometheus:** Métricas `resilience4j_circuitbreaker_*` y `resilience4j_retry_*` son recolectadas automáticamente.
3. **Grafana Dashboard:** Paneles dedicados que muestran:
   - Estado actual del Circuit Breaker (semáforo visual)
   - Tasa de fallos en gauge (0–100%)
   - Llamadas exitosas vs. fallidas por minuto
   - Intentos de Retry por resultado (exitoso sin retry, exitoso con retry, fallido)
   - Latencia HTTP p50/p95/p99

---

## 7. Validación mediante Pruebas

La resiliencia se valida de forma automatizada a través de pruebas de integración con **WireMock**:

| Test (`UsuarioClientServiceIT.java`) | Escenario | Verificación |
|--------------------------------------|-----------|--------------|
| `testVerificarExistenciaExitoso` | Servicio responde OK | Retorna `true` |
| `testVerificarExistenciaConFallback503` | Servicio devuelve 503 | Retry agota intentos → Fallback retorna `true` |
| `testVerificarExistenciaConFallback500` | Error interno 500 | Fallback activado → retorna `true` |
| `testObtenerPerfilExitoso` | Servicio responde OK | Retorna perfil real |
| `testObtenerPerfilConFallback503` | Servicio devuelve 503 | Fallback retorna `"STANDARD"` |
| `testObtenerPerfilConFallback500` | Error interno 500 | Fallback retorna `"STANDARD"` |

Estos tests usan `@SpringBootTest` con un servidor WireMock embebido que simula el servicio de usuarios respondiendo con distintos códigos HTTP, permitiendo verificar el comportamiento completo del Circuit Breaker sin necesidad de infraestructura real.