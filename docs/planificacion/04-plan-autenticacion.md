# Plan de implementación: autenticación y autorización

Este documento describe el plan para incorporar el módulo de autenticación y
autorización (RF-02, RF-03, RF-04 y RF-15) al MVP, junto con el panel inicial
del frontend.

El plan conserva los pasos de la primera iteración. El estado vigente incorpora
además el alta administrativa, la gestión de usuarios y el cambio de contraseña
descritos aquí; las secciones inicialmente mockeadas ya consumen la API, salvo
las funciones de perfil editable y notificaciones de Settings que siguen simuladas.

## 1. Alcance

- Login con usuario y contraseña contra la API.
- Emisión y validación de tokens JWT.
- Autorización por rol (`admin` / `employee`).
- Usuario administrador por defecto: **usuario `admin` / contraseña `admin`**.
- Pantalla de login en la raíz de la web (`/`).
- Panel protegido (`/dashboard`), inicialmente con secciones mockeadas:
  - Products
  - Ventas
  - Estadísticas
  - Settings
- Notificaciones de login con una librería de toasts: credenciales
  incorrectas, servidor no disponible, campos vacíos, sesión expirada, éxito.

## 2. Decisiones técnicas

### Persistencia en PostgreSQL

Los usuarios se persisten en PostgreSQL mediante la dependencia `pg`. La
conexión se configura con `DATABASE_URL` y el pool vive en
`apps/api/src/config/database.ts`. `npm run db:setup -w api` crea la base si no
existe, aplica `database/crear-base-datos.sql` y siembra el usuario `admin`.

La primera implementación del alta utilizaba un repositorio en memoria. Luego
se incorporaron la persistencia de usuarios en PostgreSQL y la administración
ampliada de cuentas. Actualmente también productos, categorías y etiquetas se
persisten en PostgreSQL; la memoria corresponde a etapas anteriores. El módulo
de usuarios mantiene rutas, controladores, servicios, validadores y repositorio.

### Contraseñas

La contraseña se guarda como hash con `bcryptjs` (nunca en texto plano). La
contraseña por defecto se puede sobrescribir con las variables
`ADMIN_USERNAME` y `ADMIN_PASSWORD`.

### JWT

- Firma con `HS256` usando `JWT_SECRET`.
- Expiración configurable con `JWT_EXPIRES_IN` (por defecto `8h`).
- El token incluye `sub`, `username` y `role`.
- El frontend lo persiste en `localStorage` y lo envía como
  `Authorization: Bearer <token>`.
- `GET /api/auth/me` valida el token al recargar la aplicación.

### Toasts

Se utiliza `react-toastify`. Se reemplazó `react-hot-toast` porque no ofrecía
botón de cierre ni descarte por arrastre: con `react-toastify` cada notificación
se puede cerrar con una X y descartar deslizándola hacia el costado, tanto con
mouse como con touch. Además, las notificaciones se muestran abajo a la derecha
(`position="bottom-right"`), donde no tapan la barra superior ni el contenido
principal. Los mensajes se centralizan en un helper (`notify`) para mantener
consistencia entre pantallas; el helper también cubre el flujo de carga que se
transforma en éxito o error.

## 3. Backend (`apps/api`)

Estructura a incorporar:

```text
src/
├── config/env.ts
├── controllers/auth.controller.ts
├── errors/app-error.ts
├── middlewares/auth.middleware.ts
├── middlewares/error.middleware.ts
├── repositories/user.repository.ts
├── routes/auth.routes.ts
├── services/auth.service.ts
├── types/auth.types.ts
└── types/express.d.ts
```

Endpoints:

| Método | Ruta             | Acceso        | Descripción                          |
| ------ | ---------------- | ------------- | ------------------------------------ |
| POST   | `/api/auth/login`| Público       | Valida credenciales y devuelve JWT   |
| GET    | `/api/auth/me`   | Autenticado   | Devuelve el usuario del token        |
| PATCH  | `/api/auth/change-password` | Autenticado | Cambia la contraseña propia |

