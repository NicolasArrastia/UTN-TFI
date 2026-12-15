# AGENTS.md

## Project state

- UTN final project: Spanish-language commercial management system (products, sales, stock, stats).
- npm workspaces monorepo: `apps/api` (Express 5 + TS) and `apps/client` (React 19 + Vite 8). The client is styled with Tailwind CSS v4 through `@tailwindcss/vite`; `apps/client/src/styles/global.css` declares the `@theme` design tokens (including the `accent` scale), the per-theme overrides, the base layer and the login hero background, while components use utility classes.
- Themes: `indigo` (default), `emerald` and `gray` are managed by `ThemeProvider`/`useTheme`, persisted in `localStorage` under `utn-tfi-theme`; the accent tokens live in `apps/client/src/styles/global.css` and each theme swaps its favicon (`apps/client/public/favicon-<theme>.svg`).
- Auth, products, tags/categories, sales and statistics are implemented in the API (JWT login, `/api/auth/me`, role middleware, `/api/products`, `/api/tags`, `/api/categories`, `/api/sales`, `/api/stats`). The client has a login screen plus a protected dashboard; **Productos** is connected to the API (list, detail, create, edit and soft delete), **Ventas** covers live history, sale creation, catalog, wide detail modal and admin-only cancellation, and **Estadisticas** plus the dashboard overview read real aggregates from `/api/stats`. **Settings** includes admin-only tags, categories and users managers (create, list, edit, soft delete and reactivate), plus real own-password changes for both roles. Profile editing and notification preferences remain simulated; theme selection persists in browser storage.
- Users, categories, tags, products, product-tag relations and sales are persisted in PostgreSQL through `pg`. `npm run db:setup -w api` seeds only the bootstrap admin from the `ADMIN_*` environment variables; it does not insert demo categories, tags, products or sales.
- Docs and SQL comments are in Spanish; code identifiers are in English.

## Setup and commands

- `npm install` or `pnpm install` from the repo root (single root lockfile; no package-level installs). pnpm needs the committed `pnpm-workspace.yaml`; both `package-lock.json` and `pnpm-lock.yaml` are tracked, so update the one for the package manager you use.
- Root `npm run dev` or `pnpm dev` runs the API and the client together with `concurrently`, with labeled output. It replaces the old sequential `--workspaces` script that blocked on the API watcher.
- Run `npm run dev -w api` and `npm run dev -w client` in separate terminals only when isolated logs are needed.
- With pnpm, workspace commands use `pnpm --filter <name> <script>` (for example `pnpm --filter client build`); `-w` in pnpm means workspace root, not workspace name.
- Client lint: `npm run lint -w client` (ESLint flat config, only workspace with lint).
- Client typecheck + build: `npm run build -w client` (`tsc -b && vite build`).
- API typecheck: `npx tsc --noEmit -p apps/api/tsconfig.json`. Production build: `npm run build -w api` (`tsc` to `apps/api/dist`, gitignored) and `npm start -w api` (`node dist/server.js`).
- Do not run `npm test` (root, api, or client): all three are placeholders that exit 1. No test framework is configured.
- No CI, formatter, or pre-commit hooks.
- API reads `PORT`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `ADMIN_FULLNAME`, `ADMIN_EMAIL`, `DATABASE_URL`, `DATABASE_SSL` and `CLIENT_URL`. The API loads the repository-root `.env` with Node's `process.loadEnvFile` when it exists (no dotenv dependency), and variables already defined in the environment win, so the Render panel overrides the file. Defaults are dev-only (`admin`/`admin`, `dev-secret-change-me`, `postgres://postgres:postgres@localhost:5432/utn_tfi`). `DATABASE_SSL` defaults to `true` for non-local hosts (Render, Neon). `CLIENT_URL` accepts a comma-separated list of allowed origins for CORS and defaults to `http://localhost:5173`.
- Prepare the database with `npm run db:setup -w api`: creates `utn_tfi` if needed, applies `database/crear-base-datos.sql` (idempotent) and seeds the bootstrap admin (`ON CONFLICT DO NOTHING`). No demo categories, tags, products or sales are inserted; an admin creates the catalog from the app. The API verifies the connection on startup and exits if PostgreSQL is unreachable, so the local database must be running first; `pnpm db:up` starts the PostgreSQL 17 container defined in `docker-compose.yml` (Docker Desktop required) and `pnpm db:down` stops it. To work without a local database, set `DATABASE_URL` in `.env` to the Render *External Database URL* (the internal one only resolves inside Render); SSL turns on automatically for non-local hosts and Docker is not needed.
- Vite serves on 5173 and proxies `/api` to `http://localhost:3000` in development; `VITE_API_URL` overrides the client's API base URL in production. The API enables `cors` with the origins listed in `CLIENT_URL`, so deployed clients must be registered there.

