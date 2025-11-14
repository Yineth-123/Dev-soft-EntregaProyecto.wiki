[Indice](https://github.com/Yineth-123/Dev-soft-EntregaProyecto/wiki/Entrega-proyecto-%E2%80%90-2)

Vista de información – Sistema de Gestión de Ventas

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





# Modelo ER


  CLIENTE {
    
    id PK int

    nombre string

    email string

    telefono string
  }

  PRODUCTO {

     id int PK

     nombre  string 

     categoria  string 

     precio  float 

     stock int
  }

  VENTA {

     id int PK

     clienteId int FK
 
     fecha  string 

     total  float 
  }

  VENTA_ITEM {

      id int PK 

      ventaId int FK

      productoId int FK

      cantidad int 

      precioUnitario float 
  }

  CLIENTE ||--o{ VENTA : "realiza"


  VENTA ||--o{ VENTA_ITEM : "contiene"


  PRODUCTO ||--o{ VENTA_ITEM : "es parte de"

