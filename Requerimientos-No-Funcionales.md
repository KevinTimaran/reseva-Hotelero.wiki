# Requerimientos No Funcionales

## Introducción

Los requerimientos no funcionales describen las restricciones, características de calidad y condiciones técnicas que debe cumplir el Sistema de Gestión de Reservas Hoteleras durante su operación.

A diferencia de los requerimientos funcionales, estos no definen funcionalidades específicas del sistema, sino aspectos relacionados con la tecnología utilizada, seguridad, rendimiento, mantenibilidad, usabilidad y diseño del software.

El cumplimiento de estos requerimientos garantiza que la solución no solo satisfaga las necesidades funcionales identificadas, sino que también mantenga niveles adecuados de calidad, escalabilidad y facilidad de mantenimiento.

---

## Resumen de Requerimientos No Funcionales

| Código | Categoría | Nombre |
|----------|----------|----------|
| RNF001 | Tecnología | Uso de Java y Spring Boot |
| RNF002 | Datos | Persistencia en MongoDB |
| RNF003 | Seguridad | Autenticación de usuarios |
| RNF004 | Seguridad | Protección de información sensible |
| RNF005 | Validación | Control de datos ingresados |
| RNF006 | Rendimiento | Tiempo de respuesta razonable |
| RNF007 | Usabilidad | Mensajes claros al usuario |
| RNF008 | Mantenibilidad | Código organizado por capas |
| RNF009 | Mantenibilidad | Facilidad de extensión |
| RNF010 | Diseño de Software | Aplicación de principios orientados a objetos |
| RNF011 | Diseño de Software | Soporte para refactorización |
| RNF012 | Disponibilidad | Conservación del historial |

---

# Requerimientos No Funcionales Detallados

## RNF001 - Uso de Java y Spring Boot

### Categoría

Tecnología

### Descripción

El sistema debe ser desarrollado utilizando Java y Spring Boot como tecnologías principales para la construcción de la aplicación.

### Justificación

Estas tecnologías permiten implementar una arquitectura por capas, facilitar el desarrollo de servicios web REST y promover buenas prácticas de ingeniería de software.

---

## RNF002 - Persistencia en MongoDB

### Categoría

Datos

### Descripción

El sistema debe utilizar MongoDB como mecanismo de persistencia para almacenar la información relacionada con clientes, habitaciones, reservas, pagos, servicios adicionales y usuarios.

### Justificación

MongoDB proporciona flexibilidad para el manejo de documentos y facilita la integración con Spring Data MongoDB.

---

## RNF003 - Autenticación de Usuarios

### Categoría

Seguridad

### Descripción

El acceso a las funcionalidades del sistema debe estar restringido exclusivamente a usuarios autenticados mediante credenciales válidas.

### Justificación

Permite evitar accesos no autorizados y proteger la información gestionada por la aplicación.

---

## RNF004 - Protección de Información Sensible

### Categoría

Seguridad

### Descripción

El sistema no debe exponer información sensible como contraseñas, configuraciones internas o datos relacionados con los mecanismos de autenticación.

### Justificación

Contribuye a la protección de la información y reduce riesgos de seguridad.

---

## RNF005 - Control de Datos Ingresados

### Categoría

Validación

### Descripción

El sistema debe validar la información proporcionada por los usuarios antes de procesarla o almacenarla.

### Justificación

Permite evitar registros inconsistentes, errores de procesamiento y datos inválidos.

### Ejemplos de Validación

- Campos obligatorios.
- Fechas válidas.
- Valores numéricos positivos.
- Correos electrónicos válidos.

---

## RNF006 - Tiempo de Respuesta Razonable

### Categoría

Rendimiento

### Descripción

Las operaciones más frecuentes del sistema deben responder en tiempos adecuados para garantizar una experiencia de uso fluida.

### Justificación

Mejora la interacción del usuario y evita retrasos innecesarios durante la operación diaria.

### Operaciones Críticas

- Consulta de habitaciones disponibles.
- Registro de clientes.
- Creación de reservas.
- Registro de pagos.

---

## RNF007 - Mensajes Claros al Usuario

### Categoría

Usabilidad

### Descripción

El sistema debe proporcionar mensajes comprensibles tanto para operaciones exitosas como para situaciones de error.

### Justificación

Facilita la interacción de los usuarios con la aplicación y reduce la posibilidad de confusiones.

### Ejemplos

- Reserva registrada correctamente.
- Cliente actualizado correctamente.
- Habitación no disponible para las fechas seleccionadas.

---

## RNF008 - Código Organizado por Capas

### Categoría

Mantenibilidad

### Descripción

La aplicación debe organizarse utilizando una arquitectura por capas que separe claramente las responsabilidades de cada componente.

### Justificación

Facilita el mantenimiento, comprensión y evolución del sistema.

### Capas Implementadas

- Controller
- DTO
- Service
- Repository
- Model

---

## RNF009 - Facilidad de Extensión

### Categoría

Mantenibilidad

### Descripción

La arquitectura del sistema debe permitir la incorporación de nuevas funcionalidades sin requerir modificaciones significativas sobre los componentes existentes.

### Justificación

Favorece la escalabilidad y la evolución futura del software.

### Ejemplos

- Nuevos tipos de habitación.
- Nuevos métodos de pago.
- Nuevos servicios adicionales.

---

## RNF010 - Aplicación de Principios Orientados a Objetos

### Categoría

Diseño de Software

### Descripción

El sistema debe aplicar principios fundamentales de programación orientada a objetos durante su diseño e implementación.

### Justificación

Permite construir soluciones más mantenibles y reutilizables.

### Principios Aplicados

- Encapsulamiento.
- Abstracción.
- Herencia.
- Polimorfismo.

---

## RNF011 - Soporte para Refactorización

### Categoría

Diseño de Software

### Descripción

La estructura del sistema debe permitir realizar mejoras o refactorizaciones sin afectar significativamente el comportamiento funcional de la aplicación.

### Justificación

Facilita la evolución del software y la aplicación de buenas prácticas de diseño.

### Ejemplos

- Sustitución de condicionales por polimorfismo.
- Extracción de nuevas clases de servicio.
- Reorganización de responsabilidades.

---

## RNF012 - Conservación del Historial

### Categoría

Disponibilidad

### Descripción

El sistema debe conservar la información histórica relacionada con reservas y pagos, incluso cuando una reserva sea cancelada o finalizada.

### Justificación

Permite realizar consultas posteriores, auditorías y seguimiento de la operación hotelera.

### Información Conservada

- Reservas canceladas.
- Reservas finalizadas.
- Pagos registrados.
- Historial del cliente.

---

## Observaciones

Los requerimientos no funcionales complementan a los requerimientos funcionales y establecen los criterios de calidad que debe cumplir el Sistema de Gestión de Reservas Hoteleras. Su cumplimiento es fundamental para garantizar una solución robusta, mantenible, segura y alineada con las buenas prácticas de ingeniería de software.