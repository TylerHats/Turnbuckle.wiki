# Endpoints, Public Downloads & Tray App

## 1. Public Download Portal (`/download`) & Anti-Abuse Safety Nets

The public `/download` page serves generic, white-labeled installers containing **only** the server URL and public branding — **zero tenant identifiers or WireGuard keys**. Protected by System Admin-configurable safety nets (**System Admin -> Download Safety**):

- Sliding-window per-IP hourly download rate limit
- Global concurrent download stream semaphore
- IP allowlist and IP blocklist (CIDR or single IP)
- Self-hosted **ALTCHA SHA-256 Proof-of-Work** (`GET /api/public/download/pow-challenge`, zero third-party cookies/tracking)
- Optional **Cloudflare Turnstile** verification
- Optional **Download Access PIN**
- Per-tenant device quotas & optional **Admin Device Approval Queue**

The public portal automatically detects the visitor's OS (Windows, macOS, or Linux) and displays step-by-step post-download installation instructions:

| OS Auto-Detection & Download Cards | Guided Install Instructions |
| :---: | :---: |
| ![Public Download OS Auto-Detection](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/ui-downloads-detected.png) | ![Public Download Install Steps](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/ui-downloads-steps.png) |

Authenticated users manage their own TOTP 2FA, WebAuthn Passkeys/hardware security keys, WireGuard `.conf`/QR exports, and active sessions in **Self-Service**:

![User Self-Service Portal](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/ui-self-service.png)

## 2. Pre-Keyed Installers (User-Bound vs. Floating Empty User Slot)

Tenant Admins (**Tenant Console -> Pre-Keyed Installers**) can generate single-use or multi-use enrollment tokens and pre-keyed download links (`/download/t/<token>`):

- **User-Bound Token**: Ties enrolled endpoints to a specific user (ideal for headless servers, Escape Endpoints, or Exit Nodes).
- **Floating Empty User Slot (`bound_user_id = null`)**: Allows endpoints (e.g., lab PCs or imaged laptops) to enroll and connect to `/ws/agent` to sync branding, custom relay ports, and OTA updates immediately — while holding **zero** VPN peers or network access (`state = floating_unassigned`) until a user signs in via browser auth or an admin assigns the device.
- **Self-Service Adoption Token (`POST /api/self/adoption-token`)**: Legacy tokenless enrollment is **disabled by default** (`allow_tokenless_enrollment = false`); signed-in users can generate short-lived adoption tokens in Self-Service for `turnbuckle-agent enroll --adoption-token <token>`.

## 3. Session Re-Authentication Policies (Rolling Window vs. Fixed vs. Always-On)

Configurable per tenant (**Tenant Console -> Session & Re-Auth**):

- **Always-On (`always_on`)**: Tailscale-like mode — no periodic re-authentication after enrollment.
- **Fixed Lifetime (`fixed`)**: Hard session expiration after `max_lifetime_secs`.
- **Rolling Inactivity Window (`rolling_window`)**: `turnbuckle-agent` sends real WireGuard RX/TX `ActivityHeartbeat` updates every 20 seconds while active, extending `idle_expires_at`. Active workday traffic stays authenticated (surviving short breaks), while overnight/weekend inactivity expires cleanly and pauses the tunnel (`paused_reauth`). Optionally bounded by a hard cap (`max_lifetime_secs`), MFA/Passkey/OIDC requirements, and configurable advance warning (`warn_before_secs`, default 15 minutes).

## 4. Headless Auto-Detection & CLI (`turnbuckle-agent`)

`turnbuckle-agent` automatically detects headless environments (no `DISPLAY`/`WAYLAND_DISPLAY` on Linux, Session 0 Windows Services, SSH sessions, or `--headless`) and runs purely in CLI/daemon mode:

```bash
turnbuckle-agent service
turnbuckle-agent enroll --server https://vpn.example.com [--token tbk_...] [--advertise-routes 10.20.0.0/24] [--exit-node]
turnbuckle-agent login
turnbuckle-agent up | down | status
turnbuckle-agent switch-tenant <TENANT_UUID>
turnbuckle-agent dns-test
turnbuckle-agent diagnostics
turnbuckle-agent update <URL> <SHA256>
```

## 5. Cross-OS White-Labeled Tray (`turnbuckle-tray`) & Enterprise Packaging

`turnbuckle-tray` communicates with `turnbuckle-agent` over an authenticated local loopback IPC channel (`127.0.0.1` + `0600` `ipc.json` token), surfaces live WireGuard telemetry (`transport_mode`, Rx/Tx bytes, handshake age, RTT), delivers native OS notifications on session/re-auth events, and renders dynamic per-user `tray_design` menus (header templates, custom links, conditional tenant switcher & admin link) alongside monochrome Light/Dark icons on:
- **Linux**: Pure-Rust D-Bus StatusNotifierItem (`ksni` + `zbus`, compatible with GNOME & KDE Plasma; zero GTK/GLib dependency) + `notify-send`, packaged via `packaging/linux/build-deb.sh` and `packaging/linux/build-rpm.sh`.
- **Windows**: Native Win32 `Shell_NotifyIconW` & `NIF_INFO` balloon notifications, packaged via WiX MSI (`packaging/windows/turnbuckle.wxs`) or Inno Setup EXE (`packaging/windows/turnbuckle.iss`).
- **macOS**: Direct AppKit (`NSStatusBar` / `NSMenu` via `objc2-app-kit`) menu bar status item with 3-second dynamic `NSTimer` refresh & `osascript` notifications; installed via Universal `.pkg` (`LaunchDaemons/io.turnbuckle.agent.plist` + `LaunchAgents/io.turnbuckle.tray.plist`) with optional Apple codesign & notarization in `.github/workflows/macos-agent.yml`.

| Windows 11 System Tray | Ubuntu 24.04 GNOME Indicator | macOS Sonoma Menu Bar |
| :---: | :---: | :---: |
| ![Windows 11 Tray](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/tray-windows.png) | ![Ubuntu 24.04 Tray](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/tray-ubuntu.png) | ![macOS Sonoma Tray](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/tray-macos.png) |
