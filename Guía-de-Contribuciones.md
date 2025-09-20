## 7. Guía de Contribuciones  

Si estás interesado/a en ayudar a mejorar CapyGaming, ¡bienvenido/a! 🤗🙏🏻     
Este proyecto valora las contribuciones de desarrolladores tanto experimentados como principiantes. 
Aquí encontrarás todo lo que necesitas para colaborar de forma efectiva.  

### Reglas Básicas de Contribución
Antes de empezar, por favor revisa estas reglas fundamentales para mantener el proyecto organizado y consistente:  

* Comunicación clara: Describe los cambios que planeas realizar mediante un issue (problema) o discútelos en un pull request.  
* Código limpio: Sigue los estándares de desarrollo y formatos de codificación establecidos por el proyecto.  
* Ramas individuales: No trabajes directamente en la rama main. Crea una rama específica para tus cambios.  

### ¿Cómo Contribuir?
¡Aquí tienes el paso a paso para colaborar de manera efectiva!  

1. Fork del Proyecto
* Haz un fork del repositorio en tu cuenta de GitHub. Esto creará una copia del proyecto en tu perfil.

2. Clona el Repositorio
* Clona tu repositorio forkeado en tu máquina local:


       git clone https://github.com/tu-usuario/CapyGaming.git

3. Crea una Rama Nueva
* Antes de realizar cambios, crea una nueva rama para tu funcionalidad o corrección:


       git checkout -b feature/nueva-funcionalidad  

**Convención de nombres para ramas**:

feature/nombre-del-feature: Para nuevas funcionalidades.  
fix/descripcion-del-error: Para correcciones de errores.  
docs/actualizacion-documentacion: Para mejoras en la documentación.  

4. Realiza los Cambios
* Haz los cambios necesarios en tu rama. Asegúrate de:  

Escribir código limpio y bien comentado.  
Probar tus cambios localmente.  
Cumplir con los estándares establecidos (linting y estilo de código).  

5. Realiza Commits Significativos  
* Asegúrate de que cada commit sea coherente y tenga un mensaje descriptivo:


        git add .
        git commit -m "Añadido formulario de contacto en la página de ayuda"  

**Convención de mensajes de commit**:

Algo así: "Corrige error en ..."  
Sé descriptivo pero breve: "Añade integración con MercadoPago".  
Opcional: Indicador de tipo entre corchetes: [Fix], [Feat], [Docs].  

6. Actualiza Tu Rama Antes de Enviar
* Antes de enviar tus cambios, asegúrate de que tu rama esté actualizada con los últimos cambios de la rama main del proyecto original:

       git checkout main
       git pull origin main
       git checkout feature/nueva-funcionalidad
       git merge main

7. Realiza el Pull Request (PR)
* Envía tu rama al repositorio forkeado:

       git push origin feature/nueva-funcionalidad

Luego, crea un pull request desde tu rama hacia la rama main del repositorio original.

**Incluye en el PR**:

* Una descripción clara de los cambios que realizaste.  
* El problema específico que resolviste o la funcionalidad que agregaste.  
* Capturas de pantalla, si es relevante.  

Revisión del Código
* Revisión por el Equipo: Un colaborador del equipo revisará tu código, te compartirá observaciones o sugerencias, y aprobará o solicitará cambios en el PR.

### Tests Automatizados:

Se verificarán los tests del sistema para asegurar que tu contribución no rompa funcionalidad existente.  
Asegúrate de correr localmente los tests con:  

**Frontend**:  

       npm run lint
       npm run test

**Backend**:

       npm run test

### Estándares del Código
CapyGaming sigue estándares específicos para mantener la consistencia en el proyecto:

* Linting: Utilizamos herramientas como ESLint para garantizar un formato de código uniforme (particularmente en el backend y frontend).  
* Uso de comillas simples ' en JavaScript.

* Archivos de nombre en camelCase para funciones y PascalCase para componentes.

Ejemplo (frontend):


       import CarritoModal from "@/components/CarritoModal.vue";

       export default {
       name: "Carrito",
       components: {
       CarritoModal,
        },
       };

Ejemplo (backend):

         const getProductos = async (req, res) => {
           try {
            const productos = await pool.query("SELECT * FROM productos");
            res.json(productos.rows);
           } catch (error) {
         res.status(500).json({ error: "Error al obtener productos" });
       }
       };

### Herramientas Recomendadas
 Para colaborar de manera más eficiente, te recomendamos las siguientes herramientas:

</> Editor de Código:

VS Code: 🔗 [Descargar Visual Studio Code](https://code.visualstudio.com/)   
Extensiones recomendadas:
* ESLint  
* Vue.js  
* Prettier - Code Formatter  

Gestión de Base de Datos:  

* pgAdmin: Interfaz gráfica para administrar PostgreSQL.  
* DBeaver: Alternativa multiplataforma para trabajar con bases de datos.  

### 🧪 Testing:

* Postman o Thunder Client: Herramientas para probar endpoints de la API.  

### Ideas para Contribuciones
¿No sabes por dónde comenzar? Aquí tenes algunas ideas:

* Feedback en el diseño UI/UX: Ayuda con mejoras visuales o diseño responsivo.  
* Nuevas Funcionalidades:  
* Paginación para el catálogo de productos.  
* Opciones de filtrado más avanzadas.  
* Implementar "Favoritos" para guardar productos.  
* Mejoras de Backend:  
* Integración de autenticación OAuth.  
* Logs de errores o auditorías.  

### 🎉 Agradecimientos
Gracias por contribuir a CapyGaming. Cualquier aporte, desde reportar un bug hasta crear una nueva funcionalidad importante, es altamente valorado. ¡Nuestra comunidad está creciendo gracias a vos! 🙌