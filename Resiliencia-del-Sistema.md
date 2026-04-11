# Resiliencia del Sistema

---

## 1. Introducción

En una arquitectura orientada a servicios, la comunicación entre componentes distribuidos introduce riesgos adicionales frente a una arquitectura monolítica. Si un servicio depende de otro para completar su lógica de negocio, una falla en la red, una demora excesiva o la indisponibilidad temporal de un componente puede afectar directamente el comportamiento general del sistema.

Para reducir este riesgo, en UniMarket se implementaron mecanismos de resiliencia sobre la comunicación entre el microservicio de ventas y el microservicio de usuarios. El objetivo es evitar que una falla puntual en el servicio proveedor detenga completamente el flujo de negocio y, en su lugar, ofrecer una respuesta controlada y predecible.

---

## 2. Problema Identificado

Dentro de la arquitectura de UniMarket, el microservicio de ventas depende del microservicio de usuarios para completar el proceso de creación de una venta. En particular, antes de registrar una venta es necesario:

- Verificar si el usuario existe
- Consultar el perfil del usuario
- Calcular la comisión correspondiente con base en dicho perfil

Esto implica que, si el microservicio de usuarios falla o deja de responder, el microservicio de ventas también podría verse afectado. Sin un mecanismo de resiliencia, esta dependencia generaría problemas como:

- Interrupción completa del flujo de ventas
- Respuestas de error no controladas
- Mayor fragilidad ante fallos temporales
- Mala experiencia para el usuario final

---

## 3. Estrategia de Resiliencia Implementada

Para mitigar estos riesgos, se implementó resiliencia en el microservicio de ventas utilizando **Resilience4j**, aplicando los siguientes patrones:

### Circuit Breaker
Evita seguir realizando llamadas a un servicio que ya presenta fallos repetidos. Cuando se supera un umbral de error, el circuito se abre y las solicitudes posteriores no intentan comunicarse con el servicio caído, sino que redirigen el flujo hacia una respuesta alternativa.

### Retry
Permite reintentar automáticamente una operación que falló, asumiendo que algunas fallas pueden ser temporales, por ejemplo, problemas momentáneos de red o latencia.

### Fallback
Define un comportamiento alternativo cuando la operación no puede completarse correctamente, ya sea porque se agotaron los reintentos o porque el circuito se encuentra abierto.

---

## 4. Punto de Aplicación

La resiliencia fue aplicada en el componente encargado de la comunicación con el microservicio de usuarios, específicamente en el cliente de integración del microservicio de ventas.

Las funcionalidades protegidas corresponden a dos operaciones clave:

- Verificación de existencia del usuario
- Obtención del perfil del usuario

Estas dos llamadas son críticas dentro del flujo de creación de ventas y, por tanto, representan un punto natural para implementar mecanismos de tolerancia a fallos.

---

## 5. Funcionalidades Cubiertas

La resiliencia se evidencia en al menos dos funcionalidades del sistema:

### 5.1 Verificación de existencia del usuario
Antes de registrar una venta, el sistema consulta al microservicio de usuarios para validar si el usuario existe. Esta operación se encuentra protegida mediante reintentos automáticos, control de fallos repetidos y un fallback.

### 5.2 Obtención del perfil del usuario
Después de validar la existencia del usuario, el microservicio de ventas solicita el perfil del usuario para determinar la estrategia de comisión correspondiente. Esta segunda operación también cuenta con mecanismos de resiliencia.

Con ello, se cumple el requisito de aplicar resiliencia en al menos dos funcionalidades o endpoints relacionados con la comunicación entre servicios.

---

## 6. Comportamiento del Sistema ante Fallos

### Antes de la implementación
Sin resiliencia, una falla del microservicio de usuarios provocaría errores directos en el microservicio de ventas. Esto afectaría la continuidad del proceso y obligaría a propagar la excepción al cliente final.

### Después de la implementación
Con la incorporación de Circuit Breaker, Retry y Fallback, el sistema responde de manera más controlada:

