![Joystick](https://raw.githubusercontent.com/MerAtim/CuartoSemestreUTN/main/Assets/joystick.png)  
<html>
<body>
<!--StartFragment--><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-markdown" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;"># Tecnologías Utilizadas

## Stack Tecnológico Completo

CapyGaming está construido con tecnologías modernas y robustas para garantizar rendimiento, escalabilidad y mantenibilidad.

---

## Frontend

### Framework Principal
- **Vue.js 3.4+**
  - Framework progresivo de JavaScript
  - Composition API y Options API
  - Reactividad declarativa
  - Virtual DOM optimizado
  - [Documentación oficial](https://vuejs.org/)

### Build Tool
- **Vite 5.0+**
  - Build tool ultra-rápido
  - Hot Module Replacement (HMR) instantáneo
  - Optimización automática de código
  - Tree-shaking incluido
  - [Documentación oficial](https://vitejs.dev/)

### Routing
- **Vue Router 4**
  - Enrutamiento SPA
  - Navegación declarativa
  - Guards de navegación
  - Lazy loading de rutas
  - [Documentación oficial](https://router.vuejs.org/)

### HTTP Client
- **Axios 1.6+**
  - Cliente HTTP basado en promesas
  - Interceptores de request/response
  - Transformación automática de datos JSON
  - Cancelación de requests
  - [Documentación oficial](https://axios-http.com/)

### Estilos
- **CSS3 Puro**
  - Variables CSS personalizadas
  - Flexbox y Grid
  - Media queries para responsive
  - Animaciones y transiciones
  - Sin frameworks CSS (tailwind, bootstrap, etc.)

### State Management
- **Composables Vue (Composition API)**
  - Estado reactivo compartido
  - Lógica reutilizable
  - No usa Vuex/Pinia
  - LocalStorage para persistencia de carrito

---

## Backend

### Runtime
- **Node.js 18+**
  - Runtime JavaScript asíncrono
  - Event-driven, non-blocking I/O
  - NPM ecosystem
  - [Documentación oficial](https://nodejs.org/)

### Framework Web
- **Express.js 4.18+**
  - Framework web minimalista
  - Middleware system
  - Routing robusto
  - Compatible con PostgreSQL
  - [Documentación oficial](https://expressjs.com/)

### Base de Datos
- **PostgreSQL 14+**
  - Base de datos relacional
  - ACID compliant
  - Soporte JSON
  - Consultas complejas con JOINs
  - [Documentación oficial](https://www.postgresql.org/)

### Database Driver
- **node-postgres (pg) 8.11+**
  - Driver nativo para PostgreSQL
  - Connection pooling
  - Prepared statements
  - [Documentación oficial](https://node-postgres.com/)

### Autenticación
- **jsonwebtoken (JWT) 9.0+**
  - Autenticación stateless
  - Tokens seguros y verificables
  - Expiración automática
  - [Documentación oficial](https://github.com/auth0/node-jsonwebtoken)

- **bcrypt 5.1+**
  - Hashing de contraseñas
  - Salting automático
  - Protección contra rainbow tables
  - [Documentación oficial](https://github.com/kelektiv/node.bcrypt.js)

### Pagos
- **MercadoPago SDK 2.0+**
  - Integración oficial de MercadoPago
  - Payment Brick
  - Webhooks
  - Gestión de preferencias
  - [Documentación oficial](https://www.mercadopago.com.ar/developers/es/docs)

### Seguridad
- **cors 2.8+**
  - Control de CORS
  - Configuración de origins permitidos
  - [Documentación oficial](https://github.com/expressjs/cors)

- **helmet 7.1+**
  - Headers de seguridad HTTP
  - Protección contra ataques comunes
  - [Documentación oficial](https://helmetjs.github.io/)

- **express-rate-limit 7.1+**
  - Rate limiting
  - Protección contra brute-force
  - [Documentación oficial](https://github.com/express-rate-limit/express-rate-limit)

### Validación
- **express-validator 7.0+**
  - Validación de inputs
  - Sanitización de datos
  - Mensajes de error personalizados
  - [Documentación oficial](https://express-validator.github.io/)

### Variables de Entorno
- **dotenv 16.3+**
  - Gestión de variables de entorno
  - Archivos .env
  - [Documentación oficial](https://github.com/motdotla/dotenv)

---

## DevOps y Herramientas

### Control de Versiones
- **Git**
  - Sistema de control de versiones distribuido
  - GitHub para hosting del repositorio
  - [Documentación oficial](https://git-scm.com/)

### Containerización (Opcional)
- **Docker**
  - Contenedores para PostgreSQL
  - docker-compose.yml incluido
  - Desarrollo consistente
  - [Documentación oficial](https://www.docker.com/)

### Tunneling (Desarrollo)
- **ngrok**
  - Exponer localhost a internet
  - Testing de webhooks MercadoPago
  - [Documentación oficial](https://ngrok.com/)

### Deployment
- **Render.com**
  - Hosting para backend (Node.js)
  - PostgreSQL managed database
  - Frontend static site
  - CI/CD automático desde GitHub
  - [Documentación oficial](https://render.com/)

### Package Manager
- **npm 9+**
  - Gestor de paquetes de Node.js
  - Scripts de automatización
  - Lockfile para dependencias
  - [Documentación oficial](https://www.npmjs.com/)

---

## Arquitectura y Patrones

### Arquitectura General
- **Arquitectura de 3 capas**
  - Presentación (Vue.js)
  - Lógica de negocio (Express.js)
  - Datos (PostgreSQL)

### Patrones de Diseño
- **MVC en Backend**
  - Models: Queries SQL
  - Views: JSON responses
  - Controllers: Lógica de negocio

- **Component-Based en Frontend**
  - Componentes reutilizables
  - Composables para lógica compartida
  - Props y Events para comunicación

- **RESTful API**
  - Endpoints semánticos
  - HTTP methods (GET, POST, PUT, DELETE)
  - Status codes apropiados

- **Service Layer**
  - Separación de lógica de negocio
  - Services reutilizables
  - Desacoplamiento

### Seguridad Implementada
- Hashing de contraseñas (bcrypt)
- Autenticación JWT
- Validación de inputs (express-validator)
- Headers de seguridad (helmet)
- Rate limiting
- CORS configurado
- Prepared statements (prevención SQL injection)
- Sanitización de datos

---

## Dependencias Principales

### Frontend (package.json)
```json
{
  "dependencies": {
    "vue": "^3.4.0",
    "vue-router": "^4.0.0",
    "axios": "^1.6.0"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^5.0.0",
    "vite": "^5.0.0"
  }
}
</code></pre><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Backend (package.json)</h3><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-json" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">{
  "dependencies": {
    "express": "^4.18.0",
    "pg": "^8.11.0",
    "jsonwebtoken": "^9.0.0",
    "bcrypt": "^5.1.0",
    "mercadopago": "^2.0.0",
    "cors": "^2.8.0",
    "helmet": "^7.1.0",
    "express-validator": "^7.0.0",
    "express-rate-limit": "^7.1.0",
    "dotenv": "^16.3.0"
  },
  "devDependencies": {
    "nodemon": "^3.0.0"
  }
}
</code></pre><hr style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Versiones Recomendadas</h2>
Tecnología | Versión Mínima | Versión Recomendada
-- | -- | --
Node.js | 18.0.0 | 20.10.0 LTS
npm | 9.0.0 | 10.2.0
PostgreSQL | 14.0 | 16.1
Vue.js | 3.4.0 | 3.4.21
Express.js | 4.18.0 | 4.18.2

<hr style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Licencias</h2><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Todas las tecnologías utilizadas son de código abierto y gratuitas:</p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><ul style="padding-inline-start: 1.5em; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li>Vue.js: MIT License</li><li>Express.js: MIT License</li><li>PostgreSQL: PostgreSQL License</li><li>Node.js: MIT License</li><li>MercadoPago SDK: Apache License 2.0</li></ul><!--EndFragment-->
</body>
</html>