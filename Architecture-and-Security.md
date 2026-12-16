# Architecture & Security

## 1. Native Control Plane Architecture

Turnbuckle uses a 100% native WireGuard control plane implemented in Rust (`turnbuckle-server`, `turnbuckle-relay`, `turnbuckle-db`, `turnbuckle-crypto`, `turnbuckle-proto`), without Headscale or third-party mesh coordinators.

- **Workspace Crates**:
  - `turnbuckle-proto`: Shared DTOs, 35 RBAC `Permission` variants, `SessionAuthPolicy`, `DnsPolicy`, `PeerMapPayload`, `ControlWsMessage`, and `AgentIpcRequest`.
  - `turnbuckle-crypto`: Argon2id password hashing, HKDF-SHA256 + AES-256-GCM `SecretVault`, `v2:` HMAC-SHA256 audit chain, RFC 6238 TOTP + recovery codes, X25519 WireGuard keypairs, ALTCHA SHA-256 PoW, TURN HMAC-SHA1 credentials, and PE Authenticode PKCS#7 structural verification.
  - `turnbuckle-db`: Dual SQLite (WAL) + PostgreSQL repository with isolated per-tenant `/16` CIDR allocation inside `100.64.0.0/10`.
  - `turnbuckle-relay`: Built-in RFC 5389 STUN/STUNS, RFC 5766 TURN/TURNS, and DERP-style `/ws/relay` hub gated by `RelayAuthOracle`.

---

## 2. Cryptographic Secret Vault

All sensitive settings (SMTP password, Signing API key, OIDC client secrets, Turnstile secret, pre-keyed enrollment ciphertexts, user TOTP secrets) are encrypted at rest with **AES-256-GCM** using purpose-bound **HKDF-SHA256** subkeys and Authenticated Associated Data (AAD).

Master key resolution priority:
1. `TURNBUCKLE_MASTER_KEY_FILE`
2. `TURNBUCKLE_MASTER_KEY`
3. Auto-generated 32-byte `<DATA_DIR>/.vault-key.json` (`0600` permissions)

---

## 3. Authentication: Local, TOTP, Passkeys & Authentik OIDC

![Turnbuckle Sign-In Portal](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/ui-login.png)

- **Local Auth**: Argon2id password hashes, `HttpOnly` + `SameSite=Lax` + `Secure` (under HTTPS) cookie sessions, strict mutation CSRF checks (`Sec-Fetch-Site: cross-site` rejection plus `Origin` / `Referer` validation), and sliding-window IP rate limiting.
- **TOTP 2FA**: RFC 6238 SHA-1/6-digit/30s TOTP with 10 single-use HMAC-SHA256 recovery codes.
- **Passkeys & Hardware Security Keys**: Full WebAuthn (`webauthn-rs`) registration and authentication supporting FIDO2 roaming hardware keys (YubiKey/Titan) and platform passkeys.
- **Authentik & OIDC SSO (`S256` PKCE + Nonce)**:
  - Full step-by-step setup: [**OIDC SSO & Authentik Guide**](OIDC-SSO-and-Authentik).
  - Encrypted `client_secret` never leaves the vault (`GET /api/admin/oidc` exposes only `client_secret_configured: bool`).
  - Set Redirect URI in Authentik to `https://vpn.example.com/api/auth/oidc/callback`.
  - Turnbuckle queries the OIDC `userinfo` endpoint, enforces `email_verified: true` when enabled, reads `group_claim` (default `groups`), grants Global Admin if `admin_group` matches, and assigns tenant memberships via `tenant_group_map` (e.g. `{"Beta Users": "beta"}`).
  - Preserves `?code=` (`device_user_code`) across SSO redirects for `/device-auth` tray approvals and safely surfaces IdP errors (`?oidc_error=...`).
- **Self-Service Password Reset**: Toggleable per tenant (`self_service_password_reset`), backed by System SMTP and single-use 30-minute SHA-256-hashed tokens.

---

## 4. RBAC & Tamper-Evident Hash-Chained Audit Log

Turnbuckle enforces 35 granular permissions across built-in roles (**Global Admin**, **Tenant Admin**, **Standard User**) and custom per-tenant roles.

Every security-relevant action is appended to `audit_logs` with an HMAC-SHA256 chain (`prev_hash` -> `entry_hash` prefixed `v2:`). System Admins can verify chain integrity at any time via **System Admin -> Audit Chain & SIEM** (`GET /api/admin/audit`) and stream alerts to external SIEM webhooks (`json`, `cef`, `slack`, `teams`, `discord`) or SMTP recipients.
