# 🖼️ MUSEO ARTE PICTÓRICO — Museum Management Web Application

<p align="center">
  <strong>Aplicación web para la gestión de un museo de arte, sus exposiciones, obras y entradas.</strong>
  <br>
  Proyecto desarrollado como parte del ciclo formativo de Desarrollo de Aplicaciones Web (DAW).
</p>

<p align="center">
    ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
    ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
    ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
    ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
    ![Alpine.js](https://img.shields.io/badge/Alpine.js-8BC0D0?style=flat-square&logo=alpinedotjs&logoColor=white)
</p>

---

## 📖 Descripción

**MUSEO ARTE PICTÓRICO** es una aplicación web desarrollada con Laravel que permite gestionar los diferentes elementos de un museo de arte, ofreciendo una plataforma para consultar obras, explorar exposiciones y adquirir entradas.

El proyecto incorpora un sistema de gestión que permite administrar el catálogo artístico, crear y modificar exposiciones, gestionar usuarios y controlar las entradas adquiridas.

La aplicación cuenta con diferentes niveles de acceso, diferenciando entre usuarios registrados y administradores, con funcionalidades específicas según los permisos de cada perfil.

El desarrollo combina tecnologías frontend y backend mediante una arquitectura basada en el patrón **Modelo-Vista-Controlador (MVC)**, utilizando Laravel para la lógica de servidor y diferentes herramientas para construir la interfaz de usuario.

## 🚀 Funcionalidades

La aplicación incorpora las siguientes características:

| Funcionalidad | Descripción |
|---|---|
| **Catálogo de obras** | Consulta de las obras disponibles, incluyendo nombre, artista, descripción, fotografía y fecha de creación. |
| **Gestión de obras** | Creación, edición y eliminación de obras del catálogo. |
| **Gestión de exposiciones** | Administración de exposiciones, incluyendo nombre, descripción, fecha de inicio y aforo. |
| **Relación obras-exposiciones** | Asociación de diferentes obras artísticas con sus respectivas exposiciones. |
| **Sistema de entradas** | Consulta de tipos de entradas, precios y adquisición de entradas para el museo. |
| **Reservas de exposiciones** | Selección y reserva de entradas para exposiciones concretas. |
| **Historial de entradas** | Consulta de las entradas adquiridas por los usuarios. |
| **Autenticación** | Registro, inicio y cierre de sesión de usuarios. |
| **Gestión de usuarios** | Administración de cuentas y modificación de información de usuarios. |
| **Control de permisos** | Diferenciación entre usuarios convencionales y administradores mediante middleware. |
| **Buscador** | Búsqueda de obras y exposiciones por nombre. |
| **Información del museo** | Página informativa con historia, presentación y localización del establecimiento. |
| **Mapa interactivo** | Integración de Leaflet y OpenStreetMap para mostrar la ubicación del museo. |

## 🛠️ Tecnologías

<p align="center">
  <img src="https://skillicons.dev/icons?i=php,laravel,bootstrap,tailwind,js,alpine,mysql,html,css,git,github,vite" />
</p>

- **PHP 8.2+:** lenguaje principal utilizado para implementar la lógica del servidor.
- **Laravel 11:** framework backend utilizado para estructurar la aplicación, gestionar rutas, controladores, modelos y operaciones con la base de datos.
- **Blade:** motor de plantillas de Laravel empleado para construir las diferentes vistas de la aplicación.
- **Bootstrap 5:** framework CSS utilizado para la maquetación y construcción de componentes de interfaz.
- **Tailwind CSS:** framework CSS utilizado para la aplicación de estilos mediante clases de utilidad.
- **JavaScript:** implementación de interacciones y funcionalidades en el lado del cliente.
- **Alpine.js:** biblioteca JavaScript ligera para gestionar interacciones dinámicas.
- **Leaflet:** biblioteca JavaScript utilizada para implementar mapas interactivos.
- **OpenStreetMap:** proveedor de cartografía utilizado para representar el mapa.
- **Vite:** herramienta de compilación y gestión de recursos frontend.
- **Composer / NPM:** gestión de dependencias del proyecto.

### Conceptos aplicados

Durante el desarrollo se han trabajado diferentes conceptos relacionados con la programación y el desarrollo de aplicaciones web:

- Arquitectura Modelo-Vista-Controlador (MVC).
- Desarrollo backend mediante PHP y Laravel.
- Creación y gestión de rutas HTTP.
- Implementación de controladores y modelos.
- Operaciones CRUD (Create, Read, Update, Delete).
- Relaciones entre modelos y tablas de bases de datos.
- Gestión de sesiones y autenticación de usuarios.
- Control de acceso mediante middleware y roles.
- Validación y procesamiento de formularios.
- Integración de bibliotecas y herramientas frontend.
- Gestión de dependencias mediante Composer y NPM.

## ⚙️ Instalación y ejecución

### Requisitos

- PHP 8.2 o superior.
- Composer.
- Node.js y NPM.
- Base de datos compatible con la configuración de Laravel.
- Git.

### 1. Clonar el repositorio

```bash
git clone https://github.com/Manuu500/Proyecto-FinalFP.git
cd Proyecto-FinalFP
```

### 2. Instalar dependencias de PHP

```bash
composer install
```

### 3. Instalar dependencias frontend

```bash
npm install
```

### 4. Configurar el entorno

```bash
cp .env.example .env
```

Configura en el archivo `.env` los parámetros correspondientes a la base de datos.

### 5. Generar la clave de aplicación

```bash
php artisan key:generate
```

### 6. Ejecutar las migraciones

```bash
php artisan migrate
```

### 7. Compilar los recursos frontend

```bash
npm run build
```

### 8. Iniciar el servidor

```bash
php artisan serve
```

La aplicación estará disponible en:

```text
http://127.0.0.1:8000
```

Durante el desarrollo también puedes utilizar:

```bash
npm run dev
```

Para compilar los recursos frontend en modo desarrollo.

## 🔐 Sistema de usuarios y permisos

La aplicación diferencia dos tipos principales de usuarios:

| Rol | Permisos |
|---|---|
| **Usuario** | Consultar obras y exposiciones, adquirir entradas y consultar sus entradas compradas. |
| **Administrador** | Gestionar obras, exposiciones y usuarios, además de disponer de las funcionalidades habituales de usuario. |

El control de acceso se implementa mediante autenticación de Laravel y middleware personalizado para restringir determinadas operaciones administrativas.

## 🗄️ Base de datos

La aplicación utiliza modelos Eloquent para representar las principales entidades del sistema.

Entre las entidades principales se encuentran:

- **Users:** almacenamiento y gestión de usuarios.
- **Obras:** información de las obras artísticas.
- **Exposiciones:** información de las exposiciones disponibles.
- **Entradas:** registro de entradas adquiridas.
- **Tipos de entrada:** clasificación de las diferentes modalidades de acceso.
- **Exposición-Obra:** relación entre obras y exposiciones.

Se utilizan relaciones entre modelos para mantener la integridad y facilitar la consulta de información relacionada.

## 🎯 Objetivos y aprendizaje

Este proyecto permitió desarrollar una aplicación web completa, poniendo en práctica los conocimientos adquiridos durante el ciclo formativo de Desarrollo de Aplicaciones Web.

Los principales objetivos de aprendizaje fueron:

- Profundizar en el desarrollo backend utilizando Laravel.
- Implementar una arquitectura MVC organizada.
- Desarrollar operaciones CRUD sobre diferentes entidades.
- Gestionar usuarios, sesiones y permisos.
- Diseñar y relacionar estructuras de bases de datos.
- Integrar diferentes tecnologías frontend.
- Construir una aplicación web con funcionalidades dinámicas.
- Implementar sistemas de búsqueda y gestión de información.

## 📚 Recursos

- [Documentación oficial de Laravel](https://laravel.com/docs/11.x).
- [Documentación de PHP](https://www.php.net/docs.php).
- [Documentación de Bootstrap](https://getbootstrap.com/docs/5.0/).
- [Documentación de Tailwind CSS](https://tailwindcss.com/docs).
- [Documentación de Alpine.js](https://alpinejs.dev/).
- [Documentación de Leaflet](https://leafletjs.com/).
- [OpenStreetMap](https://www.openstreetmap.org/).

---

<p align="center">
  <strong>🖼️ MUSEO ARTE PICTÓRICO</strong>
  <br>
  <i>Una aplicación web para conectar la gestión tecnológica con el mundo del arte.</i>
</p>
