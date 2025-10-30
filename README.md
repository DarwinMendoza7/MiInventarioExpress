# MiInventarioExpress #
Sistema de gestión de inventario de productos con autenticación de usuarios y chat en tiempo real.  

**Nombre:** Darwin Mendoza  
**Carrera:** Software  
**Universidad:** Universidad Politécnica Salesiana  
**Materia:** Aplicaciones Web  
**Correo:** dmendozas@est.ups.edu.ec  

## Descripción del Proyecto ##  
MiInventarioExpress es una aplicación web completa desarrollada con Node.js y Express que permite la gestión integral de productos mediante operaciones CRUD, incluyendo autenticación de usuarios, carga de imágenes y comunicación en tiempo real a través de un sistema de chat.  

## Tecnologías Utilizadas ##  
- **Backend:** Node.js, Express.js  
- **Base de Datos:** MongoDB con Mongoose  
- **Motor de Plantillas:** Handlebars (express-handlebars)  
- **Autenticación:** express-session, bcryptjs  
- **Validaciones:** express-validator  
- **Carga de Archivos:** Multer  
- **Tiempo Real:** Socket.io  
- **Estilos:** CSS personalizado  

## Funcionalidades Implementadas ##  

### 1. Sistema de Autenticación ###  
- Registro de nuevos usuarios  
- Login con validación de credenciales  
- Encriptación de contraseñas con bcrypt  
- Gestión de sesiones con express-session  
- Protección de rutas mediante middleware  
- Cierre de sesión seguro  

### 2. CRUD de Productos ###  
- **Crear:** Formulario para agregar nuevos productos con validación  
- **Leer:** Listado de los productos en tarjetas visuales  
- **Actualizar:** Edición de productos existentes  
- **Eliminar:** Eliminación con confirmación de usuario  

### 3. Gestión de Imágenes ###  
- Carga de imágenes para cada producto  
- Validación de tipo de archivo (JPEG, JPG, PNG, GIF)  
- Límite de tamaño de 5MB  
- Eliminación automática de imágenes al actualizar o eliminar productos    
- Imagen por defecto para productos sin foto  

### 4. Validaciones ###  
- Validación de campos en formularios (nombre, precio, descripción)  
- Mensajes de error descriptivos  
- Validación del lado del servidor con express-validator  
- Control de entradas inválidas  

### 5. Chat en Tiempo Real ###  
- Sistema de mensajería instantánea entre usuarios autenticados  
- Visualización del nombre de usuario y hora de cada mensaje
- Actualización en tiempo real con Socket.io  
- Interfaz intuitiva y responsive  
- Diferenciación visual entre mensajes propios y ajenos  

### 6. Interfaz de Usuario ###  
- Diseño responsive adaptable a diferentes dispositivos  
- Navegación intuitiva con menú superior  
- Tarjetas visuales para productos  
- Formularios con estilos modernos  
- Feedback visual en acciones del usuario  

## Estructura del Proyecto (MVC) ##  
    MiInventarioExpress/
    ├──capturasPostman/                  # Capturas pruebas Postman
    │   ├──crear-producto-postman.png         
    │   ├──listar-productos-postman.png       
    │   ├──login-postman.png                  
    │   └──ruta-protegida-postman.png         
    ├──config/                                
    │   └──database.js                   # Configuración de MongoDB                    
    ├──controllers/
    │   ├──authController.js             # Lógica de autenticación
    │   ├──chatController.js             # Lógica del chat
    │   └──productController.js          # Lógica CRUD de productos
    ├──middlewares/
    │   └──authMiddleware.js             # Middleware de autenticación
    ├──models/
    │   ├──Product.js                    # Modelo de Producto
    │   └──User.js                       # Modelo de Usuario
    ├──node_modules/
    ├──public/
    │   ├──css/
    │   │   └──style.css                 # Estilos personalizados  
    │   └──images/                       # Imágenes estáticas
    │       └──default.png   
    ├──routes/   
    │   ├──auth.js                       # Rutas de autenticación    
    │   ├──chat.js                       # Rutas del chat 
    │   └──products.js                   # Rutas de productos
    ├──scripts/
    │   └──createAdmin.js                # Script para crear usuario admin
    ├──uploads/                          # Imágenes de productos subidas
    ├──views/
    │   ├──auth/
    │   │   ├──login.hbs                 # Vista de login
    │   │   └──register.hbs              # Vista de registro              
    │   ├──chat/
    │   │   └──index.hbs                 # Vista del chat
    │   ├──layouts/
    │   │   └──main.hbs                  # Layout principal
    │   └──products/
    │       ├──form.hbs                  # Formulario crear/editar
    │       └──list.hbs                  # Listado de productos
    ├──.env                              # Variables de entorno
    ├──.gitignore                        # Archivos ignorados por git
    ├──app.js                            # Archivo principal del servidor
    ├──package-lock.json
    ├──package.json                      # Dependencias del proyecto
    └──README.md  

