# Bomelh Marketplace — Briefing de despliegue

Documento de onboarding operativo para desarrolladores nuevos en el proyecto.
Cubre cómo está desplegado el ecosistema, qué comandos usar en el día a día, y
cómo levantar todo desde cero si algo se pierde.

**No** cubre el código de las apps (Nest / Next / RN) — para eso mira los
`CLAUDE.md` / `AGENTS.md` de cada repo y el propio código.

---

## 1. Visión general

Bomelh es un marketplace de clasificados (Guinea Ecuatorial). Tres apps
independientes que comparten un backend:

- **Backend NestJS** → GraphQL + REST, sirve tanto al web como al móvil.
- **Frontend Next.js** → panel admin y web pública.
- **Mobile React Native (Expo)** → app de compradores/vendedores.

Cada uno vive en su propio repositorio de GitHub. La infraestructura (Postgres,
Redis, Nginx, Certbot) es un cuarto "componente" que también se despliega con
Docker Compose pero no pertenece a ningún repo de app.

### Diagrama

```
                  Internet (usuarios + móvil)
                         |
                         v
              ┌────────────────────┐
              │  Namecheap DNS     │  bomelh.com, www, api → droplet IP
              └────────────────────┘
                         |
                         v
              ┌────────────────────────────────────┐
              │  DigitalOcean Droplet (FRA1)       │
              │  ubuntu-s-2vcpu-4gb                │
              │                                    │
              │  ┌──────────┐   Nginx :80/:443     │
              │  │  Nginx   │───┬──▶ marketplace_frontend:3000
              │  │  (TLS)   │   └──▶ marketplace_backend:3000
              │  └──────────┘                      │
              │                                    │
              │  ┌──────────┐  ┌──────────┐        │
              │  │ Postgres │  │  Redis   │        │
              │  │   :5432  │  │  :6379   │        │
              │  └──────────┘  └──────────┘        │
              │                                    │
              │  Red Docker: marketplace_net       │
              └────────────────────────────────────┘
                         |
                         v
              ┌────────────────────┐
              │  DO Spaces (FRA1)  │  bucket bomelh-media (imágenes + CDN)
              └────────────────────┘
```

---

## 2. Stack completo

| Capa           | Tecnología                                             |
| -------------- | ------------------------------------------------------ |
| Backend        | Node 22, NestJS 11, GraphQL (Apollo), Prisma 7, BullMQ |
| Frontend       | Next.js 16 (App Router, `output: 'standalone'`)        |
| Mobile         | React Native + Expo                                    |
| BD             | PostgreSQL 16 (alpine)                                 |
| Cola/cache     | Redis 7 (alpine, BullMQ)                               |
| Reverse proxy  | Nginx (alpine) con TLS Let's Encrypt                   |
| Contenedores   | Docker + docker compose v2                             |
| Registry       | GitHub Container Registry (GHCR)                       |
| CI/CD          | GitHub Actions                                         |
| Object storage | DigitalOcean Spaces (S3-compatible, con CDN)           |
| Auth           | JWT + Google OAuth (opcional)                          |
| Push notifs    | Firebase FCM (via `expo-server-sdk`)                   |
| OTP SMS        | Twilio                                                 |
| OTP email      | SMTP (nodemailer)                                      |

---

## 3. Arquitectura de producción

### Droplet

- **Plan**: Basic Regular 2 vCPU / 4 GB RAM / 80 GB SSD (~$24/mes)
- **Región**: FRA1 (Frankfurt) — mejor latencia hacia Guinea Ecuatorial
- **OS**: Ubuntu 24.04
- **IP**: pública fija, apuntada por DNS
- **SSH**: solo por clave (`~/.ssh/bomelh` en la máquina del dev)

### DNS (Namecheap)

Tres A records apuntando a la IP del droplet:

| Type | Host | Value          |
| ---- | ---- | -------------- |
| A    | @    | `<droplet-ip>` |
| A    | www  | `<droplet-ip>` |
| A    | api  | `<droplet-ip>` |

### Docker: red y volúmenes externos

Se crean **una vez** en el droplet y son el pegamento entre los 3 composes:

```
marketplace_net       ← red compartida (external: true en los composes)
postgres_data         ← datos de Postgres (persistente)
redis_data            ← estado de Redis (persistente)
certbot_certs         ← /etc/letsencrypt (persistente)
certbot_www           ← /var/www/certbot para el reto ACME (persistente)
```

### Auto-restart de contenedores unhealthy

El servicio `autoheal` (`willfarrell/autoheal`) monta el socket Docker y
reinicia automáticamente cualquier contenedor con estado `(unhealthy)`. Cubre
el gap del `restart: unless-stopped` estándar, que solo actúa cuando el
proceso hace exit — no cuando se cuelga con el proceso vivo.

