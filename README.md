# Sistema de Control de Estudiantes (CRUD) — ITB

Este es un sistema de escritorio ligero y funcional para la gestión y control de estudiantes. Permite realizar las operaciones **CRUD** básicas (Crear, Leer, Actualizar y Eliminar) mediante una interfaz gráfica interactiva y almacenamiento local.

---

## 🚀 Características

* **Persistencia de Datos:** Almacenamiento local mediante una base de datos SQLite (`estudiantes.db`), evitando que la información se pierda al cerrar la aplicación.
* **Interfaz Gráfica (GUI):** Diseñada de forma nativa con Tkinter, incluyendo un componente `Treeview` con scrollbar para listar los datos organizadamente.
* **Validaciones de Seguridad:** Controla que no se envíen campos vacíos y restringe el campo de calificaciones para asegurar que solo se ingresen números reales.
* **Auto-completado Dinámico:** Al seleccionar cualquier fila de la tabla, los campos de texto superiores se llenan automáticamente para agilizar la edición o eliminación del registro.

---

## 🛠️ Tecnologías Utilizadas

* **Lenguaje:** Python 3.x
* **Interfaz Gráfica:** `tkinter` (módulos básicos y `ttk`)
* **Base de Datos:** `sqlite3`

---

## 📋 Requisitos e Instalación

El proyecto utiliza únicamente librerías estándar de Python, por lo que **no requiere la instalación de dependencias externas** vía `pip`.

> 💡 **Nota para usuarios de Linux (Ubuntu/Debian):** En caso de que tu distribución no incluya soporte nativo para entornos gráficos de Python, instálalo con el siguiente comando en tu terminal:
> ```bash
> sudo apt-get install python3-tk
> ```

---

## 🔧 Cómo Ejecutar el Proyecto

1. Descarga o clona este repositorio.
2. Abre la terminal o consola de comandos en la carpeta del proyecto.
3. Ejecuta el script principal con:

```bash
python nombre_de_tu_archivo.py
