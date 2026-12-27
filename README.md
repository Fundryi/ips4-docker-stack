# IPS4 and IPS5 Docker Stack

Production-ready Docker Compose setup for Invision Community 4 and 5 with MySQL 8.4, Redis 7, PHP-FPM, Nginx, and automatic SSL via Let's Encrypt.

## Choose the Version

| `IPS_VERSION` | Invision Community | PHP | PHP image | Default data folder |
|---------------|--------------------|-----|-----------|---------------------|
| `4` (default) | 4.7 | 8.2 | `php:ips4` | `/srv/docker-data/ips4` |
| `5` | 5 | 8.4 | `php:ips5` | `/srv/docker-data/ips5` |

Set `IPS_VERSION` in `.env` once, for a new site. It does not upgrade a site: with `IPS_VERSION=5` a running IPS4 site shows error 500 on every page until you set it back to `4`. The data stays intact. Without the line the stack runs version 4. For version 5 MySQL runs without the binary log, everything else is the same. Both versions can run [on one server](#ips4-and-ips5-on-one-server).

## Features

- **Full IPS4 and IPS5 Support** - PHP 8.2 or 8.4 with all required extensions + ionCube Loader
- **High Performance** - Redis caching, OPcache, optimized MySQL
- **Automatic SSL** - Let's Encrypt with auto-renewal (DNS or HTTP challenge)
- **Cloudflare Tunnel** - External access without opening ports, with auto-provisioning
- **Automated Backups** - Configurable MySQL backup service with retention
- **Task Scheduler** - Built-in IPS cron service
- **Fresh Deploy Ready** - Auto-seeds setup files on first boot
- **Configurable Data Path** - `DATA_DIR` env var for flexible storage location

## Quick Start

```bash
# 1. Setup environment
cp .env.example .env
nano .env  # Set IPS_VERSION and your passwords

# 2. Start (pulls pre-built images from ghcr.io)
docker compose up -d

# 3. Access
open http://localhost
```

To build from source instead of pulling pre-built images:

```bash
docker compose up -d --build
```

The stack runs on linux/amd64 only. The PHP image loads the x86-64 ionCube Loader, also when you build it yourself.

## Services

| Service | Description | Profile | Port |
|---------|-------------|---------|------|
| `db-init` | MySQL data directory ownership fix | _(always)_ | - |
| `db` | MySQL 8.4 | _(always)_ | 3306 |
| `redis-init` | Redis data directory ownership fix | _(always)_ | - |
| `redis` | Redis 7 | _(always)_ | 6379 |
| `web-init` | Seeds IPS placeholder files on fresh deploy | _(always)_ | - |
| `php` | PHP-FPM 8.2 or 8.4 with IPS extensions | _(always)_ | 9000 |
| `nginx` | Web server (HTTP only) | `http` | 80 |
| `nginx-https` | Web server (HTTPS) | `https` | 80, 443 |
| `certbot` | SSL certificate renewal | `https` | - |
| `nginx-reload` | Daily nginx reload for cert pickup | `https` | - |
| `db-backup` | Automated MySQL backups | `backup` | - |
| `cron` | IPS task scheduler (runs every 60s) | `cron` | - |
| `cloudflared` | Cloudflare Tunnel for external access | `tunnel` | - |
| `cf-devmode` | Keeps Cloudflare dev mode enabled | `tunnel-devmode` | - |

## Nginx Config Files

- `nginx/http.conf` is a static config for the HTTP profile.
- `nginx/https.conf.template` is intentionally a template because it uses `${DOMAIN}` values at runtime.
- In `compose.yaml`, the HTTPS service mounts it to `/etc/nginx/templates/default.conf.template`; the official nginx entrypoint renders it into `/etc/nginx/conf.d/default.conf` on container start.

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `IPS_VERSION` | `4` | Invision Community version, `4` or `5` (see above) |
| `DATA_DIR` | `/srv/docker-data/ips4` or `ips5` | Base path for all persistent volumes |
| `MYSQL_PASSWORD` | - | MySQL user password (required) |
| `MYSQL_ROOT_PASSWORD` | - | MySQL root password (required) |
| `HTTP_PORT` | `80` | HTTP port |
| `HTTPS_PORT` | `443` | HTTPS port. The `https` profile redirects to 443, whatever is set here |
| `COMPOSE_PROFILES` | `http,cron,backup` | Comma-separated profiles (see below) |
| `DOMAIN` | `example.com` | Domain for SSL certificate |
| `CERTBOT_EMAIL` | - | Email for Let's Encrypt notifications |
| `CLOUDFLARE_API_TOKEN` | - | Cloudflare API token for DNS challenge |
| `IPS_TASK_KEY` | - | IPS task key from ACP (for cron profile) |
| `BACKUP_INTERVAL_HOURS` | `1` | Hours between database backups |
| `BACKUP_RETENTION_DAYS` | `7` | Delete backups older than N days |

### PHP / PHP-FPM Tuning (optional)

Baked defaults in `php/php.ini` and `php/www.conf` are production-ready for IPS4 and IPS5. Override at runtime by setting any of the vars below on the `php` service in a `compose.override.yaml` in the project root. A line in `.env` alone has no effect. Unset vars = baked defaults apply.

```yaml
services:
  php:
    environment:
      PHP_MEMORY_LIMIT: 2048M
```

| Variable | Maps to | Baked default |
|----------|---------|---------------|
| `PHP_MEMORY_LIMIT` | `memory_limit` | `1024M` |
| `PHP_UPLOAD_MAX_FILESIZE` | `upload_max_filesize` | `512M` |
| `PHP_POST_MAX_SIZE` | `post_max_size` | `512M` |
| `PHP_MAX_EXECUTION_TIME` | `max_execution_time` | `300` |
| `PHP_MAX_INPUT_TIME` | `max_input_time` | `300` |
| `PHP_MAX_INPUT_VARS` | `max_input_vars` | `20000` |
| `PHP_DATE_TIMEZONE` | `date.timezone` | `UTC` |
| `PHP_DISPLAY_ERRORS` | `display_errors` | `Off` |
| `PHP_OPCACHE_MEMORY_CONSUMPTION` | `opcache.memory_consumption` | `512` |
| `PHP_OPCACHE_MAX_ACCELERATED_FILES` | `opcache.max_accelerated_files` | `100000` |
| `PHP_OPCACHE_VALIDATE_TIMESTAMPS` | `opcache.validate_timestamps` | `1` |
| `PHP_OPCACHE_REVALIDATE_FREQ` | `opcache.revalidate_freq` | `10` |
| `PHP_OPCACHE_INTERNED_STRINGS_BUFFER` | `opcache.interned_strings_buffer` | `32` |
| `FPM_PM` | `pm` | `dynamic` |
| `FPM_PM_MAX_CHILDREN` | `pm.max_children` | `120` |
| `FPM_PM_START_SERVERS` | `pm.start_servers` | `16` |
| `FPM_PM_MIN_SPARE_SERVERS` | `pm.min_spare_servers` | `16` |
| `FPM_PM_MAX_SPARE_SERVERS` | `pm.max_spare_servers` | `32` |
| `FPM_PM_MAX_REQUESTS` | `pm.max_requests` | `800` |
| `FPM_REQUEST_TERMINATE_TIMEOUT` | `request_terminate_timeout` | `300` |

Overrides are written at container start to `zz-env.ini` / `zz-env.conf` which load after the baked config. Never add DB credentials or other secrets to the `php` service environment.

### PHP Version

`IPS_VERSION` decides the PHP version: 8.2 for IPS4 (`php:8.2-fpm-bookworm`), 8.4 for IPS5 (`php:8.4-fpm-bookworm`). Every build pulls the latest patch release. PHP 8.1 is no longer supported and there is no separate PHP switch; if you still have `PHP_VERSION` in your `.env`, remove it, it has no effect.

Upgrading from an older 8.1 image: pull or rebuild (`docker compose pull php` or `docker compose build php cron`), then `docker compose up -d`. Check `/setup.php` or `/ips4.php` afterwards to confirm the running version.

### IPS4 and IPS5 on One Server

Both stacks can run at the same time, from two clones of this repository.

1. Clone into two folders. Docker Compose uses the folder name as project name, so the names must differ:
   ```bash
   git clone https://github.com/Fundryi/ips4-docker-stack.git
   git clone https://github.com/Fundryi/ips4-docker-stack.git ips5-docker-stack
   ```
2. Set the version and a free HTTP port in the `.env` of the second folder:
   ```bash
   IPS_VERSION=5
   HTTP_PORT=8080
   ```
3. Run `docker compose` in the folder of the stack you want to change.

The `https` profile needs ports 80 and 443, so only one stack per server can use it. Run the other one with the `http` profile, behind a reverse proxy that handles HTTPS or with the `tunnel` profile.

Never point both stacks at the same `DATA_DIR`. Open the two sites under different host names: IPS4 and IPS5 use the same cookie names, and browsers share cookies between ports of one host.

Each stack may use up to 16 GB RAM for MySQL (`mysql/my.cnf`) and 8 GB for Redis (`redis/redis.conf`). Lower both if the server has less. MySQL needs a rebuild after that: `docker compose up -d --build db`.

### Profiles

Enable profiles via `COMPOSE_PROFILES` in `.env` (comma-separated):

```bash
# HTTP with cron and backups (recommended)
COMPOSE_PROFILES=http,cron,backup

# HTTPS with all features
COMPOSE_PROFILES=https,cron,backup

# Cloudflare Tunnel (use alongside http profile)
COMPOSE_PROFILES=http,tunnel,cron,backup
```

### Cloudflare Tunnel Variables

| Variable | Description |
|----------|-------------|
| `CLOUDFLARE_TUNNEL_API_TOKEN` | CF API token (Account:Tunnel:Edit + Zone:DNS:Edit) |
| `CLOUDFLARE_TUNNEL_TOKEN` | Pre-provisioned tunnel token (skips auto-provisioning) |
| `CLOUDFLARE_TUNNEL_NAME` | Tunnel name (default: `ips4` or `ips5`) |
| `CLOUDFLARE_TUNNEL_SUBDOMAIN` | Primary subdomain for DNS |
| `CLOUDFLARE_TUNNEL_ZONE` | Cloudflare zone (domain) |
| `CLOUDFLARE_TUNNEL_ORIGIN_HOST` | Origin Host header (must match IPS base_url) |
| `CLOUDFLARE_TUNNEL_EXTRA_ROUTES` | Extra sub=service pairs, comma-separated |
| `CF_DEVMODE_ZONE_ID` | Zone ID for dev mode watcher |
| `CF_DEVMODE_API_TOKEN` | API token for dev mode (falls back to tunnel token) |

## SSL/HTTPS Setup

The stack supports two methods for obtaining SSL certificates:
- **DNS Challenge (Cloudflare)** - Works with local/internal domains, no port 80 needed
- **HTTP Challenge** - Traditional method, requires port 80 accessible from internet

### DNS Challenge Setup (Recommended)

Best for local domains, internal networks, or when port 80 isn't available.

1. **Get a Cloudflare API Token:**
   - Go to [Cloudflare API Tokens](https://dash.cloudflare.com/profile/api-tokens)
   - Create a token with **Zone:DNS:Edit** permission for your domain

2. **Configure `.env`:**
   ```bash
   DOMAIN=yourdomain.com
   CERTBOT_EMAIL=your@email.com
   CLOUDFLARE_API_TOKEN=your_cloudflare_api_token
   ```

3. **Run the SSL script** (with sudo, the certificate files belong to root):
   ```bash
   chmod +x scripts/init-ssl.sh
   sudo ./scripts/init-ssl.sh
   docker compose up -d
   ```

### HTTP Challenge Setup

Traditional method - requires port 80 to be publicly accessible.

1. **Configure `.env`:**
   ```bash
   DOMAIN=yourdomain.com
   CERTBOT_EMAIL=your@email.com
   # Leave CLOUDFLARE_API_TOKEN empty
   ```

2. **Run the SSL script** (with sudo, the certificate files belong to root):
   ```bash
   chmod +x scripts/init-ssl.sh
   sudo ./scripts/init-ssl.sh
   docker compose up -d
   ```

### Auto-Renewal

The `certbot` service checks the certificate once a day and renews it in time. Nginx loads the new one within 24 hours. No cron jobs needed.

### Toggle HTTP/HTTPS

In `.env`, change `http` to `https` in `COMPOSE_PROFILES` (or back) and keep the other profiles. `init-ssl.sh` does this for you.
```bash
# HTTP
COMPOSE_PROFILES=http,cron,backup

# HTTPS
COMPOSE_PROFILES=https,cron,backup
```

Use only one of the two. The `tunnel` profile needs `http`, it does not work with `https`.

Then restart: `docker compose down && docker compose up -d`

## Cloudflare Tunnel

Access your IPS instance externally without opening ports. The tunnel auto-provisions on first boot.

**Priority:** `CLOUDFLARE_TUNNEL_TOKEN` (direct) > `CLOUDFLARE_TUNNEL_API_TOKEN` (auto-provision) > quick tunnel (random URL).

> Use an API token of the Cloudflare account that holds the zone; a tunnel token stops working when the zone moves to another account. For the DNS-challenge `CLOUDFLARE_API_TOKEN`: certbot renewals read `ssl/cloudflare.ini`, so changing `.env` alone does not swap the token.

1. **Configure `.env`:**
   ```bash
   COMPOSE_PROFILES=http,tunnel,cron,backup
   CLOUDFLARE_TUNNEL_API_TOKEN=your_token
   CLOUDFLARE_TUNNEL_ZONE=yourdomain.com
   CLOUDFLARE_TUNNEL_SUBDOMAIN=forum
   ```

2. **Start:**
   ```bash
   docker compose up -d
   ```

The tunnel service will create a named tunnel, configure ingress, and set up DNS automatically.

> **Note:** The tunnel profile requires the `http` profile to also be active, as it depends on the nginx service.

## Local Development (Windows)

The base `compose.yaml` uses `DATA_DIR` (default `/srv/docker-data/ips4/` or `ips5/`) for production servers. For local development on Windows, a `compose.override.yaml` remaps these to the local `./data/` directory instead.

### How it works

| | Production (Linux) | Local (Windows) |
|---|---|---|
| Data location | `DATA_DIR` (default `/srv/docker-data/ips4/` or `ips5/`) | `./data/` in project dir |
| Override file | Not present | `compose.override.yaml` |
| Files editable via | Server filesystem | Windows Explorer / VS Code |
| SSL setup | `./scripts/init-ssl.sh` | Not needed, use HTTP (step 2 below) |

Docker Compose automatically loads `compose.override.yaml` when present — no extra flags needed. The override is gitignored so it never affects production.

### Setup

**1. Create `compose.override.yaml`** in the project root:

```yaml
# Local development overrides - NOT committed to git
# Remaps DATA_DIR paths to local ./data/ for Windows
services:
  db-init:
    volumes:
      - ./data/mysql:/data

  db:
    volumes:
      - ./data/mysql:/var/lib/mysql

  redis-init:
    volumes:
      - ./data/redis:/data

  redis:
    volumes:
      - ./data/redis:/data

  web-init:
    volumes:
      - ./data/ips:/data
      - ./data/ips:/seed:ro

  php:
    volumes:
      - ./data/ips:/var/www/html

  nginx:
    volumes:
      - ./data/ips:/var/www/html:ro
      - ./data/certbot/www:/var/www/certbot:ro
      - ./data/logs/nginx:/var/log/nginx

  nginx-https:
    volumes:
      - ./data/ips:/var/www/html:ro
      - ./data/ssl:/etc/nginx/ssl:ro
      - ./data/certbot/www:/var/www/certbot:ro
      - ./data/logs/nginx:/var/log/nginx

  certbot:
    volumes:
      - ./data/ssl:/etc/letsencrypt
      - ./data/certbot/www:/var/www/certbot
      - ./data/certbot/logs:/var/log/letsencrypt

  cron:
    volumes:
      - ./data/ips:/var/www/html

  db-backup:
    volumes:
      - ./data/backups/mysql:/backups
```

**2. Set HTTP mode** in `.env` (simplest for local):

```
COMPOSE_PROFILES=http
```

**3. Start:**

```powershell
docker compose up -d --build
```

Your IPS files in `data/ips/` are now served directly. Open `http://localhost`.

## IPS Installation

1. Extract the IPS files to your data directory (`DATA_DIR/ips/` or `data/ips/` locally)
2. On Linux, make the web server user the owner, otherwise the installer cannot write. Run the line for your version, or put your own `DATA_DIR` in the path:
   ```bash
   sudo chown -R 33:33 /srv/docker-data/ips4/ips   # IPS_VERSION=4
   sudo chown -R 33:33 /srv/docker-data/ips5/ips   # IPS_VERSION=5
   ```
3. Visit `http://yourdomain.com`
4. Use these database settings:
   - **Host:** `db`
   - **Database:** `ips`
   - **User:** `ips`
   - **Password:** Your `MYSQL_PASSWORD`

5. Enable Redis in AdminCP (IPS4: System > Advanced Configuration > Caching, IPS5: System > Settings > Advanced Configuration > Data Storage):
   - **Host:** `redis`
   - **Port:** `6379`

## Commands

```bash
docker compose up -d                # Start
docker compose down                 # Stop
docker compose logs -f [service]    # View logs
docker compose restart [service]    # Restart service
docker compose exec db mysqldump -u root -p ips > backup.sql  # Manual DB backup
```

## Directory Structure

```
ips4-docker-stack/
├── .github/workflows/        # CI: co-author check
├── compose.yaml              # Main Docker Compose config
├── compose.override.yaml     # Local overrides - gitignored (see Local Development)
├── .env                      # Environment config (gitignored)
├── data/
│   ├── ips/                  # Placeholder files (setup.php, index.html, ips4.php)
│   ├── mysql/                # MySQL data (gitignored)
│   ├── redis/                # Redis data (gitignored)
│   ├── ssl/                  # SSL certificates (gitignored)
│   └── certbot/              # Certbot data (gitignored)
├── docker/
│   ├── db-backup/            # Automated backup service (Dockerfile + entrypoint)
│   └── cloudflared/          # Cloudflare Tunnel service (Dockerfile + entrypoint)
├── nginx/                    # Nginx configs (http.conf, https.conf.template)
├── php/                      # PHP-FPM Dockerfile & config
├── mysql/                    # MySQL Dockerfile & config, options per IPS version
├── redis/                    # Redis config
└── scripts/                  # SSL init & helper scripts (Linux)
```

> **Note:** On production Linux servers, persistent data lives at `DATA_DIR` (default `/srv/docker-data/ips4/` or `ips5/`). Locally on Windows, `compose.override.yaml` remaps these to `./data/`.

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Default nginx page | Ensure the IPS files are in your data directory's `ips/` folder |
| 403 on fresh deploy | The `web-init` service seeds placeholder files automatically — check `docker compose logs web-init` |
| Database connection failed | Check `docker compose ps db` and verify `.env` passwords |
| SSL errors | Run `sudo bash scripts/fix-ssl.sh` to diagnose and fix |
| SSL "No such authorization" | Run `sudo bash scripts/fix-ssl.sh` then `sudo bash scripts/init-ssl.sh` |
| IPS5: AdminCP login shows the login page again | Sign in again. IPS5 saves the login after the redirect, on a fast local network the browser can be quicker. If you set your own `command` for `db`, add `--skip-log-bin` to it |
| `open …/mysql/ips6.yaml: no such file or directory` | `IPS_VERSION` in `.env` must be `4` or `5` |
| Port in use | Change `HTTP_PORT` in `.env`. The `https` profile needs ports 80 and 443 |
| Permission denied (IPS files) | Run `sudo chown -R 33:33 $DATA_DIR/ips/` (Linux) |
| Permission denied (scripts) | Run `chmod +x scripts/*.sh` or use `bash scripts/...` |
| Tunnel can't reach nginx | Ensure `http` profile is active alongside `tunnel` |
| Cron not running | Set `IPS_TASK_KEY` in `.env` (from ACP > System > Advanced Configuration > Tasks), then run `docker compose up -d` |
| Cron logs `DB unreachable, skipping this run` | Normal during a DB restart or full-stack redeploy — cron skips that cycle instead of erroring, and resumes automatically once `db` is back |

## License

This project is provided as-is for use with Invision Community.
