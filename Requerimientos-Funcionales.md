# Requerimientos Funcionales

## Introducción

Los requerimientos funcionales describen las funcionalidades y comportamientos que el Sistema de Gestión de Reservas Hoteleras debe proporcionar para satisfacer las necesidades identificadas durante el análisis del problema.

Estos requerimientos representan las capacidades que deberá ofrecer la aplicación a los diferentes actores del sistema y constituyen la base para el diseño de la arquitectura, los diagramas UML, la implementación de la lógica de negocio y las pruebas realizadas durante el desarrollo.

Cada requerimiento funcional define una necesidad específica que el sistema debe cumplir para garantizar el correcto funcionamiento de los procesos relacionados con la gestión de clientes, habitaciones, reservas, servicios adicionales, pagos y usuarios.

---

## Resumen de Requerimientos Funcionales

| Código | Nombre | Descripción |
|----------|----------|----------|
| RF001 | Registrar clientes | El sistema debe permitir registrar clientes con información básica como nombre, documento, teléfono y correo electrónico. |
| RF002 | Editar información del cliente | El sistema debe permitir consultar, actualizar y eliminar la información de los clientes registrados. |
| RF003 | Registrar habitaciones | El sistema debe permitir registrar habitaciones con datos como número, tipo de habitación, capacidad, precio por noche y estado. |
| RF004 | Consulta de disponibilidad de habitaciones | El sistema debe permitir consultar la disponibilidad de habitaciones según un rango de fechas seleccionado. |
| RF005 | Crear reservas | El sistema debe permitir crear una reserva asociando un cliente, una habitación, fecha de entrada, fecha de salida y número de huéspedes. |
| RF006 | Validación de reserva | El sistema debe validar que una habitación no pueda ser reservada si ya se encuentra ocupada, reservada o en mantenimiento durante las fechas solicitadas. |
| RF007 | Modificar estado de reserva | El sistema debe permitir modificar el estado de una reserva. |
| RF008 | Cancelar reserva | El sistema debe permitir cancelar una reserva registrada conservando su historial. |
| RF009 | Calcular valor total | El sistema debe calcular automáticamente el valor total de una reserva. |
| RF010 | Asociar servicios adicionales | El sistema debe permitir asociar servicios adicionales a una reserva. |
| RF011 | Registrar pagos relacionados | El sistema debe permitir registrar pagos asociados a una reserva. |
| RF012 | Consultar historial de reservas | El sistema debe permitir consultar el historial de reservas de un cliente. |
| RF013 | Consultar reservas activas | El sistema debe permitir consultar las reservas activas del día. |
| RF014 | Gestionar usuarios del sistema | El sistema debe permitir administrar usuarios internos del sistema. |
| RF015 | Iniciar sesión | El sistema debe permitir iniciar sesión mediante credenciales válidas. |

---

# Requerimientos Funcionales Detallados

## RF001 - Registrar Clientes

### Descripción

El sistema debe permitir registrar clientes almacenando información básica como nombre, documento de identidad, teléfono y correo electrónico.

### Actores

- Recepcionista

### Entradas

- Nombre
- Documento
- Teléfono
- Correo electrónico

### Salidas

- Cliente registrado correctamente.
- Mensaje de confirmación.

---

## RF002 - Editar Información del Cliente

### Descripción

El sistema debe permitir consultar, actualizar y eliminar la información de los clientes previamente registrados.

### Actores

- Recepcionista

### Entradas

- Identificador del cliente.
- Datos actualizados.

### Salidas

- Información actualizada.
- Confirmación de actualización o eliminación.

---

## RF003 - Registrar Habitaciones

### Descripción

El sistema debe permitir registrar habitaciones indicando número, tipo, capacidad, precio por noche y estado.

### Actores

- Administrador

### Entradas

- Número de habitación.
- Tipo de habitación.
- Capacidad.
- Precio por noche.
- Estado.

