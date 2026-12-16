# Networking, Smart DNS, Escape & Exit Nodes

## 1. Smart & Conditional DNS + Trusted-Network Auto-Pause

Configured per tenant in **Tenant Console -> Smart DNS & Bypass** (`DnsPolicy`):

- **Master VPN DNS Toggle (`use_vpn_dns`)**: Disable VPN DNS entirely or push custom upstream servers and split-DNS domains.
- **Internal Mesh DNS (`mesh_magic_dns`)**: Resolves `<device>.<tenant>.turnbuckle.internal` plus custom `A`, `AAAA`, and `CNAME` records.
- **Conditional Local Network & Adapter Rules (`local_bypass_rules`)**:
  - Match by **Local Subnet CIDR** (e.g., `192.168.10.0/24`), **Adapter Name** (e.g., `eth0`, `Wi-Fi`), **Adapter Type**, **DNS Suffix**, or **Default Gateway**.
  - Actions: `BypassVpnDns` (keep WireGuard tunnel up while using local LAN DNS), `PauseTunnel` (**Trusted-Network Auto-Pause** on office LAN), or `SplitTunnelLocal`.
- **Kill Switch (`kill_switch_enabled`)**: Enforces strict egress filtering when off trusted networks.

## 2. HA Escape Endpoints (Subnet Routers) & Exit Nodes

- **Escape Endpoints**: Any enrolled endpoint (typically a headless Linux server or VM on a site LAN) can advertise local CIDR routes (`is_escape_endpoint = true`). With `ha_escape_failover` enabled, Turnbuckle automatically elects the lowest-priority **online** Escape Endpoint per route and fails over live over `/ws/agent` if the primary disconnects.
- **Exit Nodes (Internet Redirect)**: Endpoints marked `is_exit_node = true` appear in the Tray **Exit Node** menu; selecting one routes `0.0.0.0/0` through that exit node.

## 3. Twingate-Style FQDN / App Resources

Define hostnames and ports (`app.internal.lan`, ports `443,5432`) bound to specific Escape Endpoints and optional JIT approval (`fqdn_app_resources`).

## 4. Built-In STUN / STUNS / TURN / TURNS & WSS Relay vs. External Coturn

- **Built-In Mode (Default)**: Turnbuckle embeds RFC 5389 STUN/STUNS, RFC 5766 TURN/TURNS (authenticated with ephemeral HMAC-SHA1 credentials), and a DERP-style encrypted `/ws/relay` over standard HTTPS/WSS (`443`).
- **Dynamic Port Sync**: Whenever an admin customizes STUN/STUNS/TURN/TURNS ports, `turnbuckle-server` broadcasts `NetworkConfigUpdate` over `/ws/agent` and serves `GET /api/agent/network-config` over standard HTTPS so fresh installs and running agents stay synced automatically.
- **External Coturn Toggle**: Disable `builtin_relay_enabled` server-wide under **System Admin -> STUN/TURN/Relay** to point all agents at external Coturn/STUN/TURN URLs.
