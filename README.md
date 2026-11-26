# Proyecto Final - Blog Web con Django

Proyecto web de un blog desarrollado con Python y Django. Permite crear y administrar publicaciones, gestionar usuarios y perfiles, subir im�genes, realizar b�squedas, recibir notificaciones y enviar mensajes privados.

## Tecnolog�as utilizadas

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
- Consultar el detalle de cada publicaci�n.
- Crear, editar y eliminar publicaciones.
- Gestionar estados: borrador, publicado y archivado.
- Subir y visualizar im�genes.
- Confirmaci�n antes de eliminar publicaciones.

### Usuarios y perfiles

- Registro de usuarios.
- Inicio y cierre de sesi�n.
- Visualizaci�n y edici�n del perfil.
- Biograf�a y enlace web.
- Subida y visualizaci�n de avatar.
- Navegaci�n seg�n el estado de autenticaci�n.

### B�squeda

Permite buscar publicaciones por palabras clave en el t�tulo y el contenido.

### Notificaciones y mensajer�a

- Notificaciones dentro de la plataforma.
- Env�o y recepci�n de mensajes privados.
- Bandeja de entrada y mensajes enviados.

### Administraci�n

El proyecto incluye integraci�n con Django Admin para administrar publicaciones y perfiles.



## Estructura del proyecto

- `cuentas/`: registro, autenticación, perfiles y mensajería.
- `publicaciones/`: publicaciones, formularios, vistas, modelos y administración.
- `publicaciones/plantillas/publicaciones/`: plantillas HTML de las publicaciones.
- `publicaciones/estático/publicaciones/css/`: archivos de estilos CSS.
- `cuentas/plantillas/cuentas/`: plantillas HTML de usuarios y perfiles.
- `proyecto_blog/`: configuración general, rutas y archivos del proyecto Django.
- `manage.py`: herramienta de administración de Django.
- `requirements.txt`: dependencias del proyecto.
- `.env.example`: ejemplo de configuración de variables de entorno.
## Instalaci�n y ejecuci�n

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

**6. Crear el archivo de configuraci�n privado**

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

## Panel de administraci�n

Para acceder al administrador de Django:

http://127.0.0.1:8000/admin/

Ingresar con las credenciales del superusuario creado anteriormente.

## Base de datos e im�genes

La base de datos SQLite y los archivos multimedia locales no se incluyen en el repositorio.

La base de datos se genera aplicando las migraciones con `python manage.py migrate`.

Las im�genes y los archivos subidos por los usuarios se almacenan localmente en la carpeta `media/`. Cada instalaci�n deber� cargar sus propios archivos.

## Seguridad

La clave secreta de Django se administra mediante variables de entorno utilizando `python-decouple`.

El archivo `.env` est� excluido del control de versiones mediante `.gitignore`. Se incluye `.env.example` como referencia para configurar el proyecto.

## Pruebas realizadas

- Comprobaci�n de configuraci�n con `python manage.py check`.
- Aplicaci�n de migraciones.
- Creaci�n, edici�n y eliminaci�n de publicaciones.
- Visualizaci�n de publicaciones y sus im�genes.
- Registro e inicio de sesi�n de usuarios.
- Edici�n de perfiles y avatares.
- Comprobaci�n de accesos restringidos.
- Pruebas de notificaciones y mensajer�a privada.
- Acceso al panel de administraci�n.

## Autora

Mayra Caporale

## Repositorio

[Proyecto Final - Blog Web con Django](https://github.com/mayracaporale/proyecto-final-blog-django)