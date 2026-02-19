# Admin Guide

This guide is for the person deploying and maintaining Scrivault for a newsroom. You don't need to be a developer, but you should be comfortable with a Linux terminal.

## Requirements

- A Linux server (Ubuntu 22.04+ or Debian 12+ recommended)
- Docker Engine 24+ and Docker Compose v2
- A domain name with DNS pointed to your server
- Ports 80 and 443 open

### Recommended server specs

| Newsroom size | CPU | RAM | Disk |
|--------------|-----|-----|------|
| Small (< 50 tips/month) | 1 vCPU | 1 GB | 20 GB |
| Medium (< 500 tips/month) | 2 vCPU | 2 GB | 50 GB |
| Large (500+ tips/month) | 4 vCPU | 4 GB | 100 GB+ |

Document uploads affect disk usage the most. The default max upload size is 50 MB per file.

## Installation

### 1. Install Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
# Log out and back in for group change to take effect
```

### 2. Clone and configure

```bash
git clone https://github.com/scrivault/scrivault.git
cd scrivault
cp .env.example .env
```

### 3. Generate secrets

```bash
# Generate and set POSTGRES_PASSWORD
openssl rand -base64 32

# Generate and set JWT_SECRET
openssl rand -base64 48
```

Edit `.env` with your values:

```bash
nano .env
```

Set `DOMAIN` to your actual domain. Ensure DNS is pointing to this server.

### 4. Start

```bash
docker compose up -d
```

Caddy will automatically obtain a TLS certificate from Let's Encrypt. This takes a few seconds on first start.

### 5. Initial setup

Open `https://your-domain.com/newsroom/setup` in your browser. Create the first journalist account. This account becomes the editor (admin) and can invite other journalists.

## Updating

```bash
cd /path/to/scrivault
docker compose pull
docker compose up -d
```

Database migrations run automatically when the application starts. No manual migration steps are needed.

## Backup & restore

### Database backup

The database contains only encrypted data (ciphertext). Even so, regular backups are important.

```bash
# Create a backup
docker compose exec db pg_dump -U scrivault scrivault > "backup-$(date +%F).sql"

# Automate with cron (daily at 2 AM)
# crontab -e
# 0 2 * * * cd /path/to/scrivault && docker compose exec -T db pg_dump -U scrivault scrivault > /backups/scrivault-$(date +\%F).sql
```

### Restore from backup

```bash
# Stop the application (keep database running)
docker compose stop scrivault caddy

# Restore
docker compose exec -T db psql -U scrivault scrivault < backup-2025-01-15.sql

# Restart
docker compose up -d
```

### Caddy data

Caddy stores TLS certificates in a Docker volume (`caddy_data`). These are automatically renewed, but you can back them up:

```bash
docker run --rm -v scrivault_caddy_data:/data -v $(pwd):/backup alpine tar czf /backup/caddy-data.tar.gz /data
```

## Monitoring

### Health check

```bash
curl -s https://your-domain.com/healthz
# Returns 200 OK if the application and database are healthy
```

### Logs

```bash
# All services
docker compose logs -f

# Application only
docker compose logs -f scrivault

# Caddy access logs (JSON format)
docker compose logs -f caddy

# Database
docker compose logs -f db
```

### Resource usage

```bash
docker stats
```

## Configuration reference

### Required variables

| Variable | Description |
|----------|-------------|
| `DOMAIN` | Your domain name. Caddy uses this for TLS certificate. |
| `POSTGRES_PASSWORD` | Database password. Use `openssl rand -base64 32` to generate. |
| `JWT_SECRET` | JWT signing secret. Must be at least 32 bytes. Use `openssl rand -base64 48`. |

### Optional variables

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_DB` | `scrivault` | Database name |
| `POSTGRES_USER` | `scrivault` | Database user |
| `MAX_REQUEST_BODY` | `52428800` | Max upload size in bytes (50 MB) |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn`, `error` |
| `SHUTDOWN_TIMEOUT` | `10s` | Graceful shutdown timeout |

### Changing configuration

Edit `.env` and restart:

```bash
nano .env
docker compose up -d
```

## Security considerations

### Network

- Only ports 80 and 443 are exposed. The database and application communicate on an internal Docker network.
- Caddy enforces HSTS, disables server version headers, and sets strict security headers.
- WebSocket connections are proxied through Caddy with the same TLS protection.

### Data at rest

- All tip content, messages, and documents are encrypted client-side before reaching the server.
- The database contains only ciphertext, nonces, and public keys.
- A full database dump reveals no plaintext data.

### Access control

- Journalists authenticate with email and password (Argon2id hashed).
- JWT tokens expire after 24 hours (15 minutes for access token + refresh token rotation).
- Failed login attempts trigger account lockout after 5 failures.
- Rate limiting is applied to all endpoints.

### Secrets management

- Keep your `.env` file secure. It contains the database password and JWT secret.
- The JWT secret is used to sign authentication tokens. If compromised, rotate it immediately — all journalists will need to log in again.
- The database password is standard PostgreSQL authentication. Changing it requires updating both `.env` and the database user.

## Tor hidden service (optional)

For sources who need maximum anonymity, you can expose Scrivault as a Tor hidden service alongside the clearnet site.

This requires running a Tor daemon on the host. A full guide is planned for a future release.

## Troubleshooting

### Caddy won't start / certificate errors

- Ensure DNS for your domain points to this server's IP address.
- Ensure ports 80 and 443 are open and not used by another service.
- Check Caddy logs: `docker compose logs caddy`

### Application won't start

- Check logs: `docker compose logs scrivault`
- Verify `.env` values are set correctly (no trailing spaces).
- Ensure the database is healthy: `docker compose exec db pg_isready -U scrivault`

### Database connection issues

- Check database logs: `docker compose logs db`
- Verify `POSTGRES_PASSWORD` matches between `.env` and what the database was initialized with.
- If you change the password after first run, you need to reset the database: `docker compose down -v` (this deletes all data).

### Performance

- If the server is slow, check `docker stats` for resource usage.
- Increase server resources if CPU or memory are consistently high.
- The application is lightweight — most resource usage comes from encryption operations in the browser, not the server.