Respuestas:

```json
// POST /api/auth/login
{
  "token": "<jwt>",
  "user": {
    "id": 1,
    "fullname": "Administrador",
    "username": "admin",
    "email": "admin@ejemplo.com",
    "role": "admin",
    "isActive": true
  }
}
```

```json
// Error
{ "error": { "code": "INVALID_CREDENTIALS", "message": "Usuario o contraseña incorrectos." } }
```

Reglas:

- Usuario o contraseña incorrectos → `401 INVALID_CREDENTIALS` (mismo mensaje
  para ambos casos, para no filtrar qué dato falló).
- Usuario deshabilitado → `403 USER_INACTIVE`.
- Campos faltantes → `400 VALIDATION_ERROR`.
- Token ausente, inválido o expirado → `401 UNAUTHORIZED`.
- Rol sin permisos → `403 FORBIDDEN`.

### Alta administrativa y gestión de usuarios

No existe registro público: todas las rutas de `/api/users` requieren JWT y rol
`admin`. El alta inicial fue ampliada posteriormente con listado, edición, baja
lógica y reactivación; estas operaciones utilizan la misma tabla `users`.

| Método y ruta | Contrato vigente |
|---|---|
| `POST /api/users` | Cuerpo con `fullname`, `username`, `email`, `password`, `role`; responde `201` con `{ user }` |
| `GET /api/users` | Responde `{ users }`; `includeInactive=true` incluye cuentas desactivadas |
| `PATCH /api/users/:id` | Actualiza campos presentes de `fullname`, `email`, `role`, `isActive`; responde `{ user }` |
| `DELETE /api/users/:id` | Baja lógica; responde `{ user }` sin eliminar la cuenta |

En el alta, los cinco campos son obligatorios:

| Campo | Validación de la API |
|---|---|
| `fullname` | Texto recortado, no vacío, hasta 100 caracteres |
| `username` | Texto recortado, no vacío, hasta 100 caracteres; normalizado a minúsculas |
| `email` | Texto recortado, formato de correo, hasta 150 caracteres; normalizado a minúsculas |
| `password` | String con longitud entre 8 y 72; no se recorta |
| `role` | `admin` o `employee` |

El servicio consulta duplicados de usuario y correo sin distinguir mayúsculas,
genera un hash con `bcryptjs` y factor 10 e inserta una cuenta activa mediante
SQL parametrizado. También traduce las violaciones de las restricciones de
unicidad del esquema. La respuesta pública contiene `id`, `fullname`, `username`,
`email`, `role` e `isActive`, nunca contraseña ni hash.

El usuario no se puede renombrar mediante PATCH. `isActive: true` reactiva una
cuenta; un administrador no puede darse de baja, desactivarse ni quitarse su
propio rol de administrador.

| Situación | Estado y código |
|---|---|
| Campos inválidos o PATCH sin campos conocidos | `400 VALIDATION_ERROR` |
| Usuario duplicado | `409 USERNAME_ALREADY_EXISTS` |
| Correo duplicado | `409 EMAIL_ALREADY_EXISTS` |
| Cuenta no encontrada | `404 USER_NOT_FOUND` |
| Baja, desactivación o pérdida del rol propio | `400 CANNOT_MODIFY_SELF` |

La validación y normalización de la aplicación no equivalen a una garantía
general de unicidad sin distinguir mayúsculas para escrituras externas: el SQL
define restricciones `UNIQUE` sobre las columnas.

### Cambio de contraseña propia

`PATCH /api/auth/change-password` admite administrador y empleado autenticados.
El cuerpo es `{ currentPassword: string, newPassword: string }`. La confirmación
solo existe en el formulario y no se envía a la API. Responde `200` con:

```json
{ "message": "La contraseña se actualizó correctamente." }
```

