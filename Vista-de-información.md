[Indice](https://github.com/Yineth-123/Dev-soft-EntregaProyecto/wiki/Entrega-proyecto-%E2%80%90-2)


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

