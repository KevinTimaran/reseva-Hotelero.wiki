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

...

## HU005 - Creación de Reservas
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU005 |
| **Título** | Creación de reservas |
| **Descripción** | **Como:** Recepcionista **Quiero:** crear una reserva asociando un cliente, una habitación y las fechas de estadía. **Para:** garantizar que la habitación quede separada correctamente para el cliente. |
| **Criterios de Aceptación** | 1. El sistema debe permitir seleccionar un cliente registrado para crear la reserva. 2. El sistema debe permitir seleccionar una habitación disponible. 3. El sistema debe solicitar fecha de entrada, fecha de salida y número de huéspedes. 4. El sistema debe validar que la habitación esté disponible en el rango de fechas seleccionado. 5. El sistema debe registrar la reserva en estado pendiente o confirmada, según el proceso definido por el hotel. 6. El sistema debe mostrar un mensaje de confirmación cuando la reserva sea creada correctamente. |
...

## HU006 - Validación de Disponibilidad para Reservas
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU006 |
| **Título** | Validación de disponibilidad para reservas |
| **Descripción** | **Como:** Recepcionista **Quiero:** que el sistema valide automáticamente la disponibilidad de una habitación antes de confirmar una reserva. **Para:** evitar que una misma habitación sea asignada a dos clientes en fechas iguales o cruzadas. |
| **Criterios de Aceptación** | 1. El sistema debe verificar la disponibilidad de la habitación antes de guardar o confirmar una reserva. 2. El sistema debe comparar la fecha de entrada y salida de la nueva reserva con las reservas existentes. 3. El sistema no debe permitir crear la reserva si la habitación ya está reservada, ocupada o en mantenimiento en ese rango de fechas. 4. El sistema debe mostrar un mensaje claro cuando la habitación no esté disponible. 5. El sistema debe permitir continuar con la reserva únicamente si la habitación está disponible. |
...

## HU007 - Gestión del Estado de la Reserva
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU007 |
| **Título** | Gestión del estado de la reserva |
| **Descripción** | **Como:** Recepcionista **Quiero:** cambiar el estado de una reserva según el avance del proceso. **Para:** mantener actualizado el seguimiento de la reserva y conocer si se encuentra pendiente, confirmada, cancelada o finalizada. |
| **Criterios de Aceptación** | 1. El sistema debe permitir consultar el estado actual de una reserva. 2. El sistema debe permitir cambiar el estado de una reserva a pendiente, confirmada, cancelada o finalizada. 3. El sistema debe validar que solo se puedan modificar reservas existentes. 4. El sistema debe mostrar un mensaje de confirmación cuando el estado de la reserva sea actualizado correctamente. 5. El sistema debe conservar el historial de la reserva aunque su estado cambie. |
...

## HU008 - Cancelación de Reservas
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU008 |
| **Título** | Cancelación de reservas |
| **Descripción** | **Como:** Recepcionista **Quiero:** cancelar una reserva registrada en el sistema. **Para:** liberar la habitación asociada y conservar el historial de la reserva sin eliminar la información. |
| **Criterios de Aceptación** | 1. El sistema debe permitir buscar y seleccionar una reserva existente. 2. El sistema debe mostrar la información principal de la reserva antes de cancelarla. 3. El sistema debe solicitar confirmación antes de cancelar la reserva. 4. El sistema debe cambiar el estado de la reserva a cancelada. 5. El sistema no debe eliminar la reserva del historial. 6. El sistema debe mostrar un mensaje de confirmación cuando la reserva sea cancelada correctamente. |
...

## HU009 - Cálculo del Valor Total de la Reserva
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU009 |
| **Título** | Cálculo del valor total de la reserva |
| **Descripción** | **Como:** Recepcionista **Quiero:** que el sistema calcule automáticamente el valor total de la reserva. **Para:** informar al cliente el costo final de su estadía de forma clara y evitar errores en los cálculos manuales. |
| **Criterios de Aceptación** | 1. El sistema debe calcular el valor total según el precio por noche de la habitación y la cantidad de noches reservadas. 2. El sistema debe incluir en el cálculo los servicios adicionales seleccionados por el cliente. 3. El sistema debe actualizar el valor total cuando se modifiquen las fechas, la habitación o los servicios adicionales. 4. El sistema debe mostrar un resumen con el valor de la habitación, los servicios adicionales y el total final. 5. El sistema debe evitar cálculos con fechas inválidas o valores negativos. |
...

## HU010 - Asociación de Servicios Adicionales
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU010 |
| **Título** | Asociación de servicios adicionales |
| **Descripción** | **Como:** Recepcionista **Quiero:** asociar servicios adicionales a una reserva existente. **Para:** complementar la estadía del cliente y reflejar correctamente los servicios solicitados en el valor total de la reserva. |
| **Criterios de Aceptación** | 1. El sistema debe permitir seleccionar una reserva existente. 2. El sistema debe mostrar los servicios adicionales disponibles, como desayuno, parqueadero o lavandería. 3. El sistema debe permitir agregar uno o varios servicios adicionales a la reserva. 4. El sistema debe actualizar el valor total de la reserva cuando se agreguen servicios adicionales. 5. El sistema debe mostrar un mensaje de confirmación cuando los servicios sean asociados correctamente. |
...