## Instalación y Configuración ##

### Prerrequisitos ###  
- Node.js (v14 o superior)  
- MongoDB instalado y corriendo  
- npm o yarn  

### Pasos de Instalación ###  

**1. Clonar el repositorio:**  

     git clone https://github.com/DarwinMendoza7/MiInventarioExpress.git  

**2. Instalar dependencias:**  

      npm install  

**3. Configurar variables de entorno:**  

      Crear un archivo .env en la raíz con:
      PORT=3000
      MONGODB_URI=mongodb://127.0.0.1:27017/miinventario
      SESSION_SECRET=tu_contraseña_segura_aqui
      NODE_ENV=development  

**4. Iniciar MongoDB:**  

     mongod

**5. Crear usuario administrador:**  

     node scripts/createAdmin.js  

**6. Iniciar el servidor**  

     npm run dev  

**7. Acceder a la aplicación**  

     Abrir el navegador en: `http://localhost:3000`  

## Credenciales de Acceso ##  

**Usuario administrador por defecto:**  
- **Usuario:** `admin`  
- **Contraseña:** `admin123`  

## Uso de la Aplicación ##  

### 1. Inicio de Sesión ###  
- Acceder a la página principal  
- Ingresar credenciales o registrar nuevo usuario  
- El sistema redirige automáticamente al inventario  

### 2. Gestión de Productos ###  
- **Crear:** Click en "+ Nuevo Producto", llenar formulario y subir imagen (opcional)  
- **Ver:** Los productos se muestran en tarjetas con imagen, nombre, precio y descripción  
- **Editar:** Click en "Editar" en la tarjeta del producto  
- **Eliminar:** Click en "Eliminar" y confirmar la acción  

### 3. Chat en Tiempo Real ###  
- Click en "Chat" en el menú superior  
- Escribir mensaje y presionar "Enviar" o Enter  
- Los mensajes aparecen en tiempo real para todos los usuarios conectados  

### 4. Cerrar Sesión ###  
- Click en "Cerrar Sesión" en el menú superior  

## Pruebas Realizadas ##  

### Pruebas Manuales en el Navegador ###  
- ✅ **Autenticación:** Login y logout funcionando correctamente  
- ✅ **Registro:** Creación de nuevos usuarios con validaciones  
- ✅ **CRUD de productos:** Crear, listar, editar y eliminar productos  
- ✅ **Validación de formularios:** Campos obligatorios y formatos correctos  
- ✅ **Carga de imágenes:** Validación de tipo y tamaño funcional  
- ✅ **Chat en tiempo real:** Mensajes enviados y recibidos instantáneamente  
- ✅ **Sesiones:** Rutas protegidas redirigen al login correctamente  
- ✅ **Responsive:** Funciona en diferentes tamaños de pantalla  

### Pruebas con Postman ###  
Se realizaron las siguientes pruebas de la API REST:

### 1. Login Exitoso ###  
![Login Postman](./capturasPostman/login-postman.png)  

**Endpoint:** `POST /auth/login`  
**Resultado:** Autenticación exitosa (200 OK)  

### 2. Crear Producto ###  
![Crear Producto](./capturasPostman/crear-producto-postman.png)  

**Endpoint:** `POST /products/create`  
**Resultado:** Producto creado correctamente (200 OK)  

### 3. Listar Productos ###  
![Listar Productos](./capturasPostman/listar-productos-postman.png)  

**Endpoint:** `GET /products`  
**Resultado:** Listado de productos con sesión activa (200 OK)  

### 4. Ruta Protegida sin Sesión ###  
![Ruta Protegida](./capturasPostman/ruta-protegida-postman.png)  

**Endpoint:** `GET /products` (sin cookies)  
**Resultado:** Redirección automática a login (200 OK, muestra login)  

### Validación en Consola del Navegador ###  
- ✅ Sin errores Javascript en la ejecución  
- ✅ Socket.io conectado correctamente  
- ✅ Eventos de chat funcionando sin problemas  

## Características de Seguridad ##  
- Contraseñas encriptadas con bcrypt  
- Sesiones seguras con express-session  
- Validación de entradas en el servidor  
- Protección contra inyección XSS en el chat  
- Rutas protegidas mediante middleware  
- Validación de tipos de archivo en carga de imágenes  

## Licencia ##  
Este proyecto fue desarrollado con fines educativos.  

## Repositorio ##  

    https://github.com/DarwinMendoza7/MiInventarioExpress.git



