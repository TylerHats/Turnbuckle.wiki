# Operations, Code Signing, Backups & Updates

## 1. Windows Executable Signing API (EV Authenticode)

Under **System Admin -> Windows Signing API**, configure an external PE signing endpoint (matching `Vitrine-RMM`'s signing pipeline):

- **Protocol**: `POST <endpoint>/sign` (`multipart/form-data` with `file` and `batch_id`), supporting raw PE binary responses, JSON base64 payloads, and batch `/download/<batch_id>` ZIP archives.
- **Auth Modes**: `none`, `bearer`, `x_api_key`, or `custom_header` (RFC 7230 validated).
- **Strict Verification**: Validates `IMAGE_DIRECTORY_ENTRY_SECURITY` and `WIN_CERTIFICATE` PKCS#7 `SignedData` structure before storing or serving signed `.exe` files.
- **Automation**: Automatically signs uploaded Windows agent slots (`auto_resign_on_update`) and dynamically signs pre-keyed or generic Windows downloads after embedding `TURNBUCKLE_CONFIG_V1` config trailers (`auto_sign_downloads`).

## 2. Encrypted Backups, PostgreSQL pg_dump & Off-Box Replication

- **Format**: Streaming `.tar.gz` encrypted with AES-256-GCM (`TBENC001` magic + HKDF `backup-archive-v1` subkey) containing either a WAL-safe SQLite `VACUUM INTO` snapshot or a custom-format PostgreSQL `pg_dump -Fc` (`postgres.dump` restored cleanly via `pg_restore --clean --if-exists`), `branding/` assets, and `manifest.json`.
- **Scheduling, Verification & Off-Box Sync**: Configurable cron schedule (`0 0 3 * * *` default), retention pruning, on-demand archive cryptographic/engine verification (`POST /api/admin/backups/verify/:filename`), and automatic or manual off-box replication (`POST /api/admin/backups/sync-offbox/:filename`) to **S3** (pure-Rust AWS SigV4) or **SFTP**.
- **Archive Inspector & Hardened Restore**: Pre-scans uploaded archives (`POST /api/admin/backups/inspect`) to display manifest metadata and reject path traversal (`..`), absolute paths, symlinks, and hard links before staging and restoring.

## 3. Dual-Channel Self-Updater, Visual + YAML/JSON Controls & Observability

- **Channels**:
  - `stable`: Queries GitHub Releases (`/repos/<repo>/releases/latest`) and displays release tags and release notes.
  - `alpha`: Queries the latest `main` branch commit (`/repos/<repo>/commits/main`).
- **Agent Binary Slots & Per-OS Auto vs. Manual Sync**: Manages `windows/amd64`, `linux/amd64`, `linux/arm64`, and `macos/universal` binaries under `<DATA_DIR>/agent-slots/` with `.prev` rollback support (`POST /api/admin/agent-slots/:os/:arch/rollback`) and **OS/arch-targeted** `OtaUpdateAvailable` pushes over `/ws/agent`.
  - Under **System Admin -> Updates & Client Packages**, enable **Auto-sync** independently for Windows, Linux, or macOS or trigger manual **Sync Now** (`POST /api/admin/updates/sync`). If macOS `.pkg` assets lag behind Windows/Linux on a new GitHub Release, Turnbuckle records `pending_asset` and preserves the prior macOS slot safely until the `.pkg` finishes uploading.
  - Admins can also trigger targeted recovery updates to any older connected agent (`POST /api/admin/devices/:device_id/push-ota`), and `turnbuckle-proto` preserves forward/backward `#[serde(default)]` JSON compatibility across agent and server versions.

## 4. Key REST, SCIM, Observability & WebSocket Endpoints

| Endpoint | Purpose |
| :--- | :--- |
| `GET /api/health` / `GET /api/healthz` | Liveness & OOBE completion status (always accessible) |
| `GET /api/readyz` | Readiness check verifying database connectivity |
| `GET /metrics` | Prometheus metrics (`turnbuckle_uptime_seconds`, devices by state, online agents, VPN sessions, auth/download counters; loopback or Bearer token) |
| `GET /api/agent/network-config` | Dynamic HTTPS STUN/STUNS/TURN/TURNS/WSS port sync |
| `GET /api/agent/branding` | Public white-label branding & Light/Dark theme sync |
| `POST /api/agent/enroll` | Generic or pre-keyed (user/floating) device enrollment |
| `POST /api/agent/rotate-key` | Live authenticated WireGuard X25519 key rotation |
| `GET /ws/agent` | Authenticated agent control WebSocket |
| `GET /ws/relay` | Authenticated DERP-style encrypted WireGuard packet relay |
| `GET /api/public/download/meta` | Public download capabilities & gate requirements |
| `POST /api/public/download/authorize` | ALTCHA PoW / Turnstile / PIN verification -> single-use ticket |
| `GET /api/public/download/file/:os/:arch` | Generic zero-tenant branded installer (`.exe` w/ trailer + EV signature, Linux binary w/ trailer, or macOS `.command` bootstrapper) |
| `GET /api/public/download/raw-pkg/macos/:arch` | Untouched signed macOS `.pkg` archive (`X-Turnbuckle-Sha256`) |
| `GET /api/public/download/prekeyed/:token/:os/:arch` | Pre-keyed tenant/user installer |
| `/scim/v2/*` | RFC 7644 SCIM 2.0 user provisioning & real-time de-provisioning |
