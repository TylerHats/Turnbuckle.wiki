# Turnbuckle Wiki

Welcome to the **Turnbuckle** technical documentation. Turnbuckle is a self-hosted, multi-tenant enterprise WireGuard® VPN and Zero-Trust access control plane built in Rust and React, designed for MSPs and IT teams.

## Documentation Index

- [**Installation & Setup**](Installation-and-Setup) — Docker Compose, Bare-Metal Debian/Ubuntu `systemd`, Reverse Proxy examples (Nginx, Caddy, Traefik), and OOBE Self-Tests.
- [**Architecture & Security**](Architecture-and-Security) — Native control plane, HKDF + AES-256-GCM SecretVault, Argon2id, Local/TOTP/Passkeys/Authentik OIDC SSO, CSRF defenses, 35-permission RBAC, and HMAC-SHA256 hash-chained audit logs.
- [**OIDC SSO & Authentik Guide**](OIDC-SSO-and-Authentik) — Step-by-step Authentik provider setup, Global Admin & Tenant Group mapping, and Desktop Tray `/device-auth` SSO handoff.
- [**Multi-Tenancy, Bridging & Enterprise Modules**](Multi-Tenancy-Bridging-and-Modules) — Isolated `100.64.0.0/10` CIDRs, Tray Tenant Switcher, temporary/permanent Cross-Tenant Bridges, and all 10 per-tenant feature modules.
- [**Endpoints, Public Downloads & Tray App**](Endpoints-Downloads-and-Tray) — Public `/download` anti-abuse gates, Generic vs. Pre-Keyed User/Floating-Slot installers, Headless auto-detection & CLI, Cross-OS White-Labeled Tray, and Rolling-Window session re-auth.
- [**Networking, Smart DNS, Escape & Exit Nodes**](Networking-DNS-Escape-and-Exit-Nodes) — Smart/Conditional DNS, local subnet/adapter bypass, Trusted-Network Auto-Pause, Kill Switch, HA Escape Endpoints, Exit Nodes, Twingate FQDN resources, and Built-in vs. External Coturn relays.
- [**Operations, Code Signing, Backups & Updates**](Operations-Signing-Backups-and-Updates) — Windows EV Code Signing API, System SMTP mailer, AES-256-GCM encrypted backups/inspect/restore, Stable vs. Alpha self-updater, and REST/WSS API reference.
