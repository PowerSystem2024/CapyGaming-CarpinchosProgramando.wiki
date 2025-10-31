## 3. Estructura del Proyecto
La organización del proyecto CapyGaming sigue una estructura bien definida para garantizar claridad, escalabilidad y facilidad de mantenimiento. Está dividido en dos principales directorios:

🖥️ Frontend: Encargado de la interfaz de usuario (UI) y la interacción del cliente.  
⚙️ Backend: Gestiona la lógica del servidor, la API REST y la conexión con la base de datos.  

A continuación, presentamos el desglose detallado de cada parte del proyecto:  

### El proyecto está organizado en los principales directorios y archivos:


CapyGaming/
 <br>├── backend/ 
 <br>│ ├── bd/ 
 <br>│ │ ├── pool.js # Conexión a PostgreSQL 
 <br>│ │ ├── productsData.js # Datos iniciales de productos 
 <br>│ │ └── seedProducts.js # Seed para poblar BD 
 <br>│ ├── controllers/ 
 <br>│ │   ├── authController.js # Lógica autenticación 
 <br>│ │   ├── mercadopagoController.js # Integración MercadoPago 
 <br>│ │   ├── orderController.js # Gestión de pedidos 
 <br>│ │   ├── productController.js # CRUD productos 
 <br>│ │   └── userController.js # Gestión de usuarios 
 <br>│ ├── middleware/ 
 <br>│ │   ├── auth.js # Verificación JWT 
 <br>│ │   ├── mercadopagoValidation.js # Validación pagos 
 <br>│ │   ├── validation.js # Validación datos 
 <br>│ │   └── webhookSecurity.js # Seguridad webhooks 
 <br>│ ├── routes/ 
 <br>│ │   ── authRoutes.js # Rutas autenticación 
 <br>│ │  ├── mercadopagoRoutes.js # Rutas pagos 
 <br>│ │  ├── orderRoutes.js # Rutas pedidos 
 <br>│ │  ├── productRoutes.js # Rutas productos 
 <br>│ │  └── userRoutes.js # Rutas usuarios 
 <br>│ ├── services/ 
 <br>│ │   ├── mercadopagoService.js # Servicios MercadoPago 
 <br>│ │  ├── orderService.js # Servicios pedidos 
 <br>│ │  └── userService.js # Servicios usuarios 
 <br>│ ├── server.js # Servidor Express 
 <br>│ ├── initDB.js # Inicialización BD 
 <br>│ └── package.json 
 <br>│ │
 <br>│ ├── frontend/ 
 <br>│ ├── public/ 
 <br>│ │   └── logos/ # Logos de marcas 
 <br>│ ├── src/ 
 <br>│ │   ├── api/ 
 <br>│ │   │ └── apiClient.js # Cliente Axios configurado 
 <br>│ │   ├── assets/ 
 <br>│ │   │   ├── styles/ 
 <br>│ │   │   │ └── base.css # Variables CSS globales 
 <br>│ │   │   └── IconosNavBarFooter/ # Iconos e imágenes 
 <br>│ │   ├── components/ # 34 componentes Vue 
 <br>│ │   │   ├── AuthModal.vue # Modal autenticación 
 <br>│ │   │   ├── Carrito.vue # Página carrito 
 <br>│ │   │   ├── CarritoModal.vue # Modal carrito 
 <br>│ │   │   ├── CarritoModalPreview.vue # Preview carrito 
 <br>│ │   │   ├── CatalogoCategoria.vue # Catálogo por categoría 
 <br>│ │   │   ├── CheckoutForm.vue # Formulario checkout 
 <br>│ │   │   ├── Contacto.vue # Página contacto 
 <br>│ │   │   ├── ContactoForm.vue # Formulario contacto 
 <br>│ │   │   ├── DetallePedido.vue # Detalle de pedido 
 <br>│ │   │   ├── Dropdown.vue # Dropdown genérico 
 <br>│ │   │   ├── FooterPag.vue # Footer 
 <br>│ │   │   ├── Home.vue # Página principal 
 <br>│ │   │   ├── InicioSesion.vue # Login 
 <br>│ │   │   ├── Marcas.vue # Carrusel marcas 
 <br>│ │   │   ├── MisPedidos.vue # Historial pedidos 
 <br>│ │   │   ├── Modal.vue # Modal genérico 
 <br>│ │   │   ├── NavBar.vue # Barra navegación 
 <br>│ │   │   ├── NotFound.vue # Error 404 
 <br>│ │   │   ├── Ofertas.vue # Página ofertas 
 <br>│ │   │   ├── PaymentFailure.vue # Pago fallido 
 <br>│ │   │   ├── PaymentModal.vue # Modal pago MercadoPago 
 <br>│ │   │   ├── PaymentPending.vue # Pago pendiente 
 <br>│ │   │   ├── PaymentSuccess.vue # Pago exitoso 
 <br>│ │   │   ├── Perfil.vue # Perfil usuario 
 <br>│ │   │   ├── PreguntasFrecuentes.vue # FAQ 
 <br>│ │   │   ├── ProductCard.vue # Tarjeta producto 
 <br>│ │   │   ├── ProductoDetalle.vue # Detalle producto 
 <br>│ │   │   ├── QuienesSomos.vue # Sobre nosotros 
 <br>│ │   │   ├── RecuperarContra.vue # Recuperar contraseña 
 <br>│ │   │   ├── Registro.vue # Registro usuario 
 <br>│ │   │   ├── RestablecerContra.vue # Restablecer contraseña 
 <br>│ │   │   ├── ResultadosPage.vue # Resultados búsqueda 
 <br>│ │   │   └── TerminosCondiciones.vue # Términos legales 
 <br>│ │   ├── composables/ 
 <br>│ │   │   ├── ultimoProducto.js # Estado último producto 
 <br>│ │   │   ├── useAuth.js # Hook autenticación 
 <br>│ │   │   └── usePayment.js # Hook pagos 
 <br>│ │   ├── router/ 
 <br>│ │   │   └── index.js # Vue Router config 
 <br>│ │   ├── services/ 
 <br>│ │   │   ├── authService.js # API autenticación 
 <br>│ │   │   ├── mercadopagoClient.js # API MercadoPago 
 <br>│ │   │   ├── orderService.js # API pedidos 
 <br>│ │   │   └── userService.js # API usuarios 
 <br>│ │   ├── utils/ 
 <br>│ │   │   ├── cartUtils.js # Utilidades carrito 
 <br>│ │   │   └── recentlyViewedUtils.js # Productos vistos 
 <br>│ │   ├── App.vue # Componente raíz 
 <br>│ │   └── main.js # Entry point 
 <br>│ ├── index.html 
 <br>│ ├── package.json 
 <br>│ └── vite.config.js 
 <br>│ ├── testing/ # Scripts de testing 
 <br>├── .env.example # Variables de entorno 
 <br>├── docker-compose.yml # Configuración Docker 
 <br>├── render.yaml # Deploy Render 
 <br>└── README.md

## Flujo de Datos

Usuario → Frontend (Vue) → apiClient (Axios) → Backend (Express) → PostgreSQL ↓ MercadoPago API

## Tecnologías por Capa

### Frontend
- **Framework**: Vue 3 (Composition API + Options API)
- **Build**: Vite
- **HTTP Client**: Axios
- **Routing**: Vue Router 4
- **Estilos**: CSS puro con variables CSS

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Base de Datos**: PostgreSQL
- **ORM**: SQL nativo con node-postgres
- **Autenticación**: JWT + bcrypt
- **Pagos**: MercadoPago SDK

### Infraestructura
- **Deployment**: Render.com
- **Containerización**: Docker (opcional)
- **CI/CD**: GitHub Actions (futuro)