## HU011 - Registro de Pagos de Reserva
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU011 |
| **Título** | Registro de pagos de reserva |
| **Descripción** | **Como:** Recepcionista **Quiero:** registrar los pagos realizados por el cliente sobre una reserva. **Para:** llevar control del estado de pago y verificar si la reserva está pendiente, abonada o pagada completamente. |
| **Criterios de Aceptación** | 1. El sistema debe permitir seleccionar una reserva existente para registrar el pago. 2. El sistema debe permitir ingresar el valor pagado por el cliente. 3. El sistema debe permitir seleccionar el método de pago, como efectivo, tarjeta o transferencia. 4. El sistema debe actualizar el estado del pago según el valor registrado: pendiente, parcial o pagado. 5. El sistema debe mostrar el valor total de la reserva, el valor pagado y el saldo pendiente. 6. El sistema debe mostrar un mensaje de confirmación cuando el pago sea registrado correctamente. |
...

## HU012 - Consulta del Historial de Reservas del Cliente
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU012 |
| **Título** | Consulta del historial de reservas del cliente |
| **Descripción** | **Como:** Recepcionista **Quiero:** consultar el historial de reservas de un cliente. **Para:** conocer sus reservas anteriores, actuales o canceladas y brindar una mejor atención durante el proceso de alojamiento. |
| **Criterios de Aceptación** | 1. El sistema debe permitir buscar un cliente por nombre o número de documento. 2. El sistema debe mostrar las reservas asociadas al cliente seleccionado. 3. El sistema debe mostrar información básica de cada reserva, como habitación, fecha de entrada, fecha de salida, estado y valor total. 4. El sistema debe permitir identificar reservas pendientes, confirmadas, canceladas o finalizadas. 5. El sistema no debe permitir modificar el historial desde esta consulta, solo visualizar la información. |
...

## HU013 - Consulta de Reservas Activas del Día
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU013 |
| **Título** | Consulta de reservas activas del día |
| **Descripción** | **Como:** Recepcionista **Quiero:** consultar las reservas activas del día. **Para:** conocer las entradas, salidas y reservas pendientes que deben ser atendidas durante la jornada. |
| **Criterios de Aceptación** | 1. El sistema debe mostrar las reservas activas correspondientes al día actual. 2. El sistema debe identificar reservas con entrada programada para el día. 3. El sistema debe identificar reservas con salida programada para el día. 4. El sistema debe mostrar información básica de cada reserva, como cliente, habitación, fecha de entrada, fecha de salida y estado. 5. El sistema debe permitir filtrar las reservas por estado, por ejemplo: pendiente, confirmada o finalizada. 6. El sistema debe permitir acceder al detalle de una reserva seleccionada. |
...

## HU014 - Gestión de Usuarios del Sistema
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU014 |
| **Título** | Gestión de usuarios del sistema |
| **Descripción** | **Como:** Administrador **Quiero:** gestionar los usuarios que tienen acceso al sistema. **Para:** controlar qué personas pueden ingresar y qué funciones pueden realizar según su rol. |
| **Criterios de Aceptación** | 1. El sistema debe permitir registrar usuarios con nombre, correo, contraseña y rol. 2. El sistema debe permitir asignar roles como administrador o recepcionista. 3. El sistema debe permitir consultar la lista de usuarios registrados. 4. El sistema debe permitir actualizar la información básica de un usuario. 5. El sistema debe permitir activar o desactivar usuarios del sistema. 6. El sistema debe mostrar un mensaje de confirmación cuando un usuario sea registrado, actualizado o desactivado correctamente. |

...

## HU015 - Inicio de Sesión de Usuarios
| **Campo** | **Contenido** |
| --- | --- |
| **ID** | HU015 |
| **Título** | Inicio de sesión de usuarios |
| **Descripción** | **Como:** Usuario del sistema **Quiero:** iniciar sesión con mis credenciales. **Para:** acceder de forma segura a las funcionalidades del sistema según mi rol. |
| **Criterios de Aceptación** | 1. El sistema debe permitir ingresar correo electrónico y contraseña. 2. El sistema debe validar que los campos obligatorios no estén vacíos. 3. El sistema debe verificar que las credenciales ingresadas sean correctas. 4. El sistema debe permitir el acceso solo a usuarios activos. 5. El sistema debe redirigir al usuario a la pantalla principal después de iniciar sesión correctamente. 6. El sistema debe mostrar un mensaje de error cuando las credenciales sean incorrectas. |
| **Wireframe** | `!Image` El wireframe debe mostrar una pantalla de inicio de sesión con campos para correo electrónico y contraseña, botón para ingresar, mensaje de error en caso de credenciales incorrectas y acceso al sistema según el rol del usuario. |
...

---

## Observaciones

Las historias de usuario presentadas constituyen la base funcional del Sistema de Gestión de Reservas Hoteleras y permiten derivar los requerimientos funcionales, diagramas UML, arquitectura y componentes implementados durante el desarrollo del proyecto.