El ID se toma de la sesión, no del cuerpo. El servicio consulta una cuenta
activa, verifica la contraseña actual con bcrypt y rechaza una nueva contraseña
equivalente a la almacenada. La actual debe ser un string no vacío; la nueva
debe tener una longitud de cadena de al menos 8 y no superar **72 bytes UTF-8**.
La API mide bytes con `Buffer.byteLength` y el formulario con `TextEncoder`.
Esto difiere del límite por longitud de cadena utilizado en el alta.

Se genera un nuevo hash con factor 10 y se actualiza la columna `password` por
ID, restringiendo la escritura a una cuenta activa. No se devuelve el hash.

| Situación | Estado y código |
|---|---|
| Campos inválidos o nueva contraseña equivalente a la anterior | `400 VALIDATION_ERROR` |
| Contraseña actual incorrecta | `400 INVALID_CURRENT_PASSWORD` |
| Cuenta inexistente o inactiva al consultar | `401 UNAUTHORIZED` |
| Ninguna cuenta activa afectada por la actualización | `404 USER_NOT_FOUND` |

En ambos flujos se mantiene la envoltura `{ error: { code, message } }` y los
errores de autenticación/autorización ya descritos.

## 4. Frontend (`apps/client`)

Estructura a incorporar:

```text
src/
├── components/ProtectedRoute.tsx
├── context/auth-context.ts
├── context/AuthProvider.tsx
├── hooks/useAuth.ts
├── layouts/DashboardLayout.tsx
├── pages/LoginPage.tsx
├── pages/dashboard/OverviewPage.tsx
├── pages/dashboard/ProductsPage.tsx
├── pages/dashboard/SalesPage.tsx
├── pages/dashboard/StatsPage.tsx
├── pages/dashboard/SettingsPage.tsx
├── services/api-client.ts
├── services/auth.service.ts
├── styles/global.css
└── types/auth.types.ts
```

Rutas:

| Ruta                    | Pantalla                         | Protección   |
| ----------------------- | -------------------------------- | ------------ |
| `/`                     | Login                            | Solo invitado|
| `/dashboard`            | Resumen para admin; inicio de empleado | Autenticado |
| `/dashboard/products`   | Productos conectados a la API    | Autenticado (ABM solo admin) |
| `/dashboard/sales`      | Historial, detalle modal y registro | Autenticado (cada empleado ve solo las suyas) |
| `/dashboard/stats`      | Estadísticas de la API           | Admin        |
| `/dashboard/settings`   | Gestión administrativa y cuenta propia | Autenticado |

Comportamiento:

- La raíz `/` muestra el login. Si ya hay sesión válida, redirige al panel.
- Al iniciar sesión correctamente se navega a `/dashboard`.
- Si la API no responde, el toast indica que el servidor no está disponible.
- Al recargar, el contexto valida el token con `/api/auth/me`; si expiró, se
  limpia la sesión y se notifica.
- El panel muestra los datos del usuario y permite cerrar sesión.
- Settings → Administración utiliza `UserManager` y `CreateUserForm`: valida
  campos antes del envío, muestra errores y estado de creación, y actualiza el
  listado al completar el alta. Los empleados no ven la gestión de cuentas;
  la autorización efectiva también se aplica en la API.
- Desde Settings se abre `ChangePasswordForm` en un modal para ambos roles.
  Verifica confirmación y límites, bloquea reenvíos durante la solicitud,
  informa errores y limpia el formulario al completar el cambio. Para el
  empleado se presenta junto al perfil de lectura; para el administrador, en
  Preferencias. La edición del perfil y las notificaciones siguen simuladas;
  el tema visual se guarda localmente en el navegador.

Configuración de desarrollo:

- Proxy de Vite de `/api` hacia `http://localhost:3000` para evitar CORS.
- Variable opcional `VITE_API_URL` para apuntar a otro backend.

## 5. Seguridad y alcance

- El usuario `admin`/`admin` es un valor por defecto de desarrollo; debe
  cambiarse por variables de entorno en producción.
