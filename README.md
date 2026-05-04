# Blog CRUD Django

Un proyecto básico de blog creado con Django que implementa operaciones CRUD para artículos y autenticación de usuarios.

## 🚀 Descripción

Este proyecto es una aplicación de blog sencilla con las siguientes características:

- Crear, leer, actualizar y eliminar artículos.
- Subida de imágenes para artículos con `ImageField`.
- Autenticación de usuarios con registro, login y logout.
- Uso de vistas genéricas basadas en clases (`ListView`, `DetailView`, `CreateView`, `UpdateView`, `DeleteView`).
- Plantillas personalizadas para la UI.

## 🧩 Estructura del proyecto

- `base_project/`
  - Configuración principal de Django.
  - `urls.py` enruta `blog` y `accounts`.
- `blog/`
  - Modelo `Article` con campos de título, contenido, imagen, autor y timestamps.
  - Vistas para listar, ver detalle, crear, actualizar y eliminar artículos.
  - URLs de CRUD de artículos.
- `accounts/`
  - Registro de usuario con `UserCreationForm`.
  - URLs de autenticación.
- `templates/`
  - Plantillas base y específicas para cada vista.
  - Registro y login con plantillas dentro de `registration/`.
- `db.sqlite3`
  - Base de datos SQLite utilizada por el proyecto.

## 📦 Dependencias

El proyecto utiliza las siguientes dependencias especificadas en `requirements.txt`:

- `asgiref==3.11.1`
- `Django==6.0.4`
- `pillow==12.2.0`
- `sqlparse==0.5.5`
- `tzdata==2026.1`

## 🛠️ Configuración inicial

1. Crear y activar un entorno virtual (recomendado):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Instalar las dependencias:

```powershell
pip install -r requirements.txt
```

3. Ejecutar migraciones:

```powershell
python manage.py migrate
```

4. Crear un superusuario (opcional):

```powershell
python manage.py createsuperuser
```

## ▶️ Ejecutar la aplicación

```powershell
python manage.py runserver
```

Luego, abre en el navegador:

- `http://127.0.0.1:8000/` para ver la lista de artículos.
- `http://127.0.0.1:8000/accounts/registro/` para registrarse.
- `http://127.0.0.1:8000/accounts/login/` para iniciar sesión.
- `http://127.0.0.1:8000/admin/` para acceder al administrador de Django.

## 📍 Rutas principales

- `GET /` → Lista de artículos.
- `GET /articulos/<pk>/` → Detalle de artículo.
- `GET /articulos/crear/` → Formulario de creación.
- `GET /articulos/<pk>/actualizar/` → Formulario de edición.
- `GET /articulos/<pk>/eliminar/` → Confirmación de eliminación.
- `GET /accounts/registro/` → Página de registro.
- `GET /accounts/login/` → Página de login.
- `GET /accounts/logout/` → Cierre de sesión.

## ✨ Funcionalidades principales

- `ArticleListView`: muestra la lista de artículos.
- `ArticleDetailView`: muestra el detalle de un artículo.
- `ArticleCreateView`: crea un nuevo artículo con título, contenido y autor.
- `ArticleUpdateView`: actualiza el título y contenido de un artículo.
- `ArticleDeleteView`: elimina un artículo y redirige a la página principal.
- `SignUpView`: permite registrar nuevos usuarios.

## 💡 Notas importantes

- El proyecto usa SQLite por defecto en `db.sqlite3`.
- Las imágenes de los artículos se almacenan en la carpeta `articles_images/`.
- `DEBUG` está activado en la configuración principal, por lo que no es adecuado para producción.

## 🧪 Mejoras sugeridas

- Agregar paginación para la lista de artículos.
- Agregar permisos y restricciones para edición/eliminación por autor.
- Añadir un panel de administración de imágenes y categorías.
- Implementar manejo de archivos estáticos y media en producción.

---

### 📝 Detalles del proyecto

- Django 6.0.4
- Python 3.x compatible
- Entorno de desarrollo local con `sqlite3`

¡Listo! El archivo `README.md` ha sido agregado al proyecto con documentación completa y formateo estético.