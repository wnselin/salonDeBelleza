# Salon Booking Template

[![License: MIT](https://img.shields.io/badge/License-MIT-e01b2f.svg)](LICENSE)
[![Node.js 24+](https://img.shields.io/badge/Node.js-24%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Fastify 5](https://img.shields.io/badge/Fastify-5-000000?logo=fastify&logoColor=white)](https://fastify.dev/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
![Tests: 38 passing](https://img.shields.io/badge/tests-38%20passing-16a34a)
![Manual deploy](https://img.shields.io/badge/deploy-manual%20(no%20CI%2FCD)-6b7280)

[![English](https://img.shields.io/badge/EN-English-2563eb)](README.md) [![Russian](https://img.shields.io/badge/RU-Russian-e01b2f)](README.ru.md) [![Spanish](https://img.shields.io/badge/ES-Spanish-d97706)](README.es.md) [![Hawaiian](https://img.shields.io/badge/HAW-Hawaiian-0d9488)](README.haw.md)

---

An open-source template for a beauty salon website with online booking and a protected admin panel. The public site is plain HTML/CSS/JS; the backend is Node.js + Fastify + SQLite. Fonts and assets are served locally — no external CDN, analytics, or third-party scripts.

All business details are placeholders. Replace the demo name, phone, address, map links and price list in `public/index.html`, `public/privacy.html` and `public/js/data.js` before publishing.

## Stack

| Layer | Technologies |
|---|---|
| Frontend | Vanilla HTML/CSS/JS, self-hosted Manrope and Marck Script fonts |
| Backend | Node.js 24, Fastify 5, TypeScript |
| Database | SQLite (`better-sqlite3`), WAL, `secure_delete` |
| Auth | Argon2id, server-side sessions, HttpOnly + SameSite=Strict cookies, CSRF header |
| Real-time | Server-Sent Events with 15-second polling fallback |
| Containers | Docker, Docker Compose, Caddy (automatic TLS) |
| Deployment | Manual build on the server; no CI/CD, no external registry |

## Structure

```
public/                 public site and admin panel
  index.html            landing page
  privacy.html          personal-data policy template
  admin/                admin panel (plain HTML/CSS/JS, no build step)
  css/, js/, assets/    styles, scripts, fonts, placeholder images
server/src/             Fastify application
  config.ts             environment validation
  db/                   SQLite access
  lib/                  validation, security, time, backups
  routes/               public and admin APIs
  services/             sessions, events
  scripts/              migrations, admin, backup, retention
server/test/            Vitest: API, security, retention
migrations/             SQL migrations
docker/                 container entrypoint
deploy/                 Caddyfile
Dockerfile              multi-stage build
docker-compose.yml      local run
docker-compose.prod.yml production: app + Caddy
```

## Local run without Docker

Node.js 24+ is required.

```bash
npm install
cp .env.example .env
# Generate a backup key and put it into BACKUP_KEY:
openssl rand -hex 32
# Make sure APP_ORIGIN matches the address you open the site at.

npm run dev
# http://localhost:3000
```

Migrations run automatically on start. Manually:

```bash
npm run migrate:dev          # apply migrations
npm run admin:create:dev     # create an administrator (interactive)
npm run admin:reset:dev      # change password and revoke all sessions
```

Admin panel: `http://localhost:3000/admin/`.

## Admin access (demo)

The account is not created automatically. After the first start run `npm run admin:create:dev` (in Docker: `docker compose exec app node dist/scripts/create-admin.js`) and enter:

- Login: `admin`
- Password: `DemoPassw0rd!2026` (enter it twice when prompted)

Do not use this password on a public server — change it immediately:

```bash
# without Docker
npm run admin:reset:dev

# in Docker
docker compose exec app node dist/scripts/reset-admin.js
```

The reset script asks for the login and the new password twice, then terminates all active sessions. Password rules: at least 12 characters, no spaces, at least 3 of 4 groups (lowercase, uppercase, digits, symbols), and it must not contain the login. Another account can be created with `admin:create` / `create-admin.js`.

## Environment variables

| Variable | Purpose | Default |
|---|---|---|
| `NODE_ENV` | `development` / `test` / `production` | `development` |
| `HOST`, `PORT` | bind address and port | `0.0.0.0`, `3000` |
| `APP_ORIGIN` | exact public origin used for Origin/CSRF checks | required |
| `COOKIE_SECURE` | `true` only over HTTPS | `false` |
| `TRUST_PROXY` | `true` only behind a trusted proxy (Caddy) | `false` |
| `SESSION_IDLE_HOURS` | idle session lifetime | `12` |
| `SESSION_ABSOLUTE_DAYS` | absolute session lifetime | `7` |
| `BOOKING_RETENTION_DAYS` | booking retention | `90` |
| `BACKUP_RETENTION_DAYS` | backup retention | `7` |
| `BACKUP_KEY` | 64 hex characters (32 bytes) for AES-256-GCM | — |
| `BACKUP_KEY_FILE` | path to a key file (Docker secret) | — |
| `CONSENT_VERSION` | consent version stored with each booking | `2026-11-04` |
| `RATE_LIMIT_DISABLED` | disable only in tests | `false` |
| `LOG_LEVEL` | Fastify log level | `info` |

`.env` and `.env.production` are not committed. Use `chmod 600 .env`.

## Docker locally

```bash
docker compose up -d --build
docker compose logs -f app
```

Site: `http://localhost:3000`. The port is bound to `127.0.0.1` only. Data lives in the named volume `salon-template-data`.

```bash
docker compose exec app node dist/scripts/create-admin.js
docker compose down
docker compose down -v   # careful: deletes the database
```

## Backups, restore, retention

A backup is a consistent SQLite snapshot (`VACUUM INTO`) encrypted with AES-256-GCM. Files named `salon-<timestamp>.db.enc` are written to `BACKUP_DIR`.

```bash
# without Docker
npm run backup:dev
npm run restore:dev -- data/backups/salon-....db.enc
npm run retention:dev

# in Docker
docker compose exec app node dist/scripts/backup.js
docker compose stop app
docker compose run --rm app node dist/scripts/restore.js /app/data/backups/<file>.db.enc
docker compose start app
```

`restore` checks SQLite integrity and keeps the current database next to the original before replacing it. Expired bookings, sessions and audit rows are removed automatically; `retention` can also be run from cron.

## Checks

```bash
npm run lint
npm run typecheck
npm test
npm run build
```

Tests use in-memory SQLite and never touch the local database.

## Security

- Passwords are hashed with Argon2id; session tokens are stored hashed.
- Cookies: `HttpOnly`, `SameSite=Strict`, `Secure` in production, `__Host-` prefix over HTTPS.
- Every state-changing admin request requires same-origin and the `x-csrf-token` header.
- Login is rate limited; after 10 failures an IP+login pair is blocked for 15 minutes.
- Public form: 5 requests / 10 minutes per IP, honeypot, duplicate suppression, strict Zod validation, body limit.
- SQL is always parameterized; search escapes `%` and `_`.
- CSP allows only self-hosted scripts plus the JSON-LD hash; no `unsafe-inline`.
- Logs contain no query strings, headers, names, phones or comments.
- Medical categories are rejected by the API even if the form is bypassed.
- The container runs as non-root with a read-only rootfs, no capabilities and `no-new-privileges`.

## Production: manual deployment

CI/CD and external registries are not used. The image is built on the server from source, so code and secrets never leave it.

1. Provision a VPS (Ubuntu 24.04, 2–4 vCPU, 4 GB RAM, 40+ GB SSD), point DNS at it, create a sudo user with SSH keys, configure firewall (22/80/443) and fail2ban, install Docker Engine and Compose v2.
2. Put the source on the server:

```bash
sudo mkdir -p /opt/salon-template/secrets
sudo chown -R "$USER":"$USER" /opt/salon-template
cd /opt/salon-template
# git clone <repo> . or unpack an archive

cp .env.production.example .env.production
# Set DOMAIN and APP_ORIGIN to your real domain, then:
chmod 600 .env.production

openssl rand -hex 32 > secrets/backup_key
chmod 600 secrets/backup_key
```

3. Build and start:

```bash
cd /opt/salon-template
docker compose --env-file .env.production -f docker-compose.prod.yml build
docker compose --env-file .env.production -f docker-compose.prod.yml up -d
docker compose --env-file .env.production -f docker-compose.prod.yml exec app \
  node dist/scripts/create-admin.js
```

4. Optional manual backup before updating (e.g. daily at 03:10 server time):

```cron
10 3 * * * cd /opt/salon-template && docker compose --env-file .env.production -f docker-compose.prod.yml exec -T app node dist/scripts/backup.js >> /var/log/salon-template-backup.log 2>&1
```

## Production: update and rollback

```bash
cd /opt/salon-template
docker compose --env-file .env.production -f docker-compose.prod.yml \
  exec -T app node dist/scripts/backup.js
docker tag salon-template-app:prod salon-template-app:previous
git pull --ff-only
docker compose --env-file .env.production -f docker-compose.prod.yml build app
docker compose --env-file .env.production -f docker-compose.prod.yml up -d --remove-orphans
docker compose --env-file .env.production -f docker-compose.prod.yml ps
```

If the new container fails or `/readyz` does not answer:

```bash
cd /opt/salon-template
docker tag salon-template-app:previous salon-template-app:prod
docker compose --env-file .env.production -f docker-compose.prod.yml \
  up -d --no-build --force-recreate app
```

The `salon-template-data` volume is untouched by a rollback. If a migration has already been applied, restore the database from a backup before starting the older image.

## Data and privacy

Bookings are kept for 90 days, encrypted backups for 7 days, and admin audit records for 1 year without personal data. Before going live, fill in `public/privacy.html` and handle any operator/legal requirements yourself. Remove test bookings and test admin accounts before handing the site over.

## License

MIT © 2026 wnselin. See [LICENSE](LICENSE).
