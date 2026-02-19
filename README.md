# Scrivault

**Zero-knowledge encrypted whistleblower platform for newsrooms.**

Sources submit tips, messages, and documents through an encrypted channel. Everything is encrypted in the browser before it reaches your server. Your organization never has access to plaintext data at rest — only authenticated journalists can decrypt submissions using keys derived from their credentials.

Scrivault is designed for newsrooms that need to protect confidential sources. It's self-hosted, requires no third-party services, and deploys in under 60 seconds.

## How it works

```
Source (Tor Browser)              Your Server              Journalist
       │                              │                        │
       ├── encrypts tip in browser ──►│ stores ciphertext      │
       │                              │◄── decrypts in browser ─┤
       ├── encrypts documents ───────►│ stores ciphertext      │
       │                              │◄── decrypts in browser ─┤
       └── encrypted replies ◄───────►│◄─── encrypted replies ─┘
```

The server stores only ciphertext. A full database compromise reveals nothing.

## Quick start

**Requirements:** A Linux server with Docker, a domain name with DNS pointed to it.

```bash
# 1. Clone this repo
git clone https://github.com/scrivault/scrivault.git
cd scrivault

# 2. Configure
cp .env.example .env

# Generate secrets (copy output into .env)
echo "POSTGRES_PASSWORD=$(openssl rand -base64 32)"
echo "JWT_SECRET=$(openssl rand -base64 48)"

# Edit .env — set DOMAIN to your actual domain
nano .env

# 3. Deploy
docker compose up -d
```

Caddy obtains a Let's Encrypt TLS certificate automatically. Your tip line is live at `https://your-domain.com`.

## Architecture

| Component | Technology | Role |
|-----------|-----------|------|
| Reverse proxy | Caddy 2 | Auto-HTTPS, WebSocket support, security headers |
| Application | Go + SvelteKit | API server + encrypted frontend, single container |
| Database | PostgreSQL 17 | Stores only ciphertext |
| Crypto | XChaCha20-Poly1305, X25519, Argon2id | All encryption happens client-side |

### Encryption model

- **Source identity**: 12-word BIP39 passphrase (128-bit entropy). The passphrase derives a key pair. The server never sees the passphrase.
- **Messages & documents**: Encrypted with XChaCha20-Poly1305 using keys exchanged via X25519 sealed boxes.
- **Journalist credentials**: Passwords hashed with Argon2id. Private keys encrypted at rest with password-derived keys.
- **Provenance**: Every action produces a SHA-256 hash chain for evidence integrity verification.

### What it protects against

- **Server compromise**: Database contains only ciphertext. No plaintext, no keys.
- **Network surveillance**: All traffic over HTTPS. Source-facing pages work over Tor.
- **Insider threat**: Journalists can only decrypt threads they have access to.

### What it doesn't protect against

- **Compromised client device**: If a source's browser is compromised, encryption doesn't help.
- **Journalist credential theft**: If a journalist's password is stolen, their threads are accessible.
- **Metadata**: The server knows when tips were submitted and how many messages exist, but not their content.

## Configuration

All configuration is in `.env`. See [`.env.example`](.env.example) for every option.

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `DOMAIN` | Yes | — | Your domain name (e.g., `tips.newsroom.com`) |
| `POSTGRES_PASSWORD` | Yes | — | Database password |
| `JWT_SECRET` | Yes | — | JWT signing key (min 32 bytes) |
| `POSTGRES_DB` | No | `scrivault` | Database name |
| `POSTGRES_USER` | No | `scrivault` | Database user |
| `MAX_REQUEST_BODY` | No | `52428800` | Max upload size in bytes (50 MB) |
| `LOG_LEVEL` | No | `info` | Log level: `debug`, `info`, `warn`, `error` |
| `SHUTDOWN_TIMEOUT` | No | `10s` | Graceful shutdown timeout |

## Operations

### Updating

```bash
docker compose pull
docker compose up -d
```

Database migrations run automatically on startup.

### Backups

```bash
# Dump the database (contains only ciphertext)
docker compose exec db pg_dump -U scrivault scrivault > backup-$(date +%F).sql

# Restore
docker compose exec -T db psql -U scrivault scrivault < backup-2025-01-15.sql
```

### Monitoring

```bash
# Service status
docker compose ps

# Application logs
docker compose logs -f scrivault

# Health check
curl -s https://your-domain.com/healthz
```

### Stopping

```bash
docker compose down        # stop services, keep data
docker compose down -v     # stop services AND delete all data
```

## Documentation

- **[Admin guide](docs/admin-guide.md)** — Deployment, configuration, updates, monitoring, backup, Tor setup.
- **[Source guide](docs/source-guide.md)** — Plain-language guide for sources submitting tips. Designed for newsrooms to publish on their website.

## Comparison with SecureDrop

| | Scrivault | SecureDrop |
|---|-----------|------------|
| **Deployment** | Single `docker compose up` | Requires 2+ dedicated servers, Ansible |
| **Infrastructure** | Any VPS with Docker | Dedicated hardware, air-gapped viewing station |
| **Encryption** | Client-side E2E (browser) | Server-side GPG |
| **Source interface** | Modern web app | Tor-only, text-based |
| **Setup time** | ~60 seconds | Days to weeks |
| **Maintenance** | `docker compose pull && up` | Manual OS updates, Ansible playbooks |
| **Tor support** | Optional (works over clearnet + Tor) | Required |
| **Cost** | $5-20/mo VPS | $1,000+ hardware |

Scrivault is not a replacement for SecureDrop in high-threat environments. It's designed for newsrooms that need source protection without dedicated security infrastructure.

## License

AGPL-3.0. See [LICENSE](LICENSE).
