# 💾 Scrutiny

> Hard drive S.M.A.R.T monitoring with web dashboard and alerts

**Category:** monitoring  
**Tags:** `disk`, `smart`, `health`, `monitoring`, `hardware`  
**Website:** <https://github.com/AnalogJ/scrutiny>  
**Source:** <https://github.com/AnalogJ/scrutiny>

## About

<div class="app-long-description">
<p>Scrutiny monitors hard drives and SSDs through their S.M.A.R.T. data. Its dashboard shows each disk's health, temperature and history, judged against failure rates seen in real drives, and it can send alerts.</p>
<p>Portcullis sign-in and the access group protect the dashboard. Scrutiny has no users of its own, so every member has full access.</p>
</div>

## Authentication

| Property | Value |
|----------|-------|
| **Method** | `forward-auth` |
| **SSO** | :x: No |
| **Group Access** | :white_check_mark: |
| **Group Admin** | :x: |
| **Access Group** | `users_scrutiny` |
| **Admin Group** | `admin_scrutiny` |
| **Subdomain** | `disks` |

<div class="admonition info">
<p class="admonition-title">Auth Notes</p>
<p>No SSO or user system. Access gated by group-gate middleware; all authenticated users have full access.</p>
<p><strong>Disks:</strong> list the host disks this instance monitors in the <strong>Disks</strong> setting (as many as you add, e.g. <code>/dev/sda</code>, <code>/dev/nvme0</code>; the Hub passes each one in). Only those are passed into the container, read-only, so several instances can each monitor their own disks.</p>
<ul>
<li>The container is not privileged: it gets <code>SYS_RAWIO</code> for SATA/SAS SMART passthrough, plus <code>SYS_ADMIN</code> only if <strong>NVMe capability</strong> is set to <code>SYS_ADMIN</code> (NVMe SMART logs need it).</li>
<li>With no disk listed the dashboard stays empty.</li>
<li>A listed path that doesn't exist on the host stops the container from starting.</li>
</ul>
</div>

## Routing

Traefik routers from `compose.yml`. The Hub replaces the TLS tier with the one derived from the app's [access policy](../operations/auth-policies.md#traefik-tls-tier).

| Router | Host | Paths | TLS tier | Forward-auth + group-gate |
|--------|------|-------|----------|---------------------------|
| `scrutiny` | `disks.<domain>` | all | `default` | :white_check_mark: |

## AI support

**No AI support:** No official or vetted community MCP server known (surveyed 2026-11-05).

## Images

Pinned by version tag and digest; Dependabot proposes updates.

| Service | Image | Digest |
|---------|-------|--------|
| `scrutiny` | `ghcr.io/analogj/scrutiny:v0.10.0-omnibus` | `sha256:90062edac57a…` |

## Settings

Options an admin sets in the Hub's [settings panel](../operations/hub.md#app-settings) (person-entered ones: each person, on [My apps](../operations/hub.md#my-apps)). **Scope** and **Applies** are explained in the [Manifest Reference](../guides/manifest-reference.md#settings).

| Setting | Type | Scope | Applies | Description |
|---------|------|-------|---------|-------------|
| **Disks** | `records` | instance | `restart` | The disks to monitor, as many as you add (e.g. /dev/sda or /dev/nvme0). Each is passed to Scrutiny read-only. |
| **Disks › Device** | `device` | instance | `restart` | The disk's device path on the host, e.g. /dev/sda or /dev/nvme0. Required. |
| **NVMe capability** | `enum` | instance | `restart` | SYS_RAWIO (default) is enough for SATA/SAS disks. Choose SYS_ADMIN if a listed disk is NVMe: the kernel only allows NVMe SMART reads with it. Choices: `SYS_RAWIO`, `SYS_ADMIN`. Default: `SYS_RAWIO`. |

## Access URLs

- **Dashboard**: `https://{{HOST_SCRUTINY}}`
