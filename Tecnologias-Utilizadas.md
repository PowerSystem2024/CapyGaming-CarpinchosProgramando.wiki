![Joystick](https://raw.githubusercontent.com/MerAtim/CuartoSemestreUTN/main/Assets/joystick.png)  
## 2. Tecnologías Utilizadas   
CapyGaming ha sido desarrollado con un stack tecnológico moderno para garantizar un rendimiento óptimo, una experiencia de usuario fluida, y una infraestructura sólida tanto en el frontend como en el backend.

### Frontend
Para la construcción de la interfaz de usuario (UI) utilizamos tecnologías modernas que garantizan diseño, interactividad y desarrollo eficiente:

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg" alt="HTML5" width="50" height="50"/> <br>
HTML5: Base estructural de la web, utilizada para definir los elementos visibles en la aplicación.  
<br><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg" alt="CSS3" width="50" height="50"/> <br>
CSS3: Estilo y diseño visual del proyecto, con un enfoque en una estética gamer moderna.  
<br><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" alt="JavaScript" width="50" height="50"/> <br>
JavaScript (ES6+): Lenguaje dinámico para agregar interactividad y funcionalidades avanzadas al frontend.  
<br><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vuejs/vuejs-original.svg" alt="Vue.js" width="50" height="50"/> <br>
Vue.js: Framework progresivo usado para construir interfaces dinámicas y reactivas. Vue.js simplifica la gestión del estado y la composición modular con componentes reutilizables. <br>
<br><img src="https://vitejs.dev/logo.svg" alt="Vite" width="50" height="50"/> <br>
Vite: Herramienta de construcción y desarrollo ultrarrápida, utilizada para levantar el proyecto y mantener un entorno de desarrollo ágil y moderno.
Estructura del Frontend  

### El frontend sigue una arquitectura basada en componentes para maximizar la reutilización y organización del código:

frontend/
<br>├── public/                # Archivos estáticos
<br>├── src/
<br>│    ├── assets/            # Recursos (imágenes, estilos, fuentes)
<br>│    ├── components/        # Componentes reutilizables de Vue.js
<br>│    ├── composables/       # Lógica reutilizable (hooks)
<br>│    ├── router/            # Configuración de rutas
<br>│    ├── utils/             # Utilidades y funciones auxiliares

### Backend
El backend utiliza herramientas robustas y escalables para garantizar que la aplicación sea rápida y confiable, mientras maneja las solicitudes API y la base de datos.

**Tecnologías Principales**:<br>
<br><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" alt="Node.js" width="50" height="50"/><br>
**Node.js**: Entorno de ejecución del lado del servidor que facilita el manejo de múltiples conexiones simultáneas.<br>
<br><img src="https://upload.wikimedia.org/wikipedia/commons/6/64/Expressjs.png" alt="Express.js" width="50" height="50" style="filter: drop-shadow(0px 0px 50px yellow);"/><br>
**Express.js**: Framework web minimalista para construcción de APIs RESTful en Node.js.<br>
<br><img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" width="50" height="50"/> <br>**PostgreSQL**: Base de datos relacional usada para guardar productos, usuarios, y transacciones de manera eficiente.

backend/
<br>├── bd/                     # Configuración de la base de datos
<br>│    ├── pool.js             # Archivo para gestionar la conexión a PostgreSQL
<br>│    ├── seedProducts.js     # Script para inicializar la base de datos con datos de ejemplo
<br>├── routes/                 # Rutas de la API (Endpoints)
<br>├── controllers/            # Lógica para manejar las solicitudes
<br>├── middlewares/            # Middlewares para validaciones y seguridad

### Integraciones
Para ampliar las funcionalidades del proyecto, integramos servicios externos:

MercadoPago API: Sistema de pasarela de pagos que permite realizar transacciones seguras con tarjeta de crédito, débito, y otros métodos.

Implementado en el frontend para pagos rápidos y seguros.
Validación de transacciones y soporte para cuotas sin intereses.
PostgreSQL:

Base de datos relacional para manejar entidades clave como:
Productos: Nombre, precio, stock, categoría.
Usuarios: Registro, credenciales de inicio de sesión.
Pedidos: Historial de compras.

### Estilización
El diseño visual y la experiencia de usuario son fundamentales en CapyGaming. Para mantener una interfaz moderna y relacionada al mundo gamer:

CSS3: Personalizado para garantizar colores y estilos que se alinean con la temática (negro, naranja y azul oscuro).
Iconos: Utilizamos bibliotecas de iconos modernos como Font Awesome para íconos funcionales en botones y menús.
Paleta de colores gamer (con predominancia de tonos oscuros para reducir el brillo y realzar los productos):
<br>🖤 Negro: (#1c1c1c) para fondos oscuros y mejores contrastes.
<br>🧡 Naranja: (#f58d21) para destacar botones y elementos importantes.
<br>💙 Azul Oscuro: (#475a96) en navegación lateral y superior.

### Dependencias Principales
Tanto el frontend como el backend utilizan librerías y herramientas esenciales para el desarrollo del proyecto. A continuación, se enumeran las dependencias más importantes y sus usos:

**Frontend**

| Dependencia | Uso |
| :-- | :-- |
| Vue.js | Desarrollo de componentes reactivos y dinámicos. |
| Vue Router | Manejo de rutas en la aplicación. |
| Axios | Realizar peticiones HTTP al backend. |
| Vite | Construcción y servidor de desarrollo ultrarrápido. |

**Backend**

| Dependencia | Uso |
| :-- | :-- |
| Express.js | Configuración de rutas y manejo de solicitudes. |
| pg (PostgreSQL) | Comunicación directa con la base de datos. |
| Cors | Manejo de las políticas de origen cruzado (CORS). |

### Tecnologías Clave en Acción
Esta combinación de tecnologías asegura que:

El usuario final tenga una experiencia fluida, rápida y atractiva (gracias a Vue.js y Vite).
El administrador del sistema pueda mantener una base de datos organizada y escalable (gracias a PostgreSQL).
La integración de pagos sea segura y confiable (gracias a MercadoPago).

### Diagrama Simplificado del Flujo de Datos
Aquí un esquema simplificado de cómo las tecnologías interactúan en CapyGaming:

[Frontend (Vue.js <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vuejs/vuejs-original.svg" alt="Vue.js" width="15" height="15"/>)] <----> [Backend API (Node.js <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" alt="Node.js" width="15" height="15"/> ➕ Express.js <img src="https://upload.wikimedia.org/wikipedia/commons/6/64/Expressjs.png" alt="Express.js" width="15" height="15" style="filter: drop-shadow(0px 0px 50px yellow);"/>)] <----> [Base de Datos ( PostgreSQL <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" width="15" height="15"/>)]

### Flujo de CapyGaming

Los usuarios interactúan con la aplicación en el frontend.  
El frontend se comunica con el backend para obtener datos de productos, guardar órdenes, o validar pagos.  
El backend interactúa con la base de datos PostgreSQL para almacenar y recuperar información.  


