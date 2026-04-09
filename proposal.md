# Propuesta TP DSW

## Grupo
### Integrantes

* 54310 - Cataldi, Donato
* 54152 - Vada, Gaspar Ignacio
* 55264 - Curti, Tomas Andres
* 55220 - Acosta, Ismael Fabricio

### Repositorios
* https://github.com/CataldiDonato/TP-dsw

## Tema
### Descripción
RestoFlow es una plataforma full-stack para la gestión interna de establecimientos gastronómicos que digitaliza el ciclo completo del salón, conectando en tiempo real a mozos, cocina y caja para optimizar el servicio y el control de ventas.

### Modelo
```mermaid
classDiagram
    class Usuario {
        +id: int
        +nombre: string
        +rol: enum
    }
    class Mesa {
        +id: int
        +numero: int
        +capacidad: int
        +estado: enum
        +reserva()
    }
    class Sector {
        +id: int
        +nombre: string
    }
    class Categoria {
        +id: int
        +nombre: string
    }
    class Plato {
        +id: int
        +nombre: string
        +precio: decimal
        +descripcion: string
    }
    class Comanda {
        +id: int
        +fecha: datetime
        +estado: enum
        +total: decimal
    }
    class DetalleComanda {
        +id: int
        +cantidad: int
        +precioUnitario: decimal
        +subtotal: decimal
    }
    class Reserva {
        +id: int
        +fecha: datetime
        +nombreCliente: string
        +estado: enum
    }
    class MetodoPago {
        +id: int
        +nombre: string
    }

    Usuario "1" -- "*" Comanda : atiende
    Mesa "*" -- "1" Sector : pertenece
    Plato "*" -- "1" Categoria : pertenece
    Comanda "1" -- "*" DetalleComanda : contiene
    DetalleComanda "*" -- "1" Plato : referencia
    Comanda "*" -- "1" Mesa : asignada
    Reserva "*" -- "1" Mesa : reserva
    Comanda "*" -- "1" MetodoPago : pagada con
```

## Alcance Funcional 

### Alcance Mínimo

|Req|Detalle|
|:-|:-|
|CRUD simple|1. CRUD Categoría de Menú<br>2. CRUD Mesa<br>3. CRUD Método de Pago<br>4. CRUD Sector de Salón|
|CRUD dependiente|1. CRUD Plato {depende de} Categoria<br>2. CRUD Reserva {depende de} Mesa<br>3. CRUD Comanda {depende de} Mesa y Usuario|
|Listado<br>+<br>detalle| 1. Listado de ventas filtrado por rango de fecha y método de pago => detalle de la comanda y platos consumidos.<br> 2. Pantalla de Cocina (KDS) filtrada por estado (pendiente/en proceso) => detalle de notas del pedido.<br> 3. Listado de mesas por sector filtrado por disponibilidad => detalle del estado y comanda activa.<br> 4. Ranking de platos más pedidos filtrado por categoría y periodo temporal.<br> 5. Reporte de ocupación de salón por franja horaria.|
|CUU/Epic|1. Apertura de mesa y carga de pedido inicial por el mozo.<br>2. Gestión de reserva de mesa y asignación de disponibilidad.<br>3. Ciclo completo de cocina: recepción, preparación y notificación de platos listos.<br>4. Cierre de mesa, facturación y liberación automática de disponibilidad.<br>5. Gestión avanzada de usuarios con permisos específicos por rol (Admin, Mozo, Cocinero).<br>6. División de cuentas entre múltiples comensales.<br>7. Gestión de stock de insumos críticos con alertas de faltante.|
|Otros|1. Notificaciones push al mozo cuando un plato está listo.|
