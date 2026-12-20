# Semana 8 - Backend + PostgreSQL + pgAdmin (Docker Compose)

Automatizacion del despliegue local de una API backend (Node.js + Express) con PostgreSQL y pgAdmin usando Docker Compose.

## Arquitectura
- **api** (`s8_api`): Node.js/Express, CRUD de `tasks`, puerto `3000`.
- **postgres** (`s8_postgres`): PostgreSQL 16-alpine, puerto `5432`, volumen `postgres_data`.
- **pgadmin** (`s8_pgadmin`): pgAdmin 4, puerto `5050`, volumen `pgadmin_data`.
- **Red:** `backend_net` (bridge). La API y pgAdmin se conectan a Postgres por nombre de servicio (`postgres`).

## Variables de entorno
Copiar la plantilla y ajustar si se desea:
```bash
copy .env.example .env
```
Variables: `DB_HOST/PORT/USER/PASSWORD/NAME`, `POSTGRES_*`, `PGADMIN_DEFAULT_*`, `PORT`.

## Levantar
```bash
docker compose up -d --build
```
- API: http://localhost:3000/health  y  http://localhost:3000/tasks
- pgAdmin: http://localhost:5050  (login con `PGADMIN_DEFAULT_EMAIL/PASSWORD` del `.env`)

## CRUD (tasks)
- `GET /tasks` - listar
- `GET /tasks/:id` - obtener por id
- `POST /tasks` - crear (JSON: title, description, completed)
- `PUT /tasks/:id` - actualizar
- `DELETE /tasks/:id` - eliminar

## Multi-stage build
`Dockerfile` usa 2 etapas: `deps` instala dependencias (`npm ci --omit=dev`) y `runtime` copia solo `node_modules` + `src`, corre como usuario `node` en produccion (imagen final ~246 MB).

## Detener
```bash
docker compose down          # conserva datos (volumenes)
docker compose down -v       # borra datos
```
