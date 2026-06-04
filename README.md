# 📦 Sistema Web de Inventario y Ventas

Aplicación web desarrollada con **Flask + PostgreSQL/MySQL** para administrar productos, registrar ventas y generar reportes. Proyecto académico de la asignatura de Bases de Datos.

---

## 🎯 Objetivo

Construir un sistema CRUD completo que integre un backend en Python con una base de datos relacional, aplicando vistas SQL, funciones, procedimientos almacenados y triggers.

---

## 🛠️ Tecnologías

| Capa | Tecnología |
|------|-----------|
| Frontend | HTML5, CSS3, Bootstrap 5, Bootswatch |
| Backend | Python 3.12+, Flask |
| Base de datos | PostgreSQL (principal) / MySQL (opcional) |
| Reportes | ReportLab / WeasyPrint |

---

## 📁 Estructura del Proyecto

```
proyecto_inventario/
│
├── app.py                  # Punto de entrada, rutas principales
├── config.py               # Configuración de BD y variables de entorno
├── requirements.txt        # Dependencias del proyecto
│
├── database/
│   ├── conexion.py         # Conexión a PostgreSQL / MySQL
│   ├── postgres.sql        # Script DDL + datos para PostgreSQL
│   └── mysql.sql           # Script DDL + datos para MySQL
│
├── templates/
│   ├── login.html          # Inicio de sesión
│   ├── inicio.html         # Dashboard principal
│   ├── productos.html      # CRUD de productos
│   ├── ventas.html         # Registro de ventas
│   └── reportes.html       # Consulta y exportación de reportes
│
├── static/
│   ├── css/
│   │   └── estilos.css     # Estilos personalizados
│   ├── img/                # Imágenes del sistema
│   └── pdf/                # Reportes generados (gitignored)
│
├── controllers/
│   ├── usuario_controller.py   # Lógica de autenticación
│   ├── producto_controller.py  # Lógica de productos
│   └── venta_controller.py     # Lógica de ventas
│
└── reports/
    └── generar_pdf.py      # Generación de reportes PDF
```

---

## ⚙️ Instalación y configuración

### 1. Clonar el repositorio

```bash
git clone <url-del-repositorio>
cd proyecto_inventario
```

### 2. Crear entorno virtual e instalar dependencias

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Configurar la base de datos

Editar `config.py` con tus credenciales:

```python
DB_HOST     = "localhost"
DB_PORT     = 5432          # 3306 para MySQL
DB_NAME     = "inventario"
DB_USER     = "tu_usuario"
DB_PASSWORD = "tu_contraseña"
```

Ejecutar el script SQL correspondiente:

```bash
# PostgreSQL
psql -U tu_usuario -d inventario -f database/postgres.sql

# MySQL
mysql -u tu_usuario -p inventario < database/mysql.sql
```

### 4. Ejecutar la aplicación

```bash
python app.py
```

Abrir en el navegador: `http://localhost:5000`

---

## 🗄️ Modelo de Base de Datos

### Tablas principales

| Tabla | Descripción |
|-------|-------------|
| `usuarios` | Credenciales y datos de acceso |
| `productos` | Catálogo con precio y stock |
| `ventas` | Encabezado de cada transacción |
| `detalle_venta` | Líneas de producto por venta |
| `movimientos_inventario` | Historial de entradas y salidas |

### Objetos de BD implementados

- **Vistas SQL** — para reportes consolidados
- **Funciones** — cálculo de totales, disponibilidad
- **Procedimientos almacenados** — registro de ventas
- **Triggers** — actualización automática del stock al registrar una venta

---

## 🔄 Funcionalidades

- [x] Inicio de sesión con validación
- [x] CRUD completo de productos
- [x] Registro de ventas con detalle por ítem
- [x] Actualización automática del inventario (trigger)
- [x] Consulta de reportes con filtros
- [x] Exportación de reportes a PDF

---

## 📄 Dependencias (`requirements.txt`)

```
Flask
psycopg2-binary      # PostgreSQL
mysql-connector-python  # MySQL (opcional)
reportlab            # Generación de PDF
```

---

## 📐 Convenciones del proyecto

- **Tablas y columnas**: `snake_case` en minúsculas (`id_producto`, `fecha_venta`)
- **Archivos Python**: `snake_case` con sufijo descriptivo (`producto_controller.py`)
- **Templates HTML**: nombre del módulo en minúsculas (`productos.html`)
- **Rutas Flask**: kebab-case (`/productos/nuevo`, `/ventas/registrar`)

---

## 👤 Autor

Proyecto académico — Asignatura de Bases de Datos  
Período: *dos semanas*

---

## 📝 Licencia

Uso académico interno. No redistribuir sin autorización.
