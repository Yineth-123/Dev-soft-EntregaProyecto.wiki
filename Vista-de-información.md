[Indice](https://github.com/Yineth-123/Dev-soft-EntregaProyecto/wiki/Entrega-proyecto-%E2%80%90-2)

Vista Funcional – Sistema de Gestión de Ventas

El sistema permite registrar clientes, productos y ventas, junto con los ítems asociados a cada venta.
Soporta operaciones CRUD para cada entidad y asegura la relación entre los datos según el modelo presentado.

🟦 1. Entidades Principales
🧑‍💼 CLIENTE

Datos de los clientes registrados en el sistema.

Campos:

* id (PK)
* nombre
* email
* telefono

📦 PRODUCTO

Productos disponibles para la venta.

Campos:

* id (PK)
* nombre
* categoria
* precio
* stock

🧾 VENTA

Información general de cada compra realizada por un cliente.

Campos:

* id (PK)
* clienteId (FK → CLIENTE)
* fecha
* total

🛒 VENTA_ITEM

Detalle de los productos incluidos en cada venta.

Campos:

* id (PK)
* ventaId (FK → VENTA)
* productoId (FK → PRODUCTO)
* cantidad
* precioUnitario

🟦 2. Relaciones del Sistema

CLIENTE 1 → N VENTA
(Un cliente puede realizar varias ventas)

VENTA 1 → N VENTA_ITEM
(Una venta contiene múltiples productos)

PRODUCTO 1 → N VENTA_ITEM
(Un producto puede aparecer en varias ventas)

🟦 3. Funcionalidades del Sistema
🔹 3.1. Gestión de Clientes

Crear cliente

Listar clientes

Editar cliente

Eliminar cliente

Consultar historial de ventas del cliente

🔹 3.2. Gestión de Productos

Registrar nuevos productos

Consultar lista de productos

Actualizar precio y stock

Eliminar productos

Consultar productos más vendidos

🔹 3.3. Gestión de Ventas

Crear una venta asociada a un cliente

Agregar ítems (productos) a una venta

Calcular total automáticamente

Listar todas las ventas

Consultar ventas por fecha o cliente

🔹 3.4. Gestión de Ítems de Venta

Agregar productos a la venta

Actualizar cantidades

Eliminar un ítem de la venta

Consultar el detalle completo de la venta

🟦 4. Flujo Funcional del Proceso de Venta

Seleccionar o crear un cliente

Crear nueva venta para ese cliente

Agregar productos (VENTA_ITEM)

El sistema:

Resta stock del producto

Calcula subtotal y total

Guardar venta

Consultar o imprimir detalles de la venta


erDiagram


  CLIENTE {
    int id PK
    string nombre
    string email
    string telefono
  }

  PRODUCTO {
    int id PK
    string nombre
    string categoria
    float precio
    int stock
  }

  VENTA {
    int id PK
    int clienteId FK
    string fecha
    float total
  }

  VENTA_ITEM {
    int id PK
    int ventaId FK
    int productoId FK
    int cantidad
    float precioUnitario
  }

  CLIENTE ||--o{ VENTA : "realiza"
  VENTA ||--o{ VENTA_ITEM : "contiene"
  PRODUCTO ||--o{ VENTA_ITEM : "es parte de"