## API conventions

- ESM (`"type": "module"`) with NodeNext and `allowImportingTsExtensions`: relative imports must include the `.ts` extension (e.g. `import app from "./app.ts"`).
- `verbatimModuleSyntax` is on: use `import type` for type-only imports.
- Entrypoints: `src/server.ts` (listen) and `src/app.ts` (Express app, routes mounted at `/api/<module>`).
- Follow the three-layer layout in `docs/arquitectura/01-arquitectura-general.md` (routes → controllers → services → repositories); `routes/`, `controllers/`, `services/`, `repositories/`, `middlewares/`, `errors/`, `config/` and `types/` exist today. Keep business rules in services and data access in repositories.
- Current sales exception: `sale.controller.ts` calls `sale.repository.ts` directly; the repository coordinates transactions and stock/total rules with `withTransaction`. There is no sales service. This describes the existing implementation, not a change to the intended architecture; see `docs/arquitectura/01-arquitectura-general.md`.
- Auth endpoints: `POST /api/auth/login`, `GET /api/auth/me` and authenticated `PATCH /api/auth/change-password` for both roles. The password-change body is `{ currentPassword, newPassword }`, success is `200 { message }`; it checks the active account and current password, rejects an equivalent new password, requires at least 8 string-length units and at most 72 UTF-8 bytes, and writes a bcrypt hash. Existing JWTs are not automatically revoked; middleware uses token claims without reloading the account on each request. Errors use `{ error: { code, message } }`; protect routes with `authenticate` and restrict roles with `authorize(...roles)`. Users are read from PostgreSQL; `login`, `getProfile` and `changePassword` are async. Contracts and errors are documented in `docs/planificacion/04-plan-autenticacion.md`.
- User endpoints: `GET /api/users` and every users route require `admin`. `GET /api/users?includeInactive=true` lists deactivated accounts; `POST /api/users` creates an account, `PATCH /api/users/:id` edits `fullname`, `email`, `role` and `isActive`, and `DELETE /api/users/:id` is a soft delete (`is_active = false`). The username is immutable. `PATCH` with `isActive: true` reactivates an account. An admin cannot delete, deactivate or demote their own account.
- Product endpoints: `GET /api/products` and `GET /api/products/:id` require authentication; `POST /api/products`, `PATCH /api/products/:id` and `DELETE /api/products/:id` require `admin`. Product responses include `cost` only for `admin`; for `employee` the property is omitted entirely. `GET /api/products` accepts `sortBy` (`name`, `category`, `price`, `stock`, `isActive`; default `name`) and `sortDir` (`asc`/`desc`; default `asc`), resolved through a whitelist of SQL expressions; `category` sorts with `LEFT JOIN` and `NULLS LAST`, and `id` is the final tiebreak. `DELETE` is a soft delete. In `PATCH`, a category or tag that is already assigned is kept even if it became inactive; only newly added categories/tags must be active. `POST` still requires every category and tag to be active.
- Sale endpoints: `GET /api/sales`, `GET /api/sales/:id`, `GET /api/sales/catalog`, `POST /api/sales` and `PATCH /api/sales/:id/cancel` require authentication; cancellation requires `admin`. An `admin` sees every sale, while an `employee` only sees their own in the list and detail; requesting another user's sale responds 404 `SALE_NOT_FOUND` to avoid revealing its existence. `GET /api/sales` accepts `sortBy` (`number`, `createdAt`, `user`, `total`, `paymentMethod`, `status`; default `createdAt`) and `sortDir` (`asc`/`desc`; default `desc`), plus `userId`, `from`, `to` (`YYYY-MM-DD`, inclusive and interpreted in `America/Argentina/Buenos_Aires`) and `status` (`completed`/`cancelled`); each listed sale includes `userName` and the response adds a `summary` with the completed count/total and the cancelled count (cancelled totals are not summed). Products are read from and stock is updated in PostgreSQL inside transactions.
- Sales writes: creation locks products with `FOR UPDATE` in ID order, validates active products and available stock, calculates server-side totals using `bigint` cents, snapshots name/price/cost and decrements stock. Cancellation locks the sale and then products, rejects an already cancelled sale, restores stock and retains history. These locks do not provide general conflict resolution for product stock edits; UI double-submit guards are not endpoint idempotency. Contracts are centralized in `docs/modulos/00-modulos.md`.
- Loading states: overview, sales history, statistics and sale detail modal use spinners with separate error handling; history keeps filters and table headers visible while loading. Empty results are distinguished from failures. ARIA attributes and historical checks do not certify accessibility or current functional tests; see `docs/modulos/00-modulos.md`.
- Stats endpoints: `GET /api/stats?period=month|quarter|year` and `GET /api/stats/overview` require `admin` and aggregate completed/cancelled sales, monthly revenue, low stock, the top product by units, the top revenue product and the best margin product from PostgreSQL. Profit and margin use the historical `sale_products.unit_cost` copied at sale time, not `products.cost`, so editing a product cost does not rewrite past stats. There is no mock data in the client.
- Tag endpoints: `GET /api/tags` and `GET /api/tags/:id` require authentication; `POST /api/tags`, `PATCH /api/tags/:id` and `DELETE /api/tags/:id` require `admin`. `DELETE` is a soft delete and `PATCH` with `isActive: true` reactivates. `GET /api/tags?includeInactive=true` is honored only for `admin`; for `employee` it is ignored. Names are unique case-insensitively and colors use `#RRGGBB`.
- Category endpoints: `GET /api/categories` and `GET /api/categories/:id` require authentication; `POST /api/categories`, `PATCH /api/categories/:id` and `DELETE /api/categories/:id` require `admin`. `DELETE` is a soft delete and `PATCH` with `isActive: true` reactivates. `GET /api/categories?includeInactive=true` is honored only for `admin`; for `employee` it is ignored. Names are unique case-insensitively and limited to 100 characters; `description` is optional and limited to 500. For `admin`, category responses include `activeProductCount` so the UI can warn before deactivating a category in use.
- Strict TS extras: API enables `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`; client enables `noUnusedLocals`/`noUnusedParameters`.

