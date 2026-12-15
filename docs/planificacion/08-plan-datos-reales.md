# Plan de eliminación de datos hardcodeados

Este documento describe el reemplazo de los datos de demostración y de los
arreglos mockeados del cliente por información persistida y consultada a la API.

## 1. Alcance

Incluido:

- Migración del repositorio de productos de un arreglo en memoria a PostgreSQL.
- Eliminación de los productos, categorías y etiquetas sembrados por el script
  de preparación de la base de datos.
- Conservación de un único usuario de arranque, configurado por variables de
  entorno (`ADMIN_USERNAME`, `ADMIN_PASSWORD`, `ADMIN_FULLNAME`, `ADMIN_EMAIL`).
- Eliminación de las credenciales de prueba hardcodeadas de la pantalla de
  login.
- Nuevo módulo de estadísticas en la API (`/api/stats`) con agregaciones reales
  sobre ventas, productos y stock.
- Conexión del panel principal y de la pantalla **Estadísticas** a la API, sin
  arreglos mockeados.

Fuera de alcance:

- Persistencia de las preferencias del panel y de la edición del perfil, que
  siguen simuladas.
- Exportación de reportes.

## 2. Persistencia de productos

`product.repository.ts` ahora usa `pg` y replica las columnas de `products` y la
relación `product_tags`. Las operaciones de escritura que tocan ambas tablas se
ejecutan dentro de una transacción. El alta inserta producto y relaciones; si
se reemplazan etiquetas se eliminan las relaciones anteriores y se insertan las
indicadas, no las etiquetas del catálogo. La baja cambia `is_active`, sin borrar
el producto ni sus relaciones.

El contrato de la API no cambia: servicios y controladores siguen trabajando con
los mismos tipos, salvo que las operaciones del repositorio pasan a ser
asíncronas. El conteo de productos activos por categoría también se consulta a
la base de datos.

El listado construye filtros SQL parametrizados y consulta filas y conteo para
conservar `{ products, pagination }`, con `total` y `totalPages`. Los importes
de Productos se convierten a `number`; no debe confundirse con el cálculo de
Ventas en centavos con `bigint`.

El PATCH construye el UPDATE desde un mapa fijo de columnas permitidas y solo
incluye los campos presentes. Omitir `stock` no lo vuelve a escribir; omitir
`tagIds` conserva las relaciones y enviar `[]` las quita. Esto evita sobrescribir
campos omitidos, pero no evita que un cliente envíe un stock desactualizado: no
hay control de versiones ni resolución general de conflictos entre edición y
venta concurrentes.

Productos y `/api/sales/catalog` consultan las mismas tablas PostgreSQL. Los
cambios persisten entre reinicios y las ventas/anulaciones actualizan ese stock,
sin un catálogo paralelo en memoria. El servicio mantiene las reglas existentes
para conservar categorías y etiquetas inactivas ya asignadas; solo las nuevas
asignaciones deben estar activas.

## 3. Datos iniciales

`npm run db:setup -w api` aplica el esquema y crea únicamente el administrador
de arranque. El nombre completo y el correo se toman de `ADMIN_FULLNAME` y
`ADMIN_EMAIL`; si no se definen, se derivan del usuario configurado en
`ADMIN_USERNAME`.

Una base recién preparada queda sin categorías, etiquetas, productos ni ventas.
El flujo habitual es que el administrador cree el catálogo desde la aplicación.

### Carga demostrativa opcional

[`database/carga-inicial.sql`](../../database/carga-inicial.sql) es un procedimiento
SQL independiente del setup y del arranque de la API. Genera 24 productos, con
seis categorías y siete etiquetas previstas, y ventas sintéticas desde dos meses
antes de la ejecución hasta el día actual. Puede reutilizar categorías/etiquetas
compatibles, por lo que no necesariamente agrega seis y siete registros nuevos.
Alterna los cuatro medios de pago y genera ventas completadas y anuladas,
asociadas al primer administrador activo por ID; no crea empleados.

No es una migración, un backup ni un paso obligatorio de instalación. Su uso
requiere decidir y revisar previamente un entorno autorizado y respaldado; no se
propone ejecutarlo directamente sobre la base compartida.

