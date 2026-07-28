# nginx

Automated nginx SSL/TLS reverse proxy with Let's Encrypt certificate management.

## Prerequisites

- Docker Engine 20.10+
- Docker Compose v2 (comes with Docker Desktop, or install `docker-compose-plugin`)
- A domain pointing to your server's IP address

## Quick Start

1. Clone this repository
2. Copy `.env.example` to `.env` and configure if needed
3. Create the shared `edge` network (once per host — see [Proxying to containers](#proxying-to-containers-the-edge-network)):

```sh
docker network create edge
```

4. Start the services:

```sh
docker compose up -d
```

5. Create your first SSL certificate and proxy:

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

`PROXY_URL` must be `scheme://host:port` with **no path** — see
[Proxying to containers](#proxying-to-containers-the-edge-network).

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

## Proxying to containers: the `edge` network

nginx joins a shared **external** docker network named `edge`, alongside its own `default`
network. Any application stack that needs public traffic puts its **public-facing container**
on `edge` with a unique network alias, and nginx proxies to that alias:

```sh
docker network create edge     # once per host, before the first `docker compose up`
```

```yaml
# in the application stack's compose file
networks:
  edge:
    external: true
  internal:      # everything that must NOT be publicly routable stays here

services:
  api:
    # no `ports:` — nginx reaches this container over `edge`
    networks:
      edge:
        aliases: [myapp-api-prod]
      internal:
  postgres:
    networks: [internal]
```

```sh
./scripts/cert-create api.example.com admin@example.com http://myapp-api-prod:3000
```

The application then publishes **no host port at all**, which removes port conflicts between
stacks and keeps databases off the public interface.

Rules worth respecting:

- **Always proxy to an explicit, globally unique alias**, never a bare service name. Compose also
  registers each service's plain name as an alias on every network it joins, so two stacks that
  both define a service called `api` will both answer to `api` on `edge` and DNS will round-robin
  between them.
- **Only put the public-facing container on `edge`.** Everything on `edge` can reach everything
  else on `edge`.
- **`PROXY_URL` must be `scheme://host:port`, with no path.** The generated config resolves the
  upstream through a variable (below), and nginx only passes the request URI through unchanged
  when the proxy target has no URI part.
- Proxying to a host port (`http://localhost:8000`, `http://<public-ip>:8000`) still works
  unchanged — adopting `edge` is per-domain and incremental.

### Why the generated config uses `resolver` + `$upstream`

`nginx-config-proxy` emits:

```nginx
resolver 127.0.0.11 valid=10s ipv6=off;
…
set $upstream http://myapp-api-prod:3000;
proxy_pass $upstream;
```

A literal `proxy_pass http://myapp-api-prod:3000;` would be resolved **once at config load** and
cached for the worker's lifetime. That means nginx **refuses to start** whenever that backend
container happens to be down (`host not found in upstream`) — taking every other domain on the
host down with it — and it keeps proxying a stale IP after the backend is recreated, until someone
reloads nginx.

Routing through a variable defers resolution to request time against Docker's embedded DNS
(`127.0.0.11`): nginx starts even when a backend is down (that domain returns 502, the others
serve normally) and picks up a new container IP within the TTL, so application deploys need no
nginx reload. Public DNS names still resolve — the embedded resolver forwards them upstream.

Domain configs generated before this change keep their literal `proxy_pass` until they are
regenerated (`cert-create`, or `nginx-config-proxy … | sudo tee nginx/domains/DOMAIN.conf`
followed by `./scripts/nginx-reload`).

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
