# OIDC Single Sign-On & Authentik Guide

Turnbuckle supports standards-compliant **OpenID Connect (OIDC) Authorization Code + `S256` PKCE + Nonce** authentication with **Authentik**, Keycloak, Entra ID, Okta, and Google Workspace. Every release is verified end-to-end against a live **Authentik** instance using Playwright.

---

## 1. Configure Authentik Provider & Application

In Authentik's Admin Interface:

1. Navigate to **Applications -> Providers -> Create -> OAuth2/OpenID Provider**:
   - **Name**: `Turnbuckle OIDC`
   - **Authorization flow**: `default-provider-authorization-implicit-consent` (or explicit consent)
   - **Client type**: `Confidential`
   - **Client ID** & **Client Secret**: Copy these values (Turnbuckle encrypts `client_secret` at rest with `SecretVault` HKDF + AES-256-GCM and never returns it in API responses)
   - **Strict Redirect URI**:
     ```
     https://vpn.example.com/api/auth/oidc/callback
     ```
     *(You can copy the exact callback URI directly from Turnbuckle's **System Admin -> Single Sign-On (OIDC)** panel.)*
   - **Scopes / Property Mappings**: Include `openid`, `email`, and `profile` (Authentik's `profile` scope includes user `groups`).
   - Enable **Include claims in id_token**.
2. Navigate to **Applications -> Applications -> Create**:
   - **Name**: `Turnbuckle`
   - **Slug**: `turnbuckle` (your Issuer URL will be `https://auth.example.com/application/o/turnbuckle/`)
   - **Provider**: Select `Turnbuckle OIDC`
   - **Launch URL**: `https://vpn.example.com`
3. Create **Groups** in Authentik (optional but recommended for automatic RBAC and tenant assignment):
   - e.g., `Turnbuckle Admins` -> maps to Global Admin (`is_global_admin = true`)
   - e.g., `Beta Users` -> maps to tenant slug `beta`

---

## 2. Configure Turnbuckle (`System Admin -> Single Sign-On (OIDC)`)

Open **System Admin -> Single Sign-On (OIDC)** in Turnbuckle:

| Field | Example Value (Authentik) | Notes |
| :--- | :--- | :--- |
| **Display Name** | `Authentik SSO` | Rendered as `Continue with Authentik SSO` on the login screen. |
| **Issuer URL** | `https://auth.example.com/application/o/turnbuckle/` | Trailing slash must match `.well-known/openid-configuration` `issuer`. |
| **Client ID** | `turnbuckle-client` | From Authentik Provider. |
| **Client Secret** | *(secret)* | Encrypted at rest via AES-256-GCM; redacted (`client_secret_configured: true`) on `GET /api/admin/oidc`. |
| **Scopes** | `openid profile email` | Space-delimited scopes. |
| **Group Claim** | `groups` | Claim name in ID token / UserInfo payload containing Authentik group names. |
| **Global Admin Group** | `Turnbuckle Admins` | Exact group name granting Turnbuckle Global Administrator privileges. |
| **Tenant Group Map JSON** | `{"Beta Users":"beta"}` | Maps OIDC group names to Turnbuckle tenant slugs for automatic tenant assignment. |
| **Require Verified Email** | Checked (`email_verified = true`) | Rejects accounts whose IdP claim lacks `email_verified: true`. |

![Turnbuckle System Admin Authentik OIDC Config](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/sso-authentik-config.png)

---

## 3. Browser Login & Tenant Mapping Behavior

1. Users visit `https://vpn.example.com` and click **Continue with Authentik SSO**.
   ![Turnbuckle Login with Authentik SSO Button](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/sso-login.png)
2. Turnbuckle generates a cryptographic `state` cookie, PKCE verifier (`S256`), and `nonce`, and redirects to Authentik:
   ![Authentik OIDC Prompt for Turnbuckle](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/sso-authentik-prompt.png)
3. Upon callback to `/api/auth/oidc/callback`:
   - Turnbuckle verifies `state`, exchanges the code with PKCE, validates the ID token signature and `nonce`, queries UserInfo, and syncs group memberships (`Global Admin Group` and `Tenant Group Map`).
   - Users in `Turnbuckle Admins` receive `is_global_admin: true` and access to **System Admin**.
   - Users only in `Beta Users` receive isolated access **only** to `Beta Ops` (`slug: beta`) with zero visibility into other tenants.
   - If the IdP returns an error (`?error=access_denied&error_description=...`), Turnbuckle redirects cleanly to `/?oidc_error=...` and renders the error banner on the login screen rather than failing with a raw JSON error.

---

## 4. Desktop Tray / CLI Device Sign-In Handoff (`/device-auth`)

When `turnbuckle-agent` or `turnbuckle-tray` initiates endpoint authentication (`POST /api/auth/device/start`):

1. Turnbuckle issues a short-lived `user_code` (e.g., `C4BC-D031`) and opens `/device-auth?code=C4BC-D031`.
2. Unauthenticated users see the login screen with `device_user_code` preserved on every **Continue with ...** SSO button.
3. After signing in through Authentik, Turnbuckle redirects straight back to `/device-auth?code=C4BC-D031` with the device verification code and permitted tenant workspace pre-populated:
   ![Device Auth Approval after Authentik SSO](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/sso-device-auth.png)
4. Clicking **Approve Device** enforces the tenant's `require_oidc` / `require_mfa` policies, binds floating unassigned devices (`floating_unassigned` -> `active`), starts the WireGuard VPN session, and pushes updated PeerMaps over `/ws/agent`.

---

## 5. Two-Way Group De-Provisioning & SCIM 2.0 (`/scim/v2`)

- **OIDC Two-Way Sync**: On each OIDC login, if a user is removed from `Global Admin Group` or mapped tenant groups in `Tenant Group Map`, Turnbuckle removes their access to those managed tenants, revokes active VPN sessions there, and pushes updated empty PeerMaps to affected endpoints.
- **SCIM 2.0 Bearer Endpoints**: Create Bearer tokens under **System Admin -> Single Sign-On (OIDC) -> SCIM 2.0** and point Authentik, Okta, or Entra ID SCIM provisioning at `https://vpn.example.com/scim/v2` (`/ServiceProviderConfig`, `/Users`, `/Users/:id`, `/Groups`). Setting `active: false` (`PATCH`) or `DELETE` immediately disables the user, revokes all web & VPN sessions, pauses devices (`paused_reauth`), and logs a hash-chained audit event.

