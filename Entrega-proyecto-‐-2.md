# Indice
[text](url)
[text](url)

# Vista de contexto
<img width="820" height="382" alt="image" src="https://github.com/user-attachments/assets/78dd33b3-5e98-4b9c-bce6-c16ae6311ef9" />

  Cliente[Cliente] -->|Usa UI/API| Sistema[CRM-Ventas/Inventario]
  Vendedor[Vendedor] -->|Usa UI/API| Sistema
  Administrador[Administrador] -->|Usa UI/API| Sistema
  SistemaFacturacion[Sistema de Facturación Externo] -->|API| Sistema
  Sistema -->|Accede| BaseDatos[(Base de Datos)]



# 1.2 Vista Funcional (Casos de Uso)  


 Actor
    A1[Cliente]
    A2[Vendedor]
    A3[Administrador]
  end
  A2 --> UC1[Registrar venta]
  A2 --> UC2[Consultar inventario]
  A3 --> UC3[Gestionar clientes]
  A3 --> UC4[Gestionar productos]
  A3 --> UC5[Consultar reportes]
  A2 --> UC6[Generar factura]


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


