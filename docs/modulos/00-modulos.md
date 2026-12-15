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
iteración; los detalles de SQL, actualización parcial y carga opcional están en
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
- Consultar historial y detalle en un modal.
- Anular ventas con motivo y restitución de stock, solo para administrador.

### Datos principales

La cabecera se guarda en `sales` y los renglones en `sale_products`. La respuesta
de creación contiene `id`, `number`, `userId`, `paymentMethod`, `total`, `status`,
`createdAt` e `items`. Cada ítem contiene `productId`, `productName`, `quantity`,
`unitPrice` y `subtotal`. Los importes se devuelven como cadenas decimales.

El detalle consultado añade `cancelledAt`, `cancelledBy` y `cancellationReason`,
nulos mientras no haya anulación. El listado incluye esos campos y `userName`,
pero no los ítems. Las fechas se serializan en ISO 8601 y la venta nace en estado
`completed`.

### Justificación

Este módulo es central para el valor agregado de la propuesta. La venta no se almacena solamente como fecha y monto, sino con el detalle de productos.

Esto permite posteriormente:

- Conocer productos más vendidos.
- Calcular facturación.
- Analizar ganancias.
- Actualizar stock.
- Mantener un historial detallado.

El detalle no está embebido en la base: es una relación SQL, aunque la API lo
devuelve dentro de `items`. Cada renglón conserva nombre, precio y costo del
producto al vender (`product_name`, `unit_price`, `unit_cost`), sin depender de
sus valores actuales. El costo histórico se utiliza para estadísticas y no se
expone en los ítems de la respuesta de Ventas. Para ventas anteriores a esa
columna, el esquema completa costos faltantes con el costo disponible al aplicar
la actualización, no con un costo histórico recuperado.

### Endpoints y contratos vigentes

Todas las rutas requieren autenticación con rol `admin` o `employee`; la
anulación requiere `admin`.

| Método y ruta | Entrada | Respuesta exitosa |
|---|---|---|
| `GET /api/sales/catalog` | `page`, `limit`, `search` opcionales | `{ products, pagination }` |
| `GET /api/sales` | Paginación, filtros y ordenamiento | `{ sales, pagination, summary }` |
| `GET /api/sales/:id` | ID positivo | `{ sale }` con `items` y datos de anulación |
| `POST /api/sales` | `paymentMethod`, `items` | `201`, `{ sale }` con la venta creada |
| `PATCH /api/sales/:id/cancel` | ID positivo y `{ reason: string }` | `{ sale }` con `id`, `status`, `cancelledAt`, `cancelledBy`, `cancellationReason` |

El cuerpo de creación solo envía identificadores y cantidades, no precios:

```json
{
  "paymentMethod": "cash",
  "items": [{ "productId": 1, "quantity": 2 }]
}
```

Es un ejemplo de estructura, no una operación ejecutada. Los pagos admitidos
son `cash`, `transfer`, `card` y `other`. Debe haber al menos un ítem, con ID y
cantidad enteros positivos. El motivo de anulación se recorta, es obligatorio y
admite hasta 500 caracteres.

Catálogo e historial usan `{ page, limit, hasNextPage }`, sin total de páginas:
la API consulta un registro adicional. Los valores por defecto son página 1 y
límite 20, máximo 100; el cliente solicita 10. El catálogo devuelve productos
activos con `id`, `name`, `price` y `stock`; la búsqueda parcial por nombre no
distingue mayúsculas y admite hasta 150 caracteres. Puede incluir stock cero,
pero la interfaz impide agregar unidades sin disponibilidad.

El administrador puede consultar todas las ventas; el empleado solo las propias.
La identidad se obtiene del JWT, no del cuerpo. Consultar una venta ajena como
empleado devuelve `404 SALE_NOT_FOUND`. Los filtros de usuario, fechas, estado,
ordenamiento y el contrato de `summary` se detallan en el
[Plan de ordenamiento y filtros](../planificacion/09-plan-ordenamiento-y-filtros.md),
sin duplicarlos aquí.

### Registro, transacciones y stock

La pantalla de alta se incorporó inicialmente sin confirmación de ventas.
Actualmente `/dashboard/sales/new` consulta el catálogo real y registra mediante
la API. El controlador valida entrada y llama directamente a
`saleRepository`: no existe un servicio de Ventas separado. Es una excepción
actual a la [arquitectura prevista](../arquitectura/01-arquitectura-general.md),
no una nueva decisión de organización para otros módulos.

1. Se agrupan productos repetidos y se ordenan sus IDs.
2. `withTransaction` obtiene una conexión del pool y abre `BEGIN`.
3. Se consultan los productos con `ORDER BY id FOR UPDATE`.
4. Se comprueba que existan, estén activos y tengan stock suficiente.
5. Se toman precio y costo del servidor. El backend calcula subtotales y total
   con `bigint` en centavos y rechaza totales mayores a `99.999.999,99`.
6. Se inserta la cabecera con un número de `sale_number_seq`, se guardan los
   snapshots del detalle y se descuenta el stock.
7. Se confirma con `COMMIT`; ante error se intenta `ROLLBACK`. Si el rollback
   falla, la conexión se descarta al liberarse.

