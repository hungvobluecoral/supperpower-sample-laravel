# Local MySQL Docker Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a Docker-based MySQL 8 database for local development and switch Laravel's local environment defaults from SQLite to MySQL.

**Architecture:** Keep Laravel running directly on the host machine and run only MySQL in Docker through a root-level `docker-compose.yml`. Store the local connection defaults in `.env` and `.env.example`, then document the startup order so developers bring up MySQL before running migrations or `composer setup`.

**Tech Stack:** Laravel 13, Docker Compose, MySQL 8, PHP 8.3, host-based Laravel runtime

---

## File Structure / Responsibility Map

### Create

- `docker-compose.yml` — local-only MySQL 8 container definition with persistent storage

### Modify

- `.env` — local developer connection settings for MySQL (`gitignored`, not committed)
- `.env.example` — tracked default environment template for MySQL local setup
- `README.md` — local development instructions for starting MySQL and migrating the app

## Task 1: Add the local MySQL compose service

**Files:**
- Create: `docker-compose.yml`

- [ ] **Step 1: Write the failing test**

Run:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
docker compose config
```

Expected: FAIL with a message equivalent to `no configuration file provided: not found` because `docker-compose.yml` does not exist yet.

- [ ] **Step 2: Run test to verify it fails**

Run:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
docker compose config
```

Expected: FAIL for the missing compose file, not for YAML syntax.

- [ ] **Step 3: Write minimal implementation**

Create `docker-compose.yml` with:

```yaml
services:
  mysql:
    image: mysql:8
    container_name: pos-mysql
    restart: unless-stopped
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: pos
      MYSQL_USER: pos
      MYSQL_PASSWORD: pos
    volumes:
      - pos-mysql-data:/var/lib/mysql

volumes:
  pos-mysql-data:
```

- [ ] **Step 4: Run test to verify it passes**

Run:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
docker compose config
```

Expected: PASS and print a normalized compose configuration containing the `mysql` service and `pos-mysql-data` volume.

- [ ] **Step 5: Commit**

```bash
git add docker-compose.yml
git commit -m "feat: add local mysql compose service"
```

## Task 2: Switch local environment defaults to MySQL

**Files:**
- Modify: `.env`
- Modify: `.env.example`

- [ ] **Step 1: Write the failing test**

Run:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
grep -E '^(DB_CONNECTION|DB_HOST|DB_PORT|DB_DATABASE|DB_USERNAME|DB_PASSWORD)=' .env .env.example
php artisan about | grep 'Database .. sqlite'
```

Expected:

- `grep` shows `.env` and `.env.example` are still using `DB_CONNECTION=sqlite`
- `php artisan about` still reports `Database .. sqlite`

- [ ] **Step 2: Run test to verify it fails**

Run:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
grep -E '^(DB_CONNECTION|DB_HOST|DB_PORT|DB_DATABASE|DB_USERNAME|DB_PASSWORD)=' .env .env.example
php artisan about | grep 'Database .. sqlite'
```

Expected: PASS for the reproduction because the current local defaults are still SQLite, proving the environment has not been switched yet.

- [ ] **Step 3: Write minimal implementation**

Update `.env` to:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=pos
DB_USERNAME=pos
DB_PASSWORD=pos
```

Update `.env.example` to:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=pos
DB_USERNAME=pos
DB_PASSWORD=pos
```

Leave the existing `SESSION_DRIVER=database`, `CACHE_STORE=database`, and `QUEUE_CONNECTION=database` settings unchanged.

- [ ] **Step 4: Run test to verify it passes**

Run:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
grep -E '^(DB_CONNECTION|DB_HOST|DB_PORT|DB_DATABASE|DB_USERNAME|DB_PASSWORD)=' .env .env.example
php artisan about | grep 'Database .. mysql'
```

Expected:

- both files show MySQL values
- `php artisan about` reports `Database .. mysql`

- [ ] **Step 5: Commit**

```bash
git add .env.example
git commit -m "chore: switch local defaults to mysql"
```

## Task 3: Document the local database startup workflow

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Write the failing test**

Run:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
rg -n "docker compose up -d|MYSQL|php artisan migrate|php8.3-mysql|pdo_mysql" README.md
```

Expected: FAIL with no matches because the current README is the default Laravel skeleton and does not document the local MySQL Docker workflow.

- [ ] **Step 2: Run test to verify it fails**

Run:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
rg -n "docker compose up -d|MYSQL|php artisan migrate|php8.3-mysql|pdo_mysql" README.md
```

Expected: FAIL with exit code 1 due to missing setup instructions.

- [ ] **Step 3: Write minimal implementation**

Replace the default Laravel README content with a project-focused local setup section that includes:

````md
# POS

## Local database

This project uses MySQL 8 for local development through Docker Compose.

### Start the database

```bash
docker compose up -d
```

### Laravel database settings

Local defaults:

- DB_CONNECTION=mysql
- DB_HOST=127.0.0.1
- DB_PORT=3306
- DB_DATABASE=pos
- DB_USERNAME=pos
- DB_PASSWORD=pos

### First-time setup

```bash
composer install
cp .env.example .env
php artisan key:generate
docker compose up -d
php artisan migrate
```

### Host PHP requirement

Laravel must have the MySQL PDO extension available on the host. For PHP 8.3 on Ubuntu/Debian, install:

```bash
sudo apt install php8.3-mysql
```

After installing the extension, restart any PHP services you use for local development and verify with:

```bash
php -m | grep -Ei 'pdo_mysql|mysqlnd'
```
````

- [ ] **Step 4: Run test to verify it passes**

Run:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
rg -n "docker compose up -d|php artisan migrate|php8.3-mysql|pdo_mysql" README.md
```

Expected: PASS with matches for the startup flow and the host PHP MySQL extension requirement.

- [ ] **Step 5: Commit**

```bash
git add README.md
git commit -m "docs: add local mysql setup guide"
```

## Final verification

- [ ] Validate the compose definition:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
docker compose config
```

Expected: PASS with normalized compose output.

- [ ] Validate the host PHP MySQL extension:

```bash
php -m | grep -Ei 'pdo_mysql|mysqlnd'
```

Expected: PASS with either `pdo_mysql` or `mysqlnd` present. If it fails, install the host extension first:

```bash
sudo apt install php8.3-mysql
```

- [ ] Validate Laravel resolves the MySQL driver from local env:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
php artisan about | grep 'Database .. mysql'
```

Expected: PASS and show `Database .. mysql`.

- [ ] Validate migration and live DB connectivity:

```bash
cd /home/hung/Desktop/Dev_BlueCoral/superpowers/POS
docker compose up -d
php artisan migrate --force
php artisan db:show --database=mysql
```

Expected: PASS with the MySQL container running, migrations applied, and Laravel able to query the database.
