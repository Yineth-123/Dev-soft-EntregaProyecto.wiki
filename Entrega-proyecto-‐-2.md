# Indice
* [Vista de contexto](https://github.com/Yineth-123/Dev-soft-EntregaProyecto/wiki/Vista-de-contexto)
* [Vista funcional](https://github.com/Yineth-123/Dev-soft-EntregaProyecto/wiki/Vista-funcional)
* [Vista de información](https://github.com/Yineth-123/Dev-soft-EntregaProyecto/wiki/Vista-de-informaci%C3%B3n)
* [Vista de despliegue](https://github.com/Yineth-123/Dev-soft-EntregaProyecto/wiki/Vista-de-despliegue)





### 1.3 Vista de Información (ERD)  
```markdown
## Vista de Información (Modelo ERD)  
```mermaid
erDiagram
  CLIENTE {
    INTEGER id PK
    TEXT nombre
    TEXT email
    TEXT telefono
  }
  PRODUCTO {
    INTEGER id PK
    TEXT nombre
    TEXT categoria
    REAL precio
    INTEGER stock
  }
  VENTA {
    INTEGER id PK
    INTEGER clienteId FK
    TEXT fecha
    REAL total
  }
  VENTA_ITEM {
    INTEGER id PK
    INTEGER ventaId FK
    INTEGER productoId FK
    INTEGER cantidad
    REAL precioUnitario
  }
  CLIENTE ||--o{ VENTA : realiza
  VENTA ||--o{ VENTA_ITEM : contiene
  PRODUCTO ||--o{ VENTA_ITEM : es


### 1.4 Vista de Despliegue  
```markdown
## Vista de Despliegue  
```mermaid
graph LR
  User[Cliente/Vendedor/Administrador] -->|HTTP| AppServer[Servidor Node.js (API)]
  AppServer -->|SQLite| DB[(Base de Datos SQLite)]
  AppServer -->|HTTP| Facturacion[API Externa Facturación]
  AppServer -->|SMTP| Email[Servidor SMTP Opcional]


