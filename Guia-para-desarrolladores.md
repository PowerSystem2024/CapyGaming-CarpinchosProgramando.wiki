# Guía para Desarrolladores

### Requisitos Previos

### Antes de comenzar, asegúrate de tener instalado:  

- Node.js v18+ (https://nodejs.org/)  
- npm v9+ (incluido con Node.js)  
- PostgreSQL v14+ (https://www.postgresql.org/download/)  
- Git (https://git-scm.com/)  
- Editor de código (recomendado: VS Code)  

### Extensiones VS Code Recomendadas:  
- Vue - Official (Vue Language Features)  
- ESLint  
- Prettier  
- PostgreSQL (cweijan.vscode-postgresql-client2)  

### Instalación

### 1. Clonar el Repositorio  
```bash
git clone https://github.com/PowerSystem2024/CapyGaming-CarpinchosProgramando.git
cd CapyGaming-CarpinchosProgramando
```
### 2. Configurar la Base de Datos

### Opción A: PostgreSQL Local

Crear la base de datos:
```bash
psql -U postgres
CREATE DATABASE capygaming;
\q
```
### Opción B: Docker (Recomendado)
```bash
docker-compose up -d db
```
### 3. Configurar Variables de Entorno

** Copiar el archivo de ejemplo:
```bash
cp .env.example .env
```
** Editar .env con tus credenciales:
```bash
BASE DE DATOS
DB_USER=postgres
DB_HOST=localhost
DB_NAME=capygaming
DB_PASSWORD=admin
DB_PORT=5432
```
** SERVIDOR
```bash
NODE_ENV=development
PORT=3001
```
```bash
JWT (genera uno con: node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")
JWT_SECRET=tu-jwt-secret-aqui-genera-uno-aleatorio
```
```bash
MERCADOPAGO (credenciales de PRUEBA)
MERCADOPAGO_ACCESS_TOKEN=APP_USR-tu-access-token-test
MERCADOPAGO_PUBLIC_KEY=APP_USR-tu-public-key-test
MERCADOPAGO_WEBHOOK_SECRET=tu-webhook-secret
```
```bash
URLs
FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:3001
```
```bash
Webhooks sin firma (solo desarrollo)
ALLOW_UNSIGNED_WEBHOOKS=false
```
### 4. Instalar Dependencias

** Backend:
```bash
cd backend
npm install
```
```bash
Frontend:
cd ../frontend
npm install
```
### 5. Inicializar la Base de Datos
```bash
cd ../backend
npm run init-db
npm run seed
```
### 6. Iniciar el Proyecto

Terminal 1 - Backend:
```bash
cd backend
npm run dev
```
Terminal 2 - Frontend:
```bash
cd frontend
npm run dev
```
** Abre tu navegador en: http://localhost:5173

### Comandos Útiles

** Backend:  
```bash
npm run dev - Inicia servidor en modo desarrollo (nodemon)
npm start - Inicia servidor en modo producción
npm run init-db - Crea tablas en la base de datos
npm run seed - Carga productos de prueba
npm run test-db - Verifica conexión a PostgreSQL
```

** Frontend:
```bash
npm run dev - Inicia servidor de desarrollo (Vite)
npm run build - Construye para producción
npm run preview - Preview del build de producción
```

## Configuración de MercadoPago

### 1. Obtener Credenciales de Prueba

1. Crear cuenta en https://www.mercadopago.com.ar/
2. Ir al Panel de Desarrolladores: https://www.mercadopago.com.ar/developers/panel/app
3. Crear una aplicación
4. Ir a Credenciales > Credenciales de prueba
5. Copiar Public Key y Access Token

### 2. Configurar Webhooks (Opcional para desarrollo)

Para recibir notificaciones de pagos en local:
```bash
npm install -g ngrok
ngrok http 3001
```
Copiar la URL HTTPS generada

En el panel de MercadoPago:
- URL del webhook: https://abc123.ngrok.io/api/webhooks/webhook
- Eventos: payment
- Copiar el Secret generado y pegarlo en .env como MERCADOPAGO_WEBHOOK_SECRET

### 3. Tarjetas de Prueba
```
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

Más tarjetas: https://www.mercadopago.com.ar/developers/en/docs/checkout-pro/additional-content/test-cards
```
### Estructura de Desarrollo

### Flujo de Trabajo Git

** Crear rama para nueva feature:
```
git checkout -b feature/nombre-feature
```
** Hacer cambios y commits:
```
git add .
git commit -m "feat: descripción del cambio"
```
** Subir cambios:
```
git push origin feature/nombre-feature
```
** Crear Pull Request en GitHub

** Convención de Commits
```
feat: Nueva funcionalidad
fix: Corrección de bug
style: Cambios de estilos/formato
refactor: Refactorización de código
docs: Documentación
test: Tests
chore: Tareas de mantenimiento
```
** Solución de Problemas  
```
### Error: "Cannot connect to database"
```
Verificar que PostgreSQL esté corriendo:
Windows: services.msc (Buscar PostgreSQL)
Linux/Mac: sudo service postgresql status

### Probar conexión:
```
npm run test-db
```
### Error: "Port 3001 already in use"

** Windows:
```
netstat -ano | findstr :3001
taskkill /PID [numero_pid] /F
```
** Linux/Mac:
```
lsof -ti:3001 | xargs kill -9
```
### Error: "Module not found"

** Reinstalar dependencias:
```
rm -rf node_modules package-lock.json
npm install
```
### Contacto

Si tenés dudas o problemas:
1. Revisar Issues existentes: https://github.com/PowerSystem2024/CapyGaming-CarpinchosProgramando/issues
2. Crear un nuevo Issue con detalles del problema
3. Contactar al equipo en el canal del proyecto