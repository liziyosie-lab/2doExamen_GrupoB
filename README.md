# TechBol — Sistema de Inventario y Ventas

Proyecto Flask monolítico modular para la gestión de inventario y ventas.
Desarrollado para TEM-742 Tecnologías Emergentes II.

## Tecnologías
- **Flask** — Application Factory pattern
- **Flask-SQLAlchemy** — ORM con SQLite
- **Flask-Migrate** — Migraciones con Alembic
- **Bootstrap 5** — Interfaz responsiva

## Estructura del Proyecto

```
techbol/
├── run.py                          # Punto de entrada
├── requirements.txt
├── app/
│   ├── __init__.py                 # create_app() — Application Factory
│   ├── models.py                   # Modelos: Producto, Cliente, Pedido
│   ├── blueprints/
│   │   ├── productos.py            # /productos — CRUD Productos
│   │   ├── clientes.py             # /clientes  — CRUD Clientes
│   │   └── pedidos.py              # /pedidos   — CRUD Pedidos
│   └── templates/
│       ├── base.html               # Plantilla base con sidebar Bootstrap
│       ├── productos/
│       │   ├── listar.html
│       │   └── form.html
│       ├── clientes/
│       │   ├── listar.html
│       │   └── form.html
│       └── pedidos/
│           ├── listar.html
│           └── form.html
└── migrations/                     # Generado por Flask-Migrate
```

## Modelos y Relaciones

| Modelo    | Campos                                         |
|-----------|------------------------------------------------|
| Producto  | id, nombre, precio, stock                      |
| Cliente   | id, nombre, telefono                           |
| Pedido    | id, fecha, monto, producto_id (FK), cliente_id (FK) |

- Un **Cliente** puede tener muchos **Pedidos** (One-to-Many)
- Un **Producto** puede estar en muchos **Pedidos** (One-to-Many)
- Cada **Pedido** pertenece a un Cliente y a un Producto

## Instalación y Ejecución

```bash
# 1. Crear entorno virtual
python -m venv venv
source venv/bin/activate        # Linux/Mac
venv\Scripts\activate           # Windows

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Inicializar migraciones
flask --app run db init

# 4. Crear migración inicial
flask --app run db migrate -m "Creacion inicial de tablas"

# 5. Aplicar cambios a la base de datos
flask --app run db upgrade

# 6. Ejecutar la aplicación
python run.py
```

Abrir en el navegador: http://127.0.0.1:5000

## Blueprints registrados

| Blueprint     | Prefijo      | Rutas                              |
|---------------|--------------|------------------------------------|
| bp_productos  | /productos   | /, /nuevo, /editar/<id>, /eliminar/<id> |
| bp_clientes   | /clientes    | /, /nuevo, /editar/<id>, /eliminar/<id> |
| bp_pedidos    | /pedidos     | /, /nuevo, /editar/<id>, /eliminar/<id> |
