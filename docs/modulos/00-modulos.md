# 12. Módulos del sistema

## 12.1 Módulo de autenticación y usuarios

### Funcionalidades

- Alta administrativa de usuarios, sin registro público.
- Listado, edición, baja lógica y reactivación de cuentas.
- Cambio de contraseña propia.
- Inicio de sesión.
- Autenticación mediante JWT.
- Roles.
- Permisos.
- Diferenciación de acceso según el rol.
- Soporte para varios usuarios trabajando sobre la información del mismo comercio.

### Justificación

Este módulo es necesario porque el sistema contempla colaboración entre varias personas de un mismo comercio. La autenticación permite identificar al usuario y la autorización permite determinar qué operaciones puede realizar.

JWT fue seleccionado porque forma parte del stack definido y permite mantener la API REST sin depender de una sesión tradicional del servidor.

### Estado de implementación

El módulo está implementado en la API y en Settings:

- `POST /api/auth/login`: valida usuario y contraseña y devuelve un token JWT.
- `GET /api/auth/me`: devuelve el usuario autenticado a partir del token.
- `PATCH /api/auth/change-password`: verifica la contraseña actual y actualiza
  el hash de la cuenta autenticada, tanto para administrador como empleado.
- `/api/users`: alta, listado, edición, baja lógica y reactivación, solo admin.
- Middleware de autenticación y de autorización por rol (`admin` / `employee`).
- Contraseñas almacenadas con hash `bcrypt`.
- Usuario administrador por defecto: `admin` / `admin`, configurable mediante
  las variables `ADMIN_USERNAME` y `ADMIN_PASSWORD`.

Los usuarios se persisten en la tabla `users` de PostgreSQL. La API se conecta
con `DATABASE_URL` y `npm run db:setup -w api` crea la base, aplica el esquema y
siembra el administrador.

El alta inicial fue ampliada con persistencia y administración de cuentas. Los
formularios validan antes de enviar, muestran estado de envío y errores; el
backend vuelve a validar y controla el acceso. El cambio de contraseña no
revoca tokens existentes; refresh tokens y recuperación por correo no están
implementados. Los contratos, validaciones y límites de sesión se centralizan
en el [Plan de autenticación](../planificacion/04-plan-autenticacion.md).

---

## 12.2 Módulo de productos

### Funcionalidades

- Alta de productos.
- Consulta de productos.
- Modificación de productos.
- Baja lógica.
- Consulta de stock.
- Definición de stock mínimo.
- Estado activo/inactivo.
- Asociación con una categoría.
- Asociación con múltiples etiquetas.
- Registro de precio de venta.
- Registro de costo.

### Justificación

Los productos constituyen una de las entidades principales del sistema. El módulo centraliza la información necesaria para vender, controlar stock y generar estadísticas.

La baja lógica permite conservar la información histórica sin eliminar físicamente productos que pudieron participar en ventas anteriores.

### Estado de implementación

La primera iteración del backend ya está implementada:

- `GET /api/products`: listado con filtros (`search`, `categoryId`, `tagId`,
  `isActive`, `lowStock`) y paginación.
- `GET /api/products/:id`: consulta de un producto.
- `POST /api/products`: alta de productos (rol `admin`).
- `PATCH /api/products/:id`: modificación parcial (rol `admin`).
- `DELETE /api/products/:id`: baja lógica mediante `is_active` (rol `admin`).
- Validación de categorías y etiquetas contra PostgreSQL.
- Rutas protegidas con JWT; las mutaciones requieren rol `admin`.

Productos, categorías, etiquetas y relaciones `product_tags` se persisten en
PostgreSQL mediante `pg`. Productos y el catálogo de Ventas leen las mismas
tablas: no hay un catálogo paralelo en memoria. El setup solo crea el
administrador, no siembra el catálogo.

El PATCH modifica exclusivamente campos presentes y conserva las etiquetas si
se omite `tagIds`. Crear producto y relaciones o reemplazar etiquetas se realiza
en una transacción; la baja es lógica. Esto no implementa control de versiones
ni evita que una edición envíe un stock desactualizado. El costo se omite de las
respuestas para empleados.

El [Plan de productos](../planificacion/05-plan-productos.md) conserva la primera
iteración; los detalles de SQL y actualización parcial están en
el [Plan de datos reales](../planificacion/08-plan-datos-reales.md).

---

## 12.3 Módulo de ventas

### Funcionalidades

