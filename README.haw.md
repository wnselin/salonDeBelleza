# Kumu Hoʻohālike no ke Salona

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

Aloha! He kumu hoʻohālike kēia no ka pūnaewele o kekahi salona nani: he ʻaoʻao lehulehu (HTML/CSS/JS) a me kahi papa hoʻokele no nā noi. Aia nā ʻikepili ma ka server o ʻoe iho; ʻaʻohe CDN, ʻaʻohe ʻikepili i nā lawelawe ʻē aʻe.

E hoʻololi i ka inoa, ke kelepona, ka helu wahi a me ka papa kumukūʻai ma `public/index.html`, `public/privacy.html` a me `public/js/data.js` ma mua o ka hoʻolaha ʻana.

## Nā ʻenehana

| Māhele | Nā mea i hoʻohana ʻia |
|---|---|
| ʻAoʻao lehulehu | HTML/CSS/JS, nā font Manrope lāua ʻo Marck Script ma ka server |
| Backend | Node.js 24, Fastify 5, TypeScript |
| Waihona ʻikepili | SQLite (`better-sqlite3`) |
| Palekana | Argon2id, mau kau ma ka server, cookie HttpOnly, CSRF |
| Manawa maoli | Server-Sent Events |
| Pahu hana | Docker, Docker Compose, Caddy |
| Hoʻokomo ʻana | Kūkulu lima ma ka server; ʻaʻohe CI/CD |

## Hoʻomaka wikiwiki

Pono ʻoe iā Node.js 24+.

```bash
npm install
cp .env.example .env
openssl rand -hex 32   # e waiho i ke kī ma BACKUP_KEY
npm run dev
# http://localhost:3000
```

Hoʻopili ʻakomi ʻia nā migrations. ʻO ka papa hoʻokele: `http://localhost:3000/admin/`.

## Komika i ka papa hoʻokele (demo)

ʻAʻole hana ʻakomi ʻia ka moʻokāki. E holo mua i `npm run admin:create:dev` (ma Docker: `docker compose exec app node dist/scripts/create-admin.js`) a e hoʻokomo i:

- Inoa komika: `admin`
- ʻŌlelo huna: `DemoPassw0rd!2026` (e kākau i ʻelua manawa)

Mai hoʻohana i kēia ʻōlelo huna ma ke kikowaena lehulehu; e hoʻololi koke:

```bash
# me Docker ʻole
npm run admin:reset:dev

# ma Docker
docker compose exec app node dist/scripts/reset-admin.js
```

E nīnau ke kauoha i ke inoa a me ka ʻōlelo huna hou i ʻelua manawa, a e pani i nā kau āpau. Nā kūlana: ma ka liʻiliʻi he 12 huaʻōlelo, ʻaʻohe wahi hakahaka, ma ka liʻiliʻi 3 o 4 pūʻulu (haʻahaʻa, kiʻekiʻe, helu, hōʻailona), ʻaʻole e komo ka inoa komika i loko o ka ʻōlelo huna.

Nā kauoha nui: `npm run lint`, `npm run typecheck`, `npm test`, `npm run build`. No Docker: `docker compose up -d --build`. Aia nā ʻikepili ma ka volume `salon-template-data`.

## Hoʻokomo ʻana ma ka server

Kūkulu ʻia ke kiʻi ma ka server iho; ʻaʻohe lawelawe CI a i ʻole registry waho.

```bash
sudo mkdir -p /opt/salon-template/secrets
sudo chown -R "$USER":"$USER" /opt/salon-template
cd /opt/salon-template
cp .env.production.example .env.production
# E hoʻonoho iā DOMAIN lāua ʻo APP_ORIGIN
chmod 600 .env.production
openssl rand -hex 32 > secrets/backup_key
chmod 600 secrets/backup_key

docker compose --env-file .env.production -f docker-compose.prod.yml build
docker compose --env-file .env.production -f docker-compose.prod.yml up -d
docker compose --env-file .env.production -f docker-compose.prod.yml exec app \
  node dist/scripts/create-admin.js
```

No ka hoʻololi hou ʻana: e hana i kope mua, a laila `git pull --ff-only`, `build app`, `up -d --remove-orphans`. No ka hoʻihoʻi ʻana: `docker tag salon-template-app:previous salon-template-app:prod` a me `up -d --no-build --force-recreate app`.

Mālama ʻia nā noi no 90 lā, nā kope i hoʻopuna ʻia no 7 lā. Ma mua o ka hoʻolaha ʻana, e hoʻopiha iā `public/privacy.html` a e wehe i nā ʻikepili hoʻāʻo. Laikini MIT © 2026 wnselin — nānā iā [LICENSE](LICENSE).