La secuencia puede dejar huecos si una transacción consume un número y luego
se revierte. Los bloqueos coordinan las escrituras de este flujo; no acreditan
pruebas de concurrencia ni resuelven todos los escenarios de edición simultánea
de productos. No hay control de versiones para el stock editado desde Productos.

### Anulación

Dentro de una transacción se bloquea la venta con `FOR UPDATE`, se comprueba su
existencia y se rechaza si ya está anulada. Luego se bloquean sus productos en
orden por ID, se restituyen las cantidades y se guarda estado `cancelled`, fecha,
responsable y motivo. Se conservan cabecera y detalle. El bloqueo y la comprobación
del estado evitan restituir dos veces por una segunda anulación del mismo flujo.

| Situación | Estado y código |
|---|---|
| Entrada inválida | `400 VALIDATION_ERROR` |
| Producto inexistente | `404 PRODUCT_NOT_FOUND` |
| Producto inactivo | `409 PRODUCT_INACTIVE` |
| Stock insuficiente | `409 INSUFFICIENT_STOCK` |
| Total fuera de rango | `400 SALE_TOTAL_OUT_OF_RANGE` |
| Venta inexistente o detalle ajeno para empleado | `404 SALE_NOT_FOUND` |
| Venta ya anulada | `409 SALE_ALREADY_CANCELLED` |
| Sesión inválida / rol no permitido | `401 UNAUTHORIZED` / `403 FORBIDDEN` |

Los errores mantienen `{ error: { code, message } }`. El cliente muestra el
error y permite reintentar las consultas. Bloquea reenvíos de registro y anulación
mediante estado y referencias de React; esto no implementa idempotencia del
endpoint ante reintentos de red u otros clientes.

### Historial, modal y estados de consulta

El historial conserva filtros, orden y página en la URL. El detalle utiliza
`Modal` con variante `wide` (hasta 800 px; el ancho predeterminado sigue en
520 px), desplazamiento interno y nombres de productos con varias líneas.
Administrador y empleado comparten la presentación respetando la visibilidad
de ventas; solo admin dispone de anulación de completadas.

Al cerrar se limpia selección, formulario y error de anulación. Se permite
cerrar mientras se consulta el detalle, pero no durante una anulación. El modal
reutiliza los mecanismos de foco, Escape, cierre por fondo y restauración del
scroll del componente compartido. La confirmación de anulación permanece dentro
del detalle, sin otro diálogo superpuesto.

Historial y detalle mantienen consultas independientes, `AbortController` y
claves para no usar respuestas de otra consulta vigente. Al anular se recargan
ambos. Si falla el registro, se solicita un refresco del catálogo; al completarlo
se vuelve al historial.

- **Carga del historial:** filtros y encabezados siguen visibles; el spinner se
  muestra en una fila del cuerpo de la tabla con `colSpan={7}`.
- **Carga del detalle:** el modal muestra spinner, “Cargando detalle” y
  “Consultando la venta.”.
- **Error:** historial y detalle tienen mensaje y reintento propios.
- **Sin datos:** el historial distingue ausencia general de ventas de filtros
  sin resultados y permite limpiar estos últimos.

Los indicadores usan `aria-busy`, `role="status"`, `aria-live="polite"` y spinner
decorativo oculto con `aria-hidden`. Son atributos implementados, no una
certificación de accesibilidad. Las observaciones históricas sobre foco al
reintentar, anuncio del spinner y datos conservados al reabrir requieren
verificación; no se declaran corregidas ni reproducidas en esta consolidación.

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

### Estados de consulta de Resumen y Estadísticas

Ambas pantallas consumen agregados reales de la API. Resumen muestra spinner y
“Cargando resumen...” mientras no hay respuesta vigente. Estadísticas muestra
“Cargando estadísticas...” al iniciar y al cambiar entre mes, trimestre y año;
el selector de período permanece visible. Los errores ofrecen reintento y las
respuestas sin ventas muestran mensajes específicos en gráficos y listados.

Se distinguen carga, error y ausencia de datos con claves de solicitud y
cancelación de consultas. Se reutiliza el patrón visual de Productos, sin crear
un componente de spinner compartido. Los atributos de anuncio no sustituyen
pruebas con tecnologías de asistencia. Las comprobaciones visuales, lint y build
históricamente registradas no son pruebas ejecutadas sobre el estado actual.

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
la aplicación; existe una carga demostrativa opcional e independiente, explicada
en el [Plan de datos reales](../planificacion/08-plan-datos-reales.md).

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

La prioridad siguiente corresponde al orden propuesto originalmente, no a una
lista de módulos todavía pendientes. Los mecanismos descritos arriba se
contrastaron con el código; no se ejecutaron pruebas funcionales, builds ni
operaciones de base de datos durante esta consolidación documental.

El orden de implementación recomendado es:

1. Autenticación y usuarios.
2. Productos.
3. Categorías y etiquetas.
4. Ventas.
5. Actualización de stock.
6. Estadísticas.
7. Integración y pruebas.

Esta prioridad coincide con las dependencias del sistema: las ventas necesitan productos y usuarios; las estadísticas necesitan ventas registradas; y el control de stock depende de los productos y las ventas.
