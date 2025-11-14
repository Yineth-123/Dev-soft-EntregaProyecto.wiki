[Indice](https://github.com/Yineth-123/Dev-soft-EntregaProyecto/wiki/Entrega-proyecto-%E2%80%90-2)

### 1.4 Vista de Despliegue  
```markdown
## Vista de Despliegue  
```mermaid
graph LR
  User[Cliente/Vendedor/Administrador] -->|HTTP| AppServer[Servidor Node.js (API)]
  AppServer -->|SQLite| DB[(Base de Datos SQLite)]
  AppServer -->|HTTP| Facturacion[API Externa Facturación]
  AppServer -->|SMTP| Email[Servidor SMTP Opcional]


graph TD

  %% --- USUARIOS ---
  subgraph USUARIOS["Dispositivos de Usuario"]
    U1[Navegador Web<br>Administrador]
    U2[Navegador Web<br>Vendedor]
    U3[Postman / Insomnia]
  end

  %% --- SERVIDOR BACKEND ---
  subgraph BACKEND["Servidor Backend - Node.js + Express"]
    C1[Controladores<br>(Controllers)]
    C2[Servicios<br>(Business Logic)]
    C3[Repositorios<br>(Data Access)]
    C4[Modelos<br>(Entities)]
    C5[Middleware<br>Auth / Logs / Validación]
  end

  %% --- BASE DE DATOS ---
  subgraph BD["Base de Datos<br>SQLite o JSON"]
    DB[(Archivo .db / .json)]
  end

  %% --- INTERACCIONES ---
  U1 -->|HTTP/HTTPS| C1
  U2 -->|HTTP/HTTPS| C1
  U3 -->|HTTP| C1

  C1 --> C2
  C2 --> C3
  C3 -->|Consultas SQL / Lectura| DB
