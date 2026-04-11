# Arquitectura del Sistema

---

## 1. Introducción
En esta sección se describe la evolución arquitectónica del sistema UniMarket, pasando de una arquitectura inicial básica hacia una arquitectura orientada a servicios (SOA), incorporando principios de desacoplamiento, escalabilidad y comunicación entre componentes.

---

## 2. Arquitectura Inicial

En su versión inicial, el sistema estaba compuesto por una estructura más simple, donde la lógica de negocio se encontraba menos desacoplada y sin una clara separación de responsabilidades entre componentes.

### Características principales:

- Comunicación directa entre componentes sin abstracción de servicios  
- Alto acoplamiento entre módulos  
- Ausencia de mecanismos de resiliencia ante fallos  
- Sin monitoreo ni trazabilidad del sistema  
- Falta de mecanismos de seguridad para proteger endpoints  

### Limitaciones identificadas:

- Dificultad para escalar el sistema  
- Dependencia fuerte entre componentes  
- Fallos en un módulo afectaban directamente a todo el sistema  
- Imposibilidad de monitorear el comportamiento en tiempo real  

---

## 3. Arquitectura Evolucionada

Para resolver las limitaciones anteriores, el sistema fue rediseñado bajo un enfoque de arquitectura orientada a servicios (SOA), separando responsabilidades y permitiendo la comunicación entre componentes mediante APIs REST.

### Componentes del sistema:

#### Frontend (Cliente Web)
Interfaz de usuario encargada de interactuar con los servicios del sistema mediante solicitudes HTTP.

#### Microservicio de Usuarios
Encargado de gestionar la información de los usuarios, incluyendo validación de existencia y obtención de perfiles.

#### Microservicio de Ventas
Responsable de la lógica de negocio asociada a la creación de ventas y cálculo de comisiones. Este servicio consume información del microservicio de usuarios.

#### Infraestructura de Observabilidad
Permite monitorear el sistema mediante métricas, dashboards y trazabilidad distribuida.

---

## 4. Comunicación entre Servicios

La comunicación entre los microservicios se realiza mediante APIs REST, donde el microservicio de ventas actúa como consumidor y el microservicio de usuarios como proveedor.

### Flujo de interacción:

1. El cliente realiza una solicitud para crear una venta  
2. El microservicio de ventas recibe la solicitud  
3. Se consulta al microservicio de usuarios para verificar si el usuario existe  
4. Se obtiene el perfil del usuario  
5. Se calcula la comisión según el perfil  
6. Se registra la venta y se retorna la respuesta al cliente  

### Endpoints involucrados:

**Microservicio de Usuarios (Proveedor):**
- `GET /usuarios/{id}/existe`
- `GET /usuarios/{id}/perfil`

**Microservicio de Ventas (Consumidor):**
- `POST /ventas/crear`

Esta interacción evidencia una arquitectura orientada a servicios con intercambio real de información entre componentes.

---

## 5. Principios Arquitectónicos Aplicados

Durante la evolución del sistema se aplicaron los siguientes principios:

- **Desacoplamiento:** separación de responsabilidades en diferentes servicios  
- **Reutilización:** servicios reutilizables por distintos consumidores  
- **Escalabilidad:** posibilidad de escalar servicios de forma independiente  
- **Mantenibilidad:** código más organizado y fácil de extender  
- **Interoperabilidad:** comunicación mediante estándares como HTTP y REST  

---

## 6. Diagrama de Arquitectura

A continuación se presenta el diagrama general del sistema:

*(Insertar aquí el diagrama de arquitectura general del sistema)*

Se recomienda incluir:

- Cliente (Frontend)  
- Microservicio de Ventas  
- Microservicio de Usuarios  
- Comunicación REST entre servicios  
- Herramientas de observabilidad (opcional en este diagrama)  

---

## 7. Conclusión

La evolución arquitectónica de UniMarket permitió transformar un sistema básico en una solución más robusta y alineada con prácticas modernas de desarrollo. La implementación de una arquitectura orientada a servicios mejora la escalabilidad, reduce el acoplamiento y facilita la integración de nuevas capacidades como resiliencia, observabilidad y seguridad.