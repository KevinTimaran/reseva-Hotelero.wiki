## Introducción

Las Historias de Usuario representan las necesidades funcionales de los actores que interactúan con el Sistema de Gestión de Reservas Hoteleras.

Estas historias permiten comprender los objetivos del sistema desde la perspectiva de los usuarios finales y constituyen la base para la definición de los requerimientos funcionales, el diseño de la arquitectura y la implementación de las funcionalidades del proyecto.

Cada historia de usuario describe:

- El actor que interactúa con el sistema.
- La funcionalidad requerida.
- El objetivo o beneficio esperado.
- Los criterios de aceptación que permiten validar su cumplimiento.

---

## Resumen de Historias de Usuario

| ID | Historia de Usuario | Actor |
|----|---------------------|--------|
| HU001 | Registro de clientes | Recepcionista |
| HU002 | Gestión de clientes | Recepcionista |
| HU003 | Gestión de habitaciones | Administrador |
| HU004 | Consulta de disponibilidad de habitaciones | Recepcionista |
| HU005 | Creación de reservas | Recepcionista |
| HU006 | Validación de disponibilidad para reservas | Recepcionista |
| HU007 | Gestión del estado de la reserva | Recepcionista |
| HU008 | Cancelación de reservas | Recepcionista |
| HU009 | Cálculo del valor total de la reserva | Recepcionista |
| HU010 | Asociación de servicios adicionales | Recepcionista |
| HU011 | Registro de pagos de reserva | Recepcionista |
| HU012 | Consulta del historial de reservas del cliente | Recepcionista |
| HU013 | Consulta de reservas activas del día | Recepcionista |
| HU014 | Gestión de usuarios del sistema | Administrador |
| HU015 | Inicio de sesión de usuarios | Usuario |

---

# Historias de Usuario

## HU001 - Registro de Clientes

| Campo | Contenido |
|---------|---------|
| **ID** | HU001 |
| **Título** | Registro de clientes |
| **Descripción** | **Como:** Recepcionista **Quiero:** registrar nuevos clientes en el sistema **Para:** disponer de su información durante el proceso de reserva y alojamiento. |
| **Criterios de Aceptación** | 1. El sistema debe permitir registrar nombre, documento, teléfono y correo electrónico del cliente.<br>2. El sistema debe validar que el documento no esté registrado previamente.<br>3. El sistema debe almacenar correctamente la información del cliente.<br>4. El sistema debe mostrar un mensaje de confirmación cuando el registro sea exitoso. |

---

## HU002 - Gestión de Clientes

| Campo | Contenido |
|---------|---------|
| **ID** | HU002 |
| **Título** | Gestión de clientes |
| **Descripción** | **Como:** Recepcionista **Quiero:** consultar y actualizar la información de los clientes registrados **Para:** mantener los datos correctos y facilitar la gestión de reservas. |
| **Criterios de Aceptación** | 1. El sistema debe mostrar una lista de clientes registrados.<br>2. El sistema debe permitir buscar clientes por nombre o documento.<br>3. El sistema debe permitir consultar información detallada.<br>4. El sistema debe permitir actualizar los datos del cliente.<br>5. El sistema debe mostrar un mensaje de confirmación cuando los datos sean actualizados correctamente. |

---

## HU003 - Gestión de Habitaciones

| Campo | Contenido |
|---------|---------|
| **ID** | HU003 |
| **Título** | Gestión de habitaciones |
| **Descripción** | **Como:** Administrador **Quiero:** registrar y gestionar la información de las habitaciones del hotel **Para:** mantener actualizado el inventario y controlar su disponibilidad. |
| **Criterios de Aceptación** | 1. Registrar habitaciones con número, tipo, capacidad, precio y estado.<br>2. Validar que el número de habitación no esté repetido.<br>3. Actualizar información de habitaciones registradas.<br>4. Modificar estados de habitación.<br>5. Mostrar confirmación cuando una habitación sea registrada o actualizada. |

---

## HU004 - Consulta de Disponibilidad de Habitaciones
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU004 |
| **Título** | Consulta de disponibilidad de habitaciones |
| **Descripción** | **Como:** Recepcionista **Quiero:** consultar las habitaciones disponibles según una fecha de entrada y una fecha de salida. **Para:** ofrecer al cliente opciones reales de alojamiento y evitar reservas sobre habitaciones no disponibles. |
| **Criterios de Aceptación** | 1. El sistema debe permitir ingresar una fecha de entrada y una fecha de salida para consultar disponibilidad. 2. El sistema debe validar que la fecha de entrada sea anterior a la fecha de salida. 3. El sistema debe mostrar únicamente las habitaciones disponibles para el rango de fechas seleccionado. 4. El sistema debe excluir habitaciones ocupadas, reservadas o en mantenimiento. 5. El sistema debe mostrar información básica de cada habitación disponible, como número, tipo, capacidad y precio por noche. |
| **Wireframe** | `!Image` El wireframe debe mostrar una pantalla de consulta con campos para fecha de entrada y fecha de salida, botón de búsqueda y listado de habitaciones disponibles con número, tipo, capacidad, precio y estado. |
...

## HU005 - Creación de Reservas

...

## HU006 - Validación de Disponibilidad para Reservas

...

## HU007 - Gestión del Estado de la Reserva

...

## HU008 - Cancelación de Reservas

...

## HU009 - Cálculo del Valor Total de la Reserva

...

## HU010 - Asociación de Servicios Adicionales

...

## HU011 - Registro de Pagos de Reserva

...

## HU012 - Consulta del Historial de Reservas del Cliente

...

## HU013 - Consulta de Reservas Activas del Día

...

## HU014 - Gestión de Usuarios del Sistema

...

## HU015 - Inicio de Sesión de Usuarios

...

---

## Observaciones

Las historias de usuario presentadas constituyen la base funcional del Sistema de Gestión de Reservas Hoteleras y permiten derivar los requerimientos funcionales, diagramas UML, arquitectura y componentes implementados durante el desarrollo del proyecto.