# Operations, Code Signing, Backups & Updates

## 1. Windows Executable Signing API (EV Authenticode)

Under **System Admin -> Windows Signing API**, configure an external PE signing endpoint (matching `Vitrine-RMM`'s signing pipeline):

- **Protocol**: `POST <endpoint>/sign` (`multipart/form-data` with `file` and `batch_id`), supporting raw PE binary responses, JSON base64 payloads, and batch `/download/<batch_id>` ZIP archives.
- **Auth Modes**: `none`, `bearer`, `x_api_key`, or `custom_header` (RFC 7230 validated).
- **Strict Verification**: Validates `IMAGE_DIRECTORY_ENTRY_SECURITY` and `WIN_CERTIFICATE` PKCS#7 `SignedData` structure before storing or serving signed `.exe` files.
- **Automation**: Automatically signs uploaded Windows agent slots (`auto_resign_on_update`) and dynamically signs pre-keyed or generic Windows downloads after embedding `TURNBUCKLE_CONFIG_V1` config trailers (`auto_sign_downloads`).

## 2. Encrypted Backups & Hardened Restore

- **Format**: Streaming `.tar.gz` encrypted with AES-256-GCM (`TBENC001` magic + HKDF `backup-archive-v1` subkey) containing a WAL-safe SQLite `VACUUM INTO` snapshot, `branding/` assets, and `manifest.json`.
- **Scheduling & Retention**: Configurable cron schedule (`0 0 3 * * *` default) and automatic pruning of older archives.
- **Archive Inspector & Hardened Restore**: Pre-scans uploaded archives to reject path traversal (`..`), absolute paths, symlinks, and hard links before staging and restoring.

## 3. Dual-Channel Self-Updater & Agent Slots

- **Channels**:
  - `stable`: Queries GitHub Releases (`/repos/<repo>/releases/latest`) and displays release tags and release notes.
  - `alpha`: Queries the latest `main` branch commit (`/repos/<repo>/commits/main`).
- **Agent Binary Slots**: Manages `windows/amd64`, `linux/amd64`, `linux/arm64`, and `macos/universal` binaries under `<DATA_DIR>/agent-slots/` with `.prev` rollback support (`POST /api/admin/agent-slots/:os/:arch/rollback`) and live `OtaUpdateAvailable` broadcasts over `/ws/agent`.

## 4. Key REST & WebSocket Endpoints

| Endpoint | Purpose |
| :--- | :--- |
| `GET /api/health` | Health & OOBE completion status |
| `GET /api/agent/network-config` | Dynamic HTTPS STUN/STUNS/TURN/TURNS/WSS port sync |
| `GET /api/agent/branding` | Public white-label branding & Light/Dark theme sync |
| `POST /api/agent/enroll` | Generic or pre-keyed (user/floating) device enrollment |
| `GET /ws/agent` | Authenticated agent control WebSocket |
| `GET /ws/relay` | Authenticated DERP-style encrypted WireGuard packet relay |
| `GET /api/public/download/meta` | Public download capabilities & gate requirements |
| `POST /api/public/download/authorize` | ALTCHA PoW / Turnstile / PIN verification -> single-use ticket |
| `GET /api/public/download/file/:os/:arch` | Generic zero-tenant branded installer |
| `GET /api/public/download/prekeyed/:token/:os/:arch` | Pre-keyed tenant/user installer |
