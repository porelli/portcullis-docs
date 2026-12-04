# 🐦 NetBird

> Mesh VPN + zero-trust networking with TURN relay

**Category:** vpn  
**Tags:** `vpn`, `wireguard`, `mesh`, `zero-trust`  
**Website:** <https://netbird.io/>  
**Source:** <https://github.com/netbirdio/netbird>  
**Minimum resources:** 2 GiB RAM

## About

<div class="app-long-description">
<p>NetBird is a WireGuard-based mesh VPN with zero-trust access control. Devices connect peer to peer; the management service hands out keys and access policies, and a relay helps when a direct connection isn't possible.</p>
<p>Portcullis signs people in to the dashboard through OpenID Connect.</p>
</div>

## Authentication

| Property | Value |
|----------|-------|
| **Method** | `native-oidc` |
| **SSO** | :white_check_mark: Yes |
| **Group Access** | :white_check_mark: |
| **Group Admin** | :x: |
| **Access Group** | `users_netbird` |
| **Admin Group** | `admin_netbird` |
| **Subdomain** | `netbird` |

<div class="admonition info">
<p class="admonition-title">Auth Notes</p>
<p>Dashboard uses OIDC; the management API validates the JWT audience. No group-based access restriction — all OIDC users can access the dashboard.</p>
<p><strong>Identity:</strong> management keys users on the token's <code>sub</code> (<code>AuthUserIDClaim</code>; no IdP manager, so nothing is matched by email). The dashboard sends the ID token to the management API (<code>NETBIRD_TOKEN_SOURCE=idToken</code>): its audience is the client id management checks; Keycloak access tokens would carry aud <code>account</code>.</p>
<p><strong>Upgrades:</strong> <code>netbird-management</code> and <code>netbird-signal</code> are pinned to the same release and must move together (the dashboard has its own version line); follow the upstream upgrade notes and do not skip releases with migrations.</p>
<p><strong>Instances:</strong> coturn runs with host networking (a TURN relay advertises its relay ports to peers, so they must be the host's own ports) and binds the STUN/TURN and TURNS ports and the UDP media relay range itself. All three are per-instance port settings; the defaults (3478, 5349, 49152-65535) are taken by the first instance, so the Hub's port collision check refuses to start another instance until it is given free ports and a range that doesn't overlap (e.g. 3479, 5350, 40000-40999).</p>
<p><code>management.json</code> is generated once (it holds NetBird's <code>DataStoreEncryptionKey</code>); a later hostname, STUN port or TURN public IP change is applied to it in place on the next start.</p>
</div>

## Routing

Traefik routers from `compose.yml`. The Hub replaces the TLS tier with the one derived from the app's [access policy](../operations/auth-policies.md#traefik-tls-tier).

| Router | Host | Paths | TLS tier | Forward-auth + group-gate |
|--------|------|-------|----------|---------------------------|
| `netbird-dash` | `netbird.<domain>` | all | `public@file` | :x: |
| `netbird-api` | `netbird.<domain>` | `/api` | `public@file` | :x: |
| `netbird-mgmt` | `netbird.<domain>` | `/management.ManagementService/` | `public@file` | :x: |
| `netbird-signal` | `netbird.<domain>` | `/signalexchange.SignalExchange/` | `public@file` | :x: |

## AI support

**No AI support:** An official MCP server exists, but it acts as one shared service user rather than as each person; network control planes stay out of AI reach until one supports per-person access.

Why this choice, and what to know: [AI support → NetBird](../operations/ai.md#ai-netbird).

## Images

Pinned by version tag and digest; Dependabot proposes updates.

| Service | Image | Digest |
|---------|-------|--------|
| `coturn` | `coturn/coturn:4.18.0` | `sha256:bbefd3e1fdfd…` |
| `netbird-dashboard` | `netbirdio/dashboard:v2.100.0` | `sha256:0b06599c1ce9…` |
| `netbird-management` | `netbirdio/management:0.83.2` | `sha256:e9336e426dbd…` |
| `netbird-signal` | `netbirdio/signal:0.83.2` | `sha256:075086a1b38c…` |

## Settings

Options an admin sets in the Hub's [settings panel](../operations/hub.md#app-settings) (person-entered ones: each person, on [My apps](../operations/hub.md#my-apps)). **Scope** and **Applies** are explained in the [Manifest Reference](../guides/manifest-reference.md#settings).

| Setting | Type | Scope | Applies | Description |
|---------|------|-------|---------|-------------|
| **TURN public IP** | `string` | instance | `restart` | Public IP address of this server for the TURN relay (needed for NAT traversal when peers can't connect directly). Empty = the NetBird hostname. |

## Host Ports

Ports this app binds on the host. Collisions with other enabled apps block enable; each binding can be rebound or disabled from the Hub UI.

| Port | Protocol | Default | Container | Required | Notes |
|------|----------|---------|-----------|----------|-------|
| **STUN/TURN** | `udp` | `3478` | `3478` | :white_check_mark: | host network |
| **TURNS (TLS)** | `tcp` | `5349` | `5349` | :white_check_mark: | host network |
| **TURN media relays** | `udp` | `49152-65535` | `—` | :white_check_mark: | host network, range `49152-65535` |

## Environment Variables

Per-app variables in the generated `.env`; `random` ones are generated by the Hub on first enable:

| Variable | Description | Generation |
|----------|-------------|------------|
| `NETBIRD_OIDC_CLIENT_SECRET` | OIDC client secret for NetBird dashboard | `random` |
| `COTURN_AUTH_SECRET` | Shared secret for TURN authentication | `random` |

## Keycloak Clients

**NetBird Dashboard** (`netbird-dashboard`)

Redirect URI: `https://{{HOST_NETBIRD_DASH}}/*`

## Access URLs

- **Dashboard**: `https://{{HOST_NETBIRD_DASH}}`
