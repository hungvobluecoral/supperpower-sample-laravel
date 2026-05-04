# Local MySQL Docker Design

## Overview

This document defines the local database setup for the POS project. The goal is to replace the current non-working SQLite local setup with a Docker-based MySQL 8 instance while keeping the Laravel application running directly on the host machine.

## Goals

- Provide a working local database for the Laravel app.
- Keep application runtime outside Docker.
- Use `docker compose` to run MySQL 8 only.
- Align local `.env` and `.env.example` with the selected MySQL setup.
- Support Laravel migrations, sessions, cache, and queue tables using MySQL.

## Confirmed Scope

- Add a root-level `docker-compose.yml`.
- Add one MySQL 8 service only.
- Use database `pos`, user `pos`, password `pos`.
- Update `.env` to use MySQL immediately.
- Update `.env.example` to use MySQL defaults for new developers.
- Keep port mapping at `3306:3306`.

## Out of Scope

- Dockerizing the Laravel app.
- Adding phpMyAdmin or Adminer.
- Adding startup wait scripts, healthcheck orchestration, or custom automation.
- Production deployment configuration.

## Architecture

### Runtime split

- Laravel app runs directly on the host machine.
- MySQL runs in Docker via `docker compose`.

This keeps the PHP/Laravel developer loop unchanged while making the database reproducible and isolated.

### Compose service

The compose file contains a single `mysql` service based on `mysql:8`.

Required characteristics:

- published port `3306:3306`
- named Docker volume for `/var/lib/mysql`
- environment variables for root password, app database, app user, and app password

## Application Configuration

### .env

Local environment values should be changed to:

- `DB_CONNECTION=mysql`
- `DB_HOST=127.0.0.1`
- `DB_PORT=3306`
- `DB_DATABASE=pos`
- `DB_USERNAME=pos`
- `DB_PASSWORD=pos`

Because the application currently uses database-backed session, cache, and queue settings, this change is required before migrations and runtime features can work correctly.

### .env.example

The example environment file should be updated to the same MySQL defaults so new local setups are consistent with the project's intended developer workflow.

## Local Workflow

1. Start MySQL with `docker compose up -d`.
2. Run `php artisan migrate`.
3. Start the Laravel app normally on the host.

Expected result:

- Laravel connects to MySQL successfully.
- Migrations create the required application and framework tables.
- Database-backed session, cache, and queue settings become usable.

## Error Handling

- If port `3306` is already in use, `docker compose up -d` should fail clearly and the developer must free the port or intentionally change the mapping later.
- If MySQL is not ready yet, `php artisan migrate` may fail on the first attempt. This version does not add retry scripts or wait orchestration.
- If Laravel still cannot connect after the container is running, the first checks should be `.env`, container status, and local port exposure.

## Verification

Verification for this setup should confirm:

1. `docker compose up -d` starts the MySQL container successfully.
2. Laravel resolves the configured MySQL connection from `.env`.
3. `php artisan migrate` completes successfully.
4. A runtime command that touches the database no longer fails due to the previous SQLite configuration path.

## Implementation Notes

- Keep the compose file focused on local development only.
- Do not add extra services that are not needed for the current goal.
- Prefer named volumes so database state survives container restarts.
- Preserve the current host-based Laravel workflow and only replace the broken database layer.
