# Шаблон сайта салона красоты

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

Шаблон сайта салона красоты с онлайн-записью и защищённой админ-панелью. Публичная часть — обычные HTML/CSS/JS, бэкенд — Node.js + Fastify + SQLite. Шрифты и ресурсы размещены локально, внешних CDN и аналитики нет.

Все реквизиты в шаблоне — заглушки. Перед публикацией замените демо-название, телефон, адрес, ссылки на карту и прайс в `public/index.html`, `public/privacy.html` и `public/js/data.js`.

## Стек

| Слой | Технологии |
|---|---|
| Фронтенд | Vanilla HTML/CSS/JS, локальные шрифты Manrope и Marck Script |
| Бэкенд | Node.js 24, Fastify 5, TypeScript |
| БД | SQLite (`better-sqlite3`), WAL, `secure_delete` |
| Авторизация | Argon2id, серверные сессии, HttpOnly + SameSite=Strict cookie, CSRF-заголовок |
| Real-time | Server-Sent Events, резервный polling каждые 15 секунд |
| Контейнеры | Docker, Docker Compose, Caddy (TLS) |
| Деплой | Ручная сборка на сервере, без CI/CD и внешнего registry |

## Структура

```
public/                 публичный сайт и админ-панель
  index.html            главная страница
  privacy.html          шаблон политики персональных данных
  admin/                админ-панель (HTML/CSS/JS, без сборки)
  css/, js/, assets/    стили, скрипты, шрифты, заглушки изображений
server/src/             Fastify-приложение
  config.ts             валидация окружения
  db/                   доступ к SQLite
  lib/                  валидация, безопасность, время, бэкапы
  routes/               публичный API и админ-API
  services/             сессии, события
  scripts/              миграции, админ, бэкапы, retention
server/test/            Vitest: API, безопасность, retention
migrations/             SQL-миграции
docker/                 entrypoint контейнера
deploy/                 Caddyfile
Dockerfile              multi-stage сборка
docker-compose.yml      локальный запуск
docker-compose.prod.yml production: app + Caddy
```

## Локальный запуск без Docker

Нужен Node.js 24+.

```bash
npm install
cp .env.example .env
openssl rand -hex 32   # ключ бэкапов, вставьте в BACKUP_KEY
npm run dev
# http://localhost:3000
```

Миграции применяются автоматически. Отдельно: `npm run migrate:dev`, `npm run admin:create:dev`, `npm run admin:reset:dev`. Админ-панель: `http://localhost:3000/admin/`.

## Доступ в админку (демо)

Аккаунт не создаётся автоматически. После первого запуска выполните `npm run admin:create:dev` (в Docker: `docker compose exec app node dist/scripts/create-admin.js`) и введите:

- Логин: `admin`
- Пароль: `DemoPassw0rd!2026` (дважды при создании)

Не используйте этот пароль на публичном сервере — сразу смените его:

```bash
# без Docker
npm run admin:reset:dev

# в Docker
docker compose exec app node dist/scripts/reset-admin.js
```

Скрипт запросит логин и новый пароль дважды, затем завершит все активные сессии. Требования к паролю: не менее 12 символов, без пробелов, минимум 3 из 4 групп (строчные, заглавные, цифры, спецсимволы), пароль не должен содержать логин. Другого администратора можно создать через `admin:create` / `create-admin.js`.

## Переменные окружения

| Переменная | Назначение | По умолчанию |
|---|---|---|
| `NODE_ENV` | `development` / `test` / `production` | `development` |
| `HOST`, `PORT` | адрес и порт | `0.0.0.0`, `3000` |
| `APP_ORIGIN` | точный публичный origin для Origin/CSRF | обязательна |
| `COOKIE_SECURE` | `true` только за HTTPS | `false` |
| `TRUST_PROXY` | `true` только за доверенным прокси | `false` |
| `SESSION_IDLE_HOURS` / `SESSION_ABSOLUTE_DAYS` | сроки сессии | `12` / `7` |
| `BOOKING_RETENTION_DAYS` | срок хранения заявок | `90` |
| `BACKUP_RETENTION_DAYS` | срок хранения бэкапов | `7` |
| `BACKUP_KEY` | 64 hex-символа для AES-256-GCM | — |
| `BACKUP_KEY_FILE` | путь к файлу с ключом (Docker secret) | — |
| `CONSENT_VERSION` | версия согласия | `2026-11-04` |
| `RATE_LIMIT_DISABLED` | только в тестах | `false` |
| `LOG_LEVEL` | уровень логов | `info` |

`.env` и `.env.production` не коммитятся: `chmod 600 .env`.

## Docker локально

```bash
docker compose up -d --build
docker compose logs -f app
docker compose exec app node dist/scripts/create-admin.js
docker compose down -v   # удалит базу
```

Сайт: `http://localhost:3000`, порт привязан к `127.0.0.1`. Данные — в volume `salon-template-data`.

## Бэкапы и проверки

Бэкап — консистентный снимок SQLite, зашифрованный AES-256-GCM: `salon-<timestamp>.db.enc`.

```bash
npm run backup:dev
npm run restore:dev -- data/backups/salon-....db.enc
npm run retention:dev
```

Проверки: `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`. Тесты используют in-memory SQLite.

## Безопасность

Хеши паролей Argon2id, сессии хешируются, cookie `HttpOnly`/`SameSite=Strict`/`Secure`, CSRF-заголовок, rate limit, honeypot, параметризованный SQL, строгий CSP, non-root контейнер с read-only rootfs. Подробности — в английской секции.

## Production: ручной деплой

CI/CD и внешний registry не используются: образ собирается прямо на сервере.

```bash
sudo mkdir -p /opt/salon-template/secrets
sudo chown -R "$USER":"$USER" /opt/salon-template
cd /opt/salon-template
# git clone <repo> . или распакуйте архив
cp .env.production.example .env.production
# укажите DOMAIN и APP_ORIGIN
chmod 600 .env.production
openssl rand -hex 32 > secrets/backup_key
chmod 600 secrets/backup_key

docker compose --env-file .env.production -f docker-compose.prod.yml build
docker compose --env-file .env.production -f docker-compose.prod.yml up -d
docker compose --env-file .env.production -f docker-compose.prod.yml exec app \
  node dist/scripts/create-admin.js
```

Обновление: бэкап → `docker tag salon-template-app:prod salon-template-app:previous` → `git pull --ff-only` → `build app` → `up -d --remove-orphans`. Откат: `docker tag salon-template-app:previous salon-template-app:prod` и `up -d --no-build --force-recreate app`. Volume `salon-template-data` при откате не затрагивается; при уже применённой миграции сначала восстановите БД из бэкапа.

## Данные и лицензия

Заявки — 90 дней, бэкапы — 7 дней, аудит администратора — 1 год без персональных данных. Перед публикацией заполните `public/privacy.html` и удалите тестовые заявки и учётные записи. MIT © 2026 wnselin, см. [LICENSE](LICENSE).
