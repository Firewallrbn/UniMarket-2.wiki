# Seguridad

---

## 1. Introducción

En sistemas distribuidos basados en microservicios, la seguridad es un aspecto fundamental para garantizar que solo usuarios autorizados puedan acceder a los recursos del sistema. La exposición de endpoints sin protección puede generar riesgos como acceso no autorizado, manipulación de información y uso indebido de funcionalidades críticas.

En UniMarket, se implementó un mecanismo de seguridad basado en autenticación y autorización mediante tokens, con el objetivo de proteger los endpoints relevantes del sistema y controlar el acceso a las operaciones más sensibles.

---

## 2. Problema Identificado

En la arquitectura inicial del sistema, los endpoints se encontraban expuestos sin ningún tipo de protección. Esto implicaba que cualquier cliente podía:

- Acceder a información del sistema sin autenticación  
- Ejecutar operaciones críticas como la creación de ventas  
- Interactuar con los servicios sin restricciones  

Esta situación representaba un riesgo significativo para la integridad y seguridad del sistema.

---

## 3. Estrategia de Seguridad Implementada

Para mitigar estos riesgos, se implementó un mecanismo de seguridad utilizando **Spring Security** y autenticación basada en **JSON Web Tokens (JWT)**.

Este enfoque permite validar la identidad del usuario antes de permitir el acceso a los endpoints protegidos, garantizando que solo clientes autenticados puedan interactuar con el sistema.

---

## 4. Flujo de Autenticación

El proceso de autenticación funciona de la siguiente manera:

1. El cliente envía credenciales válidas al sistema (por ejemplo, usuario y contraseña).  
2. El sistema valida las credenciales.  
3. Si son correctas, se genera un token JWT firmado.  
4. El cliente almacena el token.  
5. En cada solicitud posterior, el cliente envía el token en el encabezado HTTP.  
6. El servidor valida el token antes de permitir el acceso al endpoint solicitado.  

Este flujo permite mantener sesiones sin estado (stateless), lo cual es adecuado para arquitecturas basadas en microservicios.

---

## 5. Endpoints Protegidos

Como parte de la implementación, se protegieron al menos dos endpoints relevantes del sistema:

- `POST /ventas/crear`  
  Endpoint encargado de registrar una venta, el cual requiere autenticación para evitar operaciones no autorizadas.

- Endpoint adicional protegido (según configuración del sistema)  
  Se restringe el acceso a operaciones críticas o de consulta sensible.

Estos endpoints requieren la presencia de un token JWT válido para ser ejecutados.

---

## 6. Validación de Token

Cada solicitud que intenta acceder a un endpoint protegido debe incluir el token JWT en el encabezado:

Authorization: Bearer <token>

El sistema realiza las siguientes validaciones:

- Verifica la firma del token  
- Valida su integridad  
- Comprueba que no haya expirado  
- Extrae la información del usuario  

Si el token no es válido o no está presente, la solicitud es rechazada.

---

## 7. Comportamiento del Sistema

### Acceso con token válido
El sistema permite el acceso al endpoint solicitado y ejecuta la operación correspondiente.

### Acceso sin token
El sistema rechaza la solicitud con un error de autenticación.

### Acceso con token inválido o expirado
El sistema deniega el acceso y retorna una respuesta de error, evitando la ejecución de la operación.

---

## 8. Integración con la Arquitectura

La seguridad se integra directamente con la arquitectura orientada a servicios, protegiendo los puntos de entrada del sistema (endpoints REST) sin afectar la comunicación interna entre microservicios.

Esto permite mantener un equilibrio entre seguridad y eficiencia en la comunicación del sistema.

---

## 9. Beneficios Obtenidos

La implementación de seguridad aporta los siguientes beneficios:

- Protección de endpoints críticos  
- Control de acceso basado en identidad  
- Reducción del riesgo de uso indebido del sistema  
- Compatibilidad con arquitecturas distribuidas  
- Escalabilidad mediante autenticación stateless  

---

## 10. Evidencias Sugeridas

Para demostrar la implementación de seguridad, se recomienda incluir:

- Prueba de acceso exitoso con token válido  
- Prueba de acceso fallido sin token  
- Prueba de acceso con token inválido  
- Capturas de solicitudes en herramientas como Postman  
- Ejecución de endpoints protegidos desde el frontend  

Estas evidencias permiten validar que el mecanismo de seguridad se encuentra correctamente implementado.

---

## 11. Conclusión

La incorporación de un mecanismo de seguridad basado en JWT permitió proteger los endpoints del sistema UniMarket y garantizar que solo usuarios autenticados puedan acceder a las funcionalidades críticas.

Esto fortalece la arquitectura del sistema y lo acerca a estándares utilizados en entornos empresariales, donde la protección de la información y el control de acceso son elementos fundamentales.