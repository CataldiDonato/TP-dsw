# 🍽️ RestoFlow - Sistema de Gestión Gastronómica

**Tags:** #dsw #tp #propuesta
**Status:** draft
**Integrantes:** Donato Cataldi, Gaspar Vada, Tomas Curti.

---

## 1. Tema y Alcance (Objetivo)
**RestoFlow** es una aplicación web full-stack orientada a digitalizar y optimizar el flujo de trabajo interno de un establecimiento gastronómico (restaurante, bar o cafetería). 

El sistema permitirá gestionar el ciclo de vida completo de una venta presencial (Punto de Venta y Comandas): desde la apertura de la mesa y la toma del pedido en el salón, pasando por la visualización de preparación en la cocina, hasta el cobro y liberación de la mesa en la caja.

> **Nota de alcance:** El sistema es de uso exclusivamente **interno** (para los empleados del local). No incluye una interfaz pública (e-commerce) para que clientes externos realicen pedidos tipo delivery.

---

## 2. Roles y Niveles de Acceso
El sistema contará con 3 roles principales, cumpliendo con el requisito de múltiples niveles de acceso para la Aprobación Directa:

1. **Administrador / Cajero:** Gestiona el menú (ABM de platos y categorías), visualiza el estado general del salón, histórico de ventas y realiza el cobro de las mesas.
2. **Mozo (Salón):** Encargado de abrir mesas, cargar los pedidos de los clientes y verificar cuándo los platos están listos para ser retirados de la barra.
3. **Cocinero (Cocina):** Visualiza únicamente los pedidos entrantes (KDS - Kitchen Display System) para prepararlos y notificar su finalización.

---

## 3. Requisitos Funcionales y Distribución (3 Integrantes)
Para cumplir con las métricas exigidas por la cátedra para 3 alumnos, el sistema se compone de las siguientes entidades y listados:

### CRUDs Simples (Mínimo 3)
1. **Categorías de Menú** (Ej: Entradas, Principales, Bebidas).
2. **Mesas** (Número, Capacidad).
3. **Métodos de Pago** (Efectivo, Tarjeta, Transferencia).

### CRUDs Dependientes (Mínimo 2)
1. **Platos / Productos:** Dependen de una *Categoría*. Poseen nombre, precio, descripción y disponibilidad.
2. **Comandas / Pedidos:** Dependen de una *Mesa* y del *Usuario* (Mozo) que la abrió. Posee un estado (Abierta, Pagada, Cancelada).

### Listados con Filtros y Detalles (Mínimo 2)
1. **Dashboard de Ventas (Admin):** Listado histórico de comandas cerradas. Filtrable por *Rango de Fechas* y *Método de Pago*. Al hacer clic, se despliega el detalle exacto de los platos consumidos y el mozo que atendió.
2. **Pantalla de Cocina / KDS (Cocinero):** Listado de platos activos. Filtrable por *Estado* (Pendiente / En preparación). Al hacer clic, se ve el detalle (ej. "Sin sal", "Cocción a punto").

---

## 4. Casos de Uso / Epics Interconectados
El núcleo del sistema y su mayor regla de negocio radica en la **máquina de estados** que conecta a los 3 roles principales. La data registrada por un Epic sirve de input obligatorio para el siguiente:

*   **Epic 1: Apertura y Toma de Pedido (Mozo)**
    *   El Mozo selecciona una Mesa en estado *"Libre"* y la cambia a *"Ocupada"*. 
    *   Genera una Comanda y le agrega Platos del menú. 
    *   *Interconexión:* Al enviar el pedido, los platos pasan al estado *"Pendiente"* y aparecen automáticamente en la pantalla del Epic 2.
*   **Epic 2: Preparación y Despacho (Cocina)**
    *   El Cocinero visualiza los platos entrantes del Epic 1. 
    *   A medida que los cocina, los pasa a *"En preparación"* y finalmente presiona *"Listos para servir"*. 
    *   *Interconexión:* Esto dispara una actualización visual en la pantalla del Mozo, indicando que puede retirar la comida, y habilita la comanda para el Epic 3.
*   **Epic 3: Cierre y Facturación (Cajero)**
    *   El cliente pide la cuenta. El Cajero visualiza la mesa activa (creada en Epic 1 y procesada en Epic 2), aplica un Método de Pago y confirma el cobro. 
    *   *Regla de Negocio:* Al cobrar, el sistema cambia la Comanda a *"Pagada"*, suma el monto a la caja diaria y **libera automáticamente la Mesa**, volviendo su estado a *"Libre"* para que un Mozo pueda volver a utilizarla.

---

## 5. Requisitos Técnicos (Stack Propuesto)

*   **Frontend:**
    *   Framework: [Ej: React.js / Angular / Vue.js] - *Agnóstico del Backend.*
    *   Estilos: [Ej: Tailwind CSS / Bootstrap / Material UI] siguiendo metodología Mobile-First.
    *   Comunicación: Fetch API / Axios consumiendo la API REST.
*   **Backend:**
    *   Entorno: Node.js con [Ej: Express / Fastify / NestJS].
    *   Arquitectura: Separación por capas (Routers, Controllers, Services, Repositories).
    *   Base de Datos: [Ej: PostgreSQL / MySQL / MongoDB] (No embebida).
    *   ORM/ODM: [Ej: Prisma / Sequelize / Mongoose] para el mapeo de datos.
    *   Autenticación: JWT (JSON Web Tokens) para proteger rutas según el Rol del usuario.
*   **Gestión y Testing:**
    *   Repositorio: GitHub / GitLab.
    *   Testing Unitario e Integración: [Ej: Jest / Mocha / Cypress para E2E].
    *   Variables de entorno: Gestión mediante archivos `.env`.
