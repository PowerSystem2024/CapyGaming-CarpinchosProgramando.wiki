# Sistema de Componentes

## Arquitectura de Componentes

La aplicación cuenta con **34 componentes Vue** organizados en `frontend/src/components/`, diseñados siguiendo principios de modularidad y reutilización.

## Componentes por Categoría

### Navegación y Layout

| Componente | Descripción | Props Principales |
|-----------|-------------|------------------|
| **NavBar.vue** | Barra de navegación superior con búsqueda, categorías, auth y carrito. Responsive con menú hamburguesa en mobile | - |
| **FooterPag.vue** | Footer con enlaces, información de contacto y carrusel de marcas | - |
| **Home.vue** | Página principal con carruseles de productos destacados, categorías y ofertas | - |
| **NotFound.vue** | Página 404 personalizada | - |

### Carrito y Compra

| Componente | Descripción | Props Principales |
|-----------|-------------|------------------|
| **Carrito.vue** | Página completa del carrito con gestión de cantidades y envío | - |
| **CarritoModal.vue** | Modal flotante del carrito (versión antigua) | `visible`, `carrito` |
| **CarritoModalPreview.vue** | Preview rápido cuando agregas un producto | `visible`, `carrito`, `ultimoProducto` |
| **CheckoutForm.vue** | Formulario de checkout con datos de envío y pago | - |
| **PaymentModal.vue** | Modal con Payment Brick de MercadoPago | `items`, `formData`, `total`, `shippingCost`, `shippingMethod` |
| **PaymentSuccess.vue** | Página de confirmación de pago exitoso | - |
| **PaymentFailure.vue** | Página de pago rechazado | - |
| **PaymentPending.vue** | Página de pago pendiente | - |

### Productos y Catálogo

| Componente | Descripción | Props Principales |
|-----------|-------------|------------------|
| **ProductCard.vue** | Tarjeta de producto reutilizable con imagen, precio, stock y botón | `producto`, `showStock` |
| **ProductoDetalle.vue** | Vista detallada de un producto con galería de imágenes | - |
| **CatalogoCategoria.vue** | Catálogo filtrado por categoría con sidebar de subcategorías | - |
| **ResultadosPage.vue** | Resultados de búsqueda con filtros y ordenamiento | - |
| **Ofertas.vue** | Página de ofertas y descuentos especiales | - |
| **Marcas.vue** | Carrusel infinito de marcas con scroll automático | - |

### Autenticación y Usuario

| Componente | Descripción | Props Principales |
|-----------|-------------|------------------|
| **AuthModal.vue** | Modal unificado de autenticación con tabs login/registro | `isOpen` |
| **Registro.vue** | Formulario de registro con validación | - |
| **InicioSesion.vue** | Formulario de login | - |
| **RecuperarContra.vue** | Solicitud de recuperación de contraseña por email | - |
| **RestablecerContra.vue** | Formulario para restablecer contraseña con token | - |
| **Perfil.vue** | Página de perfil del usuario con edición de datos | - |
| **MisPedidos.vue** | Historial de pedidos del usuario | - |
| **DetallePedido.vue** | Detalle completo de un pedido específico | - |

### Información y Legal

| Componente | Descripción | Props Principales |
|-----------|-------------|------------------|
| **QuienesSomos.vue** | Página sobre la empresa | - |
| **Contacto.vue** | Página de contacto con formulario y mapa | - |
| **ContactoForm.vue** | Formulario de contacto reutilizable | - |
| **PreguntasFrecuentes.vue** | FAQ con acordeón de preguntas | - |
| **TerminosCondiciones.vue** | Términos legales y políticas | - |

### 🔧 Utilidades y Genéricos

| Componente | Descripción | Props Principales |
|-----------|-------------|------------------|
| **Modal.vue** | Modal genérico reutilizable | `isOpen`, `title` |
| **Dropdown.vue** | Dropdown personalizado | `options`, `modelValue` |

## Composables (Hooks)

Lógica reutilizable extraída en `src/composables/`:

| Composable | Función |
|-----------|---------|
| **useAuth.js** | Gestiona estado de autenticación, login, logout, registro |
| **usePayment.js** | Maneja flujo de pagos con MercadoPago |
| **ultimoProducto.js** | Estado compartido del último producto agregado al carrito |

## Utilidades

Funciones helper en `src/utils/`:

| Archivo | Función |
|---------|---------|
| **cartUtils.js** | `addToCart()`, `removeFromCart()`, `getCart()`, `clearCart()` - Gestión del carrito en localStorage |
| **recentlyViewedUtils.js** | Tracking de productos vistos recientemente |

## Services (API Clients)

Capa de comunicación con el backend en `src/services/`:

| Service | Endpoint Base | Métodos |
|---------|--------------|---------|
| **authService.js** | `/api/auth` | `login()`, `register()`, `logout()`, `verifyToken()` |
| **mercadopagoClient.js** | `/api/pagos` | `getPublicKey()`, `createPreference()`, `getPaymentStatus()` |
| **orderService.js** | `/api/ordenes` | `getOrders()`, `getOrderById()`, `createOrder()` |
| **userService.js** | `/api/usuarios` | `getUserProfile()`, `updateProfile()`, `changePassword()` |

## Flujo de Componentes Principales

### Flujo de Compra
Home/Catálogo → ProductCard (click) → ProductoDetalle → CarritoModalPreview → Carrito → CheckoutForm → PaymentModal (MercadoPago) → PaymentSuccess/Failure/Pending

### Flujo de Autenticación
NavBar (click) → AuthModal → InicioSesion/Registro → Perfil → MisPedidos → DetallePedido

### Flujo de Búsqueda
NavBar (search) → ResultadosPage → ProductCard → ProductoDetalle

## Patrón de Diseño

Seguimos el patrón **Container/Presentational**:

- **Pages (Containers)**: Home, Carrito, Perfil, etc. - Manejan lógica y estado
- **Components (Presentational)**: ProductCard, Modal, Dropdown - Solo presentación

## Ventajas del Sistema Modular

✅ **Reutilización**: ProductCard se usa en Home, Catálogo, Ofertas, Resultados  
✅ **Mantenimiento**: Cambios en un componente se reflejan en toda la app  
✅ **Escalabilidad**: Fácil agregar nuevas funcionalidades  
✅ **Testing**: Componentes pequeños son más fáciles de testear  
✅ **Performance**: Code splitting automático con Vite