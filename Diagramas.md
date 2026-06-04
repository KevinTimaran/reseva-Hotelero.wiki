# 5. Arquitectura del Software

La arquitectura del Sistema de Gestión de Reservas Hoteleras se describe mediante diferentes vistas arquitectónicas que permiten representar el sistema desde distintas perspectivas. Estas vistas facilitan la comprensión de la estructura, comportamiento, organización y despliegue de la solución propuesta.

---

# 5.1 Vista de Contexto

La Vista de Contexto permite identificar los actores y sistemas externos que interactúan con el Sistema de Gestión de Reservas Hoteleras. En ella se representan los flujos principales de información entre los usuarios del sistema, la base de datos y los servicios externos utilizados durante la operación del hotel.

<img width="1140" height="851" alt="Vista de Contexto" src="https://github.com/user-attachments/assets/208aaafc-a22b-4148-a2dd-a48cc13ead88" />

---

# 5.2 Vista Funcional

La Vista Funcional describe los componentes que conforman el sistema y las relaciones existentes entre ellos. Esta vista muestra la arquitectura por capas implementada, evidenciando la interacción entre la capa de presentación, controladores, servicios, repositorios, base de datos y sistemas externos.

<img width="1585" height="504" alt="Vista Funcional" src="https://github.com/user-attachments/assets/1e0bd046-ab81-4595-ad6e-d4ef60b050bc" />

---

# 5.3 Vista Lógica

La Vista Lógica representa la estructura conceptual del dominio del problema mediante un diagrama de clases UML. En ella se modelan las entidades principales del sistema, sus atributos, operaciones y relaciones, permitiendo representar las reglas de negocio asociadas a la gestión de reservas hoteleras.

<img width="1112" height="712" alt="Vista Lógica" src="https://github.com/user-attachments/assets/b79fba7b-f50e-4410-9e3a-dd6cf1f2acb7" />

---

# 5.4 Vista de Desarrollo

La Vista de Desarrollo muestra la organización lógica del código fuente y la estructura interna del proyecto. Esta vista evidencia la distribución de paquetes, clases, interfaces y dependencias utilizadas para implementar la arquitectura del sistema, facilitando su mantenimiento, escalabilidad y evolución.

<img width="1340" height="761" alt="Vista de Desarrollo" src="https://github.com/user-attachments/assets/aa383521-8f99-4914-a5e4-9e2ea35c2743" />

---

# 5.5 Vista de Despliegue

La Vista de Despliegue describe la distribución física de los componentes de software dentro de la infraestructura tecnológica donde opera el sistema. Esta vista permite visualizar los nodos de ejecución, los servidores involucrados y los canales de comunicación establecidos entre los distintos elementos que conforman la solución.

<img width="1185" height="761" alt="Vista de Despliegue" src="https://github.com/user-attachments/assets/c4047b0d-ed48-457e-b08b-ed60930fe7bb" />