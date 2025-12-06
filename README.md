# Mi Blog Personal

Un blog personal robusto, seguro y escalable construido con Python y Django. Este proyecto implementa una arquitectura MTVU (Modelo-Template-Vista-URL), autenticación completa de usuarios y operaciones CRUD para gestionar publicaciones.

## 🚀 Características

- **Gestión de Contenidos (CRUD)**: Crear, Leer, Actualizar y Eliminar posts.
- **Autenticación Segura**: Sistema de registro, inicio y cierre de sesión.
- **Permisos Granulares**: Solo los usuarios registrados pueden crear posts; solo los autores pueden editar o eliminar sus propios posts.
- **Diseño Responsivo**: Interfaz moderna utilizando Bootstrap 5.
- **Categorías y Etiquetas**: Organización de contenido mediante modelos relacionados.
- **Subida de Imágenes**: Soporte para imágenes destacadas en los posts.

## 📋 Requisitos Previos

- Python 3.10 o superior
- Git
- Navegador Web Moderno

## 🛠️ Instalación y Configuración

Sigue estos pasos para configurar el proyecto en tu entorno local.

### 1. Clonar el repositorio (o ubicar la carpeta)
```bash
git clone <url-del-repositorio>
cd mi_blog
```
*(Si ya tienes la carpeta descargada, solo navega a ella desde tu terminal)*

### 2. Crear y Activar Entorno Virtual

**Linux / macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
```

**Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate
```

### 3. Instalar Dependencias
```bash
pip install -r requirements.txt
```

### 4. Configurar la Base de Datos
Aplica las migraciones para crear la base de datos SQLite por defecto.
```bash
python manage.py migrate
```

### 5. Crear un Superusuario (Opcional)
Para acceder al panel de administración de Django:
```bash
python manage.py createsuperuser
```
Sigue las instrucciones en pantalla para establecer nombre de usuario, email y contraseña.

## ▶️ Uso

### Iniciar el Servidor de Desarrollo
```bash
python manage.py runserver
```

### Acceder a la Aplicación
Abre tu navegador y visita: `http://127.0.0.1:8000/`

- **Ver Posts**: Página principal.
- **Registrarse**: `http://127.0.0.1:8000/auth/signup/`
- **Iniciar Sesión**: `http://127.0.0.1:8000/accounts/login/`
- **Crear Post**: `http://127.0.0.1:8000/post/new/` (Requiere inicio de sesión)

## 📂 Estructura del Proyecto

```text
mi_blog/
├── blog/                   # Aplicación principal del blog
│   ├── migrations/         # Migraciones de base de datos
│   ├── templates/          # Plantillas HTML
│   │   ├── blog/           # Templates del blog (list, detail, form)
│   │   └── registration/   # Templates de autenticación (login, signup)
│   ├── admin.py            # Configuración del panel admin
│   ├── models.py           # Definición de modelos (Post, Category, Tag)
│   ├── urls.py             # Rutas específicas de la app blog
│   └── views.py            # Lógica de las vistas (CBVs)
├── mi_blog/                # Configuración del proyecto
│   ├── settings.py         # Configuración global
│   ├── urls.py             # Rutas principales
│   └── wsgi.py             # Punto de entrada WSGI
├── static/                 # Archivos estáticos (CSS, JS, Imágenes)
├── media/                  # Archivos subidos por usuarios (Imágenes de posts)
├── db.sqlite3              # Base de datos SQLite
├── manage.py               # Script de gestión de Django
└── requirements.txt        # Dependencias del proyecto
```

## 🛠️ Tecnologías Usadas

- **Lenguaje**: Python 3
- **Framework Web**: Django 6.0
- **Base de Datos**: SQLite (Por defecto en Django)
- **Frontend**: HTML5, CSS3, Bootstrap 5
- **Gestión de Imágenes**: Pillow

## 📄 Créditos

Desarrollado como parte de un ejercicio de Ingeniería de Software avanzado para demostrar capacidades de generación de código con IA.
