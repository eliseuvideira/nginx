# nginx

Automated nginx SSL/TLS reverse proxy with Let's Encrypt certificate management.

## Prerequisites

- Docker Engine 20.10+
- Docker Compose v2 (comes with Docker Desktop, or install `docker-compose-plugin`)
- A domain pointing to your server's IP address

## Quick Start

1. Clone this repository
2. Copy `.env.example` to `.env` and configure if needed
3. Start the services:

```sh
docker compose up -d
```

4. Create your first SSL certificate and proxy:

```sh
./scripts/cert-create subdomain.domain.com email@example.com http://localhost:8000
```

## Scripts

### Certificate Management

#### cert-create

Creates an SSL certificate and nginx proxy configuration for a domain.

```sh
./scripts/cert-create DOMAIN EMAIL PROXY_URL
```

Example:
```sh
./scripts/cert-create api.example.com admin@example.com http://localhost:3000
```

#### cert-remove

Removes a domain's SSL certificate and nginx configuration.

```sh
./scripts/cert-remove DOMAIN
```

Example:
```sh
./scripts/cert-remove api.example.com
```

#### cert-list

Lists all configured domains and their certificate expiry dates.

```sh
./scripts/cert-list
```

#### cert-renew

Manually triggers certificate renewal for all domains.

```sh
./scripts/cert-renew
```

#### backup-certs

Backs up all certificates to a specified directory.

```sh
./scripts/backup-certs BACKUP_DIR
```

Example:
```sh
./scripts/backup-certs /path/to/backups
```

### Nginx Management

#### nginx-reload

Tests and reloads the nginx configuration.

```sh
./scripts/nginx-reload
```

#### nginx-test

Tests the nginx configuration without reloading.

```sh
./scripts/nginx-test
```

#### nginx-basic-auth

Adds a user to the htpasswd file for basic authentication.

```sh
./scripts/nginx-basic-auth USERNAME PASSWORD
```

Example:
```sh
./scripts/nginx-basic-auth admin secretpassword
```

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PUBLIC_FOLDER_PATH` | Path to static files directory | `./public` |

### Directory Structure

```
nginx/
├── nginx/
│   ├── default.conf      # Default server configuration
│   ├── domains/          # Domain-specific configs (auto-generated)
│   ├── extras/           # Custom nginx configs
│   └── htpasswd          # Basic auth credentials
├── certbot/
│   ├── conf/             # SSL certificates
│   └── www/              # ACME challenge files
├── public/               # Default static content
└── scripts/              # Management scripts
```

### Custom Nginx Configuration

Place additional nginx configuration files in `nginx/extras/`. They will be automatically included.

## Security Features

The generated proxy configurations include:

- **HTTPS redirect** - All HTTP traffic redirected to HTTPS
- **HTTP/2** - Enabled by default for better performance
- **Security headers**:
  - `X-Frame-Options: SAMEORIGIN` - Clickjacking protection
  - `X-Content-Type-Options: nosniff` - MIME sniffing prevention
  - `X-XSS-Protection: 1; mode=block` - XSS filter
  - `Referrer-Policy: strict-origin-when-cross-origin`
  - `Strict-Transport-Security` (HSTS) - 1 year with subdomains
- **Gzip compression** - Enabled for text-based content
- **WebSocket support** - Proper headers for upgrade connections
- **TLS 1.2/1.3** - Modern cipher suites only

## Automatic Renewal

Certificates are automatically renewed every 12 hours by the certbot container. The renewal process only renews certificates expiring within 30 days.

## Troubleshooting

### Check nginx configuration

```sh
./scripts/nginx-test
```

### View nginx logs

```sh
docker compose logs nginx
```

### View certbot logs

```sh
docker compose logs certbot
```

### Check service health

```sh
docker compose ps
```

### Restart services

```sh
docker compose restart
```

## License

MIT