## Code style and clean code

- Keep functions small and focused on one responsibility. Use guard clauses and early returns/throws instead of deeply nested `if` blocks.
- Validate input declaratively. Define a shape that maps each field to a parser from `src/validators/validation.ts` and parse it with `parseObject`, `parsePartialObject` or `parseOptionalObject`; do not repeat one `if` per field in each validator.
- Add reusable parsers and generic helpers to `src/validators/validation.ts` instead of duplicating validation mechanics. Keep module-specific limits, messages and schemas in the module validator.
- Keep input parsing in `validators/`, business rules in `services/` and data access in `repositories/`.
- Extract named constants for limits and defaults; avoid magic numbers and duplicated strings.
- Prefer the shared parser helpers over adding a new validation dependency (for example Zod). If a dependency is still needed, make it an explicit decision first.
- Keep user-facing messages in Spanish and code identifiers in English.

## Database

- PostgreSQL on Render. The executable schema is `database/crear-base-datos.sql` (idempotent, applied by `npm run db:setup -w api` or manually with `psql -f`).
- Design source is `docs/base-de-datos/dbml.dbml`. For model changes, follow the documented order: edit `dbml.dbml` → export `db-model.png` → update `docs/base-de-datos/01-modelo-relacional.md` and the SQL script.
- Conventions: plural snake_case tables, English enum values (`admin`/`employee`, `completed`/`cancelled`, `cash`/`transfer`/`card`/`other`), money as `decimal(10,2)`, `timestamptz` stored in UTC, soft delete via `is_active` (sales use `status` + cancellation fields instead), sale numbers from `sale_number_seq`.
- The API uses `pg` (no Prisma, no `schema.prisma`, no migrations folder). `src/config/database.ts` owns the pool; `src/scripts/setup-database.ts` creates the database, applies the SQL schema and seeds the bootstrap admin.
- Users, categories, tags, products, product-tag relations and sales are read from and written to their PostgreSQL tables (`users`, `categories`, `tags`, `products`, `product_tags`, `sales`, `sale_products`).
- Product PATCH writes only present fields; omitted `tagIds` preserves relations, while an empty array removes them. Product/tag writes use transactions and share catalog/stock with Sales, but there is no version check for stale stock edits. See `docs/planificacion/08-plan-datos-reales.md`.
- `database/carga-inicial.sql` is an optional standalone synthetic catalog/sales load, not part of setup/startup or a backup. It requires the schema (including `unit_cost`), an active admin and compatible references/sequence. Its name-based repeat guard does not reconcile missing sales or relations; it writes stock and takes locks. Do not treat its historical catalog checks as proof of an end-to-end run of the final script. Preconditions and limitations are in `docs/planificacion/08-plan-datos-reales.md`; no direct run against the shared database is proposed.
- Dates are stored as `timestamptz` in UTC, while the API pool opens every session with `TimeZone=America/Argentina/Buenos_Aires` so `NOW()`, `date_trunc` and `to_char` group stats periods by the local (Argentine) day.

