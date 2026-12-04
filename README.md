# 🏪 Sistema de Ventas, Facturación e Inventario

Sistema web desarrollado para gestionar de manera sencilla las operaciones comerciales de un negocio, permitiendo administrar productos, controlar el inventario, registrar ventas y gestionar la facturación desde una plataforma centralizada.

## 🚀 Tecnologías utilizadas

- **Framework:** Laravel 12
- **Lenguaje:** PHP 8.2+
- **Base de datos:** MySQL
- **Frontend:** Blade
- **Estilos:** Tailwind CSS
- **JavaScript:** Vite
- **Servidor local:** Laragon
- **Gestor de dependencias:** Composer

## 📌 Funcionalidades principales

### 📊 Dashboard
- Resumen general del negocio.
- Indicadores de ventas.
- Información relevante del inventario.

### 📦 Gestión de productos
- Registrar productos.
- Editar y actualizar productos.
- Eliminar productos.
- Consultar información de productos.

### 🗂️ Gestión de categorías
- Registrar categorías.
- Editar categorías.
- Organizar productos por categorías.

### 📋 Gestión de inventario
- Control de existencias.
- Registro de movimientos de inventario.
- Consulta de stock disponible.
- Control de productos con bajo stock.

### 🛒 Gestión de ventas
- Registrar ventas.
- Seleccionar productos.
- Calcular subtotales y totales.
- Consultar historial de ventas.

### 🧾 Facturación
- Generación de comprobantes de venta.
- Consulta de comprobantes.
- Registro de información de las ventas.

### 👥 Gestión de clientes
- Registrar clientes.
- Actualizar información.
- Consultar historial de compras.

### 👤 Gestión de usuarios
- Administración de usuarios del sistema.
- Control de acceso.
- Gestión de permisos según la configuración implementada.

### ⚙️ Configuración del sistema
- Gestión del perfil.
- Configuración de seguridad.
- Respaldo de base de datos.

## 📋 Requisitos del sistema

- PHP 8.2 o superior.
- Composer.
- MySQL.
- Node.js y NPM.
- Laragon o servidor compatible con Laravel.

## 📥 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/jave1992/sistema-inventario-ventas-laravel
```

### 2. Ingresar al proyecto

```bash
cd inventario
```

### 3. Instalar dependencias

```bash
composer install
```

### 4. Configurar el entorno

Copiar el archivo `.env.example` y renombrar la copia a `.env`.

### 5. Generar la clave de aplicación

```bash
php artisan key:generate
```

### 6. Configurar la base de datos

Editar el archivo `.env`:

```env
APP_NAME="Sistema de Ventas"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://inventario.test

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=inventario
DB_USERNAME=root
DB_PASSWORD=
```

### 7. Ejecutar migraciones

```bash
php artisan migrate
```

### 8. Instalar dependencias frontend

```bash
npm install
```

### 9. Compilar recursos frontend

```bash
npm run build
```

## ▶️ Ejecución del sistema

Iniciar el servidor de Laravel:

```bash
php artisan serve
```

Acceder desde el navegador:

```text
http://127.0.0.1:8000
```

## 🛠️ Comandos útiles

Consultar versión de Laravel:

```bash
php artisan --version
```

Consultar rutas:

```bash
php artisan route:list
```

Limpiar caché:

```bash
php artisan optimize:clear
```

Ejecutar pruebas:

```bash
php artisan test
```

## 📁 Estructura del proyecto

```text
app/
├── Http/
│   ├── Controllers/
│   └── Middleware/
├── Models/
bootstrap/
config/
database/
├── migrations/
├── factories/
└── seeders/
public/
resources/
├── views/
├── css/
└── js/
routes/
storage/
tests/
```

## 🔐 Seguridad

- Proteger las credenciales del archivo `.env`.
- No compartir información confidencial.
- Mantener actualizadas las dependencias.
- Desactivar el modo debug en producción.
- Realizar respaldos periódicos de la base de datos.

## 👨‍💻 Autor

Desarrollado como sistema web de gestión de ventas, facturación e inventario.

## 📄 Licencia

Definir la licencia correspondiente según las condiciones de uso y distribución del proyecto.