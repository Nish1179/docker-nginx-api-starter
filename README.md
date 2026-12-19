# Docker + Nginx API Starter

A clean, production-style Docker Compose template pairing a zero-dependency Python API with an Nginx reverse proxy.

## Features
- **One-command startup** with `docker compose up --build`
- **Health-gated routing** — Nginx waits until the API `/health` check passes
- **Hardened defaults** — non-root container user, read-only API filesystem, `no-new-privileges`, internal-only API port, and read-only Nginx config mount
- **Security headers** — `server_tokens off`, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`
- **Zero external Python dependencies** — uses Python 3.12 stdlib only

## Quick Start

```bash
cp .env.example .env
docker compose up --build -d
```

Test both endpoints:
```bash
curl http://localhost:8080/
curl http://localhost:8080/health
```

Stop and clean up:
```bash
docker compose down
```

## Project Structure
```text
.
├── app/
│   ├── app.py
│   ├── Dockerfile
│   └── .dockerignore
├── nginx/
│   └── nginx.conf
├── docker-compose.yml
├── .env.example
└── .gitignore
```