1. El microservicio de ventas intenta comunicarse con el microservicio de usuarios.
2. Si ocurre una falla transitoria, la operación se reintenta automáticamente.
3. Si las fallas persisten, el Circuit Breaker registra el problema.
4. Si se supera el umbral configurado, el circuito se abre temporalmente.
5. En lugar de seguir insistiendo sobre un servicio inestable, se activa un fallback.

Este comportamiento mejora la robustez del sistema y evita que una falla puntual bloquee por completo el proceso de ventas.

---

## 7. Fallbacks Definidos

Se definieron dos respuestas alternativas para mantener la continuidad del sistema en caso de fallo:

### Fallback para verificación de existencia
Si no es posible verificar la existencia del usuario, el sistema asume temporalmente que el usuario existe, permitiendo que el flujo continúe.

### Fallback para obtención de perfil
Si no se puede recuperar el perfil del usuario, el sistema retorna un perfil por defecto de tipo `STANDARD`, lo que permite completar el cálculo de comisión con una estrategia segura y conocida.

Estos fallbacks no eliminan la necesidad de corregir la falla de origen, pero sí permiten reducir el impacto inmediato sobre la operación del sistema.

---

## 8. Configuración General de Resiliencia

La configuración implementada contempla los siguientes lineamientos generales:

- Ventana deslizante para evaluar fallos recientes
- Umbral de porcentaje de fallos para abrir el circuito
- Tiempo de espera antes de pasar nuevamente a estado de prueba
- Número limitado de llamadas permitidas en estado semiabierto
- Número máximo de reintentos por operación
- Tiempo de espera entre reintentos
- Publicación de métricas asociadas a resiliencia para monitoreo posterior

Esta configuración permite que la política de resiliencia no quede embebida únicamente en el código, sino también parametrizada y ajustable según el comportamiento del sistema.

---

## 9. Beneficios Obtenidos

La implementación de resiliencia aporta beneficios importantes a la arquitectura de UniMarket:

- Reduce el impacto de fallos temporales en la comunicación entre servicios
- Evita sobrecargar un servicio que ya presenta errores
- Mejora la continuidad del flujo de negocio
- Permite respuestas más controladas ante fallos
- Sienta las bases para monitorear el estado del sistema mediante métricas

En conjunto, estos beneficios fortalecen la robustez de la solución y la acercan a prácticas reales de arquitecturas distribuidas modernas.

---

## 10. Relación con la Arquitectura del Sistema

La resiliencia no se implementa de manera aislada, sino como complemento de la arquitectura orientada a servicios adoptada en UniMarket. Al existir comunicación real entre un servicio consumidor y un servicio proveedor, se hace necesario incorporar mecanismos que permitan manejar fallos de red, indisponibilidad temporal y errores repetidos sin comprometer completamente el sistema.

Por esta razón, la resiliencia se convierte en un componente fundamental dentro de la evolución arquitectónica del proyecto.

---

## 11. Evidencias Sugeridas

Para respaldar esta sección en la presentación y en la documentación, se recomienda incluir evidencias como:

- Capturas de logs donde se observen los intentos de comunicación
- Evidencia del uso del fallback cuando el servicio de usuarios no está disponible
- Evidencia del cambio de estado del Circuit Breaker
- Capturas de métricas expuestas por Actuator o Prometheus relacionadas con resiliencia
- Pruebas funcionales del endpoint de creación de ventas bajo condiciones normales y bajo fallo simulado

---

## 12. Conclusión

La incorporación de mecanismos de resiliencia en UniMarket permitió fortalecer la comunicación entre servicios y reducir la dependencia frágil entre componentes distribuidos. Gracias al uso de Circuit Breaker, Retry y Fallback, el sistema puede reaccionar de forma controlada ante fallos del microservicio de usuarios, manteniendo la continuidad del proceso de ventas y mejorando la estabilidad general de la arquitectura.