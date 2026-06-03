# Sistema de Gestión de Reservas Hoteleras — Wiki del Proyecto

Bienvenido a la wiki oficial del **Sistema de Gestión de Reservas Hoteleras**, una plataforma diseñada para optimizar la administración de reservas, habitaciones, clientes y pagos dentro de un establecimiento hotelero.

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

## Descripción del Proyecto

El Sistema de Gestión de Reservas Hoteleras es una plataforma web orientada a la administración integral de un hotel, permitiendo gestionar clientes, habitaciones, reservas, servicios adicionales, pagos y usuarios del sistema.

El objetivo principal es centralizar los procesos operativos del hotel, reducir errores administrativos y facilitar el control de la disponibilidad de habitaciones y el seguimiento de las reservas realizadas por los clientes.

El sistema implementa Programación Orientada a Objetos aplicando principios SOLID y una arquitectura por capas para garantizar mantenibilidad, escalabilidad y reutilización del software.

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

El sistema está construido siguiendo una arquitectura por capas:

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

Esta estructura permite una clara separación de responsabilidades entre la presentación de la API, la lógica de negocio y la persistencia de datos.

---

# Actores

## Introducción

Los actores representan las personas, sistemas o componentes que interactúan directa o indirectamente con el Sistema de Gestión de Reservas Hoteleras.

Su identificación permite comprender quién utiliza el sistema, qué responsabilidades tiene cada participante y cómo se relacionan con las diferentes funcionalidades implementadas.

Dentro del proyecto se identifican actores internos, encargados de operar el sistema, y actores externos o de soporte, que intervienen en procesos específicos como el almacenamiento de información o la gestión de pagos.

---

## Actores del Sistema

| Actor | Tipo | Descripción | Responsabilidades principales | Interacción con el sistema |
| --- | --- | --- | --- | --- |
| **Administrador** | Interno / Principal | Usuario encargado de la administración general del sistema y de la configuración operativa del hotel. | Gestionar usuarios del sistema, registrar y actualizar habitaciones, controlar roles, supervisar reservas y mantener la información general organizada. | Inicia sesión, administra usuarios, gestiona habitaciones, consulta reservas y realiza configuraciones generales del sistema. |
| **Recepcionista** | Interno / Principal | Usuario encargado de atender a los clientes y gestionar las reservas desde la operación diaria del hotel. | Registrar clientes, consultar disponibilidad, crear reservas, cambiar estados de reserva, asociar servicios adicionales y registrar pagos. | Inicia sesión, registra clientes, consulta habitaciones disponibles, crea reservas, actualiza estados, registra pagos y consulta reservas activas del día. |
| **Cliente** | Externo / Principal | Persona que solicita una reserva de habitación en el hotel y proporciona sus datos para quedar registrado en el sistema. | Proporcionar sus datos personales, solicitar disponibilidad, confirmar información de la reserva y realizar pagos según corresponda. | Sus datos son registrados por el recepcionista y quedan asociados a reservas, pagos e historial de estadías. |
| **Sistema de Pago** | Externo / Secundario | Servicio externo o mecanismo utilizado para validar o registrar los pagos realizados por los clientes. | Apoyar el registro del pago, confirmar el método utilizado y permitir controlar si una reserva está pendiente, parcial o pagada. | Se relaciona con el módulo de pagos para registrar valor pagado, método de pago y estado del pago. |
| **Base de Datos MongoDB** | Externo / Soporte Técnico | Sistema de almacenamiento encargado de conservar la información del sistema hotelero. | Guardar clientes, habitaciones, reservas, pagos, servicios adicionales y usuarios del sistema. | Recibe, almacena y devuelve información solicitada por la aplicación mediante los repositorios del backend. |
| **Sistema de Autenticación** | Interno / Soporte | Componente encargado de validar las credenciales de los usuarios que ingresan al sistema. | Verificar correo y contraseña, controlar el acceso según rol y evitar ingresos no autorizados. | Interviene durante el inicio de sesión y permite el acceso a las funciones según el tipo de usuario. |

---

## Estado Actual del Proyecto

Actualmente el proyecto cuenta con:

- Modelo de dominio implementado.
- Repositorios MongoDB.
- Servicios de negocio.
- API REST.
- DTOs para transferencia de datos.
- Manejo centralizado de excepciones.
- Integración con MongoDB Atlas.
- Pruebas mediante Postman.
- Documentación UML completa.
- Arquitectura por capas implementada.
- Persistencia de datos mediante Spring Data MongoDB.