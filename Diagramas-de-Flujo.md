## 5. Diagrama de Flujo

En CapyGaming, los flujos principales reflejan cómo interactúan los usuarios con el sistema y cómo los componentes del backend y frontend se interconectan para garantizar un servicio eficiente. Aquí presentamos los diagramas clave de la aplicación:

### 🔍 Flujo General del Usuario
El flujo de un usuario típico al utilizar la aplicación incluye los siguientes pasos:


![Usuario](https://raw.githubusercontent.com/MerAtim/CuartoSemestreUTN/main/Assets/Usuario.png)  


1. Explorar la página de Home.  
2. Buscar productos desde:
    * La barra de navegación.
    * Categorías en el menú lateral.
3. Agregar productos al carrito de compras.
4. Finalizar la compra mediante el formulario de checkout.
5. Realizar el pago con integraciones seguras como MercadoPago.

**Explicación**:  

El usuario llega al sistema a través de la página de inicio.  
Explora los productos o navega por categorías.  
Agrega productos a un carrito temporal almacenado en el frontend.  
Por último, confirma la orden y realiza el pago.

### 🛠️ Flujo Técnico: Interacción Frontend/Backend
El componente frontend (realizado con Vue.js) depende del backend (Node.js + Express.js) para cargar y enviar datos en tiempo real. Estos datos incluyen productos, usuarios y transacciones, que se gestionan en la base de datos PostgreSQL.

**Diagrama del Flujo Técnico:**  

![Interacción Frontend-Backend](https://raw.githubusercontent.com/MerAtim/CuartoSemestreUTN/main/Assets/Interacción%20FrontendBackend.png)

**Leyenda del flujo**:  

El cliente envía una solicitud desde el frontend a una ruta del backend a través de Axios.  
El backend recibe la solicitud, procesa los datos y envía consultas o modificaciones a la base de datos PostgreSQL.  
Los resultados se envían en formato JSON al frontend para renderizar la información al usuario.  

### 🛒 Flujo del Carrito de Compras
El carrito de compras es un componente clave en la funcionalidad de CapyGaming. Este es el flujo interno del carrito:

**Pasos del Carrito**:

El usuario selecciona un producto desde el catálogo.  
El producto se agrega a una lista local (frontend).  
La información del carrito es renderizada dinámicamente.  
Cuando el usuario termina la selección, el carrito se envía al backend para generar una orden temporal y proceder al pago.  

**Diagrama del Flujo del Carrito**:  Funcionamiento del carrito de compras desde el frontend hasta el backend.  

![Carrito de Compras](https://raw.githubusercontent.com/MerAtim/CuartoSemestreUTN/main/Assets/Carrito%20de%20Compras.png)

Todos los cambios en el carrito (agregar/eliminar productos) son reflejados instantáneamente gracias a la reactividad de Vue.js, actualizando los estados en tiempo real.

### 💳 Flujo de Pago con MercadoPago
CapyGaming utiliza MercadoPago para procesar pagos de forma segura. A continuación, detallamos el flujo relacionado:

El usuario confirma los detalles del pedido en el formulario de checkout.  
El backend valida el pedido y prepara la información de la transacción.  
Se redirige al usuario al formulario de MercadoPago.  
Una vez aprobado el pago, el backend registra la orden como completada y actualiza el stock de la base de datos.  

**Diagrama del Flujo de Pago**:  Proceso de validación, integración y confirmación de pagos en CapyGaming.


![Pago con MercadoPago](https://raw.githubusercontent.com/MerAtim/CuartoSemestreUTN/main/Assets/Pago%20con%20MercadoPago.png)

**Leyenda del diagrama**:

Estados previos: Validación de productos y precios.  
MercadoPago API: Solicitud de datos de pago y autorización.  
Estados posteriores: Confirmación de transacción y actualización de inventario.  

### 🎯 Flujo del Inicio de Sesión y Registro
El sistema de autenticación garantiza que los usuarios puedan acceder a sus datos y realizar operaciones seguras en CapyGaming. A continuación, detallamos las interacciones clave:

**Registro**:

El usuario proporciona su correo, contraseña y datos personales.  
El backend valida y guarda la información segura en la base de datos.  

**Inicio de sesión**:

El usuario envía sus credenciales al backend.  
El backend genera y retorna un token JWT (JSON Web Token) si las credenciales son válidas.  

**Diagrama del Flujo de Autenticación**:  Proceso de registro, validación y autenticación utilizando JWT.

![Inicio de Sesión y Registro](https://raw.githubusercontent.com/MerAtim/CuartoSemestreUTN/main/Assets/Inicio%20de%20Sesión%20y%20Registro.png)

**Casos Clave**:

El frontend guarda el token JWT en localStorage o sessionStorage.  
En cada operación posterior, este token se utiliza para verificar la identidad del usuario.  