- Modo `AUTOHEAL_CONTAINER_LABEL=all`: escanea todo container con HEALTHCHECK.
- Chequeo cada 10 s.
- Sin labels que gestionar por servicio.

Verifica que está funcionando:

```bash
docker logs marketplace_autoheal --tail 10
# Ejemplo cuando reinicia algo:
# ... [WARNING] Container marketplace_backend is unhealthy - Restarting container
# ... [INFO] Restart of container marketplace_backend succeeded
```

### Uploads: DO Spaces + CDN

Todas las imágenes (avatares, portadas, fotos de anuncios) van a un bucket
S3-compatible con CDN activado:

- **Bucket**: `bomelh-media`
- **Endpoint**: `https://fra1.digitaloceanspaces.com`
- **CDN**: `https://bomelh-media.fra1.cdn.digitaloceanspaces.com`
- **URLs en BD**: apuntan al CDN (no al endpoint directo)

El código legacy sigue soportando `/uploads/<uuid>.jpg` para URLs antiguas
guardadas en BD antes de la migración a Spaces.

---

## 4. Repositorios y responsabilidades

### `github.com/ivanrenedo/anuncios-backend`

- Código NestJS.
- **Dockerfile** — multi-stage, imagen ~250 MB.
- **docker-compose.yml** — un solo servicio `backend`, tira de
  `ghcr.io/ivanrenedo/anuncios-backend:latest`.
- **`.github/workflows/deploy.yml`** — build + push a GHCR + scp compose + `docker compose pull && up -d`.
- **`prisma.config.ts`** — Prisma 7 lee de aquí (no de schema.prisma) → se copia al runtime image.

### `github.com/ivanrenedo/anuncios-frontend`

- Código Next.js 16.
- **`next.config.ts`**: `output: 'standalone'` obligatorio, si no la imagen runtime peta.
- **Dockerfile** — recibe 3 `ARG` para los `NEXT_PUBLIC_*` (se hornean en build).
- **docker-compose.yml** — un solo servicio `frontend`.
- **workflow deploy.yml** — igual patrón que backend pero pasando las vars como `--build-arg`.

### `github.com/ivanrenedo/marketplace-mobile`

- Código React Native + Expo.
- **NO despliega al droplet** — sale por Expo/EAS Build hacia Play Store.
- Consume el backend en `https://api.bomelh.com`.

### Carpeta `infra/` (local, no versionada por defecto)

Vive en `F:/projects/MarketPlace/infra/` en tu máquina, se copia al droplet vía scp:

```
infra/
├── docker-compose.infra.yml   ← Postgres, Redis, Nginx, Certbot
├── nginx/conf.d/app.conf      ← Reverse proxy + TLS routing
├── .env.example               ← Plantilla de todas las env vars
└── README.md                  ← Este documento
```

En el droplet vive en `/opt/marketplace/infra/`. El `.env` real (con secretos) vive en `/opt/marketplace/.env` con `chmod 600`.

---

## 5. Variables de entorno

### `/opt/marketplace/.env` en el droplet

Este fichero alimenta a **los tres composes** (infra + backend + frontend) via
el flag `--env-file /opt/marketplace/.env`. Nunca versionar con valores reales.

```env
# Postgres
POSTGRES_DB=marketplace
POSTGRES_USER=marketplace
POSTGRES_PASSWORD=<openssl rand -hex 32>

# JWT
JWT_SECRET=<openssl rand -hex 48>

# Google OAuth (opcional, si login con Google)
GOOGLE_CLIENT_ID=xxx.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=xxx
GOOGLE_CALLBACK_URL=https://api.bomelh.com/auth/google/callback

# DigitalOcean Spaces
SPACES_ENDPOINT=https://fra1.digitaloceanspaces.com
SPACES_REGION=fra1
SPACES_BUCKET=bomelh-media
SPACES_ACCESS_KEY_ID=xxx
SPACES_SECRET_ACCESS_KEY=xxx
SPACES_PUBLIC_URL=https://bomelh-media.fra1.cdn.digitaloceanspaces.com

# Firebase FCM (push notifications)
FIREBASE_PROJECT_ID=xxx
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxx@xxx.iam.gserviceaccount.com
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"

# Twilio (SMS OTP, opcional)
TWILIO_ACCOUNT_SID=ACxxx
TWILIO_AUTH_TOKEN=xxx
TWILIO_FROM=+34xxxxxxxxx

# SMTP (email OTP, opcional)
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=noreply@bomelh.com
SMTP_PASSWORD=xxx
SMTP_FROM="Bomelh <noreply@bomelh.com>"
```

**Ojo `FIREBASE_PRIVATE_KEY`**: los saltos de línea van como `\n` literal
dentro de comillas dobles (una sola línea en el .env).

