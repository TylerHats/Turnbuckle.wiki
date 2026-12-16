# Multi-Tenancy, Bridging & Enterprise Modules

## 1. Strict Tenant Isolation

Each tenant receives a dedicated overlay subnet (auto-allocated `/16` from `100.64.0.0/10`, starting at `100.64.0.0/16`, `100.65.0.0/16`, etc., or custom CIDR). Both the Peer-Map compiler (`services/peermap.rs`) and the WSS Relay Hub (`RelayAuthOracle`) strictly block cross-tenant visibility and packet forwarding by default. OIDC group mappings (`{"Beta Users":"beta"}`) automatically assign SSO users strictly to their permitted tenants.

![Turnbuckle Tenant Console](https://raw.githubusercontent.com/TylerHats/Turnbuckle/main/docs/screenshots/ui-tenant.png)

## 2. Tray Tenant Switcher (MSP & Multi-Tenant Users)

Users or IT/MSP engineers belonging to multiple tenants can switch their active tenant directly from the **System Tray -> Switch Tenant** submenu or `turnbuckle-agent switch-tenant <tenant_id>`. Switching updates the device's active tenant, allocates an overlay IP in the target tenant, clears prior peers, and pushes the new tenant's peer map live over `/ws/agent`.

## 3. System Admin Cross-Tenant Bridges

Global Admins can create **Cross-Tenant Bridges** (**System Admin -> Cross-Tenant Bridges** or `POST /api/admin/bridges`):

- **Scope**: `device` (specific source device to specific target device) or `tenant` (entire tenant-to-tenant).
- **Duration**: Temporary TTL (e.g., `60` minutes for an MSP support session) or **Permanent** (`duration_minutes: null`).
- **Direction & Port Filtering**: One-way or `bidirectional`, with configurable `allowed_ports` (`["*"]` or `["443", "22", "3389"]`).
- **Live Push & Audit**: Creating or deleting a bridge immediately recompiles and pushes peer maps to affected tenants and emits a hash-chained audit event.

## 4. Toggleable Per-Tenant Enterprise Modules

Each tenant can independently enable or disable these 10 modules under **Tenant Console -> Enterprise Modules**:

| Module Flag | Description |
| :--- | :--- |
| `zero_trust_acls` | When **on**, enforces identity/tag/device ACL rules with default-deny micro-segmentation; when **off**, operates in flat Standard VPN mesh mode. |
| `fqdn_app_resources` | Twingate-style FQDN/port app targets routed through designated Escape Endpoints. |
| `ha_escape_failover` | Primary/fallback priority election among online Escape Endpoints for overlapping subnets. |
| `device_posture_checks` | Verifies OS build, disk encryption (BitLocker/LUKS/FileVault), firewall, domain/MDM join, and required processes (`quarantine_on_failure`). |
| `trusted_network_auto_pause` | Automatically pauses the VPN tunnel or switches to split-tunnel when physically connected to trusted office subnets/adapters. |
| `internal_mesh_dns` | Publishes `<device>.<tenant>.<suffix>` records (`turnbuckle.internal` by default). |
| `jit_temporary_access` | Enables user Just-In-Time temporary access requests and admin approval workflows. |
| `standard_wg_config_export` | Lets users generate standard WireGuard `.conf` profiles and SVG QR codes for phones, routers, or appliances. |
| `audit_logs_siem_alerts` | Captures tenant-scoped audit history and dispatches matching SIEM/SMTP alerts. |
| `self_service_password_reset` | Allows local users in the tenant to trigger SMTP password resets. |
