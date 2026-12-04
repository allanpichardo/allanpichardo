## Dockerized WordPress (Theme Development)

This repository is a WordPress theme. The Docker setup mounts this directory as a theme inside a WordPress container and includes Redis for object caching.

### Quick start

1) Create a local env file:

```bash
cp .env.example .env
```

2) Start the stack:

```bash
docker compose up -d
```

3) Open the installer:

```
http://localhost:8080
```

4) Activate the theme in wp-admin:
- Appearance → Themes → "Allan Pichardo"

### Optional: automate install + theme + Redis cache

Run the WP-CLI helper (uses values from `.env`):

```bash
docker compose --profile tools up --exit-code-from wpcli
```

### Notes
- Theme path inside the container: `/var/www/html/wp-content/themes/allanpichardo`
- If you rename the folder, update `WP_THEME_SLUG` in `.env` to match.
- Redis is enabled via `WP_REDIS_*` constants in `wp-config.php` (set by the container).
- PHP runtime and WordPress memory limits are configured via `docker/php.ini` (mounted into both `wordpress` and `wpcli`) and `PHP_MEMORY_LIMIT`, `WP_MEMORY_LIMIT`, and `WP_MAX_MEMORY_LIMIT` in `.env` (all default to `512M`). On an existing deployment, recreating containers with `docker compose up -d` applies updated limits without modifying the `wordpress_data` volume.
- Update versions, ports, and credentials in `.env` as needed.

### Upgrading an existing deployment (e.g., homelab)

Because `/var/www/html` is persisted in the `wordpress_data` named volume, updating `WORDPRESS_IMAGE` upgrades PHP immediately but the official WordPress entrypoint will **not** overwrite existing WordPress core files in the volume. To upgrade WordPress core safely while preserving your database, `wp-config.php`, plugins, and uploads:

1) Back up the database first:

```bash
docker compose exec -T db sh -c 'mysqldump -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"' > backup-$(date +%F).sql
```

2) Update `WORDPRESS_IMAGE` and `WPCLI_IMAGE` in `.env`, pull the new images, and recreate the stack:

```bash
docker compose pull
docker compose --profile tools pull wpcli
docker compose up -d
```

3) Update WordPress core and database schema inside the persistent volume, then flush Redis:

```bash
docker compose --profile tools run --rm --no-deps --entrypoint wp wpcli core update --version=7.1.5 --force
docker compose --profile tools run --rm --no-deps --entrypoint wp wpcli core update-db
docker compose --profile tools run --rm --no-deps --entrypoint wp wpcli redis flush
```

4) Verify versions, checksums, and plugin status:

```bash
docker compose exec wordpress php -v
docker compose --profile tools run --rm --no-deps --entrypoint wp wpcli core version
docker compose --profile tools run --rm --no-deps --entrypoint wp wpcli core verify-checksums
docker compose --profile tools run --rm --no-deps --entrypoint wp wpcli plugin list
```
