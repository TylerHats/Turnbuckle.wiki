# Installation & Setup

## 1. Deployment Options

### Option A: Docker Compose (Multi-Arch `linux/amd64` & `linux/arm64`)

Turnbuckle publishes hardened non-root (`UID 1000`) multi-arch images to `tylerhats/turnbuckle` and `ghcr.io/tylerhats/turnbuckle`.

```bash
curl -fsSLO https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docker-compose.yml
docker compose up -d
```

Exposed ports:
- `127.0.0.1:8080/tcp` — Control plane Web UI, REST API, `/ws/agent`, and `/ws/relay`
- `3478/udp` & `3478/tcp` — Built-in STUN & TURN server (customizable)
- `5349/tcp` — Built-in TLS STUNS & TURNS server (customizable)

### Option B: Bare-Metal Debian / Ubuntu (`systemd`)

```bash
git clone https://github.com/TylerHats/Turnbuckle.git
cd Turnbuckle
sudo ./install.sh
```

`install.sh` creates a locked `turnbuckle` service user, builds `web/dist`, compiles `turnbuckle-server` and `turnbuckle-agent` in `--release`, installs binaries to `/usr/local/bin/`, and activates `turnbuckle-server.service` with `ProtectSystem=strict`, `NoNewPrivileges=true`, and `UMask=0077`.

---

## 2. Reverse Proxy Configuration

Turnbuckle validates `X-Forwarded-For` and `X-Forwarded-Proto` **only** when the connecting socket IP matches `trusted_proxies` (configured in OOBE or **System Admin -> Proxy**). Ensure WebSocket upgrades are enabled for `/ws/agent` and `/ws/relay`.

### Nginx Example

```nginx
server {
    listen 443 ssl http2;
    server_name vpn.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### Caddy Example

```caddyfile
vpn.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

---

## 3. Step-by-Step OOBE Setup & Self-Tests

On first visit to `https://vpn.example.com`, all non-OOBE `/api/*` endpoints return HTTP `428 Precondition Required` until setup finishes. Bare-metal binds to `127.0.0.1` by default, and first-boot OOBE endpoints require the bootstrap setup token (`X-Oobe-Token`) auto-generated into `<DATA_DIR>/.oobe-bootstrap-token` and printed in startup logs (or set explicitly via `TURNBUCKLE_OOBE_TOKEN`).

1. **Brand**: Set platform name and primary/accent/secondary hex colors (plus optional Setup Token).
2. **Reverse Proxy Self-Test**: Enter your Public URL and trusted proxy CIDRs, then run `POST /api/oobe/test-proxy` to verify `X-Forwarded-*` trust, `Host` alignment, and protocol detection.
3. **STUN/STUNS/TURN/TURNS & WSS Relay Self-Test**: Customize UDP/TCP/TLS relay ports (or disable the built-in module server-wide to point at external Coturn) and run `POST /api/oobe/test-relay` to verify live UDP/TCP STUN binding, TLS STUNS/TURNS socket acceptance, and `/ws/relay` readiness.
4. **Admin & Initial Tenant**: Create the initial Global Administrator and first isolated tenant.
5. **Optional SMTP Test**: Verify outbound email delivery before locking OOBE (`oobe_completed = true`).

![Turnbuckle First-Run OOBE Wizard](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/ui-oobe.png)

Once OOBE completes, administrators manage reverse proxy trust, relay settings, branding, SMTP, signing API, OIDC SSO (see [OIDC SSO & Authentik Guide](OIDC-SSO-and-Authentik)), encrypted backups, and audit logs from **System Admin**:

![Turnbuckle System Admin Console](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/ui-admin.png)

---

## 4. Database Selection (SQLite WAL vs. PostgreSQL)

By default, Turnbuckle uses **SQLite in WAL mode** (`sqlite://<DATA_DIR>/turnbuckle.db`) with zero external dependencies. To use PostgreSQL instead, set:

```bash
DATABASE_URL=postgres://turnbuckle:strongpass@127.0.0.1:5432/turnbuckle
```

For Multi-Node High Availability (HA) control-plane deployments, enable distributed WebSocket event fanout across server instances:

```bash
# Option 1: PostgreSQL LISTEN/NOTIFY (zero external dependencies beyond Postgres)
TURNBUCKLE_HA_MODE=postgres

# Option 2: Redis Pub/Sub
TURNBUCKLE_HA_MODE=redis
TURNBUCKLE_REDIS_URL=redis://127.0.0.1:6379/0
```