### GitHub Secrets (ambos repos)

Repo → Settings → Secrets and variables → Actions → Secrets:

| Nombre            | Valor                                 |
| ----------------- | ------------------------------------- |
| `SSH_HOST`        | IP del droplet                        |
| `SSH_USER`        | `root`                                |
| `SSH_PRIVATE_KEY` | Contenido completo de `~/.ssh/bomelh` |

### GitHub Variables (solo repo frontend)

Repo frontend → Settings → Secrets and variables → Actions → Variables:

| Nombre                         | Valor                            |
| ------------------------------ | -------------------------------- |
| `NEXT_PUBLIC_API_URL`          | `https://api.bomelh.com`         |
| `NEXT_PUBLIC_GRAPHQL_URL`      | `https://api.bomelh.com/graphql` |
| `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | `xxx.apps.googleusercontent.com` |

Van como Variables (no Secrets) porque acaban horneadas en el bundle JS del
navegador — son públicas por diseño.

### Workflow permissions (ambos repos)

Repo → Settings → Actions → General → Workflow permissions: **Read and write permissions** activo (necesario para push a GHCR).

---

## 6. CI/CD con GitHub Actions

### Trigger

- Push a `main` (con paths-ignore para `**.md`, `.gitignore`, `.vscode/**`)
- Manual desde la pestaña Actions (`workflow_dispatch`)

### Jobs

Cada repo tiene un único workflow con **2 jobs secuenciales**:

1. **build-and-push** — Docker Buildx → GHCR con dos tags: `latest` y `sha-<7-char-sha>`. Cache de layers en GHA cache.
2. **deploy** — `webfactory/ssh-agent` carga la clave SSH → `scp docker-compose.yml` al droplet → `ssh` + `docker compose pull && up -d && image prune -f`.

### Concurrency

`concurrency: deploy-<repo>-${{ github.ref }}` — un deploy a la vez por rama.

### Rollback

Cada imagen queda taggeada con su SHA en GHCR. Para revertir a una versión anterior:

```bash
ssh bomelh
cd /opt/marketplace/backend

# Edita el docker-compose.yml y cambia:
#   image: ghcr.io/ivanrenedo/anuncios-backend:latest
# por:
#   image: ghcr.io/ivanrenedo/anuncios-backend:sha-abc1234
# Guarda y:

docker compose --env-file /opt/marketplace/.env pull
docker compose --env-file /opt/marketplace/.env up -d
```

Cuando se resuelva el bug, push a `main` vuelve a poner `latest`.

---

## 7. Comandos operativos del día a día

### Deploy manual (típico)

```bash
# En tu Windows local, en el repo backend o frontend
git add . && git commit -m "..." && git push origin main
# Ve a GitHub → Actions y espera el verde.
```

### Ver estado

```bash
ssh bomelh
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker network inspect marketplace_net --format '{{range .Containers}}{{.Name}}{{"\n"}}{{end}}'
```

### Ver logs

```bash
docker logs marketplace_backend --tail 100
docker logs -f marketplace_frontend       # follow en tiempo real
docker logs marketplace_nginx --tail 50
docker logs marketplace_postgres --tail 50
```

### Ejecutar el seed de Prisma

```bash
ssh bomelh
docker exec marketplace_backend npm run seed
```

Requiere que el runtime image incluya `src/` y `tsconfig.json` (ya lo hace el Dockerfile actual). Si el seed no es idempotente, cuidado con ejecutarlo dos veces.

### Aplicar migraciones manualmente

Las migraciones se aplican **automáticamente** al arrancar el contenedor
(`prisma migrate deploy && node dist/main.js`). Para forzar una ejecución sin
reiniciar:

```bash
docker exec marketplace_backend npx prisma migrate deploy
```

### Aplicar una migración que instala una extensión Postgres

Algunas extensiones de Postgres son "trusted" (`pg_trgm`, `citext`, `hstore`,
`fuzzystrmatch`…) y cualquier user con `CREATE` en la BD puede instalarlas.
Otras **no** — el ejemplo típico es `unaccent`, que en Postgres 13-16 requiere
superuser para `CREATE EXTENSION`. Si el user Prisma no es superuser (normal
en producción) y una migración nueva contiene `CREATE EXTENSION unaccent;`, el
`prisma migrate deploy` **falla con `42883: function does not exist`** en la
línea inmediatamente siguiente — porque el CREATE silenciosamente no tuvo
efecto (falta de permisos) y el wrapper/índice que dependa de la función
revienta.

#### Pre-flight — ¿es superuser el user Prisma?

```bash
docker exec marketplace_postgres psql -U postgres -d marketplace \
  -c "SELECT rolname, rolsuper FROM pg_roles WHERE rolname = '$POSTGRES_USER';"
```

Si `rolsuper = t`, saltas al paso 3. Si `f`, la extensión debe instalarse como
`postgres` antes del deploy.

#### Runbook completo

Ejemplo con `unaccent` — el mismo patrón vale para cualquier extensión
non-trusted que aparezca en el futuro.

**1. Backup previo** (siempre, antes de tocar):

```bash
ssh bomelh
docker exec marketplace_postgres pg_dump -U $POSTGRES_USER $POSTGRES_DB \
  | gzip > /root/backup-pre-unaccent-$(date +%Y%m%d-%H%M).sql.gz
ls -lh /root/backup-pre-unaccent-*.sql.gz
```

**2. Instala la extensión como superuser en `marketplace` Y `template1`**:

```bash
docker exec marketplace_postgres psql -U postgres -d marketplace \
  -c "CREATE EXTENSION IF NOT EXISTS unaccent;"
docker exec marketplace_postgres psql -U postgres -d template1 \
  -c "CREATE EXTENSION IF NOT EXISTS unaccent;"
```

`template1` es la plantilla de la que Postgres clona nuevas BDs. Instalarla
ahí te ahorra el mismo dolor si algún día se recrea la BD desde cero o si
Prisma crea una shadow DB.

Verifica que quedó instalada:

```bash
docker exec marketplace_postgres psql -U postgres -d marketplace \
  -c "SELECT extname, extversion FROM pg_extension WHERE extname = 'unaccent';"
```

Debe devolver una fila con `unaccent | 1.1` (o la versión que corresponda).

**3. Aplica la migración**:

```bash
docker exec marketplace_backend npx prisma migrate deploy
```

El `CREATE EXTENSION IF NOT EXISTS unaccent` dentro de la migración es no-op
(ya existe), y el resto (wrapper `IMMUTABLE`, índices GIN) se aplica con los
permisos normales del user Prisma.

**4. Verifica los objetos derivados**:

```bash
docker exec marketplace_postgres psql -U postgres -d marketplace -c "
  SELECT indexname FROM pg_indexes
  WHERE tablename IN ('products','users') AND indexname LIKE '%unaccent%';
"
docker exec marketplace_postgres psql -U postgres -d marketplace -c "
  SELECT proname FROM pg_proc WHERE proname = 'immutable_unaccent';
"
```

Deben salir los 3 índices (`products_title_unaccent_trgm_idx`,
`products_description_unaccent_trgm_idx`, `users_name_unaccent_trgm_idx`) y
la función `immutable_unaccent`.

**5. Prueba end-to-end** — busca con tildes desde la app (móvil o web):
buscando `cafe` debe devolver anuncios con "café", buscando por nombre de
vendedor con acento (`juan` → "Juán") debe funcionar. Confirmar en la UI real
es lo único que descarta un fallo silencioso.

**6. Rollback si algo va mal**:

```bash
docker exec marketplace_postgres psql -U postgres -d marketplace -c "
  DROP INDEX IF EXISTS products_title_unaccent_trgm_idx;
  DROP INDEX IF EXISTS products_description_unaccent_trgm_idx;
  DROP INDEX IF EXISTS users_name_unaccent_trgm_idx;
  DROP FUNCTION IF EXISTS immutable_unaccent(text);
  DELETE FROM _prisma_migrations
   WHERE migration_name = '20260728122407_add_unaccent_and_trgm_indexes';
"
```

Despliega la versión anterior del backend (rollback normal en GHCR con el tag
SHA). La extensión `unaccent` puedes dejarla instalada — no molesta a nada. Si
la corrupción es peor, restaura el backup del paso 1.

#### Nota sobre `CREATE INDEX` en tablas grandes

La migración crea 3 índices GIN con `CREATE INDEX` (sin `CONCURRENTLY`), que
**bloquea escrituras** en las tablas afectadas mientras construye. Con <10k
anuncios es instantáneo (<1 s). Cuando tengas 50k+ y quieras añadir índices
similares en el futuro, plantéate crearlos a mano con
`CREATE INDEX CONCURRENTLY` **fuera** de la migración Prisma (Prisma envuelve
todo en transacción y `CONCURRENTLY` no puede correr en una), y luego marcar
la migración como aplicada con `npx prisma migrate resolve --applied <nombre>`.

### Backup manual de Postgres

```bash
ssh bomelh
docker exec marketplace_postgres pg_dump -U $POSTGRES_USER $POSTGRES_DB \
  | gzip > /root/backup-$(date +%Y%m%d-%H%M).sql.gz
```

Copia el fichero a algún sitio seguro (Spaces, tu Windows, etc.).

### Restore

```bash
# Copia el .sql.gz al droplet, luego:
gunzip -c backup.sql.gz | docker exec -i marketplace_postgres psql -U $POSTGRES_USER -d $POSTGRES_DB
```

### psql en la BD

```bash
docker exec -it marketplace_postgres psql -U <POSTGRES_USER> -d <POSTGRES_DB>
# \dt  → lista tablas
# \d users  → describe tabla users
# \q   → salir
```

### Reiniciar un servicio

```bash
docker restart marketplace_backend
docker restart marketplace_nginx
# ...
```

### Recargar nginx sin bajar (si solo cambia app.conf)

```bash
scp infra/nginx/conf.d/app.conf bomelh:/opt/marketplace/infra/nginx/conf.d/app.conf
ssh bomelh "docker exec marketplace_nginx nginx -s reload"
```

### Renovar certificados manualmente

El servicio `certbot` chequea cada 12h y renueva a los <30 días. Manual:

```bash
docker exec marketplace_certbot certbot renew
docker exec marketplace_nginx nginx -s reload
```

### Ver uso de disco / limpieza

```bash
df -h                                        # espacio del droplet
docker system df                             # uso Docker
docker image prune -f                        # borra imágenes sin referencia
docker system prune -f --volumes             # borra TODO lo no usado (peligro con volumes)
```

### SSH tunnel a Postgres (para conectar DBeaver / TablePlus desde local)

```bash
ssh -L 5433:localhost:5432 bomelh
# Otra terminal: conecta cliente a localhost:5433
```

Pero Postgres no está expuesto en localhost del droplet por defecto. Para
exponerlo temporalmente, edita `docker-compose.infra.yml` y añade `ports: ["127.0.0.1:5432:5432"]` al servicio postgres. **NUNCA** expongas a `0.0.0.0`.

---

## 8. Bootstrap desde cero

Si algún día se pierde el droplet, esta es la secuencia para reconstruirlo
completo. Duración estimada: 45-60 min sin contar propagación DNS.

### 8.1 Crear el droplet

- DigitalOcean → Create → Droplets
- Ubuntu 24.04, Basic Regular, 2vCPU/4GB, FRA1
- **SSH Keys**: sube tu `~/.ssh/bomelh.pub` en el momento de creación
- Espera 30 seg. Anota la IP pública.

### 8.2 Primer SSH y sistema base

```bash
# Desde tu Windows local
ssh root@<droplet-ip>
# Prueba que entra sin password (con la clave ya autorizada)
```

Alias local (en `~/.ssh/config` de tu Windows):

```
Host bomelh
  HostName <droplet-ip>
  User root
  IdentityFile ~/.ssh/bomelh
  IdentitiesOnly yes
```

Blindado SSH — desactiva login por password:

```bash
ssh bomelh
nano /etc/ssh/sshd_config
# PasswordAuthentication no
# PermitRootLogin prohibit-password
systemctl reload sshd
# Prueba en otra terminal que sigues entrando ANTES de cerrar la sesión salvavidas
```

### 8.3 Instalar Docker

```bash
curl -fsSL https://get.docker.com | sh
docker --version
docker compose version
```

### 8.4 Crear red y volúmenes externos

```bash
docker network create marketplace_net
docker volume create postgres_data
docker volume create redis_data
docker volume create certbot_certs
docker volume create certbot_www
```

### 8.5 Login a GHCR

Genera un PAT en GitHub (Settings → Developer settings → PAT classic, scope
`read:packages`) y en el droplet:

```bash
echo <PAT_ghp_xxxx> | docker login ghcr.io -u ivanrenedo --password-stdin
```

### 8.6 Copiar carpeta infra + crear .env

Desde tu Windows local:

```bash
cd F:/projects/MarketPlace
ssh bomelh "mkdir -p /opt/marketplace"
scp -r infra/ bomelh:/opt/marketplace/
```

En el droplet:

```bash
cd /opt/marketplace
cp infra/.env.example .env
nano .env         # rellena TODOS los valores reales
chmod 600 .env
```

### 8.7 DNS en Namecheap

Los 3 A records (bomelh.com, www, api) → IP del droplet. Espera propagación:

```bash
# Desde tu Windows
nslookup bomelh.com
nslookup api.bomelh.com
# deben devolver la IP del droplet
```

### 8.8 Levantar postgres + redis primero

```bash
cd /opt/marketplace
docker compose --env-file .env -f infra/docker-compose.infra.yml up -d postgres redis
docker compose --env-file .env -f infra/docker-compose.infra.yml ps
# los dos Up y (healthy)
```

### 8.8b Preinstalar extensiones Postgres non-trusted

Algunas migraciones instalan extensiones que requieren superuser (`unaccent`
hoy, cualquier otra futura como `postgis`, `pgcrypto` según config…).
Preinstálalas ahora en `marketplace` **y** `template1` para que las
migraciones no fallen en el paso 8.11 con `42883: function does not exist`.

Lista actual del proyecto:

```bash
docker exec marketplace_postgres psql -U postgres -d marketplace \
  -c "CREATE EXTENSION IF NOT EXISTS unaccent;"
docker exec marketplace_postgres psql -U postgres -d template1 \
  -c "CREATE EXTENSION IF NOT EXISTS unaccent;"
```

Ver runbook completo (con backup y rollback) en §7 → "Aplicar una migración
que instala una extensión Postgres".

### 8.9 Bootstrap TLS con Certbot

Puerto :80 debe estar libre (sin nginx aún):

```bash
ss -tulpn | grep ':80 '   # no debe listar nada
```

Ejecuta certbot standalone (todo en una sola línea):

```bash
docker run --rm -p 80:80 -v certbot_certs:/etc/letsencrypt -v certbot_www:/var/www/certbot certbot/certbot certonly --standalone --preferred-challenges http --agree-tos --no-eff-email --email digitalcorps365@gmail.com -d bomelh.com -d www.bomelh.com -d api.bomelh.com
```

Debe terminar con `Successfully received certificate.`. El cert es SAN (cubre
los 3 dominios) y vive en `/etc/letsencrypt/live/bomelh.com/`.

Verifica:

```bash
docker run --rm -v certbot_certs:/etc/letsencrypt alpine ls /etc/letsencrypt/live/bomelh.com/
# cert.pem, chain.pem, fullchain.pem, privkey.pem
```

### 8.10 Deploy inicial de backend y frontend

En cada repo (backend y frontend), en tu Windows local:

```bash
git commit --allow-empty -m "chore: trigger initial deploy"
git push origin main
```

Ve a GitHub Actions, espera verde en ambos (~5-8 min primer build).

### 8.11 Levantar nginx + certbot

```bash
cd /opt/marketplace
docker compose --env-file .env -f infra/docker-compose.infra.yml up -d nginx certbot
docker compose --env-file .env -f infra/docker-compose.infra.yml ps
# los 4 servicios Up
```

### 8.12 Ejecutar seed (primera vez)

```bash
docker exec marketplace_backend npm run seed
```

### 8.13 Verificación final

Desde tu Windows:

```bash
curl -I https://bomelh.com          # HTTP/2 200
curl -I https://api.bomelh.com      # HTTP/2 xxx (algo válido)
```

Abre `https://bomelh.com` en el navegador. Debe cargar el frontend.

---

## 9. Desarrollo local

### Backend

```bash
cd F:/projects/MarketPlace/backend
npm install
# Necesitas un Postgres local + Redis local. La forma rápida:
docker run -d --name pg-local -e POSTGRES_PASSWORD=admin -p 5432:5432 postgres:16-alpine
docker run -d --name redis-local -p 6379:6379 redis:7-alpine
# Copia .env.example → .env con valores locales
cp .env.example .env
# Aplica migraciones
npx prisma migrate deploy
# Semilla
npm run seed
# Arranca en modo dev con hot reload
npm run start:dev
```

Servidor en `http://localhost:3000/graphql`.

### Frontend

```bash
cd F:/projects/MarketPlace/frontend
npm install
# Crea .env.local con las NEXT_PUBLIC_* apuntando al backend local:
# NEXT_PUBLIC_API_URL=http://localhost:3000
# NEXT_PUBLIC_GRAPHQL_URL=http://localhost:3000/graphql
# NEXT_PUBLIC_GOOGLE_CLIENT_ID=<tu client ID de dev>
npm run dev
```

Panel en `http://localhost:3001` (o 3000, según config; puede pisar backend, ajusta puerto).

### Mobile

```bash
cd F:/projects/MarketPlace/mobile
npm install
# .env con EXPO_PUBLIC_API_URL apuntando al backend:
#   Emulador Android: http://10.0.2.2:3000
#   Dispositivo físico: http://<IP-LAN-tu-PC>:3000
npx expo start
```

Escanea el QR con Expo Go.

---

## 10. Troubleshooting común

### `P3009: migrate found failed migrations`

Migración anterior quedó marcada como failed en `_prisma_migrations`. Si la BD
del droplet está vacía, reset limpio:

```bash
docker stop marketplace_backend
docker exec -it marketplace_postgres psql -U <POSTGRES_USER> -d <POSTGRES_DB> \
  -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"
docker start marketplace_backend
```

Si hay datos reales, marca la migration como rolled back:

```bash
docker exec marketplace_backend npx prisma migrate resolve --rolled-back <migration_name>
```

### `EACCES: permission denied, mkdir '/app/src'`

Nest intentando escribir `schema.gql` en runtime. Fix ya aplicado en
`app.module.ts`: en producción `autoSchemaFile: true` (solo memoria). Si vuelve
a aparecer, revisa que la env `NODE_ENV=production` está seteada.

### `nginx: [emerg] host not found in upstream "marketplace_frontend"`

Los contenedores están en redes distintas. Verifica:

```bash
docker network inspect marketplace_net --format '{{range .Containers}}{{.Name}}{{"\n"}}{{end}}'
```

Los 5 (postgres, redis, backend, frontend, nginx) deben aparecer. Si nginx
falta:

```bash
docker network connect marketplace_net marketplace_nginx
docker restart marketplace_nginx
```

Solución definitiva: `docker compose ... up -d --force-recreate nginx`.

### `cannot load certificate .../live/api.bomelh.com/fullchain.pem`

El certificado es SAN — cubre los 3 dominios pero solo hay una carpeta
`/etc/letsencrypt/live/bomelh.com/`. Todos los server blocks del `app.conf`
deben apuntar a esa misma ruta, no a `api.bomelh.com/`.

### Certbot cuelga en "Requesting a certificate for bomelh.com..."

Let's Encrypt no llega al droplet por :80. Comprueba en orden:

1. DNS resuelve correcto: `nslookup bomelh.com` devuelve la IP del droplet.
2. UFW permite :80: `ufw status`. Si activo, `ufw allow 80/tcp`.
3. **DigitalOcean Cloud Firewall** — DO → Networking → Firewalls. Si tu droplet
   tiene un firewall asignado, revisa que HTTP (80) esté permitido desde
   `All IPv4 + All IPv6`.
4. Puerto :80 libre: `ss -tulpn | grep ':80 '` no debe listar nada mientras
   corre certbot standalone.

### `docker-proxy` bloqueando :80

Un contenedor anterior (`tmp80`, `marketplace_nginx`) ya está bindeando :80:

```bash
docker ps --format "table {{.Names}}\t{{.Ports}}" | grep ':80'
docker stop <ese-contenedor>
```

### `prisma migrate deploy` dice que falta `datasource.url`

Prisma 7 lee la URL de `prisma.config.ts`, no de `schema.prisma`. Ese fichero
debe estar en el runtime image. Verifica que el Dockerfile del backend tiene:

```
COPY --from=build /app/prisma.config.ts ./
```

### Migración con `"marketplace"."xxx"` hardcodeado

Migraciones antiguas se generaron cuando el schema local se llamaba
`marketplace`. En prod usamos `public` y esas líneas rompen. Búscalas y
elimina el prefijo:

```bash
grep -rn '"marketplace"\.' backend/prisma/migrations/
# Reemplaza "marketplace"."xxx" por "xxx" en cada match
```

### HEALTHCHECK falla con "Connection refused" pero Nest está arriba

`docker ps` muestra `(unhealthy)` aunque los logs de Nest confirman que
`Server running on http://localhost:3000`. Ocurre en imágenes Alpine: `wget`
resuelve `localhost` primero a `::1` (IPv6), y Node solo escucha en `0.0.0.0`
(IPv4). El `wget` intenta IPv6, no encuentra nada, y devuelve "Connection
refused" — el HEALTHCHECK falla mudo (ExitCode 1, Output vacío).

Fix: usar `127.0.0.1` literal en el HEALTHCHECK del Dockerfile:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --start-period=90s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/health > /dev/null 2>&1 || exit 1
```

### Frontend con "Application error" al cargar

Normalmente falla porque `NEXT_PUBLIC_API_URL` está mal horneado (build viejo).
Verifica en el bundle:

```bash
docker exec marketplace_frontend grep -c "api.bomelh.com" .next/static/chunks/*.js
```

Debe devolver >0. Si es 0, rebuild forzando pass de la variable:

```
Actions → Deploy frontend → Run workflow → Run
```

### `Cannot connect to Docker daemon` al hacer `docker ...`

Docker no está arrancado:

```bash
systemctl start docker
systemctl enable docker
```

---

## 11. Seguridad

### SSH

- Solo login por clave (`PasswordAuthentication no` en `sshd_config`).
- Clave del droplet: `~/.ssh/bomelh` en tu Windows. **Nunca sale de ahí.**
- Clave del droplet para GitHub (Deploy Key): `~/.ssh/github_deploy` en el
  propio droplet, si algún día clonas repos privados desde ahí.

### Contenedores

- Todos corren como `USER node` (no root) en el runtime.
- Backend/frontend no exponen puertos al host — solo nginx (80/443).
- Postgres/Redis no expuestos, solo accesibles dentro de `marketplace_net`.

### Secretos

- `/opt/marketplace/.env` con `chmod 600` (solo root lee).
- **NUNCA** en git. Todos los `.dockerignore` excluyen `.env*`.
- Rotar `JWT_SECRET` implica invalidar todas las sesiones activas (los usuarios tendrán que volver a loguearse).

### GitHub

- Deploy usa el `GITHUB_TOKEN` (no PAT) para push a GHCR — más seguro y auto-rotado.
- `SSH_PRIVATE_KEY` está como Secret (nunca visible tras crearlo, solo se sobreescribe/borra).
- Variables `NEXT_PUBLIC_*` son públicas por diseño (se hornean en el bundle) — no las trates como secretos.

### Backend — Guards en Nest

- `GqlAuthGuard`: JWT válido, cualquier usuario.
- `AdminGuard`: JWT + `permission = GRANTED` + rol asignado.
- `ActionsGuard`: revisa acciones (create/read/update/delete) del rol del usuario contra la operación. Usa `@RequireActions('delete')` en el resolver.
- `SuperAdminGuard`: solo rol con label `SUPER_ADMIN` (normalizado). Se usa para operaciones críticas: purgar auditoría, borrar historial de planes, exportar payments/audit.

### Cómo dar acceso admin a un nuevo usuario

1. Login normal al panel `https://bomelh.com/admin` con Google o email.
2. Otro admin (SUPER_ADMIN) le asigna un rol desde `/admin/roles` y le habilita `permission = GRANTED`.
3. El nuevo admin ya puede entrar y hacer lo que su rol permita.

### Renovación TLS

- El servicio `certbot` del compose corre `certbot renew` cada 12h.
- Renueva automáticamente a los <30 días de expirar.
- Tras renovar, hay que recargar nginx para que use el nuevo cert:
  ```bash
  docker exec marketplace_nginx nginx -s reload
  ```
  (esto lo puedes automatizar con un cron externo si te preocupa).

---

## 12. Roadmap / deuda técnica

Cosas pendientes anotadas de sesiones anteriores:

### Prioritario

- **Backups automáticos**: snapshot semanal DO (~$2.4/mes) + cron diario de
  `pg_dump` a Spaces. **Sin esto un rm accidental cuesta el negocio.**

### Recomendado

- **Monitoring externo**: [uptimerobot.com](https://uptimerobot.com) gratis
  para ping a `https://bomelh.com` cada 5 min con aviso por email.
- **Migración legacy `/uploads/*` → Spaces**: script one-shot que suba los
  ficheros antiguos y reescriba URLs en BD. Solo relevante si había datos
  reales antes de la migración a Spaces.

### Nice-to-have

- **CI para el mobile**: EAS Build automático en push a `main`.
- **Staging environment** en un droplet más chico para probar antes de prod.
- **Alertas de errores** con Sentry o similar en backend.
- **Convertir carpeta infra local en repo `anuncios-infra`** con su propio
  workflow (`scp` + `docker compose reload`).

---

## Anexo: Cheat-sheet de un vistazo

```
# Estado
ssh bomelh
docker ps --format "table {{.Names}}\t{{.Status}}"

# Logs
docker logs -f marketplace_backend
docker logs -f marketplace_frontend
docker logs marketplace_nginx --tail 50

# Deploy
git push origin main   # (desde tu Windows, en backend o frontend)

# Seed
docker exec marketplace_backend npm run seed

# Migraciones (se aplican solas al arrancar; forzar:)
docker exec marketplace_backend npx prisma migrate deploy

# Backup Postgres
docker exec marketplace_postgres pg_dump -U $POSTGRES_USER $POSTGRES_DB \
  | gzip > /root/backup-$(date +%Y%m%d).sql.gz

# Reload nginx (tras cambio en app.conf)
scp infra/nginx/conf.d/app.conf bomelh:/opt/marketplace/infra/nginx/conf.d/
ssh bomelh "docker exec marketplace_nginx nginx -s reload"

# Reiniciar servicios individuales
docker restart marketplace_backend
docker restart marketplace_frontend
docker restart marketplace_nginx

# Ver certificados
docker run --rm -v certbot_certs:/etc/letsencrypt alpine \
  ls /etc/letsencrypt/live/bomelh.com/

# psql interactivo
docker exec -it marketplace_postgres psql -U $POSTGRES_USER -d $POSTGRES_DB
```

---

# Con el móvil conectado por USB (depuración USB activada) o en emulador:

eas build:run --platform android --profile preview

# 1) Descarga el APK del último build preview

eas build:list --platform android --profile preview --limit 1

# 2) Descárgalo con curl o el navegador y luego:

adb install -r C:\Users\Usuario\Downloads\application-72a1baa0-ecb7-433d-abf4-6088ba527f4e.apk

**Fin del briefing.** Si algo no cuadra o encuentras algo mal, actualiza este
documento — es la fuente única de verdad para la operación del sistema.
