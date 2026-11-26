# Proyecto Final - Blog Web con Django

Proyecto web de un blog desarrollado con Python y Django. Permite crear y administrar publicaciones, gestionar usuarios y perfiles, subir imágenes, realizar búsquedas, recibir notificaciones y enviar mensajes privados.

## Tecnologías utilizadas

- Python
- Django
- SQLite
- HTML y CSS
- Pillow
- python-decouple
- Git y GitHub

## Funcionalidades

### Publicaciones

- Listar publicaciones.
- Consultar el detalle de cada publicación.
- Crear, editar y eliminar publicaciones.
- Gestionar estados: borrador, publicado y archivado.
- Subir y visualizar imágenes.
- Confirmación antes de eliminar publicaciones.

### Usuarios y perfiles

- Registro de usuarios.
- Inicio y cierre de sesión.
- Visualización y edición del perfil.
- Biografía y enlace web.
- Subida y visualización de avatar.
- Navegación según el estado de autenticación.

### Búsqueda

Permite buscar publicaciones por palabras clave en el título y el contenido.

### Notificaciones y mensajería

- Notificaciones dentro de la plataforma.
- Envío y recepción de mensajes privados.
- Bandeja de entrada y mensajes enviados.

### Administración

El proyecto incluye integración con Django Admin para administrar publicaciones y perfiles.

## Estructura del proyecto

- `accounts/`: registro, autenticación, perfiles y mensajería.
- `posts/`: publicaciones, formularios, vistas y modelos.
- `posts/templates/`: plantillas HTML.
- `posts/static/`: archivos CSS.
- `blog_project/`: configuración general y rutas.
- `manage.py`: herramienta de administración de Django.
- `requirements.txt`: dependencias del proyecto.
- `.env.example`: ejemplo de configuración de variables de entorno.

## Instalación y ejecución

### Requisitos

- Python instalado.
- Git instalado.

### Pasos para ejecutar el proyecto

**1. Clonar el repositorio**

```bash
git clone https://github.com/mayracaporale/proyecto-final-blog-django.git
```

**2. Ingresar a la carpeta**

```bash
cd proyecto-final-blog-django
```

**3. Crear un entorno virtual**

```bash
python -m venv venv
```

**4. Activar el entorno virtual en Windows**

```powershell
.\venv\Scripts\Activate.ps1
```

**5. Instalar las dependencias**

```bash
pip install -r requirements.txt
```

**6. Crear el archivo de configuración privado**

Copiar el archivo de ejemplo:

```powershell
Copy-Item .env.example .env
```

Abrir `.env` y reemplazar el valor de ejemplo por una clave secreta propia de Django.

La variable requerida es:

```text
DJANGO_SECRET_KEY=tu-clave-secreta
```

No compartir ni subir el archivo `.env` a GitHub.

**7. Aplicar las migraciones**

```bash
python manage.py migrate
```

**8. Crear un superusuario**

```bash
python manage.py createsuperuser
```

**9. Iniciar el servidor**

```bash
python manage.py runserver
```

**10. Abrir el proyecto**

http://127.0.0.1:8000/

## Panel de administración

Para acceder al administrador de Django:

http://127.0.0.1:8000/admin/

Ingresar con las credenciales del superusuario creado anteriormente.

## Base de datos e imágenes

La base de datos SQLite y los archivos multimedia locales no se incluyen en el repositorio.

La base de datos se genera aplicando las migraciones con `python manage.py migrate`.

Las imágenes y los archivos subidos por los usuarios se almacenan localmente en la carpeta `media/`. Cada instalación deberá cargar sus propios archivos.

## Seguridad

La clave secreta de Django se administra mediante variables de entorno utilizando `python-decouple`.

El archivo `.env` está excluido del control de versiones mediante `.gitignore`. Se incluye `.env.example` como referencia para configurar el proyecto.

## Pruebas realizadas

- Comprobación de configuración con `python manage.py check`.
- Aplicación de migraciones.
- Creación, edición y eliminación de publicaciones.
- Visualización de publicaciones y sus imágenes.
- Registro e inicio de sesión de usuarios.
- Edición de perfiles y avatares.
- Comprobación de accesos restringidos.
- Pruebas de notificaciones y mensajería privada.
- Acceso al panel de administración.

## Autora

Mayra Caporale

## Repositorio

[Proyecto Final - Blog Web con Django](https://github.com/mayracaporale/proyecto-final-blog-django)