- Crear una venta.
- Seleccionar productos.
- Registrar cantidades.
- Calcular el total.
- Registrar fecha y hora.
- Registrar usuario responsable.
- Registrar medio de pago.
- Mantener el detalle de los productos vendidos.
- Mantener estado de la venta.
- Actualizar el stock.

### Datos principales

Una venta contempla:

- `date`
- `userId`
- `details`
  - `productId`
  - `quantity`
  - `unitPrice`
  - `subtotal`
- `total`
- `paymentMethod`
- `status`

### Justificación

Este módulo es central para el valor agregado de la propuesta. La venta no se almacena solamente como fecha y monto, sino con el detalle de productos.

Esto permite posteriormente:

- Conocer productos más vendidos.
- Calcular facturación.
- Analizar ganancias.
- Actualizar stock.
- Mantener un historial detallado.

El detalle se mantiene embebido dentro de la venta porque los productos que componen una operación se consultan normalmente junto con la venta y forman parte de la misma operación histórica.

---

## 12.4 Módulo de estadísticas

### Funcionalidades

- Cantidad de ventas.
- Facturación.
- Producto más vendido.
- Producto con mayor facturación.
- Producto con mayor ganancia.
- Estadísticas por período.
- Productos con stock bajo.

### Justificación

Las estadísticas representan uno de los principales diferenciadores del proyecto. El objetivo no es solamente registrar información, sino convertir los datos de las operaciones en información útil para la toma de decisiones.

Utilizaremos consultas SQL en PostgreSQL para relacionar la información de las ventas y sus detalles, agrupar los datos por producto o período y calcular los indicadores definidos para el MVP.

El MVP comenzará con indicadores concretos para evitar agregar complejidad innecesaria.

---

## 12.5 Módulo de categorías y etiquetas

### Categorías

Funcionalidades:

- Crear categoría.
- Consultar categorías.
- Modificar categoría.
- Asociar categoría a productos.
- Utilizar categoría como criterio de organización y consulta.

### Etiquetas

Funcionalidades:

- Crear etiqueta.
- Consultar etiquetas.
- Modificar etiqueta.
- Asociar múltiples etiquetas a un producto.
- Utilizar etiquetas como criterios de filtrado.

### Justificación

Las categorías permiten establecer una clasificación principal de los productos, mientras que las etiquetas permiten una clasificación más flexible.

Se utiliza una relación de una categoría por producto y múltiples etiquetas por producto porque un producto puede pertenecer a una categoría principal pero necesitar varios atributos de clasificación.

### Estado de implementación

El CRUD de categorías y etiquetas ya está implementado en la API y en el
cliente:

- `GET`, `POST`, `PATCH` y `DELETE` sobre `/api/categories` y `/api/tags`.
- Listado de activos por defecto; `includeInactive=true` se respeta solo para
  el rol `admin`.
- Alta, edición, baja lógica y reactivación con `isActive: true`.
- Nombres únicos sin distinguir mayúsculas y permisos de escritura exclusivos
  para `admin`; los empleados solo pueden consultar.
- Secciones **Etiquetas** y **Categorías** en Settings, visibles solo para
  administradores.
- Persistencia en las tablas `categories` y `tags` de PostgreSQL, referenciadas
  por los productos persistidos y sus relaciones `product_tags`.

El setup no inserta categorías ni etiquetas. El catálogo se administra desde
la aplicación.

---

## 12.6 Relación entre módulos

```mermaid
flowchart LR
    AU[Autenticación y usuarios] --> P[Productos]
    AU --> V[Ventas]
    AU --> E[Estadísticas]

    C[Categorías] --> P
    T[Etiquetas] --> P

    P --> V
    V --> E
    P --> E

    V --> S[Actualización de stock]
    S --> P
```

## 12.7 Flujo principal de una venta

```mermaid
flowchart TD
    A[Usuario autenticado] --> B[Seleccionar productos]
    B --> C[Validar productos y cantidades]
    C --> D[Validar stock]
    D --> E[Calcular subtotales y total]
    E --> F[Guardar venta]
    F --> G[Actualizar stock]
    G --> H[Venta registrada]
    H --> I[Datos disponibles para estadísticas]
```

## 12.8 Priorización para el MVP

El orden de implementación recomendado es:

1. Autenticación y usuarios.
2. Productos.
3. Categorías y etiquetas.
4. Ventas.
5. Actualización de stock.
6. Estadísticas.
7. Integración y pruebas.

Esta prioridad coincide con las dependencias del sistema: las ventas necesitan productos y usuarios; las estadísticas necesitan ventas registradas; y el control de stock depende de los productos y las ventas.
