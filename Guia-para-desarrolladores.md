# Guía para Desarrolladores

## 📋 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- **Node.js** v18+ ([Descargar](https://nodejs.org/))
- **npm** v9+ (incluido con Node.js)
- **PostgreSQL** v14+ ([Descargar](https://www.postgresql.org/download/))
- **Git** ([Descargar](https://git-scm.com/))
- **Editor de código** (recomendado: VS Code)

### Extensiones VS Code Recomendadas
- Vue - Official (Vue Language Features)
- ESLint
- Prettier
- PostgreSQL (cweijan.vscode-postgresql-client2)

---

## 🚀 Instalación

### 1. Clonar el Repositorio

  ```bash
      git clone https://github.com/PowerSystem2024/CapyGaming-CarpinchosProgramando.git
      cd CapyGaming-CarpinchosProgramando
  ```
      

</code></pre><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">2. Configurar la Base de Datos</h3><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Opción A: PostgreSQL Local</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;"># Crear la base de datos
psql -U postgres
CREATE DATABASE capygaming;
\q
</code></pre><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Opción B: Docker (Recomendado)</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">docker-compose up -d db
</code></pre><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">3. Configurar Variables de Entorno</h3><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;"># Copiar el archivo de ejemplo
cp .env.example .env
</code></pre><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Editar<span> </span><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">.env</code><span> </span>con tus credenciales:</p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;"># BASE DE DATOS
DB_USER=postgres
DB_HOST=localhost          # o 'db' si usas Docker
DB_NAME=capygaming
DB_PASSWORD=admin
DB_PORT=5432

# SERVIDOR
NODE_ENV=development
PORT=3001

# JWT (genera uno con: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")
JWT_SECRET=tu-jwt-secret-aqui-genera-uno-aleatorio

# MERCADOPAGO (credenciales de PRUEBA)
MERCADOPAGO_ACCESS_TOKEN=APP_USR-tu-access-token-test
MERCADOPAGO_PUBLIC_KEY=APP_USR-tu-public-key-test
MERCADOPAGO_WEBHOOK_SECRET=tu-webhook-secret

# URLs
FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:3001

# Webhooks sin firma (solo desarrollo)
ALLOW_UNSIGNED_WEBHOOKS=false
</code></pre><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">4. Instalar Dependencias</h3><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Backend:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">cd backend
npm install
</code></pre><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Frontend:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">cd ../frontend
npm install
</code></pre><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">5. Inicializar la Base de Datos</h3><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">cd ../backend
npm run init-db      # Crea las tablas
npm run seed         # Carga productos de ejemplo
</code></pre><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">6. Iniciar el Proyecto</h3><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Terminal 1 - Backend:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">cd backend
npm run dev          # Puerto 3001
</code></pre><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Terminal 2 - Frontend:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">cd frontend
npm run dev          # Puerto 5173
</code></pre><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Abre tu navegador en:<span> </span><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">http://localhost:5173</code></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><hr style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">🔧 Comandos Útiles</h2><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Backend</h3>
Comando | Descripción
-- | --
npm run dev | Inicia servidor en modo desarrollo (nodemon)
npm start | Inicia servidor en modo producción
npm run init-db | Crea tablas en la base de datos
npm run seed | Carga productos de prueba
npm run test-db | Verifica conexión a PostgreSQL

<hr style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">💳 Configuración de MercadoPago</h2><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">1. Obtener Credenciales de Prueba</h3><ol style="padding-inline-start: 1.5em; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li>Crear cuenta en<span> </span><a href="https://www.mercadopago.com.ar/" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">MercadoPago</a></li><li>Ir al<span> </span><a href="https://www.mercadopago.com.ar/developers/panel/app" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">Panel de Desarrolladores</a></li><li>Crear una aplicación</li><li>Ir a<span> </span><strong>Credenciales</strong><span> </span>→<span> </span><strong>Credenciales de prueba</strong></li><li>Copiar:<ul style="padding-inline-start: 1.5em;"><li><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">Public Key</code><span> </span>(APP_USR-...)</li><li><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">Access Token</code><span> </span>(APP_USR-...)</li></ul></li></ol><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">2. Configurar Webhooks (Opcional para desarrollo)</h3><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Para recibir notificaciones de pagos en local:</p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;"># Instalar ngrok
npm install -g ngrok

# Exponer backend a internet
ngrok http 3001
</code></pre><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Copiar la URL HTTPS (ej:<span> </span><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">https://abc123.ngrok.io</code>)</p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"><span> </span></span><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">En el panel de MercadoPago:</p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><ul style="padding-inline-start: 1.5em; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li><strong>URL del webhook:</strong><span> </span><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">https://abc123.ngrok.io/api/webhooks/webhook</code></li><li><strong>Eventos:</strong><span> </span><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">payment</code></li><li>Copiar el<span> </span><strong>Secret</strong><span> </span>generado y pegarlo en<span> </span><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">.env</code><span> </span>como<span> </span><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">MERCADOPAGO_WEBHOOK_SECRET</code></li></ul><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">3. Tarjetas de Prueba</h3><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Pago Aprobado:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">Número: 5031 7557 3453 0604
CVV: 123
Vencimiento: 11/25
Titular: APRO
</code></pre><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Pago Rechazado:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">Número: 5031 4332 1540 6351
CVV: 123
Vencimiento: 11/25
Titular: OTHE
</code></pre><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Pago Pendiente:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">Número: 5031 7557 3453 0604
CVV: 123
Vencimiento: 11/25
Titular: CONT
</code></pre><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a href="https://www.mercadopago.com.ar/developers/en/docs/checkout-pro/additional-content/test-cards" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255); text-decoration: none solid rgb(55, 148, 255);">Más tarjetas de prueba</a></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><hr style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">📁 Estructura de Desarrollo</h2><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Flujo de Trabajo Git</h3><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;"># Crear rama para nueva feature
git checkout -b feature/nombre-feature

# Hacer cambios y commits
  ```bash
    git add .
    git commit -m "feat: descripción del cambio"
  ```

# Subir cambios
git push origin feature/nombre-feature

# Crear Pull Request en GitHub
</code></pre><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Convención de Commits</h3><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Usamos<span> </span><a href="https://www.conventionalcommits.org/" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255); text-decoration: none solid rgb(55, 148, 255);">Conventional Commits</a>:</p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><ul style="padding-inline-start: 1.5em; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">feat:</code><span> </span>Nueva funcionalidad</li><li><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">fix:</code><span> </span>Corrección de bug</li><li><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">style:</code><span> </span>Cambios de estilos/formato</li><li><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">refactor:</code><span> </span>Refactorización de código</li><li><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">docs:</code><span> </span>Cambios en documentación</li><li><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">test:</code><span> </span>Agregar/modificar tests</li><li><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">chore:</code><span> </span>Tareas de mantenimiento</li></ul><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Ejemplo:</p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">git commit -m "feat: agregar filtro por precio en catálogo"
git commit -m "fix: corregir bug en carrito al eliminar productos"
</code></pre><hr style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">🔍 Testing Manual</h2><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">1. Flujo de Registro y Login</h3><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">1. Ir a http://localhost:5173
2. Click en "Iniciar Sesión"
3. Click en "Registrarse"
4. Completar formulario
5. Verificar que aparece mensaje de éxito
6. Hacer login con las credenciales
</code></pre><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">2. Flujo de Compra</h3><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">1. Buscar un producto
2. Click en "Agregar al carrito"
3. Ir al carrito
4. Modificar cantidades
5. Click en "Finalizar compra"
6. Completar datos de envío
7. Elegir método de pago
8. Usar tarjeta de prueba
9. Verificar redirección a página de éxito
</code></pre><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">3. Verificar Webhooks</h3><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">1. Iniciar ngrok
2. Configurar webhook en MercadoPago
3. Hacer una compra de prueba
4. Verificar logs del backend:
   - "Webhook recibido: payment"
   - "Webhook procesado exitosamente"
5. Verificar estado en base de datos
</code></pre><hr style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><h2 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">🐛 Troubleshooting</h2><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Error: "Cannot connect to PostgreSQL"</h3><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Solución:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;"># Verificar que PostgreSQL está corriendo
   ```bash
      psql -U postgres -l
   ```

# Si no está instalado, instalarlo:
# Mac: brew install postgresql
# Windows: descargar de postgresql.org

# Verificar credenciales en .env
DB_USER=postgres
DB_HOST=localhost
DB_PASSWORD=admin
</code></pre><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Error: "Port 3001 already in use"</h3><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Solución:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;"># Encontrar proceso usando el puerto
netstat -ano | findstr :3001    # Windows
lsof -i :3001                   # Mac/Linux

# Matar proceso
taskkill /PID &lt;PID&gt; /F          # Windows
kill -9 &lt;PID&gt;                   # Mac/Linux

# O cambiar puerto en .env
PORT=3002
</code></pre><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Error: "MercadoPago Invalid Credentials"</h3><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Solución:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><ol style="padding-inline-start: 1.5em; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li>Verificar que estás usando credenciales de<span> </span><strong>PRUEBA</strong></li><li>Las credenciales TEST empiezan con<span> </span><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">APP_USR-</code></li><li>Verificar que copiaste completo el token</li><li>No usar credenciales de producción en desarrollo</li></ol><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Frontend no carga productos</h3><p style="display: inline; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong>Solución:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;"># Verificar que backend está corriendo
curl http://localhost:3001/api/productos

# Verificar logs del backend
   ```bash
      cd backend
      npm run dev
   ```

# Re-seed la base de datos
  ```bash
     npm run seed
  ```

Build de producción falla
  Solución:</strong></p><span style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; display: inline !important; float: none;"></span><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code class="language-bash" style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;"># Limpiar caché
   ```bash 
      rm -rf node_modules package-lock.json
      npm install
   ```

# Limpiar dist
rm -rf dist

# Build limpio
npm run build
📚 Recursos Adicionales
  Documentación Oficial
  <li><a href="https://vuejs.org/" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">Vue 3</a></li><li><a href="https://router.vuejs.org/" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">Vue Router</a></li><li><a href="https://expressjs.com/" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">Express.js</a></li><li><a href="https://www.postgresql.org/docs/" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">PostgreSQL</a></li><li><a href="https://www.mercadopago.com.ar/developers/es/docs" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">MercadoPago SDK</a></li></ul><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Guías Internas</h3><ul style="padding-inline-start: 1.5em; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li><a href="vscode-webview://00hs5uemeajcbhv5deif4vfdt1mc0bntkoq1nk3l4boas3ctd9hg/Estructura-del-Proyecto" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">Estructura del Proyecto</a></li><li><a href="vscode-webview://00hs5uemeajcbhv5deif4vfdt1mc0bntkoq1nk3l4boas3ctd9hg/Sistema-de-Componentes" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">Sistema de Componentes</a></li><li><a href="vscode-webview://00hs5uemeajcbhv5deif4vfdt1mc0bntkoq1nk3l4boas3ctd9hg/Gu%C3%ADa-de-Contribuciones" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">Guía de Contribuciones</a></li></ul><h3 style="color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Soporte</h3><ul style="padding-inline-start: 1.5em; color: rgb(204, 204, 204); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li><strong>Issues:</strong><span> </span><a href="https://github.com/PowerSystem2024/CapyGaming-CarpinchosProgramando/issues" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">GitHub Issues</a></li><li><strong>Wiki:</strong><span> </span><a href="https://github.com/PowerSystem2024/CapyGaming-CarpinchosProgramando/wiki" target="_blank" rel="noopener noreferrer" style="color: rgb(55, 148, 255);">GitHub Wiki</a></li></ul><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box; color: rgb(204, 204, 204); font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(34, 37, 42); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><code style="font-family: Consolas, &quot;Courier New&quot;, monospace, Montserrat; color: rgb(215, 186, 125); background-color: rgba(255, 255, 255, 0.1); padding: 2px 4px; border-radius: 3px; font-size: 14px; word-break: break-word;">
---</code></pre><!--EndFragment-->
</body>
</html># Guía para Desarrolladores

## 📋 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- **Node.js** v18+ ([Descargar](https://nodejs.org/))
- **npm** v9+ (incluido con Node.js)
- **PostgreSQL** v14+ ([Descargar](https://www.postgresql.org/download/))
- **Git** ([Descargar](https://git-scm.com/))
- **Editor de código** (recomendado: VS Code)

### Extensiones VS Code Recomendadas
- Vue - Official (Vue Language Features)
- ESLint
- Prettier
- PostgreSQL (cweijan.vscode-postgresql-client2)

---

## 🚀 Instalación

### 1. Clonar el Repositorio

```bash
  git clone https://github.com/PowerSystem2024/CapyGaming-CarpinchosProgramando.git
  cd CapyGaming-CarpinchosProgramando
```
2. Configurar la Base de Datos
Opción A: PostgreSQL Local
# Crear la base de datos
```bash
   psql -U postgres
CREATE DATABASE capygaming;
\q
```
Opción B: Docker (Recomendado)
```bash
   docker-compose up -d db
```
3. Configurar Variables de Entorno
# Copiar el archivo de ejemplo
```bash
cp .env.example .env
```
Editar .env con tus credenciales:
# BASE DE DATOS
  ```bash
     DB_USER=postgres
     DB_HOST=localhost          # o 'db' si usas Docker
     DB_NAME=capygaming
     DB_PASSWORD=admin
     DB_PORT=5432
   ```


***

SERVIDOR
NODE_ENV=development
PORT=3001

JWT (genera uno con: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")
JWT_SECRET=tu-jwt-secret-aqui-genera-uno-aleatorio

MERCADOPAGO (credenciales de PRUEBA)
MERCADOPAGO_ACCESS_TOKEN=APP_USR-tu-access-token-test
MERCADOPAGO_PUBLIC_KEY=APP_USR-tu-public-key-test
MERCADOPAGO_WEBHOOK_SECRET=tu-webhook-secret

URLs
FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:3001

Webhooks sin firma (solo desarrollo)
ALLOW_UNSIGNED_WEBHOOKS=false
4. Instalar Dependencias
Backend:
```bash
cd backend
npm install
```
Frontend:
```bash
cd ../frontend
npm install
```
5. Inicializar la Base de Datos
```bash
cd ../backend
npm run init-db      # Crea las tablas
npm run seed         # Carga productos de ejemplo
```
6. Iniciar el Proyecto
Terminal 1 - Backend:
```bash
cd backend
npm run dev          # Puerto 3001
```
Terminal 2 - Frontend:
```bash
cd frontend
npm run dev          # Puerto 5173
```
Abre tu navegador en: http://localhost:5173
🔧 Comandos Útiles
Backend
Comando	Descripción
```bash
npm run dev	Inicia servidor en modo desarrollo (nodemon)
npm start	Inicia servidor en modo producción
npm run init-db	Crea tablas en la base de datos
npm run seed	Carga productos de prueba
npm run test-db	Verifica conexión a PostgreSQL
```
Frontend
Comando	Descripción
```bash
npm run dev	Inicia servidor de desarrollo Vite
npm run build	Compila para producción
npm run preview	Vista previa de build de producción
npm run lint	Ejecuta ESLint (si está configurado)
```
💳 Configuración de [MercadoPago](https://www.mercadopago.com.ar/)
1. Obtener Credenciales de Prueba
Crear cuenta en MercadoPago
Ir al [Panel de Desarrolladores](https://www.mercadopago.com.ar/developers/panel/app)
Crear una aplicación
Ir a Credenciales → Credenciales de prueba
Copiar:
Public Key (APP_USR-...)
Access Token (APP_USR-...)
2. Configurar Webhooks (Opcional para desarrollo)
Para recibir notificaciones de pagos en local:
# Instalar ngrok
```bash
npm install -g ngrok
```

# Exponer backend a internet
ngrok http 3001
Copiar la URL HTTPS (ej: https://abc123.ngrok.io) En el panel de MercadoPago:
URL del webhook: https://abc123.ngrok.io/api/webhooks/webhook
Eventos: payment
Copiar el Secret generado y pegarlo en .env como MERCADOPAGO_WEBHOOK_SECRET
3. Tarjetas de Prueba
Pago Aprobado:
Número: 5031 7557 3453 0604
CVV: 123
Vencimiento: 11/25
Titular: APRO
Pago Rechazado:
Número: 5031 4332 1540 6351
CVV: 123
Vencimiento: 11/25
Titular: OTHE
Pago Pendiente:
Número: 5031 7557 3453 0604
CVV: 123
Vencimiento: 11/25
Titular: CONT
[Más tarjetas de prueba](https://www.mercadopago.com.ar/developers/en/docs/checkout-pro/additional-content/test-cards)
📁 Estructura de Desarrollo
Flujo de Trabajo Git

Crear rama para nueva feature
git checkout -b feature/nombre-feature  

Hacer cambios y commits
```bash
git add .
git commit -m "feat: descripción del cambio"
```  

# Subir cambios
git push origin feature/nombre-feature

# Crear Pull Request en GitHub
Convención de Commits
Usamos [Conventional Commits](https://www.conventionalcommits.org/):
feat: Nueva funcionalidad
fix: Corrección de bug
style: Cambios de estilos/formato
refactor: Refactorización de código
docs: Cambios en documentación
test: Agregar/modificar tests
chore: Tareas de mantenimiento
Ejemplo:
```bash
git commit -m "feat: agregar filtro por precio en catálogo"
git commit -m "fix: corregir bug en carrito al eliminar productos"  
```
🔍 Testing Manual  
1. Flujo de Registro y Login
1. Ir a http://localhost:5173
2. Click en "Iniciar Sesión"
3. Click en "Registrarse"
4. Completar formulario
5. Verificar que aparece mensaje de éxito
6. Hacer login con las credenciales
2. Flujo de Compra
1. Buscar un producto
2. Click en "Agregar al carrito"
3. Ir al carrito
4. Modificar cantidades
5. Click en "Finalizar compra"
6. Completar datos de envío
7. Elegir método de pago
8. Usar tarjeta de prueba
9. Verificar redirección a página de éxito
3. Verificar Webhooks
1. Iniciar ngrok
2. Configurar webhook en MercadoPago
3. Hacer una compra de prueba
4. Verificar logs del backend:
   - "Webhook recibido: payment"
   - "Webhook procesado exitosamente"
5. Verificar estado en base de datos  
🐛 Troubleshooting
Error: "Cannot connect to PostgreSQL"  
Solución:
# Verificar que PostgreSQL está corriendo  
```bash
psql -U postgres -l
```
Si no está instalado, instalarlo:
Mac: 
```bash
brew install postgresql
```
Windows: descargar de postgresql.org

Verificar credenciales en .env  
DB_USER=postgres  
DB_HOST=localhost  
DB_PASSWORD=admin  
Error: "Port 3001 already in use"  
Solución:  
Encontrar proceso usando el puerto  
```bash
netstat -ano | findstr :3001    # Windows
lsof -i :3001                   # Mac/Linux
```
Matar proceso  
```bash
taskkill /PID <PID> /F          # Windows
kill -9 <PID>                   # Mac/Linux
```
O cambiar puerto en .env  
PORT=3002
Error: "MercadoPago Invalid Credentials"
Solución:
Verificar que estás usando credenciales de PRUEBA
Las credenciales TEST empiezan con APP_USR-
Verificar que copiaste completo el token
No usar credenciales de producción en desarrollo
Frontend no carga productos
Solución:  
Verificar que backend está corriendo
```bash
curl http://localhost:3001/api/productos
```
# Verificar logs del backend
```bash
cd backend
npm run dev
```
# Re-seed la base de datos
```bash
npm run seed
```
Build de producción falla  
Solución:  
# Limpiar caché  
```bash
rm -rf node_modules package-lock.json  
npm install  
```
# Limpiar dist
```bash
rm -rf dist
```
# Build limpio  
```bash
npm run build
```
📚 Recursos Adicionales  
Documentación Oficial  
[Vue 3](https://vuejs.org/)  
[Vue Router](https://router.vuejs.org/)  
[Express.js](https://expressjs.com/)  
[PostgreSQL](https://www.postgresql.org/docs/)  
[MercadoPago SDK](https://www.mercadopago.com.ar/developers/es/docs)  
Guías Internas
[Estructura del Proyecto](vscode-webview://00hs5uemeajcbhv5deif4vfdt1mc0bntkoq1nk3l4boas3ctd9hg/Estructura-del-Proyecto)  
[Sistema de Componentes](vscode-webview://00hs5uemeajcbhv5deif4vfdt1mc0bntkoq1nk3l4boas3ctd9hg/Sistema-de-Componentes)  
[Guía de Contribuciones](vscode-webview://00hs5uemeajcbhv5deif4vfdt1mc0bntkoq1nk3l4boas3ctd9hg/Gu%C3%ADa-de-Contribuciones)  
Soporte  
Issues: [GitHub Issues](https://github.com/PowerSystem2024/CapyGaming-CarpinchosProgramando/issues)  
Wiki: [GitHub Wiki](https://github.com/PowerSystem2024/CapyGaming-CarpinchosProgramando/wiki)  

