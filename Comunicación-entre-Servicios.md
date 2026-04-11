# Comunicación entre Servicios

---

## 1. Introducción
En una arquitectura orientada a servicios (SOA), los distintos componentes del sistema se comunican entre sí mediante interfaces bien definidas. En el caso de UniMarket, esta comunicación se realiza a través de APIs REST, permitiendo el intercambio de información entre microservicios de forma estructurada y desacoplada.

---

## 2. Tipo de Comunicación

La comunicación entre los servicios de UniMarket se basa en los siguientes principios:

- Protocolo: HTTP  
- Estilo arquitectónico: REST  
- Formato de datos: JSON  

Este enfoque permite que los servicios sean independientes entre sí y puedan evolucionar sin afectar directamente a otros componentes del sistema.

---

## 3. Servicios Involucrados

### Servicio Proveedor: Microservicio de Usuarios
Este servicio expone endpoints que permiten consultar información relacionada con los usuarios del sistema.

Responsabilidades:
- Validar la existencia de un usuario  
- Proveer el perfil del usuario  

### Servicio Consumidor: Microservicio de Ventas
Este servicio consume los endpoints del microservicio de usuarios para poder ejecutar su lógica de negocio.

Responsabilidades:
- Crear ventas  
- Calcular comisiones según el perfil del usuario  

---

## 4. Endpoints Utilizados

### Microservicio de Usuarios (Proveedor)

- `GET /usuarios/{id}/existe`  
  Permite verificar si un usuario existe en el sistema.

- `GET /usuarios/{id}/perfil`  
  Retorna el perfil del usuario (por ejemplo: básico, premium, etc.).

### Microservicio de Ventas (Consumidor)

- `POST /ventas/crear`  
  Endpoint encargado de crear una nueva venta, el cual depende de la información proporcionada por el microservicio de usuarios.

---

## 5. Flujo de Comunicación

A continuación se describe el flujo completo de interacción entre los servicios:

![Diagrama de Secuencia](imagenes/diagrama-secuencia.png)

1. El cliente (frontend) envía una solicitud para crear una venta.  
2. El microservicio de ventas recibe la solicitud.  
3. El servicio de ventas realiza una llamada al microservicio de usuarios para verificar si el usuario existe.  
4. Si el usuario existe, se realiza una segunda llamada para obtener su perfil.  
5. Con base en el perfil del usuario, se calcula la comisión correspondiente.  
6. Se registra la venta en el sistema.  
7. El microservicio de ventas responde al cliente con el resultado de la operación.  

Este flujo evidencia una interacción real entre servicios, donde uno depende de la información proporcionada por otro para completar su lógica de negocio.

---

## 6. Beneficios de la Comunicación Implementada

La adopción de este modelo de comunicación permite:

- Separación clara de responsabilidades entre servicios  
- Reducción del acoplamiento entre componentes  
- Mayor facilidad de mantenimiento y escalabilidad  
- Posibilidad de reutilizar servicios en otros contextos  
- Base para la implementación de patrones de resiliencia  

---

## 7. Consideraciones

Aunque la comunicación entre servicios ya se encuentra implementada, es importante considerar que este tipo de arquitectura introduce nuevos desafíos, como:

- Manejo de fallos en la comunicación  
- Latencia entre servicios  
- Necesidad de monitoreo y trazabilidad  

Estos aspectos serán abordados en las secciones de resiliencia y observabilidad del sistema.

---

## 8. Conclusión

La implementación de comunicación entre servicios en UniMarket representa un paso fundamental en la evolución hacia una arquitectura moderna. Esta interacción permite desacoplar la lógica de negocio, mejorar la escalabilidad del sistema y establecer las bases para incorporar mecanismos avanzados como resiliencia, observabilidad y seguridad.