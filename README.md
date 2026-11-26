# Proyecto Final - Blog Web con Django

Proyecto de blog desarrollado con Python y Django. Integra plantillas HTML, estilos CSS, publicaciones almacenadas en SQLite, gestiÃ³n de imÃ¡genes, autenticaciÃ³n de usuarios y perfiles personalizados.

## Preentregas 8 y 9: Modelos y administraciÃ³n

### Funcionalidades

- PÃ¡gina de inicio con publicaciones dinÃ¡micas.
- PÃ¡gina Acerca de.
- NavegaciÃ³n mediante URLs de Django.
- Plantilla base `base.html` reutilizada mediante herencia.
- Estilos personalizados mediante archivos estÃ¡ticos.
- Modelo `Post` para almacenar publicaciones.
- AdministraciÃ³n de publicaciones desde Django Admin.
- Estados de publicaciÃ³n: Borrador, Publicado y Archivado.
- Listado de publicaciones publicadas ordenadas desde la mÃ¡s reciente hasta la mÃ¡s antigua.

### Modelo Post

El modelo `Post` incluye los siguientes campos:

- `titulo`: tÃ­tulo de la publicaciÃ³n.
- `contenido`: contenido de la publicaciÃ³n.
- `autor`: autor de la publicaciÃ³n.
- `fecha_creacion`: fecha y hora de creaciÃ³n.
- `estado`: estado de la publicaciÃ³n.

El modelo implementa el mÃ©todo `__str__()` para mostrar el tÃ­tulo.

### AdministraciÃ³n

Se configuraron columnas para visualizar tÃ­tulo, autor, estado y fecha de creaciÃ³n, filtros por estado y fecha, y bÃºsqueda por tÃ­tulo, contenido y autor.

## Preentrega 10: CRUD de publicaciones con imÃ¡genes

Se implementÃ³ un sistema CRUD para gestionar publicaciones desde la interfaz web.

### Funcionalidades

- Listar publicaciones.
- Ver el detalle de cada publicaciÃ³n.
- Crear publicaciones.
- Editar publicaciones existentes.
- Eliminar publicaciones con confirmaciÃ³n previa.
- Subir y visualizar imÃ¡genes asociadas a cada publicaciÃ³n.

### Manejo de imÃ¡genes

Se incorporÃ³ el campo `ImageField` al modelo `Post`, utilizando Pillow para procesar imÃ¡genes.

Se configuraron:

- `MEDIA_URL = '/media/'`
- `MEDIA_ROOT = BASE_DIR / 'media'`

Los formularios utilizan `enctype="multipart/form-data"` y las vistas procesan archivos mediante `request.FILES`.

Las imÃ¡genes de publicaciones se almacenan en `media/posts/`.

## Preentrega 11: AutenticaciÃ³n, usuarios y perfiles

Se incorporÃ³ un sistema de autenticaciÃ³n y gestiÃ³n de usuarios utilizando las herramientas de Django.

### Funcionalidades

- Registro de nuevos usuarios.
- Inicio de sesiÃ³n (login).
- Cierre de sesiÃ³n (logout).
- VisualizaciÃ³n del perfil del usuario.
- EdiciÃ³n de los datos del perfil.
- IncorporaciÃ³n de biografÃ­a y enlace web.
- Subida y visualizaciÃ³n de avatar.
- NavegaciÃ³n condicional segÃºn el estado de autenticaciÃ³n.
### BÃºsqueda de publicaciones

El blog cuenta con una funciÃ³n de bÃºsqueda que permite encontrar publicaciones ingresando palabras clave. La bÃºsqueda se realiza sobre el tÃ­tulo y el contenido de las publicaciones.

### Notificaciones

El sistema incorpora notificaciones para informar al usuario sobre determinadas actividades realizadas en el blog.

### MensajerÃ­a privada

Los usuarios pueden enviar y recibir mensajes privados dentro de la plataforma, consultar su bandeja de entrada y revisar los mensajes enviados.
### Modelo Perfil

Se creÃ³ el modelo `Perfil`, relacionado con el modelo `User` de Django mediante `OneToOneField`.

Incluye los siguientes campos:

- `user`: relaciÃ³n uno a uno con el usuario.
- `biografia`: descripciÃ³n personal.
- `link_web`: enlace a un sitio web.
- `avatar`: imagen de perfil.

