# Desplegar Transport Passenger API en Render

Esta guía explica cómo desplegar la API en [Render](https://render.com) usando el Blueprint (`render.yaml`) y qué configurar para PostgreSQL y MySQL.

## Resumen del proyecto

- **Stack:** Java 17, Spring Boot 3, WebFlux, R2DBC, JWT.
- **Bases de datos:** PostgreSQL (usuarios y pasajeros) y MySQL (viajes).
- **Despliegue:** Web Service con Docker; el `Dockerfile` está en `projfix/`.

Render ofrece **PostgreSQL** como servicio gestionado. **MySQL no está disponible** en Render, así que hay que usar un MySQL externo (PlanetScale, Railway, Aiven, etc.) y configurar sus variables en el Dashboard.

---

## Opción A: Blueprint (recomendado)

El repositorio incluye un `render.yaml` en la **raíz del repo** (no dentro de `projfix/`).

### 1. Conectar el repositorio

1. Entra en [Render Dashboard](https://dashboard.render.com).
2. **New** → **Blueprint**.
3. Conecta tu cuenta de GitHub/GitLab y selecciona el repo `transport-passenger-api-docker-fixed`.

### 2. Configurar MySQL (obligatorio)

La API necesita **dos bases de datos**. Render creará automáticamente **PostgreSQL**. Para **MySQL** debes usar un servicio externo y luego rellenar las variables en Render:

- Crea una base MySQL en [PlanetScale](https://planetscale.com), [Railway](https://railway.app), [Aiven](https://aiven.io) o similar.
- Anota: host, puerto, nombre de base de datos, usuario y contraseña.

En el servicio **transport-passenger-api** de Render, en **Environment** → **Environment Variables**, rellena (Render te los pedirá al desplegar porque están con `sync: false`):

| Variable        | Ejemplo / descripción                          |
|----------------|-------------------------------------------------|
| `MYSQL_HOST`   | Host de tu MySQL (ej. `xxx.mysql.railway.internal` o público) |
| `MYSQL_PORT`   | `3306` (o el que use tu proveedor)             |
| `MYSQL_DB`     | Nombre de la base (ej. `transportdb`)          |
| `MYSQL_USER`   | Usuario MySQL                                  |
| `MYSQL_PASSWORD` | Contraseña MySQL                             |

### 3. Desplegar

1. Tras conectar el Blueprint, Render creará:
   - **Base de datos:** `transport-postgres` (PostgreSQL).
   - **Web Service:** `transport-passenger-api` (Docker desde `projfix/`).
2. La variable **POSTGRES_URL** se rellena automáticamente desde la base `transport-postgres` (connection string).
3. Añade a mano las variables de MySQL como en el paso anterior.
4. Guarda y deja que Render haga el primer deploy (build + start).

### 4. URL de la API

En el panel del Web Service verás la URL pública, por ejemplo:

- `https://transport-passenger-api-xxxx.onrender.com`

La API escucha en el puerto **8080**; Render lo expone por HTTPS en esa URL.

---

## Opción B: Crear servicios a mano (sin Blueprint)

Si prefieres no usar el `render.yaml`:

### 1. Base de datos PostgreSQL

1. **New** → **PostgreSQL**.
2. Nombre: `transport-postgres`, región y plan (por ejemplo **Free**).
3. Crea la base y en su panel copia el **Internal Database URL** (formato `postgresql://user:password@host:port/database`).

### 2. Web Service (API)

1. **New** → **Web Service**.
2. Conecta el mismo repositorio.
3. Configuración:
   - **Root Directory:** `projfix` (para que use el `Dockerfile` de esa carpeta).
   - **Runtime:** Docker (Render lo detecta por el `Dockerfile`).
   - **Instance Type:** Free (o el que quieras).

4. **Environment Variables** (añade estas):

   | Variable                     | Origen / valor |
   |-----------------------------|----------------|
   | `POSTGRES_HOST`             | Host de la base (panel de la base → Connect, Internal). |
   | `POSTGRES_PORT`             | Puerto (ej. `5432`). |
   | `POSTGRES_DB`               | Nombre de la base (ej. `transportdb`). |
   | `POSTGRES_USER`              | Usuario de la base. |
   | `POSTGRES_PASSWORD`         | Contraseña de la base. |
   | `APP_JWT_SECRET`            | Valor secreto largo y aleatorio (para firmar JWTs). |
   | `APP_JWT_EXPIRATION_MINUTES`| `60` (o el que prefieras). |
   | `MYSQL_HOST`                | Host de tu MySQL externo. |
   | `MYSQL_PORT`                | Puerto MySQL (ej. `3306`). |
   | `MYSQL_DB`                  | Nombre de la base MySQL. |
   | `MYSQL_USER`                | Usuario MySQL. |
   | `MYSQL_PASSWORD`             | Contraseña MySQL. |

5. Crea el servicio y espera al primer deploy.

---

## Rellenar variables de PostgreSQL

Tras crear el Blueprint, Render crea la base **transport-postgres**. En el Dashboard:

1. Entra en la base de datos **transport-postgres**.
2. En la sección **Connect** (o **Info**) verás: **Host**, **Port**, **Database**, **User**, **Password** (Internal).
3. Copia esos valores al Web Service **transport-passenger-api** → **Environment** y rellena:
   - `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`.

No hace falta cambiar código: la app ya usa esas variables (igual que en docker-compose).

---

## Esquemas de bases de datos

Los scripts `schema-postgres.sql` y `schema-mysql.sql` se ejecutan al arrancar la API (vía R2DBC), así que **no hace falta** ejecutarlos a mano en Render.  
Solo asegúrate de que la base MySQL externa esté creada y vacía (o que no importe que la app cree las tablas); la app crea las tablas al iniciar.

---

## Usuario administrador por defecto

Tras el primer arranque, la API crea un usuario admin si no existe:

- **Email:** `admin@transport.local`
- **Contraseña:** `Admin123!`
- **Rol:** ADMIN

Puedes usarlo para probar login y endpoints protegidos.

---

## Notas útiles

- **Plan Free:** el servicio puede “dormir” tras inactividad; la primera petición puede tardar más.
- **Secrets:** no subas `APP_JWT_SECRET` ni contraseñas a Git; usa solo variables de entorno en Render.
- **MySQL en Render:** no existe; siempre hay que usar un MySQL externo y configurar `MYSQL_*` en el Web Service.

Si algo falla, revisa los **Logs** del Web Service en Render y que todas las variables de entorno (sobre todo MySQL y `POSTGRES_URL`) estén bien definidas.
