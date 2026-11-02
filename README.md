## 👋 Welcome to forgejo 🚀

A fork of Gitea that respects user freedoms

## 📋 Description

A fork of Gitea that respects user freedoms

## 🚀 Services

- **app**: codeberg.org/forgejo/forgejo:16

### Infrastructure Components

- **forgejo-db**: Postgres database

## 📦 Installation

### Option 1: Quick Install
```bash
curl -q -LSsf "https://raw.githubusercontent.com/composemgr/forgejo/main/docker-compose.yaml" -o compose.yml
```

### Option 2: Git Clone
```bash
git clone "https://github.com/composemgr/forgejo" ~/.local/srv/docker/forgejo
cd ~/.local/srv/docker/forgejo
cp default.env .env
docker compose --env-file .env up -d
```

### Option 3: Using composemgr
```bash
composemgr install forgejo
```

## 🔧 Configuration

### Environment Variables

```shell
TZ=America/New_York
BASE_HOST_NAME=forgejo.example.com
APP_SECRET_KEY=replace-with-a-random-password
APP_INTERNAL_TOKEN=replace-with-a-random-password
DB_USER_PASS=replace-with-a-random-password
```

See `docker-compose.yaml` for complete list of configurable options.

### Environment Files

`default.env.sample` holds the full set of variables and is copied to `.env`
before starting the stack:

```bash
cp default.env .env
docker compose --env-file .env up -d
```

`app.env.sample` holds the app-specific overrides and is copied to `app.env`:

```bash
cp app.env.sample app.env
```

`composemgr up` applies `app.env` and `default.env` automatically. Raw
`docker compose` commands need `--env-file .env` to pick up the same values.

### Reverse Proxy

Three standalone compose files ship in this repo:

| File | Use |
|------|-----|
| `docker-compose.yaml` | Default, published on `172.17.0.1:64176` |
| `docker-compose.traefik.yaml` | Behind an existing external `traefik` network |
| `docker-compose.tunnel.yaml` | Behind an existing external `cloudflare` tunnel network |

```bash
docker compose -f docker-compose.traefik.yaml --env-file .env up -d
```

The proxy variants publish no ports at all.

Git over SSH listens on port 22 of the container and is not published to the
host in any variant. It is reachable over the compose project network only, so
clone over HTTPS unless you publish `2222:22` yourself in your own copy.

## 🌐 Access

- **Web Interface**: http://172.17.0.1:64176
- **SSH**: not published to the host, reachable on the `forgejo` network only

Non-HTTP protocol ports are published identically in all three compose variants, because they cannot be proxied over HTTP: `2223` (Git SSH, container `22`).

## 📂 Volumes

- `./volumes/data/forgejo` - Git repositories and application data
- `./volumes/db/postgres/forgejo` - Database data

## 🔐 Security

- Change all default passwords before deploying to production
- Set `APP_SECRET_KEY` and `APP_INTERNAL_TOKEN` to strong random values
- SSH is not published to the host; add a `'2222:22'` mapping in your own copy
  if you need git over SSH from outside the compose network
- Forgejo sends transactional emails; configure a real SMTP relay
- Configure HTTPS using a reverse proxy (nginx, traefik, caddy)
- Regularly update Docker images for security patches
- Backup your data regularly

## 🔍 Logging

```shell
docker compose --env-file .env logs -f app
```

## 🛠️ Management

```bash
# Start services
docker compose --env-file .env up -d

# Stop services
docker compose --env-file .env down

# Update to latest images
docker compose --env-file .env pull && docker compose --env-file .env up -d

# View logs
docker compose --env-file .env logs -f

# Restart services
docker compose --env-file .env restart
```

## 📋 Requirements

- Docker Engine 20.10+
- Docker Compose V2+

## 🤝 Author

🤖 casjay: [Github](https://github.com/casjay) 🤖  
🦄 composemgr: [Github](https://github.com/composemgr) 🦄
