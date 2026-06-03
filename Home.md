<html><head></head><body><h1>Sistema de Gestión de Reservas Hoteleras — Wiki del Proyecto</h1><p>Bienvenido a la wiki oficial del Sistema de Gestión de Reservas Hoteleras, una plataforma diseñada para optimizar la administración de reservas, habitaciones, clientes y pagos dentro de un establecimiento hotelero.</p><h2>Contenido de la Wiki</h2>
Página | Descripción
-- | --
Historias de Usuario | Las 15 HU con criterios de aceptación y prioridad
Requerimientos Funcionales | Los 15 RF del sistema
Requerimientos No Funcionales | Los 15 RNF organizados por atributos de calidad
Diagramas UML | Diagramas de Casos de Uso, Clases, Componentes, Despliegue y Vista de Desarrollo
Arquitectura del Sistema | Arquitectura por capas y organización del proyecto
Base de Datos | Modelo de datos y colecciones MongoDB
API REST | Endpoints y documentación técnica del backend

<h2>Funcionalidades Principales</h2><ul><li><p>Gestión de usuarios del sistema.</p></li><li><p>Inicio de sesión de administradores y recepcionistas.</p></li><li><p>Registro y administración de clientes.</p></li><li><p>Registro y administración de habitaciones.</p></li><li><p>Consulta de disponibilidad de habitaciones.</p></li><li><p>Creación y gestión de reservas.</p></li><li><p>Actualización y cancelación de reservas.</p></li><li><p>Gestión de servicios adicionales.</p></li><li><p>Registro de pagos.</p></li><li><p>Consulta de historial de reservas.</p></li><li><p>Consulta de reservas activas.</p></li></ul><h2>Arquitectura General</h2><p>El sistema está construido siguiendo una arquitectura por capas:</p><pre><code class="language-text">Controller
↓
DTO
↓
Service
↓
Repository
↓
MongoDB Atlas
</code></pre><p>Esta estructura permite una clara separación de responsabilidades entre la presentación de la API, la lógica de negocio y la persistencia de datos.</p><h2>Estado Actual del Proyecto</h2><p>Actualmente el proyecto cuenta con:</p><ul><li><p>Modelo de dominio implementado.</p></li><li><p>Repositorios MongoDB.</p></li><li><p>Servicios de negocio.</p></li><li><p>API REST.</p></li><li><p>DTOs para transferencia de datos.</p></li><li><p>Manejo centralizado de excepciones.</p></li><li><p>Integración con MongoDB Atlas.</p></li><li><p>Pruebas mediante Postman.</p></li><li><p>Documentación UML completa.</p></li></ul></body></html>