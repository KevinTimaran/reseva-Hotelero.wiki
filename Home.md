# Sistema de Gestión de Reservas Hoteleras — Wiki del Proyecto

Bienvenido a la wiki oficial del **Sistema de Gestión de Reservas Hoteleras**, una plataforma web desarrollada para apoyar la administración operativa de establecimientos hoteleros mediante la gestión centralizada de clientes, habitaciones, reservas, servicios adicionales, pagos y usuarios del sistema.

El proyecto surge de la necesidad de optimizar los procesos relacionados con la reserva y ocupación de habitaciones, permitiendo mantener un control eficiente de la disponibilidad, el historial de reservas y los pagos asociados a cada estadía.

La solución ha sido diseñada siguiendo principios de **Programación Orientada a Objetos**, aplicando una **arquitectura por capas**, principios **SOLID** y buenas prácticas de desarrollo de software, con el objetivo de garantizar un sistema mantenible, escalable y fácil de evolucionar.

La aplicación utiliza **Spring Boot** como framework principal para el desarrollo del backend, **MongoDB Atlas** como sistema de persistencia de datos y una API REST para la comunicación entre los diferentes componentes del sistema.

---

## Contenido de la Wiki

| Página | Descripción |
|----------|----------|
| Historias de Usuario | Las 15 HU con criterios de aceptación y prioridad |
| Requerimientos Funcionales | Los 15 RF del sistema |
| Requerimientos No Funcionales | Los 15 RNF organizados por atributos de calidad |
| Diagramas UML | Diagramas de Casos de Uso, Clases, Componentes, Despliegue y Vista de Desarrollo |
| Arquitectura del Sistema | Arquitectura por capas y organización del proyecto |
| Base de Datos | Modelo de datos y colecciones MongoDB |
| API REST | Endpoints y documentación técnica del backend |

---

## Funcionalidades Principales

- Gestión de usuarios del sistema.
- Inicio de sesión de administradores y recepcionistas.
- Registro y administración de clientes.
- Registro y administración de habitaciones.
- Consulta de disponibilidad de habitaciones.
- Creación y gestión de reservas.
- Actualización y cancelación de reservas.
- Gestión de servicios adicionales.
- Registro de pagos.
- Consulta de historial de reservas.
- Consulta de reservas activas.

---

## Arquitectura General

El sistema está construido siguiendo una arquitectura por capas que separa claramente las responsabilidades de cada componente, permitiendo desacoplar la lógica de presentación, la lógica de negocio y el acceso a datos.

```text
Controller
↓
DTO
↓
Service
↓
Repository
↓
MongoDB Atlas
```

Esta organización facilita el mantenimiento del sistema, mejora la reutilización de código y favorece la escalabilidad de la aplicación.

---

# Actores

Los actores representan las personas, sistemas o componentes que interactúan con el Sistema de Gestión de Reservas Hoteleras. Su identificación permite comprender quién utiliza el sistema, cuáles son sus responsabilidades y cómo participan dentro de los diferentes procesos funcionales implementados.

| **Módulo funcional** | **Propósito** | **Funcionalidades principales** | **Entradas principales** | **Salidas principales** | **Requisitos asociados** |
| --- | --- | --- | --- | --- | --- |
| **Gestión de autenticación** | Controlar el acceso seguro de los usuarios al sistema. | Inicio de sesión, validación de credenciales, control de acceso según rol y verificación de usuarios activos. | Correo electrónico, contraseña y rol del usuario. | Acceso permitido, acceso denegado, mensaje de error o redirección al sistema. | RF-015 |
| **Gestión de clientes** | Administrar la información de los clientes del hotel. | Registro de clientes, consulta de clientes, actualización de datos y validación de documento único. | Nombre, documento, teléfono, correo electrónico y datos de búsqueda. | Cliente registrado, cliente actualizado, listado de clientes o mensaje de validación. | RF-001, RF-002 |
| **Gestión de habitaciones** | Mantener actualizado el inventario de habitaciones del hotel. | Registro de habitaciones, actualización de datos, consulta de habitaciones y cambio de estado. | Número de habitación, tipo, capacidad, precio por noche y estado. | Habitación registrada, habitación actualizada, listado de habitaciones o estado actualizado. | RF-003 |
| **Consulta de disponibilidad** | Verificar qué habitaciones pueden reservarse en un rango de fechas. | Búsqueda por fecha de entrada y salida, validación de disponibilidad y exclusión de habitaciones ocupadas, reservadas o en mantenimiento. | Fecha de entrada, fecha de salida, tipo de habitación y número de huéspedes. | Listado de habitaciones disponibles o mensaje de no disponibilidad. | RF-004, RF-006 |
| **Gestión de reservas** | Administrar el proceso principal de creación y seguimiento de reservas hoteleras. | Creación de reservas, asignación de cliente y habitación, validación de fechas, cambio de estado, cancelación y finalización de reservas. | Cliente, habitación, fecha de entrada, fecha de salida, número de huéspedes y estado de la reserva. | Reserva creada, reserva actualizada, reserva cancelada, reserva finalizada o mensaje de error. | RF-005, RF-006, RF-007, RF-008, RF-013 |
| **Gestión de servicios adicionales** | Asociar servicios complementarios a una reserva. | Consulta de servicios disponibles, selección de servicios, asociación de servicios a la reserva y actualización del valor total. | Reserva seleccionada, servicio adicional, cantidad o selección del servicio. | Servicios asociados, resumen actualizado de la reserva y nuevo valor total. | RF-010 |
| **Cálculo de valor total** | Calcular automáticamente el costo final de la estadía. | Cálculo por número de noches, precio de habitación, servicios adicionales y actualización del total al modificar datos. | Precio por noche, fechas de estadía, número de noches y servicios adicionales. | Subtotal, valor de servicios adicionales y valor total de la reserva. | RF-009, RF-010 |
| **Gestión de pagos** | Registrar y controlar los pagos realizados por los clientes. | Registro de pagos, selección de método de pago, cálculo de saldo pendiente y actualización del estado del pago. | Reserva, valor pagado, método de pago y fecha del pago. | Pago registrado, estado de pago actualizado, saldo pendiente o comprobante básico. | RF-011 |
| **Consulta de historial** | Permitir la revisión de reservas anteriores, actuales o canceladas de un cliente. | Búsqueda de cliente, consulta de reservas asociadas, visualización de estados y detalle de reserva. | Nombre o documento del cliente. | Historial de reservas, detalle de reserva y estados asociados. | RF-012 |
| **Gestión de usuarios** | Administrar los usuarios internos que pueden utilizar el sistema. | Registro de usuarios, asignación de roles, actualización de datos, activación y desactivación de usuarios. | Nombre, correo, contraseña, rol y estado del usuario. | Usuario registrado, usuario actualizado, usuario desactivado o listado de usuarios. | RF-014, RF-015 |