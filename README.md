# Laravel + Docker Local Development Guide (WSL + Traefik + phpMyAdmin)

A handy, reusable reference for running **Laravel** projects locally inside **WSL + Docker** behind a shared **Traefik reverse proxy (`_proxy`)** using clean `.localhost` domains—covering both **MySQL (Docker)** and **SQLite (Shared Hosting)** setups.

---

## Table of Contents

 1. [Architecture Overview](#1-architecture-overview)
 2. [Why This Standard? (Key Decisions)](#2-why-this-standard-key-decisions)
 3. [Project Standard: Hybrid Root + `docker/`](#3-project-standard-hybrid-root--docker)
 4. [Shared Infrastructure (`_proxy` & phpMyAdmin)](#4-shared-infrastructure-_proxy--phpmyadmin)
 5. [Setup A: New Laravel Project (PHP 8.5 + MySQL 8.4)](#5-setup-a-new-laravel-project-php-85--mysql-84)
 6. [Setup B: Existing Laravel Project (SQLite + Shared Hosting)](#6-setup-b-existing-laravel-project-sqlite--shared-hosting)
 7. [Frontend Assets (Node & Vite via Docker)](#7-frontend-assets-node--vite-via-docker)
 8. [Managing Databases with `http://pma.localhost`](#8-managing-databases-with-httppmalocalhost)
 9. [Common Issues & Troubleshooting](#9-common-issues--troubleshooting)
10. [Daily Command Cheat Sheet](#10-daily-command-cheat-sheet)

---

## 1. Architecture Overview

Instead of binding every project to different ports (`:8000`, `:8001`, `:8080`), a single shared **Traefik** container (`proxy-traefik-1`) listens on **port 80** and routes requests based on the hostname:

* `http://<project>.localhost` → routes to that project's Nginx (`web`) container.
* `http://pma.localhost` → routes to the shared phpMyAdmin (`proxy-phpmyadmin-1`) container.

Each project keeps its own **private Docker network** (`<project>_default`) for internal communication (`app` ↔ `mysql`), while only exposing `web` (and optionally `mysql` in dev) to the external **`proxy`** network.

```text
Browser (Windows)
  │
  ├── http://adishakticlasses.localhost ──► proxy-traefik-1 (:80) ──► adishakticlasses-web-1
  └── http://pma.localhost              ──► proxy-traefik-1 (:80) ──► proxy-phpmyadmin-1
                                                                            │
                                                      (via `proxy` network) ▼
                                                              adishakticlasses-mysql-1
```

---

## 2. Why This Standard? (Key Decisions)

| Decision | Why We Do It |
| :--- | :--- |
| **Use `compose.dev.yaml` overlay** | Keeps `compose.yaml` clean and generic (safe to commit/deploy). All local-only overrides (`APP_URL`, `APP_DEBUG`, Traefik labels, `proxy` network) live in `compose.dev.yaml`, so you never accidentally ship local settings to production. |
| **Use `.localhost` instead of `.test`** | Modern browsers and Windows/WSL resolve `*.localhost` to `127.0.0.1` automatically—no need to edit the Windows `hosts` file. |
| **Use `node:26-slim` one-off containers** | Avoids installing Node.js globally in WSL, prevents version conflicts between projects, and keeps containers lightweight. Passing `-u $(id -u):$(id -g)` ensures `node_modules/` and `public/build/` are owned by your WSL user, not `root`. |
| **Attach `mysql` to `proxy` in `compose.dev.yaml`** | Allows `http://pma.localhost` to connect to any project's database permanently across restarts without exposing MySQL ports to the host machine or modifying `compose.yaml`. |
| **Hybrid Root + `docker/` structure** | Placing `compose.yaml`, `compose.dev.yaml`, `Dockerfile`, and `.dockerignore` at the root follows Docker conventions (commands work from root without extra `-f` flags), while keeping supporting configs (`nginx/`, `php/`) organized inside `docker/`. |
| **`WORKDIR /var/www/html` vs `/var/www`** | Official PHP images default to `/var/www/html`. Either works identically as long as `Dockerfile`, `compose.yaml` volumes, and `docker/nginx/default.conf` all match the same path. |

---

## 3. Project Standard: Hybrid Root + `docker/`

```text
myproject/
├── compose.yaml          # Base services (generic, no local proxy settings)
├── compose.dev.yaml      # Local Traefik labels, APP_DEBUG, proxy network
├── Dockerfile            # PHP-FPM + extensions + Composer
├── .dockerignore         # Excludes .git, .env, vendor, node_modules from build
└── docker/
    └── nginx/
        └── default.conf  # Nginx server block pointing to /public
```

> **Note for Shared Hosting projects (no Docker in production):** Add `compose.yaml`, `compose.dev.yaml`, `Dockerfile`, `.dockerignore`, and `docker/` to `.gitignore` (or `.git/info/exclude`) so they stay out of your repo and production uploads.

---

## 4. Shared Infrastructure (`_proxy` & phpMyAdmin)

* **Port 80 conflict:** `proxy-traefik-1` binds to port `80`. If you have local XAMPP (`my-xampp`) running, stop it before starting Docker projects.
* **Verify phpMyAdmin is routed to `pma.localhost`:**

  ```bash
  docker inspect proxy-phpmyadmin-1 --format '{{index .Config.Labels "traefik.http.routers.pma.rule"}}'
  ```

  If it still says `Host(\`pma.test\`)`, update it in `\~/\_proxy/compose.yaml\` to:

  ```yaml
  - "traefik.http.routers.pma.rule=Host(`pma.localhost`)"
  ```

  Then apply the change:

  ```bash
  cd ~/_proxy && docker compose up -d
  ```

---

## 5. Setup A: New Laravel Project (PHP 8.5 + MySQL 8.4)

Example project name: **`adishakticlasses.in`** (slug: `adishakticlasses`).

### Step 1: Create folders and Docker config files

```bash
mkdir -p ~/projects/adishakticlasses.in/docker/nginx
cd ~/projects/adishakticlasses.in
```

**`Dockerfile`** (at root):

```dockerfile
FROM php:8.5-fpm-alpine

RUN apk add --no-cache \
    git unzip curl libpng-dev libzip-dev oniguruma-dev icu-dev \
    && docker-php-ext-install pdo pdo_mysql mbstring zip gd intl bcmath

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
```

**`.dockerignore`** (at root):

```text
.git
.env
node_modules
vendor
storage/logs/*
public/build
```

**`docker/nginx/default.conf`**:

```nginx
server {
    listen 80;
    index index.php index.html;
    root /var/www/html/public;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass app:9000;
        fastcgi_index index.php;
        include fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

**`compose.yaml`** (at root):

```yaml
name: adishakticlasses

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    working_dir: /var/www/html
    volumes:
      - .:/var/www/html
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - default

  web:
    image: nginx:alpine
    restart: unless-stopped
    volumes:
      - .:/var/www/html
      - ./docker/nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      - app
    networks:
      - default

  mysql:
    image: mysql:8.4
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: ${DB_DATABASE:-adishakticlasses}
      MYSQL_USER: ${DB_USERNAME:-adishakti}
      MYSQL_PASSWORD: ${DB_PASSWORD:-local-development}
      MYSQL_RANDOM_ROOT_PASSWORD: "yes"
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "MYSQL_PWD=\"$$MYSQL_PASSWORD\" mysql -h 127.0.0.1 -u \"$$MYSQL_USER\" \"$$MYSQL_DATABASE\" -e 'SELECT 1'"]
      interval: 5s
      timeout: 5s
      retries: 30
    networks:
      - default

volumes:
  mysql_data:
    name: adishakticlasses_mysql_data

networks:
  default:
```

**`compose.dev.yaml`** (at root):

```yaml
x-dev-env: &dev-env
  APP_ENV: local
  APP_DEBUG: ${APP_DEBUG:-true}
  APP_URL: http://adishakticlasses.localhost
  DB_CONNECTION: mysql
  DB_HOST: mysql
  DB_PORT: "3306"
  DB_DATABASE: ${DB_DATABASE:-adishakticlasses}
  DB_USERNAME: ${DB_USERNAME:-adishakti}
  DB_PASSWORD: ${DB_PASSWORD:-local-development}

services:
  app:
    environment: *dev-env

  web:
    networks:
      - default
      - proxy
    labels:
      - "traefik.enable=true"
      - "traefik.docker.network=proxy"
      - "traefik.http.routers.adishakticlasses.rule=Host(`adishakticlasses.localhost`)"
      - "traefik.http.routers.adishakticlasses.entrypoints=web"
      - "traefik.http.services.adishakticlasses.loadbalancer.server.port=80"

  mysql:
    networks:
      - default
      - proxy

networks:
  default:
  proxy:
    external: true
```

### Step 2: Build the image & install Laravel

> **Why `/tmp/laravel`?** `composer create-project` refuses to run in a directory that already contains files (`compose.yaml`, `Dockerfile`, etc.). Installing to `/tmp/laravel` inside the container and copying with `cp -a` cleanly copies all files—including hidden ones like `.env` and `.gitignore`.

```bash
# Build the PHP 8.5 image
docker compose -f compose.yaml -f compose.dev.yaml build app

# Install fresh Laravel and copy into /var/www/html
docker compose -f compose.yaml -f compose.dev.yaml run --rm -u $(id -u):$(id -g) app \
  sh -c "composer create-project laravel/laravel /tmp/laravel && cp -a /tmp/laravel/. /var/www/html/ && rm -rf /tmp/laravel"
```

### Step 3: Start containers, fix permissions & run migrations

```bash
# Start all services
docker compose -f compose.yaml -f compose.dev.yaml up -d

# Fix permissions so PHP-FPM (www-data) can write to storage/ and bootstrap/cache/
docker compose -f compose.yaml -f compose.dev.yaml exec app chown -R www-data:www-data storage bootstrap/cache
docker compose -f compose.yaml -f compose.dev.yaml exec app chmod -R ug+rwx storage bootstrap/cache

# Run MySQL migrations and link storage
docker compose -f compose.yaml -f compose.dev.yaml exec -u $(id -u):$(id -g) app php artisan migrate
docker compose -f compose.yaml -f compose.dev.yaml exec -u $(id -u):$(id -g) app php artisan storage:link
```

*(Optional: remove the unused `database/database.sqlite` file created by Composer: `rm -f database/database.sqlite`.)*

---

## 6. Setup B: Existing Laravel Project (SQLite + Shared Hosting)

For projects deployed to shared hosting without Docker in production, no `mysql` service or database volume is needed.

### Step 1: Minimal `Dockerfile` (with `pdo_sqlite`)

```dockerfile
FROM php:8.4-fpm-alpine

RUN apk add --no-cache \
    git unzip curl sqlite-dev libpng-dev libzip-dev oniguruma-dev \
    && docker-php-ext-install pdo pdo_sqlite mbstring zip gd

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
```

*(Use the same `docker/nginx/default.conf` as Setup A, and omit the `mysql` service from `compose.yaml` and `compose.dev.yaml`. Set `DB_CONNECTION: sqlite` in `compose.dev.yaml`.)*

### Step 2: Bootstrap the cloned repo

```bash
cp .env.example .env
touch database/database.sqlite

docker compose -f compose.yaml -f compose.dev.yaml up -d --build
docker compose -f compose.yaml -f compose.dev.yaml exec -u $(id -u):$(id -g) app composer install
docker compose -f compose.yaml -f compose.dev.yaml exec -u $(id -u):$(id -g) app php artisan key:generate
docker compose -f compose.yaml -f compose.dev.yaml exec app chown -R www-data:www-data storage bootstrap/cache database/database.sqlite
docker compose -f compose.yaml -f compose.dev.yaml exec -u $(id -u):$(id -g) app php artisan migrate
docker compose -f compose.yaml -f compose.dev.yaml exec -u $(id -u):$(id -g) app php artisan storage:link
```

### Shared Hosting Deployment Reminders

* **Do not upload:** `compose.yaml`, `compose.dev.yaml`, `Dockerfile`, `.dockerignore`, `docker/`, or `node_modules/`.
* **Always run `npm run build`** locally via Docker before uploading so `public/build/` is ready.
* Ensure `storage/`, `bootstrap/cache/`, and `database/database.sqlite` are writable by PHP on the host.

---

## 7. Frontend Assets (Node & Vite via Docker)

Use one-off **`node:26-slim`** containers from your project root:

```bash
# Install npm packages
docker run --rm -u $(id -u):$(id -g) -v "$(pwd)":/app -w /app node:26-slim npm install

# Build production assets (writes to public/build/)
docker run --rm -u $(id -u):$(id -g) -v "$(pwd)":/app -w /app node:26-slim npm run build

# Watch mode during active frontend development
docker run --rm -u $(id -u):$(id -g) -v "$(pwd)":/app -w /app node:26-slim npm run build -- --watch
```

---

## 8. Managing Databases with `http://pma.localhost`

A single phpMyAdmin container can connect to **every** project's MySQL container as long as that project's `mysql` service is attached to the `proxy` network in `compose.dev.yaml`:

```yaml
services:
  mysql:
    networks:
      - default
      - proxy

networks:
  default:
  proxy:
    external: true
```

### Login Details

1. Find the exact running MySQL container name and verify `proxy` is attached:

   ```bash
   docker ps --format "table {{.Names}}\t{{.Networks}}" | grep mysql
   ```
2. Open **`http://pma.localhost`** and enter:
   * **Server:** The exact container name (e.g., `adishakticlasses-mysql-1` or `arundhatijewellers-mysql-1`) — *never* `localhost`, `127.0.0.1`, or just `mysql`.
   * **Username:** Project's `MYSQL_USER` (e.g., `adishakti` or `arundhati`).
   * **Password:** Project's `MYSQL_PASSWORD` (default: `local-development`).

---

## 9. Common Issues & Troubleshooting

### 1. `ErrorException: tempnam(): file created in the system's temporary directory`

* **Cause:** `storage/` or `bootstrap/cache/` is owned by your WSL user instead of `www-data`, so PHP-FPM cannot write compiled Blade views or cache files.
* **Fix:**

  ```bash
  docker compose -f compose.yaml -f compose.dev.yaml exec app chown -R www-data:www-data storage bootstrap/cache
  docker compose -f compose.yaml -f compose.dev.yaml exec app chmod -R ug+rwx storage bootstrap/cache
  ```

### 2. `php_network_getaddresses: getaddrinfo for <container> failed` in phpMyAdmin

* **Cause:** The MySQL container is only on its private `<project>_default` network and is not attached to `proxy`.
* **Fix (immediate):**

  ```bash
  docker network connect proxy <mysql-container-name>
  ```
* **Fix (permanent):** Add `proxy` under `services.mysql.networks` in `compose.dev.yaml` and run `docker compose -f compose.yaml -f compose.dev.yaml up -d`.

### 3. `WARN: volume "<project>_mysql_data" already exists but was not created by Docker Compose`

* **Cause:** You created or migrated the volume manually earlier, so it lacks Compose metadata labels. Your data is safe and unaffected.
* **Fix (optional, silences warning & prevents accidental deletion on `down -v`):**

  ```yaml
  volumes:
    mysql_data:
      external: true
      name: <project>_mysql_data
  ```

### 4. `Could not open input file: artisan`

* **Cause:** Running `php artisan` before Laravel files were copied into `/var/www/html/`.
* **Fix:** Verify with `ls -la` and run the `composer create-project` + `cp -a` command from Step 2 of Setup A.

---

## 10. Daily Command Cheat Sheet

```bash
# Start project with dev overrides
docker compose -f compose.yaml -f compose.dev.yaml up -d

# Stop project containers (keeps database volumes intact)
docker compose -f compose.yaml -f compose.dev.yaml down

# Run Artisan command
docker compose -f compose.yaml -f compose.dev.yaml exec -u $(id -u):$(id -g) app php artisan <command>

# Run Composer command
docker compose -f compose.yaml -f compose.dev.yaml exec -u $(id -u):$(id -g) app composer <command>

# Check running MySQL containers and their networks
docker ps --format "table {{.Names}}\t{{.Networks}}" | grep mysql

# Inspect a Docker network
docker network inspect <project>_default
```