- `JWT_SECRET` también debe definirse por entorno; el valor por defecto es
  solo para desarrollo.
- La primera iteración no incluía alta de cuentas; actualmente existe el alta
  administrativa, no un registro anónimo. No hay refresh tokens ni recuperación
  de contraseña por correo.
- Cambiar la contraseña no revoca los JWT ya emitidos ni cierra todas las
  sesiones. El middleware valida el token y utiliza su rol sin consultar la
  cuenta en cada solicitud; desactivar una cuenta o cambiar su rol tampoco
  invalida inmediatamente esos tokens. `/api/auth/me` y el cambio de contraseña
  sí consultan que la cuenta siga activa.

## 6. Pasos y commits

1. `docs: add authentication implementation plan`
2. `chore(api): add JWT dependencies and environment config`
3. `feat(api): add JWT auth module with seeded admin user`
4. `chore(client): add router and toast dependencies with API proxy`
5. `feat(client): add auth context and login page with toast feedback`
6. `feat(client): add dashboard layout with mocked sections`
7. `docs: document authentication module and update repo guidance`

Cada commit debe dejar el repositorio compilando (`tsc` en la API, `lint` y
`build` en el cliente) y contar con un mensaje que describa una única tarea.

## 7. Verificación

La lista siguiente corresponde a la verificación prevista en el plan original,
no a pruebas ejecutadas durante esta consolidación documental. Las pruebas
históricas declaradas para alta y cambio de contraseña no certifican el estado
actual ni la revocación de sesiones.

- `npx tsc --noEmit -p apps/api/tsconfig.json`
- `npm run lint -w client`
- `npm run build -w client`
- Prueba manual:
  1. API apagada → toast de servidor no disponible.
  2. Credenciales incorrectas → toast de credenciales inválidas.
  3. `admin` / `admin` → redirección al dashboard.
  4. Recargar → la sesión se mantiene.
  5. Cerrar sesión → vuelve al login.

## 8. Trabajo futuro

La persistencia de productos, categorías y etiquetas y la administración de
usuarios ya fueron incorporadas por el equipo. Permanecen fuera de la
implementación actual:

- Refresh tokens o sesiones con expiración deslizante.
- Rate limiting en el endpoint de login.

## 9. Matriz de permisos por rol

| Permiso                                              | Empleado | Admin |
| ---------------------------------------------------- | :------: | :---: |
| Registrar venta                                      |    ✓     |   ✓   |
| Consultar stock y precio                             |    ✓     |   ✓   |
| Ver costo y margen                                   |    ✗     |   ✓   |
| Ver sus propias ventas                               |    ✓     |   ✓   |
| Ver todas las ventas o anularlas                     |    ✗     |   ✓   |
| Estadísticas y facturación                           |    ✗     |   ✓   |
| ABM de productos, categorías, etiquetas y usuarios   |    ✗     |   ✓   |
| Cambiar su contraseña                                |    ✓     |   ✓   |

Implementación:

- Productos: `list` y `getById` reciben el rol y omiten la propiedad `cost`
  cuando el usuario no es `admin` (`forRole` en el service). Las respuestas de
  empleados no incluyen `cost` en absoluto.
- Ventas: el repositorio filtra por `user_id` cuando el solicitante es
  `employee`. Pedir una venta ajena responde `404 SALE_NOT_FOUND` (no `403`)
  para no revelar que existe. La anulación sigue siendo exclusiva de `admin`.
- Estadísticas: `/api/stats` y `/api/stats/overview` usan `authorize("admin")`.
- Cliente: `RoleHome` muestra `EmployeeHomePage` a los empleados en `/dashboard`;
  `/dashboard/stats` queda envuelto en `AdminOnly` con un
  mensaje específico; el menú oculta Resumen y Estadísticas para empleados
  (`adminOnly` en `NAV_ITEMS`); el detalle de producto no muestra las tarjetas
  de costo y margen cuando `cost` no viene en la respuesta.
