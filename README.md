# 🎸 Bossanova – Tienda de Música

## 📌 Descripción

Bossanova es una aplicación web desarrollada para la gestión y comercialización de productos de una tienda de música.

El proyecto está dividido en dos partes: un **Frontend**, orientado a los clientes, donde pueden explorar el catálogo de productos y gestionar su carrito de compras; y un **Backend**, destinado a la administración de los productos.

## 🚀 Funcionalidades

### 🛍️ Frontend

- Visualización del catálogo de productos.
- Carrito de compras.
- Generación y visualización del ticket de compra.
- Alternar entre modo oscuro y modo claro.
- Diseño adaptable a diferentes dispositivos.

### ⚙️ Backend

- Inicio de sesión de administrador.
- Creación de usuarios.
- Creación de productos.
- Consulta de productos por ID.
- Modificación de productos.
- Baja lógica de productos.
- Reactivación de productos.
- Gestión y visualización de productos activos e inactivos.
- Renderizado de vistas mediante EJS.
- Validación de datos mediante middlewares.

## 🛠️ Tecnologías utilizadas

### Frontend
- HTML5
- CSS3
- JavaScript
- Bootstrap

### Backend
- Node.js
- Express.js
- EJS
- MySQL

## 📁 Estructura del proyecto

```text
bossanova/
│
├── back/
│   ├── BBDD/
│   ├── src/
│   │   ├── api/
│   │   │   ├── config/
│   │   │   ├── controllers/
│   │   │   ├── database/
│   │   │   ├── middlewares/
│   │   │   ├── models/
│   │   │   ├── routes/
│   │   │   └── utils/
│   │   │
│   │   ├── public/
│   │   │   ├── assets/
│   │   │   ├── css/
│   │   │   └── js/
│   │   │
│   │   └── views/
│   │       ├── partials/
│   │       ├── createUser.ejs
│   │       ├── delete.ejs
│   │       ├── get.ejs
│   │       ├── index.ejs
│   │       ├── login.ejs
│   │       ├── post.ejs
│   │       └── put.ejs
│   │
│   ├── .gitignore
│   ├── index.js
│   ├── package.json
│   └── package-lock.json
│
└── front/
    ├── assets/
    │   ├── iconos/
    │   ├── logo/
    │   └── productos/
    │
    ├── css/
    ├── js/
    │   ├── carrito.js
    │   ├── index.js
    │   ├── productos.js
    │   ├── storage-carrito.js
    │   ├── tema.js
    │   └── ticket.js
    │
    ├── carrito.html
    ├── index.html
    ├── productos.html
    └── ticket.html
```

## ⚙️ Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/Agusgrandon/Bossanova-tienda-de-musica.git
```

### 2. Ingresar a la carpeta del Backend

```bash
cd bossanova/back
```

### 3. Instalar las dependencias

```bash
npm install
```

### 4. Configurar las variables de entorno

Configurar las variables necesarias para la conexión con la base de datos MySQL y el funcionamiento del servidor.

### 5. Configurar la base de datos

Importar el archivo SQL ubicado en la carpeta `back/BBDD/` en MySQL.

### 6. Iniciar el servidor

Desde la carpeta back, ejecutar el siguiente comando: npm run dev

### 7. Abrir el Frontend

Abrir el archivo `front/index.html` desde el navegador.

## 👥 Autores

- **Mateo Rapetti**
- **Agus Grandon**

---

**Bossanova** 🎶