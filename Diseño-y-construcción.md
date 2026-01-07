El sistema TuFood centraliza todas las operaciones de un negocio de comida rápida. Su objetivo es facilitar tanto a los trabajadores como a los usuarios, pedir comida, ya sea a domicilio o en tienda. TuFood ayuda a los trabajadores ofreciendo una interfaz sencilla para controlar las mesas disponibles, los pedidos actuales y su propio perfil de usuario. 

# Componentes y Actores
* TuFood: El núcleo de la solución. Maneja la lógica de negocio, persistencia de datos y coordinación de pedidos.
* Cliente Online: Usuario externo que accede vía web para realizar pedidos a domicilio o para recoger.
* Cliente Presencial: Usuario que interactúa físicamente en el local para consumir en sitio.
* Administrador: Usuario con permisos totales para el mantenimiento del catálogo de comida, de la plantilla de trabajadores, de la gestión de mesas entre otras.
* Trabajador: pueden gestionar mesas y pedidos.

# Flujos de operación
## Gestión de pedidos
El sistema recibe entradas de Clientes y Trabajadores. A su vez, distribuye la información instantemente en el panel de gestión

## Gestión Administrativa
El Administrador realiza operaciones de mantenimiento (CRUD): crear, consultar, actualizar o borrar sobre el catálogo de productos, el registro de empleados y las mesas del negocio, asegurando el buen funcionamiento del negocio.

# Web Application (Frontend)
* Tecnología: Vaadin, HTML5 y CSS.
* Responsabilidad: Proporcionar una interfaz de usuario fluida e interactiva para todos los actores (Clientes, Trabajadores y Administradores).

# Server Application (Backend & UI Logic)
* Tecnología: Java, Spring y Vaadin.
* Responsabilidades:
* * Lógica de Negocio: Validar pedidos, gestionar productos y coordinar los flujos de trabajo.
* * Seguridad: Privar de aquellas funcionalidades destinadas a roles exclusivos a usuarios ajenos al mismo.
* * Orquestación: Decidir qué información debe ver cada empleado en tiempo real.

# Database (Persistencia)
* Tecnología: SQL, subida en tidbcloud.
* Responsabilidad: Almacenar de forma segura y consistente toda la información del negocio.


