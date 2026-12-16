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
2. `TURNBUCKLE_MASTER_KEY` (32-byte hex/base64 keys are used directly; human passphrases are automatically stretched with **Argon2id** `64 MiB` memory cost, `3` iterations, salt `tb-vault-kdf-v2!`)
3. Auto-generated 32-byte `<DATA_DIR>/.vault-key.json` (`0600` permissions)

---

## 3. Authentication: Local, TOTP, Passkeys & Authentik OIDC

![Turnbuckle Sign-In Portal](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/ui-login.png)

- **Local Auth**: Argon2id password hashes (with timing equalization across unknown/SSO accounts), `HttpOnly` + `SameSite=Lax` + `Secure` (under HTTPS) cookie sessions, strict mutation CSRF checks (`Sec-Fetch-Site: cross-site` rejection plus required matching `Origin`), HSTS/COOP/Permissions-Policy headers, and sliding-window IP rate limiting.
- **TOTP 2FA & Step-Up MFA**: RFC 6238 SHA-1/6-digit/30s TOTP with 10 single-use HMAC-SHA256 recovery codes; pending re-enrollment secrets stay in memory until confirmed so abandoning enrollment never disables MFA. Optional **Admin Step-Up MFA** (`POST /api/auth/step-up` — automatically prompted via modal in System Admin when enabled) enforces fresh TOTP verification before high-risk System Admin mutations.
- **Static Peer Zero-Trust Enforcement & Posture Checks**: When a tenant enables `zero_trust_acls`, generated static WireGuard `.conf` peers are filtered through the exact same ACL evaluator rather than bypassing zero-trust policy. Device posture enforces `min_windows_build`, `min_macos_version`, `min_linux_kernel`, and `min_agent_version`, plus disk encryption, firewall, domain/MDM join, and required processes.
- **Passkeys & Hardware Security Keys**: Full WebAuthn (`webauthn-rs`) registration and authentication supporting FIDO2 roaming hardware keys and platform passkeys, with `sign_count` rollback clone detection (`passkey_clone_suspected`).
- **Authentik & OIDC SSO (`S256` PKCE + Nonce via native `jsonwebtoken`/`ring`)**:
  - Full step-by-step setup: [**OIDC SSO & Authentik Guide**](OIDC-SSO-and-Authentik) (includes RFC 7644 **SCIM 2.0** provisioning/de-provisioning at `/scim/v2/*`).
  - Encrypted `client_secret` never leaves the vault (`GET /api/admin/oidc` exposes only `client_secret_configured: bool`).
  - Set Redirect URI in Authentik to `https://vpn.example.com/api/auth/oidc/callback`.
  - Turnbuckle verifies the asymmetric JWKS signature (rejecting symmetric algorithms), queries `userinfo`, enforces `email_verified: true` when enabled, reads `group_claim` (default `groups`), performs two-way sync of `admin_group` and `tenant_group_map` (including de-provisioning removed tenants and revoking VPN sessions), preserves `?code=` across `/device-auth` redirects, and surfaces IdP errors (`?oidc_error=...`).
- **Self-Service Password Reset**: Toggleable per tenant (`self_service_password_reset`), backed by System SMTP, single-use 30-minute SHA-256-hashed tokens, automatic revocation of all existing web sessions, and `/reset-password?token=...` UI form.

---

## 4. RBAC, Endpoint Key Rotation & Tamper-Evident Audit Log

Turnbuckle enforces 35 granular permissions across built-in roles (**Global Admin**, **Tenant Admin**, **Standard User**) and custom per-tenant roles. Tenant role editors are blocked from adding system-scoped permissions (`Permission::is_system()`), modifying built-in or cross-tenant roles, or assigning `role-global-admin`.

Tenants can configure scheduled **WireGuard Key Rotation** (`wg_key_rotation_days`, pushing `RotateKeyRequired` to connected agents for live `POST /api/agent/rotate-key` re-keying) and automatic **Floating Unassigned Device Expiry** (`floating_device_expiry_hours`).

Every security-relevant action is appended to `audit_logs` with an HMAC-SHA256 chain (`prev_hash` -> `entry_hash` prefixed `v2:`). System Admins can verify chain integrity at any time via **System Admin -> Audit Chain & SIEM** (`GET /api/admin/audit`) and stream alerts to external SIEM webhooks (`json`, `cef`, `slack`, `teams`, `discord`) or SMTP recipients.
