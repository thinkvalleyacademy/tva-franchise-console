# Deployment

Production runs on one Linux server in **rootless Docker** under an ordinary user (here called `deploy`), so
day-to-day work needs no sudo. Every published port binds to `127.0.0.1`; the internet reaches the server
only through a tunnel or reverse proxy (we use a Cloudflare Tunnel).

## Traffic path

```
console.example.org
  browser ─► Cloudflare ─► cloudflared ─► 127.0.0.1:6090 Traefik (docker-files/traefik, routes in dynamic/mgps.yml)
          ─► mgps-prod-proxy:80 (nginx) ─► frontend / backend:8080 / agent:8000
```

PostgreSQL (`mgps-postgres`) has no host port: it is reachable only on the `mgps-shared` Docker network.

## Layout on the server

```
~/mgpsv2/code/<repo>                         git checkout everything is built and run from
  docker-files/postgres/.env                 POSTGRES_PASSWORD                         (chmod 600, generated)
  docker-files/application/production/.env   DB_PASSWORD, JWT_SECRET, ENCRYPTION_KEY, SETUP_TOKEN, mail, AI
~/mgpsv2/backups                             nightly dumps (cron 02:15, 14 days)
```

`.env` files are created on the server by `deploy-all.sh` with freshly generated secrets and are never
committed. **Never change `ENCRYPTION_KEY`** once there is data: encrypted fields would become unreadable.

## Deploying

```bash
cd ~/mgpsv2/code/<repo>
./docker-files/deploy-all.sh                       # everything, in order (idempotent)
./docker-files/application/production/deploy.sh   # the app only
```

Each script pulls (`git pull --ff-only`), builds, recreates changed containers and waits for the health check.
Set `SKIP_PULL=1` to deploy the checkout as it is.

Set your own domain in `docker-files/traefik/dynamic/mgps.yml` and, in the app's `.env`, `APP_PUBLIC_URL` and
`APP_CORS_ALLOWED_ORIGINS`.

## First super admin

`POST /api/setup/superadmin` works once, and only with the setup token from the app's `.env` (`SETUP_TOKEN`).
Open `https://<your-domain>/setup/superadmin` and paste it into "Setup token".

## Email and AI (optional)

- **Email:** set `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` and `MAIL_FROM` for any SMTP relay.
  With no `MAIL_HOST`, invites and password links are shared by copy or WhatsApp instead.
- **AI assistant:** set `GEMINI_API_KEY` and `VECTOR_DB_PASSWORD`, then turn it on for chosen branches in
  Settings → AI assistant. See `mgps-agent/README.md`.

## Operations

```bash
docker ps
cd docker-files/application/production && docker compose logs -f backend
docker exec -it mgps-postgres psql -U postgres -d mgps_master
```

Backups and restore: `docker-files/postgres/backup/README.md`. Keep a copy of the backups off the server.

Rootless Docker runs as a systemd *user* service with linger enabled, so it and every container
(`restart: unless-stopped`) come back after a reboot.

## Local development

See the main [README](../README.md).
