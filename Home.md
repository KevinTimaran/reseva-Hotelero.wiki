# Sistema de Gestión de Reservas Hoteleras — Wiki del Proyecto

El presente proyecto corresponde al diseño y desarrollo de un **Sistema de Gestión de Reservas Hoteleras**, una solución informática orientada a apoyar la administración y control de los procesos operativos de un establecimiento hotelero. La plataforma permite gestionar clientes, habitaciones, reservas, servicios adicionales, pagos y usuarios del sistema de manera centralizada, contribuyendo a mejorar la organización y eficiencia de las actividades relacionadas con la operación diaria del hotel.

La necesidad de este sistema surge debido a las dificultades que pueden presentarse cuando la gestión de reservas y ocupación de habitaciones se realiza de forma manual o mediante herramientas dispersas. Estas situaciones pueden ocasionar inconsistencias en la información, errores en la disponibilidad de habitaciones, problemas en el registro de pagos y dificultades para realizar el seguimiento de las reservas realizadas por los clientes.

Con el propósito de mitigar estas problemáticas, se propone una solución basada en una arquitectura de software moderna que permita centralizar la información, automatizar procesos y proporcionar herramientas de apoyo para la toma de decisiones operativas. El sistema está dirigido principalmente a administradores y recepcionistas, quienes cuentan con funcionalidades específicas de acuerdo con sus responsabilidades dentro de la organización.

Desde una perspectiva técnica, el proyecto fue desarrollado aplicando principios de **Programación Orientada a Objetos**, principios **SOLID** y una **arquitectura por capas**, favoreciendo la mantenibilidad, escalabilidad y reutilización del software. Para su implementación se emplean tecnologías como **Java**, **Spring Boot**, **MongoDB Atlas**, **Maven** y herramientas complementarias para pruebas y documentación.

La presente wiki reúne la documentación funcional, arquitectónica y técnica del proyecto, permitiendo comprender las decisiones de análisis, diseño e implementación adoptadas durante su desarrollo.

---

## Contenido de la Wiki

| Página | Descripción |
|----------|----------|
| Historias de Usuario | Las 15 historias de usuario con sus criterios de aceptación. |
| Requerimientos Funcionales | Los requerimientos funcionales definidos para el sistema. |
| Requerimientos No Funcionales | Los atributos de calidad y restricciones del sistema. |
| Vista Funcional | Descripción de los módulos funcionales y su relación con los requerimientos. |
| Diagramas UML | Diagramas de Casos de Uso, Clases, Componentes, Despliegue y Vista de Desarrollo. |
| Arquitectura del Sistema | Arquitectura por capas y organización del backend. |
| Base de Datos | Modelo de datos y estructura de colecciones MongoDB. |
| API REST | Endpoints implementados y estructura de intercambio de datos. |

---

## Objetivos del Sistema

### Objetivo General

Desarrollar un sistema de gestión de reservas hoteleras que permita administrar de manera eficiente los procesos relacionados con clientes, habitaciones, reservas, servicios adicionales, pagos y usuarios del sistema.

### Objetivos Específicos

- Centralizar la información relacionada con la operación hotelera.
- Facilitar el registro y consulta de clientes.
- Gestionar el inventario y disponibilidad de habitaciones.
- Automatizar la creación y administración de reservas.
- Registrar y controlar los pagos asociados a las reservas.
- Mejorar la trazabilidad y seguimiento de las operaciones realizadas.
- Proporcionar una plataforma organizada y fácil de mantener.

---

## Funcionalidades Principales

El sistema incorpora las siguientes funcionalidades:

- Gestión de usuarios del sistema.
- Inicio de sesión y control de acceso.
- Registro y actualización de clientes.
- Gestión de habitaciones.
- Consulta de disponibilidad de habitaciones.
- Creación de reservas.
- Validación de disponibilidad para reservas.
- Actualización de estados de reserva.
- Cancelación de reservas.
- Asociación de servicios adicionales.
- Cálculo automático del valor total de la reserva.
- Registro de pagos.
- Consulta del historial de reservas.
- Consulta de reservas activas.
- Administración general de la información del hotel.

---

## Arquitectura General

La solución fue diseñada siguiendo una arquitectura por capas, permitiendo separar las responsabilidades de cada componente del sistema y favoreciendo la mantenibilidad del software.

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

### Descripción de Capas

| Capa | Responsabilidad |
|--------|--------|
| Controller | Gestiona las solicitudes HTTP y expone los endpoints de la API REST. |
| DTO | Transporta información entre las diferentes capas del sistema. |
| Service | Implementa la lógica de negocio y las reglas funcionales. |
| Repository | Gestiona el acceso y persistencia de datos. |
| MongoDB Atlas | Almacena la información del sistema de forma permanente. |

---

## Actores del Sistema

Los actores representan las personas, sistemas o componentes que interactúan directa o indirectamente con la solución.

| Actor | Tipo | Descripción |
|--------|--------|--------|
| Administrador | Interno / Principal | Gestiona usuarios, habitaciones y supervisa la operación general del sistema. |
| Recepcionista | Interno / Principal | Gestiona clientes, reservas, servicios adicionales y pagos. |
| Cliente | Externo / Principal | Solicita reservas y proporciona información personal para el proceso de alojamiento. |
| Sistema de Pago | Externo / Secundario | Apoya el registro y control de pagos asociados a las reservas. |
| Base de Datos MongoDB | Externo / Soporte | Almacena toda la información persistente del sistema. |
| Sistema de Autenticación | Interno / Soporte | Valida credenciales y controla el acceso de los usuarios. |

---

## Stack Tecnológico

| Componente | Tecnología |
|------------|------------|
| Lenguaje | Java 21 |
| Framework Backend | Spring Boot 3.x |
| Base de Datos | MongoDB Atlas |
| Persistencia | Spring Data MongoDB |
| Gestión de Dependencias | Maven |
| Arquitectura | Arquitectura por Capas |
| API | REST |
| Pruebas | Postman |
| Control de Versiones | Git y GitHub |
| Documentación | GitHub Wiki |

---

## Estado Actual del Proyecto

Actualmente el proyecto cuenta con:

- Modelo de dominio implementado.
- Entidades y enumeraciones definidas.
- Arquitectura por capas implementada.
- Repositorios MongoDB funcionales.
- Servicios de negocio desarrollados.
- API REST implementada.
- DTOs para transferencia de datos.
- Manejo centralizado de excepciones.
- Integración con MongoDB Atlas.
- Pruebas mediante Postman.
- Diagramas UML completos.
- Documentación técnica y funcional en GitHub Wiki.

---

## Autor

Proyecto académico desarrollado como parte del proceso de análisis, diseño e implementación de software, aplicando buenas prácticas de ingeniería de software, modelado UML y desarrollo backend con Spring Boot y MongoDB.