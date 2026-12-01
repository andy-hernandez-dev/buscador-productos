# Buscador de Productos 🔎

Aplicación web desarrollada con Python y Django para la búsqueda y consulta de productos, utilizando SQLite como sistema de gestión de bases de datos.

## 🚀 Tecnologías utilizadas

- **Python:** lenguaje de programación principal.
- **Django:** framework para el desarrollo backend y la aplicación web.
- **SQLite:** sistema de gestión de bases de datos.
- **HTML:** estructura de las páginas web.

## 📋 Descripción del proyecto

Buscador de Productos es una aplicación web orientada a facilitar la búsqueda y consulta de productos mediante una interfaz desarrollada con Django.

El sistema permite acceder a información de productos almacenada en una base de datos y localizar artículos según los criterios de búsqueda implementados.

## ⚙️ Funcionalidades

- Búsqueda de productos.
- Consulta de información de productos.
- Visualización de resultados.
- Acceso a información almacenada en la base de datos.

*Las funcionalidades específicas deben corresponder a las implementadas en el proyecto.*

## 🗄️ Base de datos

El proyecto utiliza **SQLite** para almacenar y gestionar la información de los productos.

## 📦 Instalación y ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/AndyWeed2025/buscador-productos.git
```

### 2. Ingresar al directorio

```bash
cd buscador-productos
```

### 3. Crear un entorno virtual

```bash
python -m venv venv
```

### 4. Activar el entorno virtual

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 5. Instalar dependencias

Si el proyecto incluye `requirements.txt`:

```bash
pip install -r requirements.txt
```

### 6. Aplicar migraciones

```bash
python manage.py migrate
```

### 7. Iniciar el servidor

```bash
python manage.py runserver
```

La aplicación estará disponible en:

http://127.0.0.1:8000/

## 👨‍💻 Información del proyecto

- **Nombre:** Buscador de Productos.
- **Tipo:** Aplicación web.
- **Backend:** Python y Django.
- **Base de datos:** SQLite.
- **JavaScript:** No utilizado.