El perfil se crea desde la vista de registro mediante la creaciÃ³n explÃ­cita de una instancia asociada al usuario.

### Formularios

Se implementaron formularios utilizando:

- `UserCreationForm` para el registro de usuarios.
- `ModelForm` para la ediciÃ³n del perfil.

### ProtecciÃ³n de vistas

Se utilizÃ³ el decorador `@login_required` para restringir el acceso a las siguientes funcionalidades:

- Crear publicaciones.
- Editar publicaciones.
- Eliminar publicaciones.

Las pÃ¡ginas pÃºblicas del blog continÃºan disponibles para los visitantes.

### AdministraciÃ³n de perfiles

El modelo `Perfil` se registrÃ³ en Django Admin para permitir visualizar y administrar los perfiles de los usuarios.

## Estructura del proyecto

- `posts/models.py`: modelo de publicaciones.
- `posts/admin.py`: configuraciÃ³n del administrador de publicaciones.
- `posts/views.py`: vistas y consultas mediante el ORM.
- `posts/urls.py`: rutas de publicaciones.
- `posts/forms.py`: formulario de publicaciones.
- `posts/templates/posts/`: plantillas HTML del blog.
- `posts/static/posts/css/estilos.css`: estilos visuales.
- `accounts/models.py`: modelo de perfil.
- `accounts/forms.py`: formularios de registro y perfil.
- `accounts/views.py`: vistas de registro y gestiÃ³n de perfiles.
- `accounts/urls.py`: rutas de autenticaciÃ³n y perfiles.
- `accounts/admin.py`: configuraciÃ³n del administrador de perfiles.
- `blog_project/settings.py`: configuraciÃ³n general del proyecto.
- `blog_project/urls.py`: rutas principales del proyecto.

## InstalaciÃ³n y ejecuciÃ³n

### Requisitos

- Python instalado.
- Git instalado.

### Pasos para ejecutar el proyecto

1. Clonar el repositorio:

```bash
git clone https://github.com/mayracaporale/blog-django.git
```

2. Ingresar a la carpeta:

```bash
cd blog-django
```

3. Crear un entorno virtual:

```bash
python -m venv venv
```

4. Activar el entorno virtual en Windows:

```powershell
.\venv\Scripts\Activate.ps1
```

5. Instalar las dependencias:

```bash
pip install -r requirements.txt
```

6. Aplicar las migraciones:

```bash
python manage.py migrate
```

7. Crear un superusuario para acceder al panel administrativo:

```bash
python manage.py createsuperuser
```

8. Iniciar el servidor:

```bash
python manage.py runserver
```

9. Abrir el sitio en el navegador:

http://127.0.0.1:8000/

## Panel de administraciÃ³n

Para acceder al administrador de Django:

http://127.0.0.1:8000/admin/

Ingresar con las credenciales del superusuario creado anteriormente.

Desde el panel se pueden administrar publicaciones y perfiles de usuarios.

## Pruebas realizadas

- ComprobaciÃ³n de la configuraciÃ³n mediante `python manage.py check`.
- GeneraciÃ³n y aplicaciÃ³n de migraciones.
- CreaciÃ³n y administraciÃ³n de publicaciones.
- VerificaciÃ³n de publicaciones con distintos estados.
- ComprobaciÃ³n del listado y detalle de publicaciones.
- Pruebas de creaciÃ³n, ediciÃ³n y eliminaciÃ³n de publicaciones.
- VerificaciÃ³n de subida y visualizaciÃ³n de imÃ¡genes.
- Registro de nuevos usuarios.
- Pruebas de inicio y cierre de sesiÃ³n.
- VisualizaciÃ³n y ediciÃ³n del perfil.
- VerificaciÃ³n de subida y visualizaciÃ³n del avatar.
- ComprobaciÃ³n de acceso restringido a las vistas de creaciÃ³n, ediciÃ³n y eliminaciÃ³n de publicaciones.
- VerificaciÃ³n del acceso al panel de administraciÃ³n.

## TecnologÃ­as utilizadas

Python Â· Django Â· SQLite Â· HTML Â· CSS Â· Pillow Â· Git Â· GitHub

## Repositorio

[GitHub - Blog Django](https://github.com/mayracaporale/blog-django)
