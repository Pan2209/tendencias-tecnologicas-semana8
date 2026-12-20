# Práctica semana 8 - Despliegue backend con base de datos local

## 1. Descripción general

En esta práctica se automatizó el despliegue local de una aplicación backend utilizando **Docker** y **Docker Compose**. La solución integra tres servicios: una base de datos **PostgreSQL**, el panel de administración **pgAdmin** y una **API REST** en Node.js/Express con un CRUD completo sobre la tabla `tasks`. Todo el entorno se levanta con un solo comando, usando volúmenes para persistencia, una red bridge para la comunicación entre contenedores y variables de entorno definidas en un archivo `.env`.

## 2. Arquitectura

La arquitectura se compone de tres contenedores dentro de la red `backend_net`:

- **s8_postgres** (`postgres:16-alpine`): base de datos `tasksdb`, puerto `5432`, volumen `postgres_data` para persistir los datos.
- **s8_pgadmin** (`dpage/pgadmin4:8`): panel web de administración, puerto `5050` (mapeado al 80 del contenedor), volumen `pgadmin_data`.
- **s8_api** (`semana_8-api`): API Node.js/Express, puerto `3000`, construida con un Dockerfile multi-stage. Se conecta a PostgreSQL usando el nombre de servicio `postgres` como host.

![Figura 1 - Arquitectura de la solución](img/fig1-arquitectura.png)

## 3. Aplicación backend (CRUD)

Se desarrolló una API con **Node.js + Express** y el cliente `pg`. Al iniciar, la aplicación crea la tabla `tasks` si no existe (`initDb`) y expone los endpoints del CRUD:

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/health` | Verifica estado de la API y conexión a BD |
| GET | `/tasks` | Lista todas las tareas |
| GET | `/tasks/:id` | Obtiene una tarea por id |
| POST | `/tasks` | Crea una tarea |
| PUT | `/tasks/:id` | Actualiza una tarea |
| DELETE | `/tasks/:id` | Elimina una tarea |

![Figura 2 - Estructura del proyecto](img/fig2-estructura.png)

## 4. Variables de entorno

Las credenciales y parámetros de conexión se definieron en `.env` (no versionado) y se publicó una plantilla `.env.example`. Docker Compose inyecta estas variables a los servicios mediante `${VARIABLE}`.

- `.env` / `.env.example`: definen `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`, `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`, `PGADMIN_DEFAULT_EMAIL`, `PGADMIN_DEFAULT_PASSWORD`, `PORT`.
- `.dockerignore`: excluye `node_modules`, `.env`, `informe`, `audio`, etc. del contexto de build.

![Figura 4 - Archivos .dockerignore y .env.example](img/fig4-dockerignore.png)

## 5. Dockerfile multi-stage (optimización)

Se investigó y aplicó la técnica **multi-stage build**. El Dockerfile tiene dos etapas:

1. **`deps` (node:22-alpine)**: copia `package*.json` y ejecuta `npm ci --omit=dev` para instalar solo dependencias de producción.
2. **`runtime` (node:22-alpine)**: copia desde `deps` únicamente `node_modules` y luego el código fuente (`src`). Define `NODE_ENV=production`, expone el puerto 3000 y ejecuta como usuario `node` (no root).

Esto reduce la superficie de la imagen final (no arrastra cache de npm ni herramientas innecesarias) y separa el proceso de instalación del de ejecución.

![Figura 3 - Esquema multi-stage](img/fig3-multistage.png)

![Figura 5 - Dockerfile multi-stage](img/fig5-dockerfile.png)

## 6. Docker Compose: servicios, red y volúmenes

El archivo `docker-compose.yml` orquesta los tres servicios:

- **postgres**: imagen `postgres:16-alpine`, variables `POSTGRES_*`, volumen `postgres_data:/var/lib/postgresql/data`, red `backend_net`, healthcheck con `pg_isready`.
- **pgadmin**: imagen `dpage/pgadmin4:8`, variables `PGADMIN_DEFAULT_*`, volumen `pgadmin_data:/var/lib/pgadmin`, red `backend_net`, depende de postgres saludable.
- **api**: build desde el `Dockerfile`, variables `DB_*` y `PORT`, red `backend_net`, depende de postgres saludable.

Se declararon los volúmenes nombrados `postgres_data` y `pgadmin_data` (persistencia) y la red `backend_net` (driver bridge) para la conectividad entre servicios.

![Figura 6 - docker-compose.yml](img/fig6-compose.png)

![Figura 6b - Volúmenes y red creados](img/fig6b-volumenes-red.png)

## 7. Construcción y levantamiento

Se construyó la imagen y se levantaron los contenedores con:

```bash
docker compose up -d --build
```

La verificación con `docker compose ps` mostró los tres contenedores activos y `s8_postgres` en estado **healthy**.

![Figura 7 - docker compose up / ps](img/fig7-compose-up.png)

## 8. Verificación de pgAdmin y PostgreSQL

Se accedió a pgAdmin en `http://localhost:5050` con las credenciales definidas en `.env`. Desde pgAdmin se registró el servidor PostgreSQL usando el host `postgres` (nombre del servicio en la red `backend_net`), puerto `5432` y las credenciales de la base de datos, confirmando la conectividad entre ambos servicios. Además, la API y el healthcheck (`pg_isready`) validaron la conexión a PostgreSQL.

![Figura 8 - pgAdmin en ejecución](img/fig8-pgadmin-login.png)

## 9. Prueba del CRUD

Se probó la API en `http://localhost:3000`:

- `GET /health` respondió `{"status":"ok"}`.
- `POST /tasks` creó una tarea.
- `GET /tasks` listó la tarea creada.

![Figura 9 - Prueba CRUD por consola](img/fig9-crud.png)

![Figura 10 - Respuesta de la API /tasks](img/fig10-api-tasks.png)

También se verificó la persistencia/estructura consultando directamente la tabla en PostgreSQL:

![Figura 12 - Consulta SQL y red](img/fig12-db-red.png)

> Para detener el entorno: `docker compose down` (conserva volúmenes) o `docker compose down -v` (los elimina).

## 10. Tamaño de imagen (multi-stage)

La imagen final de la API (`semana_8-api`) quedó en **246 MB**, conteniendo solo el runtime de Node, las dependencias de producción y el código fuente.

![Figura 11 - Tamaño de imágenes](img/fig11-image-size.png)

## 11. Conclusiones

- Se automatizó el despliegue completo (BD + panel + API) con un solo `docker compose up -d --build`.
- Se garantizó persistencia con volúmenes (`postgres_data`, `pgadmin_data`) y conectividad con la red `backend_net`.
- Se implementó un CRUD funcional en Node.js/Express conectado a PostgreSQL mediante variables de entorno.
- Se aplicó un Dockerfile multi-stage, reduciendo la imagen final y separando build de runtime.

## 12. Enlaces / evidencias

- Código fuente: carpeta `semana_8` del repositorio.
- Audio de la práctica: `audio/audio-semana-8.ogg`.
