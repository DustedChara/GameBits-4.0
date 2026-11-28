## Actualizaciones Recientes e Integración Full Stack

Se migró el frontend de **GameBites** desde almacenamiento estático/local (`products.js` y `localStorage`) hacia una arquitectura conectada en tiempo real con el backend **Spring Boot** desplegado en Render y base de datos **PostgreSQL (Neon)**, manteniendo `localStorage` únicamente para la sesión activa (`gamebites_user`) y el carrito temporal previo al pago (`gamebites_cart`).

### Resumen de Cambios por Archivo

* **Conexión con API REST (`src/services/api.js`):**
  * Configuración de `API_URL` apuntando al servidor en Render (`https://gamebits-backend.onrender.com/api`) mediante variables de entorno (`VITE_API_URL`).
  * Mapeo bidireccional de datos entre el modelo de React y las entidades de Java (`/productos`, `/usuarios`, `/pedidos`, `/contacto`).
* **Header Dinámico y Alineación (`src/components/organisms/Navbar.jsx`, `Navbar.css`, `Footer.css`):**
  * Homologación de contenedor principal a `max-width: 1400px` con paddings responsivos idénticos entre cabecera y pie de página.
  * Navegación contextual en el `Navbar`: al ingresar a `/admin`, el menú reemplaza los enlaces de tienda por las pestañas administrativas (**Ventas**, **Agregar Producto**, **Catálogo**, **Mensajes**), acceso a **Ver Tienda** y cierre de sesión.
* **Panel de Administración por Vistas (`src/pages/Admin.jsx`):**
  * Separación de secciones mediante parámetros de URL (`?tab=ventas`, `nuevo`, `catalogo`, `mensajes`) y protección de acceso verificando el rol `admin` de la sesión.
  * Conexión directa con el backend para consultar historial de pedidos, crear/eliminar productos y leer mensajes de contacto.
* **Catálogo Dinámico (`src/pages/Home.jsx`, `Products.jsx`, `ProductDetail.jsx`, `Promociones.jsx`):**
  * Sustitución de datos locales estáticos por consultas asíncronas a `getProductos()` y `getProductoPorId()`, reflejando cambios de inventario al instante.
* **Autenticación, Carrito y Contacto (`src/pages/Login.jsx`, `Carrito.jsx`, `Contacto.jsx`):**
  * Validación de inicio de sesión y registro contra `/api/usuarios/login` y `/api/usuarios/registro` sin credenciales expuestas en el cliente.
  * Envío de órdenes de compra a `/api/pedidos` con estructura exacta (`clienteEmail`, `detalleProductos`, `total`).
  * Envío de consultas de clientes a `/api/contacto`.

### Pendientes (Por Completar)

* **Despliegue de ajustes en Backend (Spring Boot / Render):**
  * Incorporar `DataInitializer.java` (`CommandLineRunner`) para inicializar automáticamente el usuario administrador en PostgreSQL al arrancar el servidor.
  * Forzar el rol `"cliente"` por defecto en `UsuarioService.registrar()` para blindar el endpoint público de registro.
* **Despliegue de Frontend en Producción (Vercel):**
  * Configurar la variable de entorno `VITE_API_URL` en Vercel y autorizar el dominio de producción en `CorsConfig.java` del backend.