Precondiciones:

- Esquema disponible, incluidos enums, `sale_number_seq` y `sale_products.unit_cost`.
- Un administrador activo existente.
- Permisos para tablas, secuencia y bloqueos.
- Referencias activas de categorías/etiquetas compatibles con las comprobaciones
  del script y secuencia de ventas no atrasada respecto de los números existentes.

El script abre una transacción, fija zona argentina y `lock_timeout` de cinco
segundos, crea un catálogo temporal y bloquea categorías, etiquetas y productos
en modo `SHARE ROW EXCLUSIVE`. Inserta catálogo, cabeceras y detalles con nombre,
precio y costo copiados. Solo descuenta stock de las ventas completadas; las
anuladas se generan con sus datos de anulación y sin descuento neto de stock.

| Condición comprobada | Comportamiento del script |
|---|---|
| Ya coinciden los 24 nombres de productos, sin distinguir mayúsculas | Emite aviso y termina sin agregar registros |
| Coincide solo parte del catálogo | Lanza excepción; no sobrescribe el catálogo |
| No hay administrador activo o la secuencia está atrasada | Lanza excepción si se alcanza esa comprobación |
| No hay exactamente una referencia activa por categoría/etiqueta prevista | Lanza excepción |
| No se recuperan exactamente 24 productos tras insertarlos | Lanza excepción |

La salida por 24 nombres existentes ocurre antes de las comprobaciones
posteriores. No revisa ni repara precios, relaciones o ventas faltantes: es una
protección limitada contra repetición, no un reconciliador. Las restricciones
del esquema pueden hacer fallar la carga, incluido un descuento que produzca
stock negativo. Las fechas dependen de `NOW()`: se versiona el procedimiento,
no un conjunto de resultados idéntico para cualquier fecha.

Aunque no borra registros existentes, inserta datos, modifica stock y mantiene
bloqueos que pueden afectar operaciones. Una reversión puede dejar huecos en
las secuencias. La declaración histórica de visibilidad del catálogo no acredita
una ejecución integral de la versión definitiva, una repetición completa ni una
prueba de rollback forzado. El script no se ejecutó durante esta consolidación.

## 4. Estadísticas

La API expone dos endpoints autenticados, restringidos a `admin`:

- `GET /api/stats/overview`: ventas y facturación del mes, ticket promedio,
  cantidad de productos con stock bajo, listado de reposición, facturación de
  los últimos seis meses y últimas ventas.
- `GET /api/stats?period=month|quarter|year`: totales del período actual,
  variaciones contra el período anterior, ganancia estimada, ventas anuladas,
  facturación mensual y productos más vendidos.

Las consultas solo consideran ventas completadas para la facturación y la
ganancia; las anuladas se informan por separado. La ganancia utiliza
`(unit_price - unit_cost) * quantity` de `sale_products`, no el costo actual de
Productos. Modificar un costo no reescribe las estadísticas de ventas que ya
conservan su snapshot. Para ventas anteriores a `unit_cost`, el esquema rellena
el costo faltante con el disponible al aplicar la actualización; no recupera
el costo real del momento de esas operaciones.

## 5. Verificación

Los pasos siguientes son una guía de verificación separada de esta consolidación:
no se ejecutaron comandos de aplicación ni operaciones de base de datos. Las
pruebas históricas de persistencia, PATCH de nombre sin perder stock/etiquetas y
ciclo de stock al vender/anular no acreditan pruebas actuales de concurrencia.

1. Ejecutar `npm run db:setup -w api` sobre una base vacía y confirmar que solo
   se crea el usuario administrador.
2. Iniciar sesión como administrador, crear una categoría, una etiqueta y un
   producto, y verificar que el producto persiste al reiniciar la API.
3. Registrar una venta, comprobar la actualización del stock y anularla para
   confirmar la devolución de unidades.
4. Abrir `/dashboard` y `/dashboard/stats` y verificar que los indicadores,
   gráficos y tablas reflejan las operaciones registradas.
5. Ejecutar `pnpm lint -w client` y los builds de ambos workspaces.
