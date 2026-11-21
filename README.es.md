# Plantilla de sitio web para salón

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

Plantilla de código abierto para el sitio web de un salón de belleza, con reserva en línea y un panel de administración protegido. La parte pública es HTML/CSS/JS sin frameworks; el backend usa Node.js + Fastify + SQLite. Las fuentes y los recursos se sirven localmente: sin CDN externos ni analítica.

Todos los datos comerciales son de ejemplo. Sustituye el nombre, teléfono, dirección, enlaces de mapa y lista de precios en `public/index.html`, `public/privacy.html` y `public/js/data.js`.

## Tecnologías

| Capa | Tecnologías |
|---|---|
| Frontend | HTML/CSS/JS puro, fuentes locales Manrope y Marck Script |
| Backend | Node.js 24, Fastify 5, TypeScript |
| Base de datos | SQLite (`better-sqlite3`), WAL, `secure_delete` |
| Autenticación | Argon2id, sesiones en servidor, cookies HttpOnly + SameSite=Strict, cabecera CSRF |
| Tiempo real | Server-Sent Events con respaldo de sondeo cada 15 s |
| Contenedores | Docker, Docker Compose, Caddy (TLS) |
| Despliegue | Compilación manual en el servidor; sin CI/CD ni registro externo |

## Estructura

```
public/                 sitio público y panel de administración
  index.html            página principal
  privacy.html          plantilla de política de datos personales
  admin/                panel de administración (HTML/CSS/JS)
  css/, js/, assets/    estilos, scripts, fuentes e imágenes de ejemplo
server/src/             aplicación Fastify
  config.ts             validación del entorno
  db/, lib/, routes/, services/, scripts/
server/test/            pruebas Vitest
migrations/             migraciones SQL
docker/, deploy/        entrypoint y Caddyfile
Dockerfile              compilación multi-etapa
docker-compose.yml      ejecución local
docker-compose.prod.yml producción: app + Caddy
```

## Inicio local sin Docker

Se requiere Node.js 24+.

```bash
npm install
cp .env.example .env
openssl rand -hex 32   # clave de copias de seguridad → BACKUP_KEY
npm run dev
# http://localhost:3000
```

Las migraciones se aplican al iniciar. También: `npm run migrate:dev`, `npm run admin:create:dev`, `npm run admin:reset:dev`. Panel: `http://localhost:3000/admin/`.

## Acceso al panel (demo)

La cuenta no se crea automáticamente. Tras el primer inicio ejecuta `npm run admin:create:dev` (en Docker: `docker compose exec app node dist/scripts/create-admin.js`) e introduce:

- Usuario: `admin`
- Contraseña: `DemoPassw0rd!2026` (dos veces al crearla)

No uses esta contraseña en un servidor público; cámbiala enseguida:

```bash
# sin Docker
npm run admin:reset:dev

# en Docker
docker compose exec app node dist/scripts/reset-admin.js
```

El script pide el usuario y la nueva contraseña dos veces y cierra todas las sesiones activas. Reglas: al menos 12 caracteres, sin espacios, al menos 3 de 4 grupos (minúsculas, mayúsculas, dígitos, símbolos) y la contraseña no debe contener el usuario. Otra cuenta se crea con `admin:create` / `create-admin.js`.

## Variables de entorno

| Variable | Uso | Valor por defecto |
|---|---|---|
| `NODE_ENV` | `development` / `test` / `production` | `development` |
| `HOST`, `PORT` | dirección y puerto | `0.0.0.0`, `3000` |
| `APP_ORIGIN` | origen público exacto para Origin/CSRF | obligatoria |
| `COOKIE_SECURE` | `true` solo con HTTPS | `false` |
| `TRUST_PROXY` | `true` solo tras proxy de confianza | `false` |
| `SESSION_IDLE_HOURS` / `SESSION_ABSOLUTE_DAYS` | duración de sesión | `12` / `7` |
| `BOOKING_RETENTION_DAYS` | retención de reservas | `90` |
| `BACKUP_RETENTION_DAYS` | retención de copias | `7` |
| `BACKUP_KEY` | 64 caracteres hex para AES-256-GCM | — |
| `BACKUP_KEY_FILE` | ruta al archivo de clave (secreto Docker) | — |
| `CONSENT_VERSION` | versión del consentimiento | `2026-11-04` |
| `RATE_LIMIT_DISABLED` | solo en pruebas | `false` |
| `LOG_LEVEL` | nivel de registro | `info` |

`.env` y `.env.production` no se versionan: `chmod 600 .env`.

## Docker local

```bash
docker compose up -d --build
docker compose exec app node dist/scripts/create-admin.js
docker compose down -v   # cuidado: borra la base de datos
```

Sitio: `http://localhost:3000`, puerto enlazado solo a `127.0.0.1`. Datos en el volumen `salon-template-data`.

## Copias de seguridad y comprobaciones

Copia coherente de SQLite cifrada con AES-256-GCM: `salon-<timestamp>.db.enc`.

```bash
npm run backup:dev
npm run restore:dev -- data/backups/salon-....db.enc
npm run retention:dev
```

Comprobaciones: `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`. Las pruebas usan SQLite en memoria.

## Seguridad

Contraseñas con hash Argon2id, sesiones con hash, cookies `HttpOnly`/`SameSite=Strict`/`Secure`, cabecera CSRF, límite de frecuencia, honeypot, SQL parametrizado, CSP estricto y contenedor non-root con sistema de archivos de solo lectura.

## Producción: despliegue manual

Sin CI/CD ni registro externo: la imagen se compila en el servidor.

```bash
sudo mkdir -p /opt/salon-template/secrets
sudo chown -R "$USER":"$USER" /opt/salon-template
cd /opt/salon-template
# git clone <repo> . o descomprima el archivo
cp .env.production.example .env.production
# configure DOMAIN y APP_ORIGIN
chmod 600 .env.production
openssl rand -hex 32 > secrets/backup_key
chmod 600 secrets/backup_key

docker compose --env-file .env.production -f docker-compose.prod.yml build
docker compose --env-file .env.production -f docker-compose.prod.yml up -d
docker compose --env-file .env.production -f docker-compose.prod.yml exec app \
  node dist/scripts/create-admin.js
```

Actualización: copia de seguridad → `docker tag salon-template-app:prod salon-template-app:previous` → `git pull --ff-only` → `build app` → `up -d --remove-orphans`. Reversión: `docker tag salon-template-app:previous salon-template-app:prod` y `up -d --no-build --force-recreate app`. El volumen `salon-template-data` no se toca; si ya se aplicó una migración, restaure la base desde una copia antes de iniciar la imagen anterior.

## Datos y licencia

Reservas: 90 días; copias cifradas: 7 días; auditoría del administrador: 1 año sin datos personales. Antes de publicar, complete `public/privacy.html` y elimine reservas y cuentas de prueba. MIT © 2026 wnselin, véase [LICENSE](LICENSE).
