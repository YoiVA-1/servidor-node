README — E-Commerce de Tecnología Móvil
Descripción

Proyecto de Node.js con Express orientado al desarrollo de una plataforma de comercio electrónico especializada en la venta de teléfonos celulares de alta gama y productos tecnológicos relacionados.

La aplicación está diseñada con una arquitectura preparada para gestionar productos, usuarios, inventario, categorías y procesos de compra, utilizando una API REST como medio principal de comunicación entre el backend y otros clientes o aplicaciones.

Software
Node.js
Visual Studio Code
MySQL
Git
GitHub
Tecnologías utilizadas
Node.js: entorno de ejecución para JavaScript en el servidor.
Express: framework utilizado para construir la API REST y gestionar rutas, solicitudes y respuestas HTTP.
Nodemon: herramienta para reiniciar automáticamente el servidor durante el desarrollo.
Sequelize: ORM utilizado para la comunicación y gestión de modelos de datos con MySQL.
MySQL2: driver utilizado para establecer la conexión entre Sequelize y la base de datos MySQL.
Propósito

El propósito del proyecto es desarrollar una plataforma e-commerce moderna y escalable enfocada en la comercialización de smartphones de alta gama.

Entre los principales objetivos se encuentran:

Gestionar un catálogo de teléfonos celulares.
Administrar categorías y características de los productos.
Controlar precios e inventario.
Gestionar usuarios y clientes.
Permitir la creación y administración de pedidos.
Implementar una API REST organizada y escalable.
Aplicar buenas prácticas de desarrollo backend.
Facilitar futuras integraciones con aplicaciones web o móviles.
Modelo de base de datos

El modelo de datos inicial contempla las principales entidades necesarias para el funcionamiento del comercio electrónico:

USUARIOS
   │
   └──────────< PEDIDOS
                  │
                  └──────────< DETALLE_PEDIDO >────────── PRODUCTOS
                                                           │
                                                           │
                                                       CATEGORIAS

Entidades principales
Usuarios: almacena la información de los clientes y usuarios del sistema.
Productos: contiene la información de los teléfonos celulares disponibles para la venta, incluyendo nombre, descripción, precio, stock y características.
Categorías: permite clasificar los productos por tipo, marca o segmento.
Pedidos: registra las compras realizadas por los usuarios.
Detalle_Pedido: relaciona cada pedido con los productos adquiridos y almacena cantidades y precios.
Relaciones principales
Un usuario puede realizar múltiples pedidos.
Un pedido puede contener múltiples productos.
Un producto puede pertenecer a una categoría.
Un pedido se relaciona con sus productos mediante la entidad Detalle_Pedido.

El modelo podrá evolucionar conforme se incorporen funcionalidades como pagos, direcciones de envío, marcas, promociones, favoritos y métodos de pago.

Flujo de colaboración

El desarrollo del proyecto seguirá un flujo de trabajo basado en Git:

Clonar el repositorio.
Crear una rama específica para cada funcionalidad o corrección.
Realizar los cambios y pruebas correspondientes.
Registrar los cambios mediante commits descriptivos.
Subir la rama al repositorio remoto.
Crear un Pull Request.
Realizar la revisión del código.
Corregir observaciones, si es necesario.
Integrar la rama principal después de su aprobación.
Ejemplo de flujo
git clone <repositorio>

git checkout -b feature/nombre-funcionalidad

git add .

git commit -m "feat: agregar gestión de productos"

git push origin feature/nombre-funcionalidad


Se recomienda utilizar mensajes de commit claros y mantener cada rama enfocada en una funcionalidad específica.

Derechos de autor

© 2026 Jaime Zapata. Todos los derechos reservados.

El código, documentación y demás componentes originales de este proyecto son propiedad de Jaime Zapata, salvo aquellos elementos que pertenezcan a terceros y estén sujetos a sus respectivas licencias.

Licenciamiento

Este proyecto se distribuye bajo la licencia MIT.

La licencia MIT permite utilizar, copiar, modificar, distribuir y sublicenciar el software, siempre que se conserve el aviso de copyright y la licencia correspondiente.

Para una implementación formal del proyecto, se recomienda incluir un archivo LICENSE en la raíz del repositorio con el texto completo de la licencia MIT.