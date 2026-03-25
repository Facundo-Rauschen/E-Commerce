# 🛒 E-Commerce - Node.js & MongoDB 

Este proyecto es una plataforma de comercio electrónico integral desarrollada con **Node.js** y **Express**. La aplicación destaca por su arquitectura profesional, gestión avanzada de inventario y una experiencia de usuario fluida con actualizaciones en tiempo real.

## 🌟 Características Destacadas

* **Arquitectura por Capas:** Separación clara entre modelos (Mongoose), lógica de negocio (Managers) y controladores de rutas, garantizando un código mantenible y escalable.
* **Proceso de Checkout Robusto:**
    * Validación atómica de stock antes de procesar cualquier transacción.
    * Generación de **Tickets de Compra** con códigos únicos y montos totales.
    * Gestión inteligente de remanentes: los productos sin stock permanecen en el carrito para la próxima compra, mientras se procesan los disponibles.
* **Panel de Control en Tiempo Real:** Administración de productos (CRUD) mediante **WebSockets (Socket.io)**, permitiendo que los cambios se reflejen instantáneamente en todos los clientes conectados.
* **Interfaz Dinámica y UX:**
    * Vistas renderizadas con **Handlebars**.
    * Filtrado avanzado por categorías, ordenamiento de precios y disponibilidad (Solo en Stock) mediante un menú lateral (Offcanvas).
    * Buscador con **autocompletado (Live Search)** y sistema de *debounce* para optimizar peticiones al servidor.
* **Persistencia Híbrida:** Gestión de carritos mediante `localStorage` para la sesión del navegador, sincronizada con la base de datos **MongoDB Atlas**.

## 🛠️ Stack Tecnológico

* **Backend:** Node.js, Express.js.
* **Base de Datos:** MongoDB & Mongoose (Agregaciones, Pagination, Populate).
* **Frontend:** Handlebars, Bootstrap 5, SweetAlert2 (Notificaciones y modales).
* **Comunicación:** WebSockets (Socket.io) y REST API.
* **Herramientas:** Dotenv, Multer (Subida de imágenes), Path.

## 🚀 Instalación y Configuración

1.  **Clonar el repositorio:**
    ```bash
    git clone https://github.com/Facundo-Rauschen/E-Commerce.git
    cd E-Commerce
    ```

2.  **Instalar dependencias:**
    ```bash
    npm install
    ```

3.  **Configurar variables de entorno:**
    Crea un archivo `.env` en la raíz del proyecto con los siguientes datos:
    ```env
    PORT=8080
    MONGO_URL=tu_cadena_de_conexion_mongodb_atlas
    ```

4.  **Iniciar la aplicación:**
    ```bash
    npm start
    ```

## 🛣️ Endpoints Principales

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/api/products` | Lista de productos con paginación, filtros y ordenamiento. |
| `POST` | `/api/products` | Creación de productos (Soporta carga de imágenes). |
| `POST` | `/api/carts/:cid/products/:pid` | Agrega o incrementa la cantidad de un producto en el carrito. |
| `POST` | `/api/carts/:cid/finalizar` | **Procesar checkout:** Valida stock y emite boleta. |
| `DELETE` | `/api/carts/:cid/products/:pid` | Elimina un producto específico del carrito. |

---