### Salidas

- Habitación registrada.
- Confirmación de registro.

---

## RF004 - Consulta de Disponibilidad de Habitaciones

### Descripción

El sistema debe permitir consultar las habitaciones disponibles para un rango de fechas determinado.

### Actores

- Recepcionista

### Entradas

- Fecha de entrada.
- Fecha de salida.

### Salidas

- Listado de habitaciones disponibles.

---

## RF005 - Crear Reservas

### Descripción

El sistema debe permitir crear reservas asociando un cliente, una habitación y las fechas de alojamiento.

### Actores

- Recepcionista

### Entradas

- Cliente.
- Habitación.
- Fecha de entrada.
- Fecha de salida.
- Número de huéspedes.

### Salidas

- Reserva creada.
- Confirmación de reserva.

---

## RF006 - Validación de Reserva

### Descripción

El sistema debe validar que una habitación no pueda reservarse cuando ya se encuentre ocupada, reservada o en mantenimiento.

### Actores

- Recepcionista

### Entradas

- Fechas solicitadas.
- Habitación seleccionada.

### Salidas

- Confirmación de disponibilidad.
- Mensaje de indisponibilidad.

---

## RF007 - Modificar Estado de Reserva

### Descripción

El sistema debe permitir modificar el estado de una reserva entre pendiente, confirmada, cancelada o finalizada.

### Actores

- Recepcionista

### Entradas

- Reserva seleccionada.
- Nuevo estado.

### Salidas

- Estado actualizado.

---

## RF008 - Cancelar Reserva

### Descripción

El sistema debe permitir cancelar una reserva manteniendo su registro histórico.

### Actores

- Recepcionista

### Entradas

- Reserva seleccionada.

### Salidas

- Estado actualizado a cancelada.

---

## RF009 - Calcular Valor Total

### Descripción

El sistema debe calcular automáticamente el costo total de una reserva teniendo en cuenta noches reservadas, habitación y servicios adicionales.

### Actores

- Recepcionista

### Entradas

- Fechas de estadía.
- Precio por noche.
- Servicios adicionales.

### Salidas

- Valor total calculado.

---

## RF010 - Asociar Servicios Adicionales

### Descripción

El sistema debe permitir asociar servicios complementarios a una reserva.

### Actores

- Recepcionista

### Entradas

- Reserva seleccionada.
- Servicio adicional.

### Salidas

- Servicio asociado.
- Actualización del valor total.

---

## RF011 - Registrar Pagos Relacionados

### Descripción

El sistema debe registrar pagos asociados a una reserva indicando método de pago y estado.

### Actores

- Recepcionista

### Entradas

- Reserva.
- Valor pagado.
- Método de pago.

### Salidas

- Pago registrado.
- Estado actualizado.

---

## RF012 - Consultar Historial de Reservas

### Descripción

El sistema debe permitir consultar el historial de reservas de un cliente.

### Actores

- Recepcionista

### Entradas

- Cliente.

### Salidas

- Historial de reservas.

---

## RF013 - Consultar Reservas Activas

### Descripción

El sistema debe permitir consultar las reservas activas correspondientes al día actual.

### Actores

- Recepcionista

### Entradas

- Fecha actual.

### Salidas

- Listado de reservas activas.

---

## RF014 - Gestionar Usuarios del Sistema

### Descripción

El sistema debe permitir administrar usuarios internos como administradores y recepcionistas.

### Actores

- Administrador

### Entradas

- Información del usuario.
- Rol asignado.

### Salidas

- Usuario registrado o actualizado.

---

## RF015 - Iniciar Sesión

### Descripción

El sistema debe permitir autenticar usuarios mediante correo electrónico y contraseña.

### Actores

- Administrador
- Recepcionista

### Entradas

- Correo electrónico.
- Contraseña.

### Salidas

- Acceso autorizado.
- Mensaje de error por credenciales inválidas.