## Deployment

- Frontend on Vercel; the API and PostgreSQL run on Render. `apps/client/vercel.json` rewrites every route to `index.html` so the React Router deep links work.
- Render Web Service (repo root, Node 22): build `npm install --include=dev && npm run build -w api`, start `npm start -w api`, health check path `/api/health`. Required env vars: `DATABASE_URL` (Render Postgres internal URL; database and service must share a region), `JWT_SECRET` and `CLIENT_URL`; `JWT_EXPIRES_IN` is optional. `ADMIN_USERNAME`/`ADMIN_PASSWORD` only matter when running `db:setup`.
- Vercel (root directory `apps/client`): build `npm run build`, output `dist`, env `VITE_API_URL=https://<service>.onrender.com/api` (must include `/api`). Vite bakes it in at build time, so redeploy the client after changing it.
- Apply the schema against Render Postgres from a local machine with the external database URL before the first API deploy; the API warns at startup and `/api/health` returns 503 when the schema is missing. Free Render Postgres expires 30 days after creation and has no backups.

## Git workflow

- Always commit and push changes when a task is finished, including doc-only edits to `AGENTS.md`.
- Commits must always be atomic: one logical task per commit, only the files related to it, and the build must stay green. Do not mix features, fixes, refactors, formatting or docs in the same commit; split the work into ordered commits.
- Start each task from an up-to-date `main` on a topic branch. Work directly on `main` only for trivial changes explicitly requested.
- Branch names follow `<type>/<scope>-<short-description>`:
  - `type`: same values as commit types (`feat`, `fix`, `docs`, `refactor`, `chore`, `test`, `perf`, `build`, `ci`).
  - `scope`: affected area (`api`, `client`, `docs`, `db`, `repo`).
  - `short-description`: lowercase kebab-case, imperative and brief.
  - Examples: `feat/api-products-crud`, `fix/client-login-redirect`, `docs/product-plan`.
- Push the topic branch to `origin` and report its name. Merge or open a pull request only when explicitly requested.
- Commit messages are written in English and follow [Conventional Commits](https://www.conventionalcommits.org/): `<type>(<scope>): <subject>`.
  - `type`: `feat`, `fix`, `docs`, `refactor`, `chore`, `test`, `perf`, `build` or `ci`.
  - `scope`: optional but recommended; use the affected area (`api`, `client`, `docs`, `db`, `repo`).
  - `subject`: imperative, lowercase, no trailing period, at most 72 characters.
  - Add a body when the reason for the change is not obvious and a `BREAKING CHANGE:` footer when applicable.
  - Examples: `feat(api): add products CRUD`, `docs: define branch and commit conventions`.
- Confirm `git status` is clean and the push succeeded before reporting the task as done.

## Docs

- `docs/README.md` is the index; `README.md` has the stack table, DB diagram and setup commands.
- `docs/planificacion/04-plan-autenticacion.md` documents the auth plan, endpoints, routes and pending work.
- `docs/planificacion/05-plan-productos.md` documents the products plan, endpoints and pending work.
- `docs/planificacion/06-plan-productos-frontend.md` documents the client integration for products and its verification steps.
- `docs/planificacion/07-plan-tags-categorias.md` documents the tags and categories CRUD (API and Settings UI), permissions, the inactive category/tag product-edit rule and verification.
- `docs/planificacion/08-plan-datos-reales.md` documents the removal of hardcoded data: products in PostgreSQL, the admin-only seed and the real stats endpoints used by the dashboard.
- `docs/planificacion/09-plan-ordenamiento-y-filtros.md` documents column sorting for products and sales, and the sales history filters, role rules and totals summary.
- `docs/arquitectura` and `docs/modulos` define intended structure and module priority (auth → products → categories/tags → sales → stock → stats), useful for deciding where new code belongs.
