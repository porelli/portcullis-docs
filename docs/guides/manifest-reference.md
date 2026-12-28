# Manifest Reference

Every app template has a `manifest.yaml` that describes the app to the Hub.
This page documents every field of the schema.

The authoritative definition is the JSON Schema (draft 2020-12)
[`schema/manifest.schema.json`](https://github.com/porelli/portcullis-templates/blob/main/schema/manifest.schema.json)
in the templates repo. The Hub enforces the same rules and skips templates that
fail them (see [Integration Contracts §3](integration-contracts.md#3-template-layout)).
Rules that need the compose file, the filesystem or several templates at once
are checked by `tests/validate.py` (see [Validation](#validation)).

For editor completion, start the manifest with:

```yaml
# yaml-language-server: $schema=../schema/manifest.schema.json
```

## Conventions

Several types recur throughout the schema:

| Type | Rule |
|------|------|
| *single line* | A string without control characters (U+0000–U+001F, U+007F) |
| *env key* | `^[A-Za-z_][A-Za-z0-9_]{0,127}$`. It becomes a key in the per-app `.env` |
| *group* | An LLDAP group name: `^[A-Za-z0-9][A-Za-z0-9_.-]{0,63}$` |
| *service* | A service name from the template's `compose.yml`: `^[a-zA-Z0-9][a-zA-Z0-9_.-]*$` |
| `{{DOMAIN}}` | In `urls` and redirect URIs, replaced with `PORTCULLIS_DOMAIN` (the main domain) |
| `{{HOST_<ROUTER>}}` | **NEW (contract v2).** In `urls` and redirect URIs, replaced with the instance's full hostname for host router `<router>` (`<ROUTER>` as in [instances](#instances)) |

**No other keys are allowed.** Every object in the schema sets
`additionalProperties: false`, so a typo is an error, not a silently ignored
field.

## Top-level fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | single line, 1–64 chars | Yes | Display name shown in the Hub |
| `description` | single line, 1–200 chars | Yes | One-line description of what the app does |
| `icon` | single line, 1–16 chars | Yes | Unicode emoji for the Marketplace card and Apps list, e.g. `"\U0001F4CA"` |
| `category` | one of the 16 slugs below | Yes | Catalog category: the Marketplace's chips and their order |
| `tags` | list of unique strings `^[a-z0-9][a-z0-9.+-]{0,31}$` | Yes | Searchable tags (lowercase) |
| `links` | object | Yes | The app's own website and source repository. See [links](#links) |
| `long_description` | Markdown, ≤ 16 KiB | No | **NEW (ux3).** The Marketplace's detail drawer and the docs app page. See [Catalog fields](#catalog-fields) |
| `logo` | SVG file name in the template folder | No | **NEW (ux3).** Shown instead of the emoji `icon`. See [Catalog fields](#catalog-fields) |
| `resources` | object `{min_memory_mib, min_disk_gib}` | No | **NEW (ux3).** The minimum the project documents. See [Catalog fields](#catalog-fields) |
| `screenshots` | list of `{file, caption}`, ≤ 6 | No | **NEW (ux3).** See [Catalog fields](#catalog-fields) |
| `auth` | object | Yes | See [auth](#auth) |
| `settings` | object `{sections, options}` | No | Options set in the Hub (template contract v3). See [settings](#settings) |
| `files` | list | No | Data files for file deliveries. See [files](#files) |
| `hooks` | list | No | Commands the Hub runs with the settings on stdin. See [hooks](#hooks) |
| `reload` | object | No | The app's reload action. See [reload](#reload) |
| `ports` | list | No | See [ports](#ports) |
| `env` | list | No | See [env](#env) |
| `keycloak_clients` | list | No; required (at least one) for `native-oidc` | See [keycloak_clients](#keycloak_clients) |
| `config_files` | list | No | See [config_files](#config_files) |
| `urls` | list | No | See [urls](#urls) |
| `tests` | object | Yes, for templates in the default catalog (`tests.signin`; validate.py) | CI only, the Hub ignores it. See [tests.signin](#testssignin) |
| `instances` | `multi` or `single` | No (default `single`) | **NEW (contract v2).** Whether the Hub may run more than the default instance. See [instances](#instances) |
| `hosts` | object | No | **NEW (Firefox own accounts): `reasons`.** Per-host properties by host router name: `immutable`, `reasons`. See [hosts.immutable](#hostsimmutable) and [hosts.reasons](#hostsreasons) |
| `jobs` | list of compose service names | No | **NEW (apps).** One-off setup services that exit when done. See [jobs](#jobs) |
| `derived_volumes` | list of compose volume keys | No | **NEW (full-text search).** Volumes the app rebuilds by itself (a search index): backups skip them, a restore leaves them empty. See [derived_volumes](#derived_volumes) |
| `mail_sender` | object `{label}` | No | **NEW (Firefox own accounts).** The Hub asks the mail provider for a submission-only sender. See [mail_sender](#mail_sender) |
| `ai` | object | Yes | **NEW (AI support).** `mcp` (companions) or `unsupported` (the reason). See [ai](#ai) |
| `vpn` | object | No | **NEW (VPN).** The app is a VPN the Hub can wire as a VPN provider. See [vpn](#vpn) |
| `placement` | `any` or `primary_only` | No (default `any`) | **NEW (multiple servers).** Whether an instance may run on a worker server. See [placement](#placement) |
| `mail` | object | No | **NEW (mail provider).** The app is a mail server the Hub can wire into the mail slot. See [mail](#mail) |
| `updates` | object | No | **NEW (app updates).** The template's own major and the updates that fix advisories. See [updates](#updates) |

**Categories** (`category`; the schema refuses any other slug), in the
Marketplace's order, with the label the Hub shows:

| Slug | Label |
|------|-------|
| `productivity` | Productivity |
| `communication` | Communication |
| `mail` | Mail |
| `storage` | Files & storage |
| `media` | Media |
| `creative` | Creative tools |
| `home-automation` | Home automation |
| `ai` | AI |
| `finance` | Finance |
| `devops` | Developer tools |
| `monitoring` | Monitoring |
| `networking` | Networking |
| `vpn` | VPN |
| `remote-access` | Remote access |
| `security` | Security |
| `public` | Public sites |

A community template source's slug outside the list still loads in the Hub:
it is labelled from the slug (`weird-thing` → "Weird thing") and sorted last.

## links

Where the app itself comes from. The docs site shows both on the app's page.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `website` | `https://` URL (≤ 512 chars, no credentials or placeholders) | Yes | The project's own homepage (not a mirror, store page or Docker Hub). If it has none, its repository or documentation site |
| `source` | `https://` URL or `null` | Yes | The canonical upstream code repository (GitHub, GitLab, Codeberg, Gitea, SourceHut, …), or the repository the template's image is built from when that differs (name the upstream in `auth.notes`). `null` only for closed-source apps |
| `source_note` | single line, 10–200 chars | Only with `source: null` | Why there is no source repository, e.g. "Plex Media Server is proprietary" |

`tests/validate.py` refuses registry and package pages, this templates
repository, and non-repository URLs on known code hosts.

```yaml
links:
  website: https://jellyfin.org/
  source: https://github.com/jellyfin/jellyfin
```

## Catalog fields

**NEW (ux3).** What the Hub's [Marketplace](../operations/hub.md#marketplace)
shows about a template beyond its name, icon, description and tags
(contract §3 "Catalog fields"). All are optional. The Marketplace links
`links.website` as the app's homepage; there is no separate `homepage` key.

| Field | Type | Description |
|-------|------|-------------|
| `long_description` | Markdown string, ≤ 16 KiB | What the app is, what it is good for and what Portcullis wires (sign-in, groups, AI, VPN, mail), in 2–5 short paragraphs. Write it as a literal block (`|`). The [auth.notes](#authnotes) rules apply: no raw HTML or images, only `http`, `https` and `mailto` links, nesting ≤ 16, no hidden characters. Never a copy of `auth.notes`: the detail drawer shows both. Errors read `long_description: …` |
| `logo` | file name `^[a-z0-9][a-z0-9_-]{0,62}\.svg$` | An SVG in the template folder itself (no directory part, no symlink), UTF-8, at most 256 KiB, passing the logo lint (below). Without one the emoji `icon` is shown |
| `resources.min_memory_mib` | integer 16–1048576 | Minimum RAM in MiB, as the project's own documentation states it |
| `resources.min_disk_gib` | integer 1–65536 | Minimum disk in GiB, as the project's own documentation states it. Leave a figure out when upstream documents none; `resources: {}` adds nothing |
| `screenshots[].file` | `^[a-z0-9][a-z0-9_-]{0,62}\.(png|jpg|webp)$` | A file in the template folder, at most 512 KiB, whose leading bytes match its extension; at most 4096 × 4096 pixels (`tests/validate.py`). No template ships screenshots yet |
| `screenshots[].caption` | single line, 1–120 chars | Shown under the screenshot |

**Logos.** The Hub only ever shows a logo as an `<img>` served from its own
route with a sandboxing Content-Security-Policy, so a logo can't run script.
Both the Hub and `tests/validate.py` still lint it at load (an allowlist,
`tests/svgsafe.py`) and refuse the template with the reason. The root is an
`<svg>` with a `viewBox`; only plain shapes, groups, gradients, clip paths,
masks, `<use>`, `<symbol>`, `<title>` and `<desc>` are allowed, with
presentation attributes (`fill`, `stroke-*`, `transform`, …). Refused:
`<script>`, `<foreignObject>`, `<style>` elements and `style` attributes,
`on*` attributes, any reference but a local `#id` (`href`, `url(#id)`),
`<!DOCTYPE>`, entities and CDATA, quotes, backslashes and CSS image
functions in attribute values, text outside `<title>` / `<desc>`, more than 32
`<use>` elements or a `<use>` whose target contains one, nesting deeper than
64, an encoding other than UTF-8 and an XML version other than 1.0. Write
styles as presentation attributes (`fill="#00a4dc"`), not CSS classes.
Ship a logo only when the
project publishes it under terms that allow redistribution and the mark's
terms allow this use, with a REUSE sidecar `logo.svg.license` next to it:

```text
SPDX-FileCopyrightText: 2019 The Jellyfin contributors
SPDX-License-Identifier: CC-BY-SA-4.0

Source: https://github.com/jellyfin/jellyfin-ux/blob/<commit>/branding/SVG/icon-transparent.svg
Modified (where present): …
```

The licence text goes in the templates repo's `LICENSES/<identifier>.txt`, and
the source in its `CHANGELOG.md`. The docs app page shows the logo with that
attribution.

```yaml
long_description: |
  Jellyfin is a free media server for movies, TV shows, music, books and live TV.

  Portcullis signs people in through Jellyfin's SSO plugin.
logo: logo.svg
```

```yaml
resources:
  min_memory_mib: 8192   # gitlab: the minimum GitLab documents
```

## auth

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `method` | enum | Yes | `native-oidc`, `forward-auth`, `header-auth`, `mtls`, `custom` or `public` (see below) |
| `sso` | `true`, `false` or `"partial"` | Yes | Whether single sign-on is supported |
| `group_access` | boolean | Yes | group-gate restricts the instance's hostnames to its access group (`access_group` for the default instance). For `custom` apps only while Portcullis sign-in is in front of them (`native_login`), or on a router-less `custom` template (no Traefik router), where the access group decides only who may create file-share passwords |
| `group_admin` | boolean | Yes | The app maps `admin_group` to its admin role |
| `access_group` | group | If `group_access: true` | LLDAP group required for access, by convention `users_<app>`. It is the **default instance's** group; every other instance uses `users_<instance-id>` ([instances](#instances)) |
| `admin_group` | group | If `group_admin: true` or `admin_paths` is non-empty | LLDAP group for admin privileges, by convention `admin_<app>`. The default instance's; other instances use `admin_<instance-id>` |
| `admin_paths` | list of path prefixes | No | Paths that additionally require `admin_group` (see below) |
| `public_access` | object | No | Public path exceptions: share-link paths the Hub can open without forward-auth (see [auth.public_access](#authpublic_access)) |
| `native_login` | object | No | The app has its own login and no SSO (`method: custom` only); enables the Hub's Sign-in setting (see [auth.native_login](#authnative_login)) |
| `keycloak_access_role` | boolean | No | `native-oidc` only, needs `access_group`. Keycloak itself refuses sign-in to anyone outside the instance's access group (see below) |
| `identity_headers` | list of header names | If `method: header-auth` and `public_access` is set | Headers the app reads the user from (e.g. `X-Forwarded-User`); the Hub strips them on public paths |
| `notes` | Markdown string | No | Notes about the app and its auth integration, for admins. Shown on the app's docs page, the portal (its first paragraph, for an app without a web page), the policy view and the app detail. Upgrade constraints go here too. Markdown (see [auth.notes](#authnotes)); no raw HTML |

Constraints the schema enforces:

- `group_access: true` requires `access_group`.
- `group_admin: true` requires `admin_group`.
- A non-empty `admin_paths` requires `admin_group`.
- `method: public` requires `group_access: false` and an empty (or missing)
  `admin_paths`.
- `public_access` is only allowed with `method` `forward-auth`, `header-auth`
  or `native-oidc`; with `header-auth` it requires a non-empty
  `identity_headers` (each `^[A-Za-z][A-Za-z0-9-]{0,63}$`, unique).
- `native_login` requires `method: custom` and `sso: false`.
- Every method except `custom` needs at least one Traefik HTTP router. A
  `custom` template may have none (router-less: no web page), and may then
  set `group_access: true` without `native_login`.
- `keycloak_access_role: true` requires `method: native-oidc` and
  `access_group`; so does `method: native-oidc` with `group_access: false`.

`access_group` is only *enforced* by group-gate when `group_access: true`.
Otherwise it is informational, unless the Keycloak access role applies.

**`keycloak_access_role`.** The Hub restricts sign-in to the instance's access
group in Keycloak ([contract §8](integration-contracts.md#8-keycloak-clients-core-hub-templates),
"Access role"): every client of the instance gets a client role `access`, the
access group gets that role, and the client's browser flow denies sign-in
without it (also when the user already has a Keycloak session). The Hub does
the same for every `native-oidc` template with `group_access: false`. Set it
for apps that can't restrict sign-in to a group themselves or that let
outsiders create accounts without rights (Immich, Headscale, NetBird,
DokuWiki, Wiki.js, Actual), and as defence in depth on apps whose login paths
are gated by group-gate or that check groups themselves (Paperless,
Vaultwarden, GitLab, Nextcloud). It fails closed: without the group or the
role nobody signs in. Only access-group members sign in — admin-group members
too only if they are also in the access group. Every client of such an app has
direct access grants, implicit flow, service accounts, device and CIBA grants
and standard token exchange switched off (only the browser flow signs in):
don't use it for an app whose client needs one of them. CI has no Hub, so the
sign-in test runs without the access role (see
[tests.signin](#testssignin) `expected_fail`).

### Auth methods

| `method` | Meaning | Router middlewares |
|----------|---------|--------------------|
| `native-oidc` | The app talks OIDC to Keycloak itself. Needs `keycloak_clients` | **No** `portcullis-auth` on the host-wide router. Login or admin paths may use a separate `PathPrefix` router with forward-auth |
| `forward-auth` | oauth2-proxy + group-gate in front. The app has its own login, or none | `portcullis-auth@docker,portcullis-groups@docker` |
| `header-auth` | Forward-auth, and the app also trusts `X-Forwarded-User` from Traefik (and only from Traefik) | `portcullis-auth@docker,portcullis-groups@docker` |
| `mtls` | A YubiKey certificate at the TLS layer (Traefik's `protected` option trusts only the YubiKey certificate authority: a browser certificate is refused at the handshake) | `tls.options: protected@file`, no forward-auth |
| `custom` | The app handles its own sign-in (app-specific account system, e.g. plex.tv). With `native_login`, the Hub can put Portcullis sign-in in front of it | None: the Hub's override adds the gateway pair for Portcullis sign-in |
| `public` | No authentication | None |

See [Choosing an auth method](https://github.com/porelli/portcullis-templates/blob/main/CONTRIBUTING.md#choosing-an-auth-method)
in the templates repo's contributing guide.

### SSO values

- `true`: the user authenticates once in Keycloak and is logged into the app automatically.
- `false`: the app has its own login form. Forward-auth only gates access, and the user logs in again.
- `"partial"`: the app auto-creates users from the identity, but needs extra setup, e.g. role assignment.

### auth.notes

`auth.notes` is Markdown ([contract §3](integration-contracts.md)). Write it
for admins and keep it readable as plain text:

- Use a YAML literal block (`notes: |`) so blank lines and line breaks
  survive; a folded block (`>`) or a quoted string joins everything into one
  paragraph.
- Open with a **summary paragraph** of one or two sentences: what the app is
  and how sign-in works. It is the portal note of an app without a web page
  (plain text, at most 300 characters, else the portal shows "No web page.").
- Then short paragraphs or lists. Put commands, paths, variables, users and
  image names in backticks.
- The Hub shows CommonMark plus GitHub tables and autolinks: paragraphs,
  emphasis, code, headings, quotes, lists, rules, tables and links. Raw HTML is
  never shown, and the validator refuses it; images are not shown (their alt
  text is) and are refused too; only `http`, `https` (no `user@` part) and
  `mailto` links stay links, and they open in a new tab.
- At most 16 KiB, block quotes and lists nested at most 16 deep, and no
  hidden characters (controls other than newline and tab, bidi, zero-width
  and similar).

```yaml
auth:
  notes: |
    Stalwart is the mail server. Portcullis manages it: accounts, domains and
    DNS are set in **Settings → Mail**.

    Services:

    - `stalwart`: the mail server.
    - `mailctl`: the adapter, the only holder of Stalwart's API key.
```

### auth.native_login

For a `custom` app that has its own login and no SSO. The Hub then shows a
per-app **Sign-in** setting and implements it with compose-override labels;
the template itself never changes.

```yaml
auth:
  method: custom
  sso: false
  group_access: true          # enforced only behind Portcullis sign-in
  access_group: users_plex
  group_admin: false
  native_login:
    supported: true
    allow_without_gateway: true
    note: Plex signs users in with plex.tv accounts; its TV and mobile apps need "App's own login only".
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `supported` | `true` | Yes | The app's own login protects it on its own |
| `allow_without_gateway` | boolean | No (default `false`) | Admins may choose **App's own login only (no Portcullis)** |
| `note` | string (≤ 500) | No | Shown next to the Sign-in setting: what the app's login is, what breaks behind forward-auth |

The two modes ([Apps with their own login](../operations/auth-policies.md#apps-with-their-own-login)):

- **Portcullis sign-in, then the app's own login** (default): every router
  gets `portcullis-auth@docker,portcullis-groups@docker` in front of its own
  middlewares, the TLS tier from the policy, and group-gate requires
  `access_group` if `group_access: true`. The access policy applies as for
  `forward-auth`.
- **App's own login only** (only with `allow_without_gateway: true`): the
  template's middlewares without the gateway pair, `public@file`, no group.

Rules (schema and `tests/validate.py`; the Hub checks the first two too):

- only with `method: custom` and `sso: false`: an app with SSO is signed in
  through Portcullis and never gets a way around it;
- `supported` must be `true` (omit the block otherwise);
- a `custom` app with `group_access: true` needs `native_login` (group-gate
  only runs behind Portcullis sign-in);
- the compose file of a `custom` app never uses `portcullis-auth@docker` or
  `portcullis-groups@docker`: the Hub adds them.

### admin_paths

`admin_paths` lists path prefixes on the app's hostnames that need
the admin group **in addition** to the hostname's group. The Hub publishes them
as group-gate `path_groups` (see [Groups → Path rules](../operations/groups.md#path-rules-path_groups-and-admin_paths)).

Each item must:

- match `^/[A-Za-z0-9._~%!$&'()*+,;=:@/-]*$`, be at most 256 characters, and be unique in the list
- not contain `..` or `//`, and have no `.` segment (`/./`, a trailing `/.`)

Matching is a segment-boundary prefix match: `/admin` matches `/admin` and
`/admin/x`, but not `/administrator`.

Path rules only take effect on routers that use `portcullis-groups@docker`.
`validate.py` therefore fails if no router with
`portcullis-auth@docker,portcullis-groups@docker` serves each listed path.

```yaml
auth:
  method: native-oidc
  sso: true
  group_access: true
  group_admin: false
  access_group: users_vaultwarden
  admin_group: admin_vaultwarden
  admin_paths: ["/admin"]
```

### auth.public_access

Public path exceptions let anonymous visitors use an app's share links
(Nextcloud `/s/<token>`, Grafana shared dashboards) while the rest of the
host stays behind Portcullis. The template only **declares** the paths. When
an admin turns the exception on in the [Hub](../operations/hub.md#public-exceptions),
the Hub adds one Traefik router for them **without** forward-auth and
group-gate (contracts §3). A template must never ship such a router in
`compose.yml`. The app's own auth (share token, share password, expiry) is
all that protects these paths; see
[Sign-in methods → Public exceptions](../operations/auth-policies.md#public-exceptions).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `enabled_by_default` | boolean | No (default `false`) | State of the Hub toggle until an admin chooses |
| `description` | string, one line, ≤ 500 | No | Shown in the Hub above the warning |
| `default_mode` | `listed` or `all` | No | `listed`: only shares an admin lists in the Hub; `all`: every share. Default `listed` if a path has `{token}`, else `all`. `listed` needs a `{token}` path |
| `token_pattern` | anchored regex `^...$`, ≤ 200 | If a path has `{token}` (and only then) | Every listed share token must match it |
| `credential_headers` | list of header names | No | Headers besides `Authorization` / `Proxy-Authorization` (always refused) the app logs a user in with, e.g. Immich `x-api-key` |
| `credential_cookies` | list of cookie names | No | Cookies the app logs a user in with (session, remember-me, render keys) |
| `credential_query` | list of parameter names | No | Query parameters the app logs a user in with (e.g. Immich `apiKey`, Grafana `auth_token`) |
| `static_extensions` | list of `[a-z0-9]{1,8}` | No | Extra file extensions supporting paths may serve (default: `avif css eot gif ico jpeg jpg js map mjs otf png svg ttf webp woff woff2`). Script extensions (`php`, `phtml`, `cgi`, `py`, `jsp`, …) are refused |
| `service` | compose service | No | Service the public router targets. Default: the only service with HTTP routers |
| `paths` | list, 1–20 | Yes | See below |

Each `paths` item:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `prefix` | path | Yes | Segment-boundary prefix: `/s` matches `/s` and `/s/...`, not `/sx`. Letters, digits and `. _ ~ -` per segment, optional trailing `/`; one whole segment may be `{token}`. Not `/` itself; no wildcards, `..`, `//`, `%`, `?`, `#`, `$`, quotes or backticks |
| `description` | string, one line, ≤ 200 | Yes | What the path is for (shown in the Hub and on the app page) |
| `supporting` | boolean | No | Token-free path the share page needs. Opened in both modes, and **only for static files** below it unless `exact`. Can't have `{token}` |
| `exact` | boolean | No | Opens only this path itself (`Path`, no subpaths): a single app route or file the page needs. Requires `justification`; can't have `{token}`. A path on the broad list (an exact `/index.php` is still the whole front controller) also needs `broad: true` |
| `broad` | boolean | No | Acknowledges a prefix on the broad list; requires `justification` |
| `justification` | string | If `broad: true` or `exact: true` | Why the broad prefix / exact route is needed |

What each mode opens:

| Path kind | Mode `listed` | Mode `all` |
|-----------|---------------|------------|
| `{token}` path, e.g. `/s/{token}` | `/s/<t>` for each listed token `<t>` | `/s` (up to the segment before `{token}`) |
| `supporting: true` | static files under the prefix (see below) | same |
| `supporting: true` + `exact: true` | the exact path | same |
| other token-free paths | no | segment-boundary prefix (or the exact path with `exact: true`) |

Static files means Traefik's `PathRegexp` of the prefix, dot-free directory
segments and a file name ending in a static extension, e.g.
`/dist/core-common.js` or `/core/img/actions/a.svg`, but not `/dist/`,
`/dist/a`, `/dist/a.php` or `/dist/x.php/a.js`. An app route that only
accepts extension-less paths is therefore never reached through a
supporting path.

Logins never ride the public router: core's public guard (contracts §5)
answers 403 to requests carrying `Authorization`, `Proxy-Authorization`,
a `credential_headers` header, a `credential_cookies` cookie or a
`credential_query` parameter. Cookie and query names are compared
case-insensitively after PHP's name mangling (leading spaces dropped, ` `
and `.` become `_`, `name[…]` is `name`), raw and percent-decoded. List
**every** way the app authenticates a request at the pinned version.

In mode `listed` with no listed share, nothing is opened and no router is
generated.

Rules (schema, `tests/validate.py` and the Hub):

- **Broad prefixes** need `broad: true` and a `justification`: `/api`, `/apps`,
  `/index.php`, `/ocs`, `/ocs/v1.php`, `/ocs/v2.php`, `/remote.php`,
  `/remote.php/dav`, `/remote.php/webdav`, `/public.php`, `/dav`, `/webdav`,
  `/graphql`, `/rest`, `/v1`, `/v2`, `/v3`, `/auth`, `/login`, `/user`,
  `/users`, `/account`, `/settings`, `/identity`, `/sso`, `/oidc`, and any
  bare `/<name>.php`. A `{token}` path is checked on its mode-`all` extent
  (`/api/{token}` is broad).
- **Never public**: anything overlapping `/oauth2`, `/admin` or
  `/.well-known`, or the app's `admin_paths`.
- **No overlap with other routers**: a prefix (mode-`all` extent) may not
  overlap a `Path`/`PathPrefix` of another router on the app's hosts (login
  gates, admin routers, API splits). Traefik's `PathPrefix` is a plain string
  prefix, so `PathPrefix(`/login`)` overlaps `/logins`.
- **Analysable routing only**: routers on the app's hosts may use only
  `Host`, `Path`, `PathPrefix`, `Method`, `Header`, `HeaderRegexp`, `Query`,
  `QueryRegexp` and `ClientIP`, without negation. `PathRegexp`, negated
  matchers or unknown matchers make the Hub refuse the template's public
  plan (it can't prove there is no overlap).
- **`token_pattern`** must be anchored and compile, and must reject `""`,
  `.`, `..`, `a/b`, `/`, backticks, spaces, `%2F`, `${X}`, `)` and newlines.
  The Hub additionally requires tokens of `[A-Za-z0-9._~-]{1,128}`.
- **Routing names**: routers and middlewares named `portcullis-public-*` are
  reserved for the Hub.
- **Service**: with several routed services, set `service`. If it defines
  several Traefik services, exactly one host-wide router on it must name one.

- **Supporting prefixes are directories**: a supporting prefix whose last
  segment looks like a file (`/custom.css`) must be `exact`.

Set `enabled_by_default: true` only when turning the exception on opens
nothing by itself (mode `listed`) and can't weaken the host. Example
(Nextcloud, abridged):

```yaml
auth:
  method: forward-auth
  public_access:
    enabled_by_default: true
    default_mode: listed
    description: Public share links for people without a Portcullis account.
    token_pattern: '^[A-Za-z0-9-]{1,32}$'
    credential_cookies: [nc_username, nc_token, nc_session_id]
    paths:
      - prefix: "/s/{token}"          # quote: { } in flow style is YAML syntax
        description: Share page, password form, download and direct preview
      - prefix: "/public.php/dav/files/{token}"
        description: Public WebDAV of the share
      - prefix: /dist
        description: Compiled JS/CSS
        supporting: true                # static files only
      - prefix: /core/mimeicon
        description: File-type icon for files without a preview
        supporting: true
        exact: true
        justification: "#[PublicPage] route that only redirects to a static icon"
      - prefix: /apps/text/public
        description: Markdown viewer sessions (token in the body, so only in mode all)
```

## settings

Options an admin (or each person) sets in the Hub: template contract v3,
[Integration Contracts §13](integration-contracts.md#13-settings). Each option
has a type, a scope, constraints and one or more deliveries (how the value
reaches the app). The Hub validates, stores, resolves and delivers the values;
the template only declares them. Decoding is strict: an unknown key anywhere
under `settings`, `files`, `hooks` or `reload` is refused.

```yaml
settings:
  sections: [Storage, Accounts, Library]   # panel sections, in order
  options: [...]                           # the options below
```

| Field | Type | Description |
|-------|------|-------------|
| `sections` | list of `^[A-Za-z0-9][A-Za-z0-9 ]{0,31}$`, unique | Panel sections, in display order |
| `options` | list of options | The options, in display order |

A list directly under `settings:` (contract v2) is refused.

**Immich example (abridged):**

```yaml
settings:
  sections: [Storage, Accounts, Library]
  options:
    - key: trash_days
      label: Keep deleted items for
      type: int
      unit: days
      min: 0
      max: 3650
      default: 30
      section: Library
      applies: restart
      delivery: [{env: IMMICH_TRASH_DAYS}]
    - key: storage_quota
      label: Storage quota
      type: size
      step: 1GiB
      allow_unlimited: true
      scope: person
      default: 100GiB
      resolve: max
      resolve_choices: [max, min, priority]
      section: Storage
      applies: next_sign_in
      delivery:
        - claim: {client: immich, name: immich_quota, json_type: int,
                  render: {unit: GiB, unlimited: "-1"}}
    - key: role
      label: Role
      type: enum
      options: [{value: user, label: User}, {value: admin, label: Administrator}]
      scope: person
      privileged: true
      default: user
      group_values: {"{{ADMIN_GROUP}}": admin}
      resolve: max
      section: Accounts
      applies: next_sign_in
      delivery: [{claim: {client: immich, name: immich_role, json_type: string}}]
    - key: external_library
      label: External photo library
      type: path
      mode: ro
      needs: read
      writes_as: {uid: 0, gid: 0}
      target: {service: immich-server, mount: /usr/src/app/external}
      applies: restart
```

### Option fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `key` | `^[a-z][a-z0-9_]{0,39}$`, unique | Yes | Identifier (not an env name) |
| `label` | single line, 1–64 chars | Yes | Panel label |
| `description` | text, ≤ 500 chars, no control characters | No | Help text in the panel and on My apps |
| `section` | one of `settings.sections` | No | Panel section |
| `type` | see [Types](#types) | Yes | |
| `scope` | `instance`, `person`, `group`, `person_entered` | No (default `instance`) | See [Scopes](#scopes). Refused on `person_secret` and `person_id` (always per person, set by the Hub) |
| `required` | boolean | No | The value must be non-empty. A set secret counts as non-empty. On `person` scope the default must be non-empty; not for `group` scope |
| `default` | a value of the option's type | `person`: yes; refused for `group`, `person_entered` and secrets | The template's default (for `person`: everyone else with access) |
| `applies` | `live`, `reload`, `next_request`, `next_sign_in`, `restart`, `account_creation` | No | When a change takes effect. Default: `next_sign_in` with a claim delivery, `next_request` with a header delivery, otherwise `restart`. See [Applies](#applies) |
| `requires` | list of option keys | No | Instance options only: other instance options that must be non-empty when this one is (not itself) |
| `requires_any` | list of option keys | No | Instance options only: when this one is non-empty, at least one of the listed instance options must be non-empty (not itself). Records use `record.requires_any` instead (Samba's shares need a reader or writer group) |
| `delivery` | list of [deliveries](#deliveries) | See [Deliveries](#deliveries) | How the value reaches the app |
| `resolve` | `max`, `min`, `priority`, `union`, `intersection`, `any`, `all` | `person` only, and required there | How one value is picked for a person in several groups. See [Scopes](#scopes) |
| `resolve_choices` | list of the above | `person` only | Other rules the admin may switch to; each must fit the type |
| `group_values` | map `{{ACCESS_GROUP}}` / `{{ADMIN_GROUP}}` → value | `person` only | Preset rows for the instance's own groups (the manifest needs `access_group` / `admin_group`). Other group names are refused: the admin picks them |
| `privileged` | boolean | `person` only | The option grants a privilege. Only `enum` and `bool`; the default must be the lowest value (the first `options` entry, or `false`); no `{{ACCESS_GROUP}}` preset |
| `self_visible` | boolean (default `true`) | `person` (and `person_id`, which requires `false`); on an instance option only `true` | `false` hides the person's value from My apps. An instance option with `self_visible: true` may be shown in a `person_secret` `info` line (`{value:<key>}`) |
| `unique` | boolean | `list`, or `person_entered` `string` / `int` | No two items (list) or no two people (person-entered) hold the same value |
| `admin_override` | boolean | `person_entered` only | Admins may enter a value for someone (they can always clear one) |
| `setup` | boolean | `instance` scope, not `secret` | **NEW (apps).** A setup choice: asked in the setup form before the first start. See [Setup options](#setup-options-setup-fixed_after_start-profiles) |
| `fixed_after_start` | boolean | with `setup` only | **NEW (apps).** The value can't change after the instance's first successful start |
| `profiles` | map: option value → list of compose profiles | `setup` `enum` options only | **NEW (apps).** The compose profiles each value starts (`[]` for none); every value has an entry |

Type constraints (`pattern`, `min`, `options`, …) are in [Types](#types). A
constraint the type doesn't take (`min` on an `enum`) is refused.

### Types

Values are stored canonically: sizes in bytes, durations in seconds. Write
sizes with binary units only (`10GiB`, `512MiB`; `10GB` and `10G` are
refused) and durations with a unit (`30d`, `90m`, `60s`). `default`, `min` /
`max` / `step` and `group_values` must be valid values of the option.

| Type | Holds | Constraints |
|------|-------|-------------|
| `string` | Text (one line) | `reserved` (**NEW, records:** values refused case-insensitively), `pattern` (anchored `^…$`, Go RE2 syntax: no lookarounds or backreferences, matches the whole value), `min_len` / `max_len` (0–65535), `format`: `hostname` (lowercase, at least two labels; a dotted IPv4 address such as `192.168.1.10` matches too, an IPv6 address or a single label doesn't), `ip`, `cidr` (no host bits), `url` (http/https), `email`, `iana_tz`, `locale`, `cron`, `semver`, `hex` |
| `int` | 64-bit integer | `min`, `max`, `step` (values are `min + k × step`), `unit` (a label, e.g. `days`) |
| `size` | Bytes | `min`, `max`, `step` (values are `k × step`), `allow_unlimited` (the value `unlimited`; every delivery must then set `render.unlimited`) |
| `duration` | Seconds | `min`, `max` |
| `bool` | `true` / `false` | — |
| `enum` | One choice | `options: [{value, label}]` (at least one; value ≤ 128 chars, label one line ≤ 64). The order is the rank for `max` / `min` |
| `multi_enum` | A set of choices | `options` as for `enum`, `min_items` / `max_items`; stored in option order |
| `list` | Ordered items | `items: {type, …}` (`string`, `int`, `bool` or `enum`, with that type's constraints), `min_items` / `max_items` (0–1000), `unique` |
| `records` | **NEW (records).** A repeatable group of settings: an ordered list of records, each a group of typed fields, with Hub-assigned ids | `max_items` (required, 1–256), `min_items`, `record: {label, title, unique, requires_any, fields}`. See [Records](#records) |
| `path` | A host directory, bind-mounted | `target: {service, mount}` (an absolute, clean container path), `mode` (`ro` / `rw`), `needs` (`read` / `write`; `write` with `ro` is refused), `writes_as: {uid, gid}` (numbers, or keys of instance `int` / `string` options; shown in the panel), or instead of those three a `folder` block, and `checks` ([Shared folders](#shared-folders-folder-checks-lan_only)). Instance scope only, no `delivery`: the target is the delivery. The value is a host path or `folder:<id>[/<subpath>]` |
| `secret` | A write-only value | `min_len` / `max_len`, `generate: {length, charset}` (length 8–128; charset `hex`, `alphanumeric` or `ascii_printable`: printable ASCII without space, `'` and `\`). No `default`. Values can't contain `'` or control characters |
| `group` / `groups` | One / a set of LLDAP groups | `groups`: `min_items` / `max_items`. Instance values are bound to the groups' LLDAP ids: a deleted or re-created group grants nothing and is purged. A file delivery may render the members instead (`render.expand_members`) |
| `person_secret` | A per-person file-share password; the Hub keeps only its hash | See [Per-person credentials and ids](#per-person-credentials-and-ids-person_secret-person_id) |
| `person_id` | A Hub-allocated per-person number (a Unix uid) | See [Per-person credentials and ids](#per-person-credentials-and-ids-person_secret-person_id) |
| `verified_email` | **NEW (Firefox own accounts).** The person's verified email ([contracts §9.8](integration-contracts.md#98-verified-emails-new-firefox-own-accounts)) | Effective scope `person`. The Hub sets it (`self_visible: false` required). Only `{file: {name, field}}` deliveries. Only on templates with `group_access: true` and an `access_group`. People without a verified email are left out of the file |
| `user` / `users` | One / a set of LLDAP usernames (lowercased; never an email) | `users`: `min_items` / `max_items` |
| `device` | **NEW (records), record fields only.** A host device path (`/dev/sda`, `/dev/video0`) the Hub passes to a service | `target: {service}`, `mode: ro \| rw`, optional `pattern`. See [Records](#records) |

**Refused:** the contract v2 types `text`, `boolean`, `select` and `paths`
(use `string`, `bool`, `enum` with `options: [{value, label}]`, and one `path`
per directory), and the reserved type `folder` (a shared folder is a
`type: path` option with a `folder` block). `env[].generate: none` is gone: a
value the admin enters is a setting.

### Shared folders (`folder`, `checks`, `lan_only`)

[Integration Contracts §13.15](integration-contracts.md#1315-shared-folders-checks-and-lan-only-ports)
and [§14](integration-contracts.md#14-shared-folders-and-the-doctor).

**`folder`** (a `path` option; replaces `mode`, `needs` and `writes_as`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `access` | `read` / `write` | Yes | `read` always mounts read-only |
| `runs_as` | `{uid, gid}` numbers, or `{uid_env, gid_env}` env names of instance `int` options, or `{uid_from, gid_from}` keys of a `person_id` option (each person's own id); one source per id | Yes | The uid and gid the app uses on this mount; numbers must match the service's compose `user:` when the service sets one. `uid_from` alone (no gid source) needs `joins_group: template`; `gid_from` needs `uid_from` and `joins_group: template` (a per-person tree) |
| `joins_group` | `group_add` / `gid_env` / `template` | No (default `group_add`) | How the app joins the folder's group; `gid_env` needs `runs_as.gid_env` |
| `must_own` | boolean | No | The Hub also sets the owner to the app's uid. Writers only |

**`checks`** (option level, next to `folder`): a list of `{kind, reason, …}`;
`reason` is required (one line, ≤ 200 characters).

| `kind` | On | Parameters |
|--------|----|------------|
| `filesystem` | a `path` option with `folder` | `needs`: from `[xattr, acl]`; `not`: from `[nfs, cifs, fuse]` |
| `exclusive` | a `path` option with `folder.access: write` | — |
| `free_space` | a `path` option | `min`: a size in binary units (`500GiB`) |
| `requires_group_value` | a `scope: person` option | — |

**`ports[].lan_only`**: see [ports](#ports).

**Choosing `runs_as` and `joins_group`.** Give the ids the app's process
really has on the mount:

- the image runs as root and the compose service sets no `user:` (Jellyfin,
  Immich): `runs_as: {uid: 0, gid: 0}` with the default `group_add`;
- the service sets `user: "1000:1000"`: the same numbers;
- the service sets `user: "${PUID:-1000}:${PGID:-1000}"`: `runs_as:
  {uid_env: PUID, gid_env: PGID}`, both instance `int` options;
- the image drops supplementary groups before starting the app (s6
  `s6-setuidgid`, `su -g`, many PUID/PGID images): a `group_add` gid never
  reaches the process. Use `joins_group: gid_env` so the Hub writes the
  folder's gid into the app's primary group variable instead (Plex:
  `PLEX_GID`), or, for a root process that keeps its own rights, say so in
  the notes (motionEye).

**One primary group per process.** With `joins_group: gid_env` every
folder option of the service shares that one variable, so they must all
use the **same shared folder** (subfolders are fine) or all use host paths;
the Hub refuses an assignment that would need two gids ("point both
settings at the same shared folder"). Plex's three libraries follow this
rule; say it in the template's notes so admins know. The variable may not
be read by another service's `user:` or `group_add`.

**Hardware transcoding next to a folder block.** Next to a `folder` block,
every `group_add` entry of the target service must be a number or exactly
one `${NAME}` of an instance `int` option; group names (`video`,
`render`) are refused. The render group's gid differs from host to host,
so declare an `int` option (for example `render_gid`, env `RENDER_GID`,
default `109`) and write `group_add: ["${RENDER_GID:-109}"]`. A variable
that isn't a declared `int` option is refused on every service.

**Jellyfin example** (a records option of read-only library folders, [Records](#records)):

```yaml
settings:
  sections: [Libraries]
  options:
    - key: libraries
      label: Libraries
      section: Libraries
      type: records
      max_items: 64
      applies: restart
      record:
        label: Library
        title: name
        unique: [{field: name, fold: case}]
        fields:
          - {key: name, label: Name, type: string, required: true, max_len: 64}
          - key: folder
            label: Folder
            type: path
            required: true
            target: {service: jellyfin, mount: "/data/libraries/{id}"}
            folder:
              access: read
              runs_as: {uid: 0, gid: 0}
              joins_group: group_add
            applies: restart
```

`compose.yml` makes `/data/libraries` a small `tmpfs` of the service, so only the records' folders are there.

### Scopes

| Scope | Values | Rules |
|-------|--------|-------|
| `instance` | One value for the instance | Without `delivery`: `env: <UPPER(key)>` |
| `person` | A `default` plus per-group rows the admin adds; resolved to one value per person with access | Needs `default` and a per-person delivery (claim, header, file or hook); env is refused |
| `group` | One record per group the admin adds; not resolved per person | No `default`. Env needs `render.format: json`. Records are delivered only for groups that still exist with the same LLDAP id |
| `person_entered` | Each person enters their own value on My apps | See [Person-entered options](#person-entered-options) |

**`resolve`** picks one value for a person in several groups with a row:

| Rule | Types |
|------|-------|
| `max`, `min` | `int`, `size`, `duration`, `enum` (by option order); `unlimited` beats any number under `max` and loses under `min` |
| `priority` | Any: the first row (in the admin's order) the person is in |
| `union`, `intersection` | `list`, `multi_enum`, `groups` |
| `any`, `all` | `bool` |

The default is a fallback for people in none of the rows' groups and never
takes part in `max` / `union`. Nobody outside the population (the access
group's members, minus expired memberships) gets a value.

**Group values must only grant.** A group-scope record, and a group row, is
left out when its group was deleted or re-created, and records aren't
delivered at all while Users & Groups is unavailable. The app must treat a
missing record as "nothing granted", never as "no restriction".

### Person-entered options

`scope: person_entered`: each person with access enters their own value
(Firefox Sync's Mozilla account ID). See
[Adding an App](adding-an-app.md#values-each-person-enters) for the full
example.

- Types `string`, `int`, `bool` or `enum` only (not `secret`). A `string`
  needs `max_len` (at most 256), a `pattern` or a `format`.
- `unique: true` (string / int): no two people of one instance hold the same
  value. `admin_override: true`: admins may enter one for someone.
- Refused: `default`, `required`, `resolve`, `resolve_choices`,
  `group_values`, `privileged`, `requires` (in either direction),
  `self_visible: false`, `applies: account_creation`.
- `applies` must match the delivery:
    - `file`: the file's `on_membership_change` (`restart` → `restart`,
      `reload` → `reload`, `hook` → `live`; a file without one is refused);
    - `hook`: `live`, and the hook's `when` lists `membership_change`;
    - `claim`: `next_sign_in`; `header`: `next_request`;
    - `env`: `restart`, and `render.join` or `render.format: json` (the
      variable is the list of everyone's values).
- A template whose routes can run without Portcullis identity (method
  `public` or `custom`, or `native_login.allow_without_gateway`) needs
  `auth.access_group`: its members may enter a value.

### Per-person credentials and ids (`person_secret`, `person_id`)

[Integration Contracts §13.16](integration-contracts.md#1316-per-person-credentials-and-ids-new-file-sharing)
and [§13.17](integration-contracts.md#1317-the-file-sharing-template-samba-new-file-sharing).
Both types are allowed only on a router-less `custom` template (no Traefik
router) with `group_access: true` and an `access_group`: its population is
the access group's members. Neither takes `scope`, `default`, `required`,
`resolve`, `resolve_choices`, `group_values`, `privileged`, `requires` or
`requires_any`; neither can be set by an admin.

**`person_secret`**: each person with access creates their own file-share
password on My apps after a fresh sign-in (a method the app's template
accepts). It is shown once; the Hub
keeps only its NT hash, outside every backup, and destroys it when the
person loses access.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `hash` | `nt` | Yes | The NT hash (MD4 of the UTF-16LE password), the one form Samba imports |
| `length` | integer ≥ 24, a multiple of 4 | Yes | Password length, shown in groups of 4 joined by `-` (24 → 29 characters with the dashes) |
| `delivery` | exactly `file` (a scalar, not a list) | Yes | The hashes are files in a read-only directory (below); no other delivery |
| `mount` | `{service, path}` | Yes | The compose service and the absolute, clean container directory where the Hub mounts the directory of `<username>.nt` files (32 hex characters each), read-only. Not colliding with a path target or data-file mount on that service |
| `revoke_on_leave` | `true` | Yes | The credential is destroyed when the person leaves the population, is deleted or is re-created |
| `on_restore` | `void` | Yes | Any restore voids every credential of the instance |
| `username` | `{pattern, reserved, reason}` | No | Usernames the app can serve. `pattern`: anchored `^…$`, only literals, bracket classes and `{m,n}` (what Go RE2 and busybox ERE read alike); `reserved`: lowercase names the image already has; `reason`: one line ≤ 200 characters shown to people whose name fails. If compose passes it to the container, it is `PORTCULLIS_USERNAME_PATTERN` in `environment:` with every `$` written `$$`, and must equal `pattern` |
| `info` | list of `{label, value}` | No | Lines on the person's credential card. `value` placeholders: `{user}`, `{value:<key>}` (an instance `string` / `int` / `enum` / `bool` option with `self_visible: true`; never a secret or path), `{port:<PORT KEY>}` (the instance's host port), `{port_suffix:<PORT KEY>:<default>}` (empty when the host port is `<default>`, else `:<port>`). Any other `{…}` is refused |
| `applies` | `live` | No | Credential changes reach the app through hooks with `credential_change` |

`label`, `description` and `section` work as for every option;
`self_visible` and `checks` are refused. The template must declare at least
one hook on `mount.service` whose `when` includes `credential_change`: it
applies revocations live (within 8 s, else the Hub stops and restarts the
instance).

**`person_id`**: a stable number per person, allocated by the Hub.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `pool` | `posix_uid` | Yes | The Hub-wide uid pool, 20000–59999 (never 0–999, 1000, 10000–10099, 65534 or 60000–60999). Every option with the pool, in every instance, gives a person the same id; ids are never reused, and a deleted and re-created account gets a new one |
| `self_visible` | `false` | Yes | Never shown on My apps |
| `delivery` | `file` deliveries only | Yes | `{file: {name, field}}`: the person's id in the people section of the data file |

A `folder` block's `runs_as.uid_from` / `gid_from` name a `person_id` option
([Shared folders](#shared-folders-folder-checks-lan_only)): `{uid_from: uid}`
with `joins_group: template` for a shared folder every person writes (files
land as `<person's uid>:<folder gid>`; the template reads
`${PORTCULLIS_FOLDER_GID_<KEY>}` in compose `environment:`, the one allowed
form), `{uid_from: uid, gid_from: uid}` with `joins_group: template` for a
per-person tree (each `<username>` directory `<uid>:<uid>` 0700; such an
option never takes a shared folder).

**Samba example (abridged):**

```yaml
instances: multi
auth:
  method: custom                  # no Traefik router: no web page
  sso: false
  group_access: true
  group_admin: false
  access_group: users_samba
  notes: "No web page: file sharing over SMB with per-person file-share passwords; LAN/VPN only."
ports:
  - {key: SAMBA_SMB, label: SMB, container: 445, default: 445, protocol: tcp,
     service: samba, lan_only: true}
files:
  - {name: people, service: samba, mount: /portcullis/data, format: tsv,
     on_membership_change: hook}        # the sync hook applies changes live
hooks:
  - name: sync
    service: samba
    command: [/portcullis/bin/portcullis-sync]
    when: [start, settings_change, membership_change, credential_change]
    timeout: 60s
settings:
  sections: [Access, Homes, Shared folders, Network]
  options:
    - key: share_password
      label: File-share password
      type: person_secret
      hash: nt
      length: 24
      delivery: file                          # <username>.nt files, read-only at mount.path
      mount: {service: samba, path: /portcullis/secrets}
      revoke_on_leave: true
      on_restore: void
      username:
        pattern: "^[a-z_][a-z0-9_.-]{0,31}$"
        reserved: [root, nobody, guest]       # every account of the image
        reason: "isn't a valid Samba and Unix name"
      info:
        - {label: Connect, value: "smb://{value:connect_address}{port_suffix:SAMBA_SMB:445}/Home"}
        - {label: Username, value: "{user}"}
      applies: live
      section: Access
    - key: uid
      label: File owner id
      type: person_id
      pool: posix_uid
      self_visible: false
      delivery: [{file: {name: people, field: uid}}]
    - key: homes
      label: Home folders
      type: path
      target: {service: samba, mount: /homes}
      folder:
        access: write
        runs_as: {uid_from: uid, gid_from: uid}   # a per-person tree
        joins_group: template
      checks:
        - {kind: filesystem, needs: [xattr], not: [nfs, cifs, fuse],
           reason: macOS clients store metadata in extended attributes}
      applies: restart
      section: Homes
    - key: shares                                 # a records option (see Records)
      label: Shared folders
      type: records
      max_items: 64
      section: Shared folders
      applies: live
      delivery: [{file: {name: people}}]
      record:
        label: Share
        title: name
        unique: [{field: name, fold: case}]
        requires_any: [readers, writers]
        fields:
          - key: folder
            label: Folder
            type: path
            required: true
            folder_only: true
            target: {service: samba, mount: "/shares/{id}"}
            folder: {access: write, runs_as: {uid_from: uid}, joins_group: template, read_only_from: read_only}
            applies: restart
          - {key: name, label: Share name, type: string, required: true,
             pattern: "^[A-Za-z0-9][A-Za-z0-9 _.-]{0,62}$",
             reserved: [global, homes, printers, "print$", "ipc$", home], applies: live}
          - {key: readers, label: Readers, type: groups, applies: live, render: {expand_members: true}}
          - {key: writers, label: Writers, type: groups, applies: live, render: {expand_members: true}}
          - {key: read_only, label: Read-only, type: bool, default: false, applies: restart}
          - {key: time_machine, label: Time Machine, type: bool, default: false, applies: live}
    - key: connect_address
      label: Address people connect to
      type: string
      format: hostname                            # an IPv4 address matches too
      required: true
      self_visible: true
      section: Network
      applies: live
      delivery: [{file: {name: people}}]
```

The data file `people.tsv` then holds lines such as `person	alice	uid	20000`,
`record	shares	k3j2m7qa	name	Family` and `record	shares	k3j2m7qa	@folder.gid	60003`.

### Records

**NEW (records).** A `records` option is a repeatable group of settings:
the admin adds, removes and reorders records (Samba's shares, the media
servers' libraries, scrutiny's disks, motionEye's cameras), each a group of
typed fields ([contracts §13.20](integration-contracts.md#1320-records-new-records)).
It replaces numbered series: **both validators refuse option keys that
differ only in a run of digits** (`share1_name` / `share2_name`) and the
indexed env form `NAME_{n}`.

| Field | Required | Description |
|-------|----------|-------------|
| `max_items` | Yes | 1–256: the most records an instance may have (the panel shows it only when it is reached) |
| `min_items` | No | 0–256, at most `max_items` (default 0) |
| `record.label` | Yes | One line, ≤ 32 characters: the panel's buttons read "Add <label>", "Remove <label>" |
| `record.title` | No | A `string` field shown as each card's heading |
| `record.unique` | No | `[{field, fold: case \| none}]`: `string` fields whose values must differ across records |
| `record.requires_any` | No | Fields of the record: a complete record needs at least one of them non-empty |
| `record.fields` | Yes | The fields (at least one) |
| `delivery` | See below | Exactly one `file` or `hook` delivery; none for a mount-only option (every field a `path` or `device`, plus scalars only the panel shows). Env is refused |

**Fields** take the option fields of their type (`key` `^[a-z][a-z0-9_]{0,31}$`,
`label`, `description`, `type`, `required`, `default`, constraints, `applies`,
`requires`, `checks`, `folder`, `target`, `generate`) plus a `render` of
their own (`unit`, `integer`, `true` / `false`, `unlimited`, `join`,
`expand_members`; never `format`). They can't take `scope`, `section`,
`delivery`, `group_values`, `resolve*`, `setup`, `fixed_after_start`,
`profiles`, `self_visible`, `admin_override` or `privileged`. A field is any
type but `records`, `person_secret`, `person_id` and `verified_email`.

- **Path fields** are `required`, mount at `target.mount` with `{id}` once, as
  the last segment (`/shares/{id}`), on a base that is a `tmpfs` of the
  service; `folder_only: true` refuses hand-typed host paths;
  `folder.read_only_from: <bool field>` mounts that record's folder
  read-only when the field is true; `joins_group: template` takes the gid
  from the data file (`@<field>.gid`), not from `PORTCULLIS_FOLDER_GID_*`.
- **Device fields** (`type: device`) pass a host device to `target.service`
  at the same path, `mode: ro` (`:r`) or `rw` (`:rw`). The Hub refuses
  `/dev/mem`, `/dev/null`, `/dev/net/tun`, terminals and the other entries of
  the contract's deny list, and every device on rootless Podman and
  Kubernetes. `compose.yml` declares no `devices:` for them.
- **Delivery.** The data file gets `records.<key>` (JSON) or `record`
  lines (tsv): each complete record's id, position, rendered fields and, per
  path field, its mount, gid, owner uid and read-only flag. An incomplete or
  invalid record is left out.

Each record gets a stable id from the Hub (8 lowercase base32 characters),
never reused. Changes to records through the AI always need the admin's
confirmation.

### Setup options (`setup`, `fixed_after_start`, `profiles`)

**NEW (apps).** The Hub asks for an instance's setup choices before its
first start (Install… / + Add instance), with their defaults
([contracts §13.18](integration-contracts.md#1318-setup-options-and-compose-profiles-new-apps)). After the first start they are ordinary
settings, except those with `fixed_after_start: true`: changing one would
mean moving the data, so a save that changes it is refused (`409`); the way
to another choice is a new instance and a restore of a backup.

A setup `enum` may switch which compose services run: `profiles` maps each
value to the compose profiles it starts, and the Hub writes the instance's
`COMPOSE_PROFILES` from the current values.

```yaml
settings:
  options:
    - key: database
      label: Database
      type: enum
      options:
        - {value: mysql, label: MySQL / MariaDB}
        - {value: postgres, label: PostgreSQL}
      default: mysql
      setup: true
      fixed_after_start: true
      profiles:
        mysql: [db-mysql]
        postgres: [db-postgres]
```

```yaml
# compose.yml
services:
  db-mysql:
    profiles: [db-mysql]
    # …
  db-postgres:
    profiles: [db-postgres]
    # …
```

Rules (the Hub and `tests/validate.py` refuse anything else, naming the
option):

- `setup` only on `scope: instance` options that aren't `secret`;
  `fixed_after_start` only with `setup`.
- `profiles` only on `setup` `enum` options of scope instance, with a
  `default`; its keys are exactly the option's values (write `value: []`
  for a value that starts no profile); each profile matches
  `^[A-Za-z0-9][A-Za-z0-9_.-]*$` and is listed by at least one compose
  service.
- A compose service's `profiles:` is a list of literal names of that form,
  and every service with `profiles:` is started by some value of some
  option's `profiles` — otherwise the Hub would never start it.
- A service without `profiles:` may not name a profiled service in
  `depends_on`, `network_mode: service:<x>` or `volumes_from`: compose
  couldn't start it for a choice that leaves that service off.
- `COMPOSE_PROFILES` is the Hub's: a manifest may not declare it.

**Memory hint — NEW (full-text search).** For each value of a `profiles`
option, the Hub adds up the `mem_limit` of the long-running services that
value's profiles start (one-off jobs aren't counted) and shows it next to
the choice in the setup form and in Settings, e.g. "On adds up to 2 GiB of
memory (nextcloud-search, nextcloud-search-indexer)", amber when it is more
than the server has free. It needs no manifest field: give the profiled
services a literal `mem_limit` (services without one are named as "without
a memory limit" and not counted).

### Deliveries

Each entry of `delivery` is exactly one of:

| Delivery | Form | For |
|----------|------|-----|
| env | `{env: NAME}` | `instance`, `group` (`render.format: json`), `person_entered` (the list). The name must match the env-key rule, not be `PORTCULLIS_*`, not be used by another option, `env:`, `ports:` or a client's `secret_env`, and be interpolated in `compose.yml` as `${NAME…}` (not hard-coded in a service's `environment`) |
| claim | `{claim: {client, name, json_type, render}}` | `person`, `person_entered` on `native-oidc` templates. `client` is a `keycloak_clients[]` `client_id`; `name` matches `^[a-z][a-z0-9_]{0,63}$` and isn't a standard OIDC / JWT, Keycloak, `attr_*` or `portcullis_*` claim; one option per claim and client |
| header | `{header: {name, render}}` | `person`, `person_entered`. `name` matches `^X-Forwarded-Attr-[A-Za-z0-9]+(-[A-Za-z0-9]+){0,30}$`; one option per header. See the header rules below |
| file | `{file: {name, field, render}}` | Any scope. `name` is a `files[]` entry. `field` (`person`, `person_entered` and `person_id` only; default the option key, `^[a-z][a-z0-9_]{0,39}$`) names the value in the file's `people` / `entries`; one option per field |
| hook | `{hook: <name>, render}` | Any scope. `name` is a `hooks[]` entry |

`render` goes inside the claim, header or file; on an env or hook delivery
it is the entry's own `render` key.

**`json_type`** (claims): `string`, `int`, `bool` or `json`. `int` is a
32-bit integer (Keycloak's conversion): a size must be rendered in a unit
(`render.unit: GiB`) and `render.unlimited` must be a 32-bit integer
(`"-1"`). `bool` needs a `bool` option whose `render.true` / `render.false`
are exactly `true` / `false`. `json` takes `render.format: json` or
numbers. Statically visible mismatches are refused; a value that doesn't fit
at delivery time is not delivered (the person's claim is cleared).

**Headers** are per-person values group-gate adds on the instance's hosts.
They need routers with `portcullis-groups@docker`, and every router that
reaches the delivering backend (its network namespace, `network_mode:
service:` followed) must run Portcullis forward-auth, so no client can send
the header itself. Refused: method `public` or `custom` without Portcullis
sign-in, `native_login.allow_without_gateway`, and Traefik-labelled services
on `network_mode: host`. The Hub's public-exception router strips every
declared header name (and its `_` spelling).

### Render

| Field | For | Meaning |
|-------|-----|---------|
| `unit` | `size`: `B`, `KiB`, `MiB`, `GiB`, `TiB` (binary) or `KB`, `MB`, `GB`, `TB` (decimal, strictly 10ⁿ); `duration`: `s`, `m`, `h`, `d`; `int`: its own `unit` | The value divided by the unit |
| `integer` | `size`, `duration` | Refuse values that aren't whole in the unit (the save names the app and the unit) |
| `unlimited` | `size` with `allow_unlimited` (required there) | What `unlimited` renders as for this app, e.g. `"-1"`, `"0"`, `"none"`. Stored values are never numbers for unlimited |
| `true` / `false` | `bool` | The strings for true and false (default `true` / `false`) |
| `join` | lists, sets, person-entered env lists | Separator (default `,`) |
| `format` | structured values | `json`, `yaml` or `csv` |
| `expand_members` | file deliveries of `group` / `groups` options | `true`: the file holds the members of the groups who have access to the instance (sorted usernames), not the group names |

Env, header and claim values are one line; headers are at most 1 KiB and
claims 4 KiB. Env values are single-quoted, so a value with `'`, `\` or a
newline is refused at save.

### Applies

| `applies` | Effect of a change |
|-----------|--------------------|
| `live` | A hook applied it; no restart. Needs a hook delivery (or a file with `on_membership_change: hook`) |
| `reload` | The template's `reload` action. Needs `reload` |
| `next_request` | Headers: each request reads the attributes file |
| `next_sign_in` | Claims: Keycloak reads them at sign-in |
| `restart` | The Hub restarts the instance |
| `account_creation` | Only new accounts get it; the panel warns "existing accounts keep their value" |

A save does the strongest effect of the changed options once (restart over
reload over nothing).

## files

Data files the Hub writes for file deliveries
([contracts §13.7](integration-contracts.md#137-data-files)).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `^[a-z][a-z0-9_-]{0,31}$`, unique | Yes | The file is `<mount>/<name>.json` (and `<name>.secrets.json` when it holds a secret option), or `<mount>/<name>.tsv` with `format: tsv` |
| `service` | service | Yes | The compose service that reads it |
| `mount` | absolute, clean container directory (no `:`) | Yes | The Hub bind-mounts the file's directory here read-only (a directory, not a file: atomic renames give a new inode). It may not collide with another file's or a path option's target on the same service |
| `format` | `json` (default) or `tsv` | No | `tsv`: one tab-separated record per line, for apps that read the file with a shell ([contracts §13.7](integration-contracts.md#137-data-files)). No secret and no `table` option may be delivered into a `tsv` file |
| `on_membership_change` | `restart`, `reload`, `hook`, `none` (default) | No | What happens when people joining or leaving change the file. `reload` needs `reload`; `hook` a hook with `membership_change` |

The data file is mode 0640 and the secrets file 0600, both owned by the
Hub's uid 10001: the reading service runs as root, or with
`group_add: ["10001"]` for the data file and `user: "10001"` for a secrets
file.

## hooks

Commands the Hub runs in the app's running containers with the desired
settings on standard input
([contracts §13.8](integration-contracts.md#138-hooks-and-reload)).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `^[a-z][a-z0-9_-]{0,31}$`, unique | Yes | Referenced by `{hook: <name>}` |
| `service` | service | Yes | Where it runs (a running container of this instance) |
| `command` | non-empty list of non-empty strings, no control characters | Yes | argv, run directly (never through `sh -c`) |
| `user` | string | No | User to run as (default: the container's) |
| `when` | list of `start`, `settings_change`, `membership_change`, `credential_change`, `db_upgraded`, `updated` (at least one), or exactly `[ai]`, or exactly `[vpn]` | Yes | `start`: after every successful start; `settings_change`: after a save that changed its input; `membership_change`: after people joining or leaving changed its input; `credential_change`: right after a file-share password was created, regenerated, revoked or voided (also how a revocation is applied live: within 8 s). A hook whose last run failed runs again at its next trigger. **NEW (AI support)** `ai`: run only by AI support (`mint`, `revoke`, `on_change` of the [ai](#ai) block), never by settings deliveries or a retry; it gets the AI stdin instead of the settings and its stdout is never stored ([contracts §15.5](integration-contracts.md#155-identity-modes-tool-policy-and-hook-io)). `ai` can't be combined with another trigger, and no delivery `{hook}` or `reload: {hook}` may name such a hook. **NEW (database upgrades)** `db_upgraded`: after a database upgrade started the app on the new major; a failure rolls the upgrade back ([databases](#databases)). **NEW (app updates)** `updated`: after an app update started the new version and every service is ready; a failure rolls the update back ([updates](#updates)). **NEW (VPN)** `vpn`: run only by the VPN machinery, as the [vpn](#vpn) block's identity or DNS hook, with the VPN stdin; the same rules as `ai` (alone, named by the block, never a delivery or reload hook) |
| `timeout` | Go duration, e.g. `60s` | No (default `30s`) | At most `10m` |

A hook of a template with `person_secret` options also gets `credentials` on
stdin (who has an active password: id and version, never a hash). A hook may
print one line `PORTCULLIS-REPORT <json>` (findings and per-person folders
for the doctor and the File sharing tab; shape and limits in
[contracts §13.8](integration-contracts.md#138-hooks-and-reload)); all other
output is log only.

## reload

The template's reload action, at most one: `{service, signal}` (signal `HUP`,
`USR1` or `USR2`, sent to the service's running containers; applied when the
container still runs, and isn't unhealthy, 10 s later) or `{hook: <name>}` (a
declared hook). Not both. `applies: reload` and
`on_membership_change: reload` need it.

## ports

Host port bindings the app needs (for non-HTTP protocols such as DNS or TURN;
HTTP always goes through Traefik). The Hub:

1. Refuses to enable the app if one of its ports is already claimed by another enabled app.
2. Shows each port as an editable field, so users can rebind it or (if not `required`) disable it.
3. Writes the effective bindings into the per-app compose override. `compose.yml` must **not** publish these ports itself.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `key` | env key | Yes | Variable holding the user-overridable host port |
| `label` | single line, non-empty | Yes | UI label, e.g. `DNS (TCP)` |
| `protocol` | `tcp` or `udp` | Yes | |
| `service` | service | Yes | Compose service the port belongs to |
| `container` | integer 1–65535 | Yes, unless `range` is set | Container-side port |
| `default` | integer 1–65535 | Yes, unless `range` is set | Default host port |
| `range` | `"low-high"` | No | Inclusive port range, e.g. `"49152-65535"`. Mutually exclusive with `container` and `default`; can't be rebound |
| `bind` | IPv4 or IPv6 address | No | Default bind address (default `0.0.0.0`) |
| `required` | boolean | No | If not `true`, the user can clear the host port to disable the binding |
| `description` | string | No | Help text |
| `network_mode_host` | boolean | No | The service uses `network_mode: host`. Ports are claimed globally and can't be rebound |
| `lan_only` | boolean | No | The port should be reachable only from the local networks; the Hub's doctor warns when it is bound to all interfaces or a public address ([§14.7](integration-contracts.md#147-local-networks-and-exposure)) |

```yaml
ports:
  - key: ADGUARD_DNS_TCP_HOST
    label: DNS (TCP)
    container: 53
    protocol: tcp
    default: 53
    required: true
    service: adguard
  - key: COTURN_MEDIA_RANGE
    label: TURN media relays
    protocol: udp
    range: "49152-65535"
    required: true
    service: coturn
    network_mode_host: true
```

## env

Per-app environment variables. **Contract v3:** `env` entries with `generate: none` are refused. An admin-entered variable is a `settings` option (see above).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `key` | env key | Yes | Variable name |
| `description` | non-empty string | Yes | What it is for |
| `generate` | `random` or `""` | No | `random`: the Hub generates 32 hex characters on first enable and writes them to the per-app `.env` |
| `required` | boolean | No | The variable must have a value |

Secrets (passwords, OIDC client secrets, app keys) must be `generate: random`
entries. Never hard-code a secret in `compose.yml`. A variable that
`compose.yml` references as required (`${VAR:?...}`) must be an `env` entry with
`generate: random`, because that is all the Hub writes.

```yaml
env:
  - key: VAULTWARDEN_ADMIN_TOKEN
    description: Vaultwarden admin panel token
    generate: random
  - key: VAULTWARDEN_OIDC_SECRET
    description: Vaultwarden OIDC client secret
    generate: random
```

## keycloak_clients

OIDC clients the Hub registers in Keycloak when the app is enabled. Required
(at least one) for `native-oidc`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `client_id` | `^[A-Za-z0-9][A-Za-z0-9_.-]{0,63}$` | Yes | Keycloak client ID of the default instance. Other instances get `<instance-id>` (first entry) and `<instance-id>-<client_id>` (further entries); compose reads the id from `PORTCULLIS_OIDC_CLIENT_ID` / `PORTCULLIS_OIDC_CLIENT_ID_<KEY>`. Core clients such as `portcullis-forward-auth` are reserved, and so is the prefix `portcullis-ai-` |
| `secret_env` | env key | Yes | The `env` entry (with `generate: random`) holding the client secret |
| `name` | single line, non-empty | Yes | Display name in Keycloak |
| `redirect_uri` | URI | Exactly one of the two | A single redirect URI |
| `redirect_uris` | list of URIs (at least one) | Exactly one of the two | Several redirect URIs |
| `backchannel_logout_url` | `https://{{HOST_<ROUTER>}}/<path>` | No | The app's OIDC back-channel logout endpoint on one of its own hosts (`single` templates may use `https://<sub>.{{DOMAIN}}/<path>`). The Hub sets it as the client's back-channel logout URL with "session required" (logout tokens carry `sid`), so a Keycloak sign-out — the Hub signs users out when they leave a group — ends the app's session too. It follows hostname changes. The path must be routed without forward-auth (Keycloak posts to it server-to-server). Nextcloud uses it |
| `post_logout_redirect_uri` | `https://{{HOST_<ROUTER>}}/<path>` | No (at most one of the two) | The page the app's logout sends the browser to after Keycloak's end-session endpoint (its `post_logout_redirect_uri`). The Hub registers it in the client's *Valid post logout redirect URIs*; without it Keycloak shows "Invalid redirect uri" on logout. `single` templates may use `https://<sub>.{{DOMAIN}}/<path>`. No wildcard, query or fragment; the host must be one of the instance's own. It follows hostname changes. OxiCloud uses it ([contracts §8](integration-contracts.md#8-keycloak-clients-core-hub-templates)) |
| `post_logout_redirect_uris` | list of `https://{{HOST_<ROUTER>}}/<path>` (at least one) | No (at most one of the two) | Several post-logout redirect URIs, same rules |
| `ai_client` | boolean | No (default `false`) | **NEW (AI support).** Only in an `ai.chat` template (exactly one such entry): the AI page's MCP client. The Hub registers it as an AI client — confidential, consent required, no default ACR (mcp-gate checks the resource's sign-in rule), default scopes `basic` + `acr` only, optional scope `mcp:all` only — keeping the instance's access role ([contracts §8](integration-contracts.md#8-keycloak-clients-core-hub-templates)) |
| `email_verified_claim` | boolean | No (default `true`) | `false`: the client gets the `email-unverified` scope instead of `email`, so tokens carry `email` but no `email_verified` claim. For apps that refuse `email_verified=false` but accept the claim being absent (Vaultwarden). The app must then not request the `email` scope |

Redirect URIs must match `^[a-z][a-z0-9+.-]*://\S+$`, so custom schemes such
as `app.immich:///oauth-callback` work. `{{DOMAIN}}` and `{{HOST_<ROUTER>}}`
are replaced; a `multi` template names its own hosts only as
`{{HOST_<ROUTER>}}` (e.g. `https://{{HOST_IMMICH}}/auth/login`).

The Hub tags each client with the **instance id** that owns it (the template
id for the default instance), and attaches the
`acr` and `groups` scopes (see [Hub → Keycloak clients](../operations/hub.md#keycloak-clients)).

**`email_verified_claim`.** Keycloak never trusts the LLDAP email (users can
edit it), so the built-in `email` scope always sends `email_verified: false`.
Some apps refuse that value. With `email_verified_claim: false` the Hub
attaches core's `email-unverified` scope instead (the `email` claim only) and
removes `email` from the client. Keycloak rejects a request for a scope the
client doesn't have (`invalid_scope`), so drop `email` from the scopes the app
requests; `tests/validate.py` checks `*SCOPE*` environment variables. The
email is still unverified: identity stays `sub` / `preferred_username`, and
the app must never link accounts by email
([contract §8](integration-contracts.md#8-keycloak-clients-core-hub-templates)).

```yaml
keycloak_clients:
  - client_id: vaultwarden
    secret_env: VAULTWARDEN_OIDC_SECRET
    redirect_uri: "https://{{HOST_VAULTWARDEN}}/identity/connect/oidc-signin"
    name: Vaultwarden
    email_verified_claim: false
```

```yaml
keycloak_clients:
  - client_id: immich
    secret_env: IMMICH_OIDC_SECRET
    redirect_uris:
      - "https://{{HOST_IMMICH}}/auth/login"
      - "https://{{HOST_IMMICH}}/user-settings"
      - "app.immich:///oauth-callback"
    name: Immich
```

## ai

**NEW (AI support), required in every template.** Whether the AI can act in
the app through MCP, and how
([contracts §3.2](integration-contracts.md#32-ai-support-the-ai-block-new-ai-support),
[§15](integration-contracts.md#15-ai-support-mcp-new-ai-support)). Exactly one
of `mcp` and `unsupported`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `mcp` | non-empty list of companions (below) | One of the two | The app has AI support through these MCP servers: the app's built-in one or an upstream / vetted community image, pinned by digest. Never code written for Portcullis |
| `unsupported` | single line, 1–200 chars | One of the two | Why there is no AI support, shown to the admin, e.g. `"No official MCP server; community servers are small and not vetted by Portcullis"` |
| `alternative` | `{name, source, note}` | No; only with `unsupported` | A community server the admin may evaluate on their own (displayed only, labelled "not vetted by Portcullis"). `name` single line ≤ 64, `source` `https://` URL, `note` single line ≤ 200 |
| `on_change` | hook name | No; only with `mcp` | Hook run when a companion is switched on or off or its mode changes (stdin in [§15.5](integration-contracts.md#155-identity-modes-tool-policy-and-hook-io)) |
| `chat` | `{provider_kinds, file, env}` | No; only with `unsupported` | The template is an AI page (an MCP client), see below |

**Companion** (`ai.mcp[]`):

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | `^[a-z][a-z0-9]*(-[a-z0-9]+)*$`, ≤ 31 chars, unique | Yes | Companion name: scope `mcp:<instance>.<name>`, router and alias `portcullis-mcp-<instance>--<name>`, variable `PORTCULLIS_AI_READONLY_<NAME>` |
| `label` | single line, 1–64 chars | Yes | Shown to people and the admin |
| `kind` | `companion` or `builtin` | Yes | `companion`: a compose service only for AI (the Hub scales it to 0 while AI is off); `builtin`: the app's own service serves MCP |
| `service` | service whose name matches `^[a-z0-9]+(-[a-z0-9]+)*$` | Yes | The service that serves MCP. A `companion` service has no Traefik labels, doesn't join `portcullis-proxy` (the Hub adds it with the alias), has no `network_mode`, `container_name`, `hostname` or host `ports` (the gate is its only way in), and backs one companion only. No other service may use `network_mode: service:<it>` (or `pid: service:<it>`) |
| `port` | integer 1–65535 | Yes | Its container port (unused for `app_oauth`) |
| `path` | absolute clean path | No (default `/mcp`) | The upstream MCP path |
| `router` | host router name | Yes | The endpoint is `https://<that router's host><public_path>` |
| `public_path` | absolute clean path | No (default `/mcp`) | Not `/`, never at or under `/.well-known/` or `/oauth2/`, never at, under or above a public-access path, and never at, under or above another companion's endpoint path on the same router (its `public_path`, or an `app_oauth` companion's `path`). Not for `app_oauth` |
| `identity` | object (below) | Yes | How the person's identity reaches the companion |
| `modes` | list of `read_only`, `read_write` | Yes | What the admin may choose; `app_oauth`: exactly `[read_write]` |
| `default_mode` | one of `modes` | When `modes` has two | |
| `tools` | `{writes, confirm, never}` lists of patterns | No | Tool names with `*` globs, or `tool:method` for consolidated tools (`^[A-Za-z0-9_.*-]{1,128}(:[A-Za-z0-9_.*-]{1,128})?$`, case-insensitive): `writes` are hidden in read-only mode, `confirm` need the person's passkey in their browser, `never` are hidden and refused |
| `aggregate` | boolean | No (default `true`; `app_oauth`: `false`, `true` refused) | Whether its tools are in "all my apps" |
| `upstream` | `official` or `community` | Yes | `builtin` companions are `official` |
| `source` | `https://` URL | Yes | The companion project |
| `protocol` | list of `2025-06-18`, `2025-11-25`, `2026-07-28` | Yes | The MCP versions it speaks |

**`identity`**, by `mode` (only that mode's fields):

| `mode` | Fields |
|--------|--------|
| `app_token` | `header` (default `Authorization`); exactly one of `format` (`"<Scheme> {credential}"`, e.g. `"token {credential}"`) and `basic: {user, password}` (`user` `{username}` or a literal without `:`, `{`, `}`; `password` exactly `{credential}`); `mint`, `revoke` (hook names, required); `scopes: {read_only: [...], read_write: [...]}` (optional, passed to `mint`) |
| `identity_headers` | `caller_secret: {env, header, format}` (required; `env` a `generate: random` entry, `header` default `Authorization`, `format` default `"Bearer {secret}"`) |
| `app_oauth` | `revoke` (hook name, required); only with `kind: builtin` |

A `header` is `^[A-Za-z0-9-]{1,64}$`, never `Host`, `Cookie`, `Content-Type`,
`Accept`, `Proxy-Authorization`, the hop-by-hop and framing headers
(`Content-Length`, `Transfer-Encoding`, `Connection`, `Keep-Alive`, `TE`,
`Trailer`, `Upgrade`, `Proxy-Connection`), `Mcp-*`, `MCP-Protocol-Version`,
`Mcp-Session-Id`, `X-Forwarded-*`, `X-Auth-Request-*`, `Remote-*` or
`X-Portcullis-*` (case-insensitive).

An `identity_headers` companion of kind `companion` needs a **trust network**:
it joins exactly one network, declared at the top level as exactly
`{internal: true}`, whose only members are the companion and the service(s)
of its `router` (the app that trusts the headers). No other service joins it
or shares a member's network or pid namespace, no service of the template
uses `network_mode: host` or `pid: host`, and the caller secret's variable is
interpolated only in the companion's service. The app trusts identity
headers only from that network's addresses (Grafana's `trust.sh` reads the
prefix at start) and the companion reaches the app by a name ending in
`-internal` on it
([contracts §3.2](integration-contracts.md#32-ai-support-the-ai-block-new-ai-support)).

**`chat`** (AI page templates):

| Field | Type | Description |
|-------|------|-------------|
| `provider_kinds` | map of kind → `one` or `many` | Model provider kinds the template renders: `litellm`, `openai_compatible`, `anthropic`, `openai`, `google`, `bedrock`, `azure_openai` |
| `file` | `{service, mount}` | The service that reads `ai-providers.json` and the directory it is mounted at (read-only; a [files](#files) mount's rules) |
| `env` | `{service}` | The service that receives the selected providers' `PORTCULLIS_AI_PROVIDER_*` variables (the Hub adds them; the template never references them) |

A `chat` template has exactly one `keycloak_clients` entry with
`ai_client: true`, and that entry needs `secret_env` (the AI page's client is
confidential). `chat.file.mount` may not collide with a [files](#files) mount
on the same service.

Hooks named by `ai` (`mint`, `revoke`, `on_change`) must have exactly
`when: [ai]` and never run on a `kind: companion` service (it is scaled to 0
while off). Templates may read `${PORTCULLIS_AI_ENABLED:-false}`,
`${PORTCULLIS_AI_READONLY_<NAME>:-true}` and
`${PORTCULLIS_MCP_GATE_IP:-172.31.250.3}` (only in these forms), and never set
or reference a `PORTCULLIS_AI_PROVIDER_*` variable (the Hub adds them to the
`chat.env` service).

A companion is never code written for Portcullis: vet the project before
adding it (maintained, an open licence, a multi-user identity that fits an
identity mode, no shared admin identity, a pinned release) and write down why
in the template's notes; the [AI support](../operations/ai.md#app-notes) page
keeps the reasons for the shipped templates.

```yaml
ai:
  mcp:
    - name: gitea
      label: Gitea
      kind: companion
      service: gitea-mcp
      port: 8080
      router: gitea
      upstream: official
      source: https://gitea.com/gitea/gitea-mcp
      protocol: ["2026-07-28", "2025-11-25"]
      modes: [read_only, read_write]
      default_mode: read_write
      identity:
        mode: app_token
        format: "token {credential}"
        mint: mcp-mint
        revoke: mcp-revoke
      tools:
        writes: ["*_write", "create_*", "update_*", "delete_*"]
        confirm: ["delete_*", "repo_write:delete"]
```

```yaml
ai:
  unsupported: "No official MCP server; community servers are small and not vetted by Portcullis"
  alternative:
    name: paperless-mcp
    source: https://github.com/nloui/paperless-mcp
    note: "community, 248★, last change Nov 2025, API token per person"
```

## vpn

**NEW (VPN), optional.** The template is a VPN (a mesh, a WireGuard server)
that the admin may wire as a **VPN provider** for
[VPN-only access](../operations/vpn.md)
([contracts §3.3](integration-contracts.md#33-vpn-only-access-the-vpn-block-new-vpn)).
Installing the template doesn't make it a provider: the admin turns that on
per instance on its VPN tab. Without the block an instance can't be a
provider, but any instance can still be made VPN-only.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `label` | single line, 1–64 chars | Yes | Shown on Settings → Network → VPN, the instance and the device lists |
| `ranges` | list of 1–8 IPv4 prefixes | Yes | The addresses the app hands to its clients, each /8–/30, no overlaps. Each entry is a literal prefix or exactly `{{setting:<key>}}`, naming a `string` option with `format: cidr` and `scope: instance`; the Hub resolves it per instance, and an unset or invalid value refuses the wiring |
| `ingress` | `{service, proxy_protocol}` | Yes | `service`: the compose service the Hub joins to `portcullis-vpn` (the gateway); `proxy_protocol`: exactly `v2` |
| `identity` | `{source, hook, owner, refresh}` | Yes | How the device list is built: `source: hook` (with `hook` and `owner`) or `source: static` (no `hook`, no `owner`; the admin assigns addresses on the VPN tab). `refresh`: a Go duration, `15s`–`10m`, default `60s` |
| `dns` | `{hook}` or `{manual: true}` | Yes | Exactly one: a hook that receives the A records to apply, or the VPN tab shows them for the admin to configure (doctor `vpn_dns_manual` until acknowledged) |
| `control_routers` | list of host router names | No (default `[]`) | Routers clients need to connect (coordination, signal, relay). They stay on `websecure,vpnsecure` with no allowlist whatever the instance's access or the mode. Never a router of an admin UI (`auth.admin_paths`, or any router of a `group_admin` template) |

**`identity.hook`** names a hook with exactly `when: [vpn]`; **`owner`** is
`oidc_sub` (the hook reports Keycloak user ids, resolved to LLDAP usernames
through Keycloak's LDAP link, never an email) or `username` (LLDAP usernames,
exact lowercase). The hook gets
`{"version": 1, "trigger": "vpn", "instance": "<id>", "op": "devices", "ranges": [...]}`
on stdin and prints one JSON document (at most 4 MiB and 10 000 devices,
unknown keys refused):

```json
{"version": 1, "gateway": "100.64.0.1",
 "devices": [{"id": "12", "name": "laptop", "address": "100.64.0.7", "owner": "<sub or username>",
              "online": true, "last_seen": "2026-11-12T10:00:00Z", "expires": null}]}
```

`gateway` (required, inside the ranges) is the gateway node's tunnel address,
the DNS target, never a device. A refused document keeps the last good list
until it is stale (`max(3 × refresh, 3 min)`). Single devices are left out
(IPv6, outside the ranges, the gateway's address, expired, a shared address,
an owner who isn't a Portcullis person), each shown on the VPN tab.

**`dns.hook`** names a hook with exactly `when: [vpn]` that gets
`{"version": 1, "trigger": "vpn", "instance": "<id>", "op": "dns", "records": [{"name": "<fqdn>", "type": "A", "value": "<gateway>"}, ...]}`
(one record per Portcullis hostname served from this server) after a devices
run that changed `gateway` and after any hostname change. It exits 0 once
they are applied; its output is ignored.

**The ingress namespace.** `ingress.service` has no `network_mode`, isn't a
job or a `kind: companion` AI service, and has no Traefik router or
`traefik.*` label: the gateway is reached only over `portcullis-vpn`. The only
other service allowed in its network namespace (`network_mode:
service:<ingress.service>`) is core's forwarder image
`ghcr.io/porelli/portcullis-forwarder`, pinned by digest (for clients with a
real tunnel interface, which can't send PROXY v2 themselves; it needs
`cap_add: [NET_BIND_SERVICE]` for `:443`). Every service in the namespace
follows the same rules and publishes no `ports`. With a `vpn:` block no
service uses `pid: host`, and `network_mode: host` is allowed only outside
the ingress namespace on a service with no Traefik router or label.

**`PORTCULLIS_VPN_EDGE`.** The Hub sets it (`<wg ip>:<9001 + slot>`) on the
ingress service and every service sharing its namespace. Read it only as
`$$PORTCULLIS_VPN_EDGE` in a container shell: `${PORTCULLIS_VPN_*}` is
reserved (core's and the Hub's) and refused anywhere in a template.

```yaml
# manifest.yaml (excerpt, headscale)
vpn:
  label: Headscale tailnet
  ranges: ["100.64.0.0/10"]
  ingress: {service: gateway, proxy_protocol: v2}
  identity: {source: hook, hook: vpn-devices, owner: oidc_sub, refresh: 60s}
  dns: {hook: vpn-dns}
  control_routers: [headscale]
```

## mail

**NEW (mail provider), optional.** The template is a mail server that a full
administrator may wire as the server's **mail provider**
([Mail operations](../operations/mail.md#wiring-a-provider),
[contracts §3.5](integration-contracts.md#35-mail-providers-the-mail-block-new-mail-provider)).
Installing the template grants nothing: only the wired instance gets the
mail slot's powers (the public ports 25, 465, 587 and 993, the provider API
network, the mail certificate, the slot files, the well-known router). The
Marketplace shows such a template with a "Mail server" badge.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `label` | single line, 1–64 chars | Yes | Shown on Settings → Mail and the instance's Mail tab |
| `api_version` | integer, exactly `1` | Yes | The provider API v1 ([contracts §19.5](integration-contracts.md#195-the-provider-api-v1-hub-provider)) |
| `api` | [mailEndpoint](#mailendpoint) | Yes | The service and container port the Hub dials on `portcullis-mail-api` |
| `listeners` | `{service, smtp, submissions, submission, imaps}` | Yes | The four container ports (1024–65535), all on one service; the Hub publishes host ports 25, 465, 587 and 993 onto them |
| `wellknown` | [mailEndpoint](#mailendpoint) | Yes | MTA-STS, autoconfig and autodiscover: the Hub's `portcullis-mail-wellknown` router routes to it |
| `metrics` | [mailEndpoint](#mailendpoint) | Yes | The provider's metrics, scraped by core's Prometheus |
| `server_metrics` | `{service, port, path}` | No | The mail server's own metrics; `path` an absolute URL path |
| `tls` | list of services | Yes | Services that get the mail certificate, read-only; the listener and `api` services must be listed |
| `gated` | list of services | Yes | Services that get the gate files and must honour them: every service that serves mail or holds credentials; the listener and `api` services must be listed |
| `sessions` | `{restart: <service>}` | Yes | The service the Hub restarts after every removal and every revoked mail password |
| `export` | `{service, argv}` | No | The former-account export: a literal argv with exactly one `{former_id}` element, run by `./portcullis mail export` as an exec in `service` (stdout is the mbox) |

### mailEndpoint

`{service, port}`: a compose service of the template (not a job, not an AI
companion, no `network_mode`) and a container port, 1024–65535.

**The whole template is held to stricter rules** (the VPN gateway's, applied
to every service): no `ports:` and no manifest `ports`, no Traefik router or
`traefik.*` label, not privileged, `cap_drop: [ALL]` and at most
`NET_BIND_SERVICE` added, no devices, no `pid`, `ipc`, `volumes_from` or
host network, binds only of the template's own files and read-only, plain
volumes, only its own plain networks (no core network, no IPv6, fixed
addresses only inside its own declared subnet), literal image references, no
YAML anchors, no `person_secret` or `person_id` options, `instances:
single`, and `auth` `method: custom` with no routers and `group_access:
false`. The mailbox population is the Hub's `mail_users` group, never the
template's. A mail template never interpolates `${PORTCULLIS_MAIL_*}`: the
Hub's override sets the provider's environment, which its programs read at
run time ([contracts §19.4](integration-contracts.md#194-the-provider-environment-gate-and-obligations)).
A mail provider is primary-only.

```yaml
# manifest.yaml (excerpt, stalwart)
instances: single
mail:
  label: Stalwart
  api_version: 1
  api:       {service: adapter, port: 8080}
  listeners: {service: stalwart, smtp: 10025, submissions: 10465, submission: 10587, imaps: 10993}
  wellknown: {service: adapter, port: 8081}
  metrics:   {service: adapter, port: 9100}
  server_metrics: {service: stalwart, port: 9180, path: /metrics/prometheus}
  tls:       [stalwart, adapter, bootstrap]
  gated:     [stalwart, adapter, bootstrap]
  sessions:  {restart: stalwart}
  export:    {service: adapter, argv: ["mailctl", "export", "--former", "{former_id}"]}
```

The app page of such a template shows the block and the provider's own
notes ([Stalwart](../apps/stalwart.md)).

## mail_sender

**NEW (Firefox own accounts), optional.** The template sends outbound mail (sign-up codes, notifications). The Hub asks the mail provider ([contracts §19.14](integration-contracts.md#1914-app-mail-senders-new-firefox-own-accounts)) for a submission-only account and delivers five `PORTCULLIS_MAIL_SENDER_*` env variables.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `label` | single line, 1–64 chars, no `'` or `\` | Yes | The sender's display name, e.g. `Firefox accounts`. `FROM` is an RFC 5322 name-addr: `"Firefox accounts" <address>` |

The Hub delivers:

- `PORTCULLIS_MAIL_SENDER_HOST` (= `MAIL_HOSTNAME`)
- `PORTCULLIS_MAIL_SENDER_PORT` (`587`, STARTTLS: the normal submission listener; the sender follows LAN-only like everyone, and the provider limits it to 10 messages a minute and 60 an hour)
- `PORTCULLIS_MAIL_SENDER_USER` (= the sender's address, `portcullis-app-<instance>@<primary_domain>`)
- `PORTCULLIS_MAIL_SENDER_PASSWORD` (the credential's password, also written to the 0600 `.env`; never logged or audited)
- `PORTCULLIS_MAIL_SENDER_FROM` (an RFC 5322 name-addr of the label and the address, the label quoted as needed)

All five are **empty while no provider is wired or mail is off**. The doctor kind `mail_sender_unwired` (Warning) names the instance; it fires even while mail is off, and never on Kubernetes (mail can't be wired there).

```yaml
# manifest.yaml
mail_sender:
  label: Firefox accounts
```

## config_files

Files the Hub copies from the template directory into the core checkout when
the app is enabled.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `src` | relative path, no `..` segment, no whitespace | Yes | Path relative to the template directory. Must exist (`validate.py`) |
| `dest` | non-empty, no `..` segment | Yes | Destination relative to the core checkout. Must stay inside it and not at its top level |

The Hub already copies the whole template directory to
`<core>/templates/<app-id>/` before every `compose up`. Mounting
`./templates/<app-id>/<file>` is usually all you need, and every built-in
template uses `config_files: []`.

## urls

Links shown in the Hub.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `label` | single line, non-empty | Yes | Link text |
| `url` | `^https?://\S+$` | Yes | URL, with `{{DOMAIN}}` and `{{HOST_<ROUTER>}}` replaced. A `multi` template uses `{{HOST_<ROUTER>}}` for its own hosts |

```yaml
urls:
  - label: Vault
    url: "https://passwords.{{DOMAIN}}"
```

## tests.signin

How CI signs real users in to the app (`tests/e2e/app_signin.py` in the
templates repo, run by `test-apps.yml` after the app's shell test). The Hub
ignores `tests`. The test creates `e2eadmin` (access + admin group),
`e2emember` (access group) and `e2eoutsider` (no group), registers the
template's Keycloak clients and writes the group-gate policy as the Hub would,
and signs
each in through a setup link with a virtual security key. It passes when the
member is signed in (and not admin), the admin has admin rights and the
outsider is refused; a visible password field fails it unless `password`
explains it. CI runs **without the Hub**: the clients are plain Keycloak
clients, so the Hub's Keycloak access role
([`keycloak_access_role`](#auth)) is not applied there.

| Field | Type | Description |
|-------|------|-------------|
| `skip` | string | Why the app can't be signed into in CI. Only for `public`, `custom` and `mtls` apps; then nothing else is set |
| `path` | `^/` | Required otherwise. Page opened on the host; the setup link lands there |
| `host` | `{{HOST_<ROUTER>}}` | Host to sign in on (default: the host of the first `urls` entry) |
| `login` | list of Playwright selectors | The app's own SSO buttons, clicked when visible |
| `fill` | list of `{selector, value}` | Inputs filled before clicking |
| `signed_in` | check | Required otherwise. How to recognise the signed-in user |
| `admin` | check | Required when `auth.group_admin` is true. How to recognise admin rights |
| `password` | string | Why a password field on the app's pages is expected (a documented own login or break-glass) |
| `setup` | list of `{service, command, save_env, user}` or `{restart: true}` | Post-start steps an admin would do: run `command` in `service` (as `user`); with `save_env`, save the last output line as that env/setting and restart the app; `restart: true` restarts the app (a documented restart after the first start) |
| `expected_fail` | `{member, admin, outsider}: {reason, match, not_match}` | Known failures: reported, not fatal, only if the failure matches `match` and not `not_match` (regexes, case-insensitive), searched in that check's own evidence only: its detail, the pages its flow saw, and the app's container logs / `log_files` since its flow started. A flow the test broke (password field, Keycloak/enroll or browser error, never on the app) or an exception always fails; a marked check that passes fails the run. A `native-oidc` app that can't restrict sign-in by group itself (`group_access: false`, or `keycloak_access_role: true`) and lets outsiders in marks `outsider`: with the Hub its access role refuses them at Keycloak, but CI has no Hub and doesn't apply the role. `forward-auth` / `header-auth` apps never may. Never widen an app's access (e.g. auto-provisioning) to make a check pass: mark it |
| `refused_users` | list of usernames | Extra users in `access_group` and `admin_group` that must be refused with HTTP 403 (names the app reserves, e.g. CloudBeaver's `cbadmin-*`) |
| `log_files` | list of `{service, path}` | Files inside the app's containers, searched by `expected_fail.match` and kept as artifacts |
| `pause_between_users` | seconds | Wait between the users' sign-ins, for apps whose per-client rate limits CI's single client address would trip (Actual: 500 requests a minute) |
| `max_clicks` | integer | How often each `login` selector may be clicked per user (default 5; lower for apps that rate-limit logins, e.g. Actual) |
| `boot_timeout`, `timeout`, `refused_after` | seconds | Container readiness (600), per-user sign-in (240), how long the outsider is watched once on the app (45) |

A **check** is one of:

| Form | Passes when |
|------|-------------|
| `text: "{username}"` (+ `url: /path`) | the visible text contains it (case-insensitive) |
| `html: "{username}"` | the page source contains it |
| `json: {url, field, equals, contains, headers}` | `GET url` with the session's cookies answers JSON whose dotted `field` equals `equals` (default `{username}`) or is a list containing `contains` |
| `js: "<expression>"` (+ `equals`, `url`) | the expression, evaluated in the app's page (after opening `url`, if set; may return a promise), equals `equals` (default `{username}`) |
| `reach: /path` (+ `text`) | the path answers 2xx on the app host (and shows `text`) |

Plus `wait` (seconds to poll, default 10), `url_contains` and `absent` (text
that must not be on the page: the app's own denial, e.g. DokuWiki's
"Permission Denied" for a session without rights). Strings may use
`{username}`, `{email}`, `{access_group}` and `{admin_group}`.

**NEW (Firefox own accounts): an admin UI on a host of its own.** The `admin`
check may also set:

- `host` (`{{HOST_<ROUTER>}}`): run the admin check, and the member's "not
  admin" check, on that host router instead of `tests.signin.host`. The
  outsider must also be refused there with group-gate's own 403
  (`outsider_admin_host`).
- `refused`: the text the member's refusal on that host must show (who
  refuses, e.g. the app's own gate), so the member's check can't pass on
  some other refusal.

Both are allowed on `admin` only (validate.py `check_signin_test`). An app
whose stack needs something before it starts in CI (firefox-sync-fxa's test
SMTP server) ships `tests/e2e/prep/<app>.sh` in the templates repo
(CONTRIBUTING.md "Sign-in test").

```yaml
tests:
  signin:
    host: "{{HOST_FIREFOX_SYNC_FXA_ACCOUNTS}}"
    path: /settings
    signed_in: {html: "Mozilla accounts", wait: 60}
    admin:
      host: "{{HOST_FIREFOX_SYNC_FXA_ADMIN}}"
      reach: /auth/login
      text: "Access managed elsewhere"
      refused: "fxa-gate: the admin UI is for the instance's admin group only"
      wait: 60
```

```yaml
tests:
  signin:
    path: /
    signed_in:
      json: {url: /api/user, field: login}     # Grafana (group_admin: false: no admin check)
```

With admin rights mapped from `admin_group` (DokuWiki):

```yaml
tests:
  signin:
    path: /doku.php?do=login
    login: ["a:has-text('Portcullis')"]
    signed_in: {text: "{username}", absent: "Permission Denied"}
    admin: {reach: /doku.php?do=admin, text: "Access Control List"}
```

A known failure (Immich: native OIDC with no group restriction of its own;
with the Hub its Keycloak access role keeps outsiders out, but CI runs without
the Hub, so every test user gets in there):

```yaml
tests:
  signin:
    path: /auth/login
    signed_in:
      json: {url: /api/users/me, field: storageLabel}
    expected_fail:
      outsider:
        reason: "Immich has no OIDC group restriction of its own: only the Hub's Keycloak access role (keycloak_access_role) keeps outsiders out, and CI runs without the Hub (app_signin.py registers plain clients)"
        match: "e2eoutsider signed in"
```

## jobs

**NEW (apps).** Compose services that run once and exit (a setup or
migration container). The Hub counts a job's container as done when it
exited 0 and as failed when it exited non-zero, whatever its `restart:`
policy, so a finished job never makes the app "not all running"
([contracts §11.9](integration-contracts.md#119-labels-groups-setup-choices-env-overrides-and-jobs-new-apps)). A service another service waits for with
`depends_on: {<job>: {condition: service_completed_successfully}}` is a
job without being listed; list the others here.

```yaml
jobs: [migrate]
```

Each entry is a service of `compose.yml`, listed once. No job — listed
or found through `depends_on` — may have a Traefik router (a job serves
nothing).

## databases

**NEW (database upgrades).** Every database server the template bundles,
so the Hub can upgrade its data when a template version moves it to a new
major ([contracts §13.19](integration-contracts.md#1319-databases-and-major-upgrades-new-database-upgrades);
admins: [Upgrading a database](../operations/database-upgrades.md)). The
templates' lint requires an entry for every PostgreSQL, MariaDB, MySQL,
MongoDB or Elasticsearch server with a data volume.

```yaml
databases:
  - service: vikunja-db
    engine: postgres
    major: 18
    volume: vikunja-db-data
    data_path: /var/lib/postgresql
    runs_with: [17, 18]
    upgrade_from: [17]
    clients: [vikunja-perms]
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `service` | service | Yes | The database server's compose service: the official `postgres`, `mariadb` or `mysql` image |
| `engine` | `postgres`, `mariadb`, `mysql`, `mongo`, `elasticsearch` | Yes | The official image of the engine |
| `major` | integer, or a quoted release series | Yes | The major this version runs: the image tag's (`18.7-alpine` → 18; MariaDB and MySQL their release series, quoted: `"11.8"` for `11.8.10`, `"8.4"` for `8.4.13.1`) |
| `volume` | volume key | Yes | Its data volume |
| `data_path` | path | Yes | The volume's mount target: `/var/lib/postgresql` for 18 and later, `/var/lib/postgresql/data` before (the official images' layouts; PGDATA, if set, must be the default); MariaDB and MySQL `/var/lib/mysql` |
| `runs_with` | list of majors | No (default `[major]`) | Majors the app of this version works with. An older one listed here lets an instance keep running on its old server, pinned, until it is upgraded |
| `upgrade_from` | list of majors | No | Majors this version can upgrade from. PostgreSQL: each a hop the helper images carry (today 16 → 18 and 17 → 18). MariaDB: the previous series, or the previous LTS (11.8 → 12.3); MySQL: the previous LTS (8.4 → 9.7) or an innovation release. A longer path lists every series on the way (`["11.4", "11.8"]` for 12.3) |
| `method` | `pg_upgrade`, `server_upgrade`, `fcv_stepwise`, `rebuild` | No | The engine's only method, the default: PostgreSQL `pg_upgrade`, MariaDB and MySQL `server_upgrade` (the new server's own upgrade), MongoDB `fcv_stepwise` (one major at a time), Elasticsearch `rebuild` (the volume must be in `derived_volumes`: it is emptied and the app rebuilds it) |
| `clients` | list of services | No | Services on the same image (one-shot tools): they move with the server |
| `database_only_backup` | boolean | No | The upgrade may offer a backup of the database volumes only (big apps) |
| `verify` | list of `{hook}` | No | Hooks with `when: [db_upgraded]` that check the app after an upgrade |

**Accepting a Dependabot major.** A PR that moves a declared database's
image to a new major fails the `db-major-guard` lint until it also:

1. sets `major` to the new one;
2. lists the old major in `upgrade_from` (leaving it out makes the new
   version refuse old data: then the source sync keeps the previous
   version for instances that have it — the guard warns);
3. keeps `runs_with` honest: list the old major only if the app of this
   version really works with it (the upgrade test checks it);
4. moves the mount to the new major's `data_path` (PostgreSQL 18:
   `/var/lib/postgresql`, PGDATA `/var/lib/postgresql/18/docker`).

For MariaDB and MySQL the release series is the major: the guard treats
any new series as a new major (Dependabot calls 12.0 → 12.1 a minor; it
is a new series all the same). `MARIADB_AUTO_UPGRADE` may stay on: the Hub
never starts a new series on old data (it pins the old server, or keeps
the previous template version, until the upgrade), so the image's own
upgrade only ever runs for a patch release of the same series.

The template's database upgrade test (`tests/dbupgrade.sh <template>`,
run by Test Apps for such PRs) starts the old version, upgrades its data
with the pinned helper exactly as the Hub does, and runs the app's own
test on the upgraded data. Images with extensions the official image
lacks (Immich's VectorChord) can't use `pg_upgrade` and get no entry yet.
New PostgreSQL 18 installs turn data checksums on by default; upgraded
data keeps what it had.

## updates

**NEW (app updates).** Optional. An instance keeps running the template
version it was installed or last updated with; this block tells the Hub
how to judge an update of the template
([contracts §11.12, §13.21](integration-contracts.md#1321-updates-block-new-app-updates)).

```yaml
updates:
  major: 2
  security:
    - service: vikunja
      fixed_in: "2.8.1"
      advisories: [GHSA-xxxx-xxxx-xxxx, CVE-2026-12345]
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `major` | integer 1–1000 | No (default 1) | The template's own major: raise it for a breaking change of the template itself (settings, data, routes). An update that raises it is a major update, applied automatically only to instances in mode "majors too" |
| `security` | list (at most 50) | No | Updates that fix advisories: an update that moves `service`'s image tag from below `fixed_in` to it or later is flagged as a security update; held longer than the Hub's security delay, the doctor warns |
| `security[].service` | string | Yes | A compose service whose image tag is a version |
| `security[].fixed_in` | string | Yes | A version (numbers and dots, like `2.8.1`) |
| `security[].advisories` | list of 1–20 ids | Yes | `GHSA-xxxx-xxxx-xxxx` or `CVE-YYYY-NNNN` |

Entries name a version, not a digest, so later Dependabot bumps keep them
true. Add the entry to a Dependabot security PR before it merges (or right
after): Dependabot's commit carries no advisory the Hub could read.

## derived_volumes

**NEW (full-text search).** Compose volumes whose contents the app
rebuilds by itself, such as a search index derived from the app's files
and database. The Hub's backups never copy them (no `volumes/<key>.tar`
in the archive, every reason: manual, delete, restore, move, scheduled,
core), and a restore leaves them empty, so the app must notice and
rebuild ([contracts §11.5](integration-contracts.md#115-backups),
[§11.6](integration-contracts.md#116-restore)). Use it only for data that
is safe to lose: everything else belongs in an archive.

```yaml
derived_volumes: [nextcloud-search-data]
```

Each entry is a key of `compose.yml`'s top-level `volumes:`, listed once
(`derived_volumes: <v> is not a volume of compose.yml` /
`derived_volumes: <v> is listed twice`; the Hub and `tests/validate.py`
refuse the same).

## placement

**NEW (multiple servers).** Whether an instance of the template may run on a
[worker server](../operations/servers.md): `any` (the default) or
`primary_only`.

```yaml
placement: primary_only
```

The Hub (and the validator's `placement_reasons()`, on the same shared
vectors) already makes a template primary-only when it mounts a core
volume, has a Traefik TCP/UDP router, a `person_secret` option, an `ai.mcp`
or `ai.chat` block, a `vpn:` block, `host-gateway`, a host device, a
capability beyond the Kubernetes baseline, a non-HTTP backend scheme, or an
absolute bind outside the server's folder roots
([contracts §3](integration-contracts.md#3-template-layout)). Set
`primary_only` for what detection misses, above all an app that needs a
cookie for a parent or sibling host: on a worker the relay makes every
`Set-Cookie` host-only and removes Portcullis' cookies
([the cookie rule](../operations/servers.md#the-cookie-rule)).

`python3 tests/validate.py --placement` prints each template as
`worker-placeable` or `primary-only: <reasons>`.

## instances

**NEW (contract v2).** `instances: multi` lets the Hub run several fully
separate instances of the template, each with its own project, volumes,
settings, secrets, Keycloak clients, groups and hostnames
([Integration Contracts §3.1](integration-contracts.md#31-template-contract-v2-instances-and-hostname-variables-new-contract-v2)
and [§11](integration-contracts.md#11-app-instances-hub-new-instances)).
`single` (the default) means only the default instance, whose id is the
template id. Keep a template `single` only when it needs host-level uniqueness
(e.g. fixed host devices), and say why in `auth.notes`. Host ports are no
reason: they are per-instance settings.

```yaml
instances: multi
```

**Hostname variables.** Each hostname the template serves has one *host
router* (a rule with `Host()` alone; path-scoped routers on the same host reuse
its variable). The Hub sets `PORTCULLIS_HOST_<ROUTER>` to the instance's full
hostname for it; `<ROUTER>` is the template's original router name
upper-cased, with `-` and `.` turned into `_`. The default subdomain `<sub>` is
one DNS label (`^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$`), and a template uses one
rule form for all its routers. Router rules use it with the default subdomain:

```yaml
traefik.http.routers.grafana.rule: Host(`${PORTCULLIS_HOST_GRAFANA:-grafana.portcullis.local}`)
traefik.http.routers.vaultwarden-admin.rule: Host(`${PORTCULLIS_HOST_VAULTWARDEN:-passwords.portcullis.local}`) && PathPrefix(`/admin`)
```

**Instance variables** the Hub sets for every instance (never declare them in
`env`, `settings` or `ports`; always use the default form with the default
instance's value):

| Variable | Value |
|----------|-------|
| `PORTCULLIS_INSTANCE` | Instance id (the template id for the default instance) |
| `PORTCULLIS_HOST_<ROUTER>` | Full hostname for host router `<router>` |
| `PORTCULLIS_OIDC_CLIENT_ID` | Keycloak client id of the first `keycloak_clients` entry |
| `PORTCULLIS_OIDC_CLIENT_ID_<KEY>` | Keycloak client id of each entry; `<KEY>` = its `client_id` upper-cased, `-`/`.` → `_` (two entries mapping to the same `<KEY>` are an error) |
| `PORTCULLIS_ACCESS_GROUP` | The instance's access group (`access_group` for the default instance, else `users_<id>`) |
| `PORTCULLIS_ADMIN_GROUP` | The instance's admin group (`admin_group` for the default instance, else `admin_<id>`) |

A `multi` template has no `${PORTCULLIS_DOMAIN}` in router rules (it may still
use it for core hosts such as `auth.${PORTCULLIS_DOMAIN:-portcullis.local}`),
no volume `name:` (the Hub sets `portcullis_<key>` for the default instance and
`portcullis_<instance-id>-<key>` for the others), and no hard-coded Keycloak
client id or group name in `compose.yml`. Routers that may serve
extra-domain hostnames list `portcullis-auth@docker` on the router itself,
never inside a chain middleware (the Hub swaps it for the extra-domain sign-in
there, and refuses extra-domain hostnames for a router whose own chain reaches
it).

### hosts.immutable

Host routers whose hostname is fixed once the instance exists, for apps that
bind their data to their own hostname (Synapse's `server_name` is part of
every user and room id):

```yaml
hosts:
  immutable: [matrix]   # host router names
```

The admin chooses the hostname when creating the instance; the Hub refuses
every later change (`409`), the default instance's too, and moving it means a
new instance. The default instance's immutable hosts start as
`<sub>.<main domain>` and are pinned on its first enable: a later main-domain
change never moves them (the instance shows as error until the old domain is
added as an extra domain). A restore into a new id keeps the archive's
hostname for such routers
([contract §11.3, §11.6](integration-contracts.md#11-app-instances-hub-new-instances)).
`tests/validate.py` requires the list where it knows the app needs it
(`IMMUTABLE_HOSTS`: matrix; firefox-sync-fxa's Sync, API and accounts hosts, which the
tokenserver's stored users and every Firefox's setup depend on).

### hosts.reasons

**NEW (Firefox own accounts).** A per-host reason for open routers, shown on the bypass badge:

```yaml
hosts:
  reasons:
    firefox-sync-fxa-api: "Firefox calls the accounts API in the background, without cookies; the sign-up list decides who may create an account."
```

Each key is one of the template's host routers; each value is one line, ≤ 200 runes. For an `open_router` bypass badge on that host ([contracts §5](integration-contracts.md#5-hub-traefik)), `Note` = the reason. It falls back to the first paragraph of `auth.notes`.

## Validation

Run the validator from the templates repo:

```bash
python3 -m venv .venv && .venv/bin/pip install -r tests/requirements.txt
.venv/bin/python tests/validate.py            # all templates
.venv/bin/python tests/validate.py my-app     # one template (cross-template checks still run)
.venv/bin/python tests/validate.py --strict   # warnings fail too
```

It prints one line per problem with a hint. Exit codes: `0` OK, `1` rule
violations, `2` usage or setup error. Besides the schema, it checks:

**Layout**

- the directory name is a valid app ID (`^[a-z0-9][a-z0-9_-]{0,63}$`)
- the files are named exactly `manifest.yaml` and `compose.yml`
- `tests/apps/<app-id>.sh` exists
- the directory is listed in `.github/dependabot.yml`
- `.core-ref` holds exactly one ref

**Manifest**

- no variable is written twice across `env`, `ports` and the settings' env deliveries, and none shadows a core variable
- `links` (see [links](#links))
- every `secret_env` is an `env` entry with `generate: random`
- port `bind` values are IPs and `range` values are valid
- `config_files` sources exist
- `auth.native_login` only with `method: custom` and `sso: false`, and a `custom` app with `group_access: true` declares it
- `auth.notes` (parsed as CommonMark with markdown-it-py) has no raw HTML (`html_block` / `html_inline`), no image and no link the Hub turns into text (not http/https with a host and no userinfo, nor mailto); it is at most 16 KiB, nests at most 16 deep and has no hidden character; see [auth.notes](#authnotes)

**Networks and volumes**

- Traefik-routed services use `networks: [default, portcullis-proxy]`, and internal services stay off `portcullis-proxy`
- `portcullis-proxy` is declared `external: true`, and no other networks are used
- volumes of `single` templates declare `name: portcullis_<volume>`, unique across templates and never external; volumes of `multi` templates declare no `name:` (**NEW**, contract v2)

**Variables**

- core variables use their default form, e.g. `${PORTCULLIS_TRAEFIK_IP:-172.31.250.2}`
- instance variables (`PORTCULLIS_INSTANCE`, `PORTCULLIS_HOST_*`, `PORTCULLIS_OIDC_CLIENT_ID*`, `PORTCULLIS_ACCESS_GROUP`, `PORTCULLIS_ADMIN_GROUP`) use their default form with the default instance's value, the same default at every use, and are never declared in the manifest (**NEW**, contract v2)
- every other variable is declared in the manifest
- required `${VAR:?}` variables are `generate: random` env entries

**Services**

- no `ports:`, `build:`, `container_name:` or `env_file:`
- every image is pinned `tag@sha256:digest`, and floating tags (`latest`, `16-alpine`, ...) are rejected

**Bind mounts**

- only `./templates/<app-id>/<file>` (the file must exist) and `./certs/ca-bundle.crt:<path>:ro`
- never `./scripts/` or another template's files

**Routers**

- every router has a rule of the form `` Host(`${PORTCULLIS_HOST_<ROUTER>:-<sub>.portcullis.local}`) `` (**NEW**, contract v2), optionally `&& <path matchers>`, where `<ROUTER>` is the host router of that hostname; `single` templates may still use `` Host(`<sub>.${PORTCULLIS_DOMAIN:-portcullis.local}`) ``. No core subdomain
- each hostname has exactly one host router, no two host routers map to the same variable, and the template doesn't mix the two rule forms
- no router, service or middleware name contains `_` (**NEW**, contract v2)
- `entrypoints: websecure`, and `tls.options` one of `default`, `public@file`, `protected@file` (`mtls` apps need `protected@file`)
- `security-headers@file` is in the middlewares
- `portcullis-auth@docker` and `portcullis-groups@docker` always appear together, in that order
- forward-auth and header-auth routers use them; native-OIDC host-wide routers don't
- `public`, `custom` and `mtls` routers use neither (for `custom` apps the Hub adds them, see [auth.native_login](#authnative_login))
- each `admin_paths` entry is served by a gated router

**Public exceptions** (`auth.public_access`)

- only for `forward-auth`, `header-auth` and `native-oidc`; header-auth apps list `identity_headers`, and every identity-like `X-…`/`Remote-…` header in `compose.yml` must be among them
- the prefix, broad, never-public, overlap, matcher and `token_pattern` rules of [auth.public_access](#authpublic_access)
- `exact` paths have a `justification` and no `{token}`; supporting prefixes don't name a file
- no router or middleware named `portcullis-public-*`

**Header trust**

- header-auth apps restrict identity headers to Traefik's IP
- nothing trusts `**`, `0.0.0.0/0`, `::/0` or the proxy subnet

**Instances** (**NEW**, contract v2; `instances: multi`)

- no `${PORTCULLIS_DOMAIN}` in any router rule
- every env value, `hostname:` or label that names one of the template's own hosts uses its `PORTCULLIS_HOST_<ROUTER>` variable (no `https://<sub>.${PORTCULLIS_DOMAIN…}` for its own subdomains)
- `urls` and redirect URIs name the template's own hosts only as `{{HOST_<ROUTER>}}`
- no hard-coded Keycloak client id or group name in `compose.yml` (use `PORTCULLIS_OIDC_CLIENT_ID*`, `PORTCULLIS_ACCESS_GROUP`, `PORTCULLIS_ADMIN_GROUP`)
- no router, service or middleware name starting with `portcullis-`, and no own paths under `/oauth2/`
- bind mounts of support files are read-only (`:ro`)

**AI support** (`check_ai`, the Hub's `ValidateAI` rule for rule; **NEW**)

- an `ai:` block with exactly one of `mcp` and `unsupported` (non-empty, ≤ 200 characters); `alternative` and `chat` only with `unsupported`, `on_change` only with `mcp`
- the alias `portcullis-mcp-<id>--<companion>` is one DNS label: `15 + len(<id>) + 2 + len(<companion>) ≤ 63`, checked with the template id (the default instance; the Hub also checks it for every other instance at create and at AI switch-on)
- companions: the field rules of [ai](#ai); `source` set; `service` in `compose.yml` with a name matching `^[a-z0-9]+(-[a-z0-9]+)*$`; a `companion` service without Traefik labels, off `portcullis-proxy`, without `network_mode` / `container_name` / `hostname`, used by one companion; `router` a host router; `public_path` rules; `builtin` with `upstream: official`; `app_oauth` only `builtin`, with `revoke` and `modes: [read_write]`; `app_token` with `mint` and `revoke`; `identity_headers` with a `caller_secret` whose `env` is a `generate: random` entry; `default_mode` in `modes`
- every hook the block names exists with exactly `when: [ai]`; no `ai` hook the block doesn't name; `ai` never next to another trigger
- no `ai.mcp` with `auth.admin_paths`, `auth.method` `public` or `mtls`, or without an HTTP router
- `ai_client` only in an `ai.chat` template, which has exactly one
- the prefix `portcullis-mcp-` nowhere in `compose.yml` (any key or value, case-insensitive: router, service or middleware names, compose services, `container_name`, `hostname`, network aliases included); no `keycloak_clients[].client_id` starting `portcullis-ai-`; `mcp` isn't a default subdomain; the core names `mcp-gate` (service), `mcp_gate_data` (volume) and the Traefik names `mcp`, `hub-mcp`, `people-mcp`, `mcp-gate` are reserved
- a `companion` service publishes no host `ports`; no service uses `network_mode: service:<a companion service>`; an `identity_headers` companion has its trust network (above)
- `PORTCULLIS_AI_*` and `PORTCULLIS_MCP_GATE_IP` never declared; `PORTCULLIS_AI_ENABLED` / `PORTCULLIS_AI_READONLY_<NAME>` only as `${…:-false}` / `${…:-true}`, `PORTCULLIS_MCP_GATE_IP` only as `${PORTCULLIS_MCP_GATE_IP:-172.31.250.3}`; `PORTCULLIS_AI_PROVIDER_*` never referenced, and no service sets one (an `environment` key or list item, any case); no `environment` variable name built by interpolation; no `PORTCULLIS_AI_` in a `${…}` default or alternate value; `ai-providers` not a `files[]` name
- an `ai_client` entry has `secret_env`; `ai.chat.file.mount` doesn't collide with a `files[]` mount on that service; AI hooks don't run on a `kind: companion` service
- companion images pinned `tag@sha256:digest` like every image

**VPN** (`check_vpn`, the Hub's `ValidateVPN` rule for rule, with the same
refusal texts in the same order through the shared vectors
`tests/vpn_vectors.json`; **NEW**)

- the field rules of [vpn](#vpn): `vpn.label: a single line of 1–64 characters`, `vpn.ranges: 1–8 IPv4 prefixes`, `vpn.ranges[<i>]: <v> is not an IPv4 prefix between /8 and /30`, `vpn.ranges: <a> overlaps <b>`, `vpn.ranges[<i>]: {{setting:<k>}} must name a cidr setting`, `vpn.ingress.proxy_protocol: only v2`, `vpn.identity.source: hook or static`, `vpn.identity.owner: oidc_sub or username`, `vpn.identity: source static takes no hook or owner`, `vpn.identity.refresh: between 15s and 10m`, `vpn.dns: exactly one of hook and manual: true`
- the ingress service and its namespace: `vpn.ingress.service: <s> is not a service of compose.yml`, `… has network_mode`, `… is a job`, `… is an AI companion`, `… has a Traefik router`, `… publishes ports`, `… shares <s>'s network namespace: only the pinned ghcr.io/porelli/portcullis-forwarder image may`; `vpn: service <n> uses network_mode: host`, `vpn: service <n> uses pid: host`
- hooks: `vpn.identity.hook` / `vpn.dns.hook: <h> is not a hook with exactly when: [vpn]`, `hooks[<n>]: when: [vpn] needs a vpn: block that names it`, `hooks[<n>]: vpn can't be combined with other triggers`
- `vpn.control_routers: <r> is not a host router of the template`, `vpn.control_routers: <r> serves an admin UI`
- every template router, with or without a `vpn:` block: `router <r>: entrypoints must be 'websecure'` (the Hub adds `vpnsecure` per instance)
- reserved: `${PORTCULLIS_VPN_*}` anywhere (`$$PORTCULLIS_VPN_EDGE` in a shell is fine) and as a `settings`/`env` key; the prefix `portcullis-vpn` anywhere in `compose.yml`; the core names `wg` (service), `wg_data` and `vpn_doc` (volumes), `portcullis-vpn`, `portcullis-vpn-edge`, `portcullis-metrics-wg` and `wg-egress` (networks). `strip-client-forwarded@file` may be listed in a router's middlewares (core runs it first anyway)

**Mail** (`check_mail`, the Hub's `ValidateMail` rule for rule, with the same
refusal texts in the same order through the shared vectors
`tests/mail_vectors.json`; **NEW**)

- the field rules of [mail](#mail) and the stricter rules for every service, with the exact refusal list of [contracts §3.5](integration-contracts.md#35-mail-providers-the-mail-block-new-mail-provider) (for example `mail.listeners: exactly smtp, submissions, submission and imaps, on one service`, `mail.gated: <s> serves mail and must be listed`, `mail: <s> adds <cap>: a mail provider may add only NET_BIND_SERVICE`, `mail: network <n> is one of core's networks: a mail template declares only its own`)
- reserved: the core names `mail_slot`, `mail_provider_slot`, `portcullis-mail-api`, `mail-api`, `mail-provider-metrics` and `mail-provider-server-metrics`; no template may mount `portcullis_mail_tls` or `portcullis_mail_provider_slot`

**Cross-template**

- no default subdomain or volume name is used by two templates

### Settings, files, hooks and reload

`check_settings` in `tests/validate.py` refuses what the Hub refuses when it
discovers the template, with the same messages (`setting <key>: …`). A
green Lint means the Hub lists the template. Besides the field rules above:

- **Options:** keys unique; `section` listed in `sections`; `label`,
  `description`, `scope` and `applies` valid; the type known (contract v2
  types and the reserved `folder` type refused); only the constraints the type takes;
  `default`, bounds, `step` and `group_values` valid values of the option.
- **Scope fields:** `privileged`, `self_visible`, `resolve`,
  `resolve_choices` and `group_values` only with `scope: person`, which needs
  a `default`; `admin_override` only with `person_entered`; no `default` for
  `group`; `unique` only for lists and person-entered `string` / `int`;
  `generate` only for secrets; `writes_as` only for paths; paths instance
  only.
- **Privileged:** `enum` or `bool` only, the default its lowest value, no
  `{{ACCESS_GROUP}}` preset.
- **`resolve`** fits the type; `group_values` keys are only
  `{{ACCESS_GROUP}}` / `{{ADMIN_GROUP}}` and the manifest declares that group.
- **`requires`:** instance options only, naming existing instance options,
  not itself.
- **Deliveries:** each one exactly one kind; at least one for every scope
  but instance; a per-person delivery for `person`; no per-person env;
  group env with `render.format: json`; `applies: live` with a hook (or a
  file with `on_membership_change: hook`); `applies: reload` and
  `on_membership_change: reload` with `reload`.
- **Env:** the name rules of [Deliveries](#deliveries); compose interpolates
  it and doesn't hard-code it; indexed env only for instance lists with
  `max_items` (≤ 64), covering every index compose references.
- **Claims:** `native-oidc`, a declared client, a name that isn't reserved,
  a `json_type` that fits the render, one option per claim and client.
- **Headers:** the name form, gated routers, every router to the backend's
  network namespace behind forward-auth, no identity-less method, no
  Traefik-labelled `network_mode: host` service, one option per header.
- **Files:** declared, `field` only for per-person scopes, one option per
  field; names unique, services in `compose.yml`, mounts absolute and clean,
  not colliding with another file or a path target on the same service.
- **Hooks:** names unique, services in `compose.yml`, a non-empty argv
  without control characters, valid `when`, `timeout` ≤ 10m.
- **Reload:** `{service, signal}` or `{hook}`, not both; the service or hook
  declared; signal `HUP`, `USR1` or `USR2`.
- **Person-entered:** the rules of [Person-entered options](#person-entered-options).
- **Render:** units, `integer`, `unlimited` (required with
  `allow_unlimited`), `true` / `false`, `join` and `format` fit the type;
  `yaml` / `csv` only on file and hook deliveries (never for a
  `person_entered` scalar); on an env delivery `true`, `false`,
  `unlimited` and `join` without `'` or `\`; a numeric `unlimited` no size
  within `min` / `max` renders as.
- **Values:** the `default` and every `group_values` value render through
  every delivery (the implicit `UPPER(key)` env included), and an env value
  holds no `'`, `\` or line break (JSON text: no `\"` escapes either).
- **Secrets:** `scope: instance` only; `generate.length` within `min_len` /
  `max_len`.
- **Shared folders, checks and gids:** the rules and every refusal are
  listed in
  [contracts §13.15](integration-contracts.md#1315-shared-folders-checks-and-lan-only-ports).
  In short: `folder` only on instance `path` options and never with `mode`,
  `needs` or `writes_as`; `runs_as` matches the service's compose `user:`;
  gids 60000–60999 (the folder groups) are refused wherever a gid comes
  from; on **every** service, the compose `user:` uid is a whole number, a
  user name or one reference, its gid a whole number or one reference, and
  each `group_add` entry a whole number, a group name or one reference,
  where a reference is exactly `$NAME`, `${NAME}`, `${NAME:-n}` or
  `${NAME-n}` naming an instance `int` option (no mixed text, nesting or
  `+` forms); YAML `!!binary` is refused anywhere.

- **Setup options and jobs** (**NEW (apps)**): the rules of
  [Setup options](#setup-options-setup-fixed_after_start-profiles) and
  [jobs](#jobs), with the Hub's messages (`setting <key>: …`,
  `jobs: <service> …`, `service <s>: …`).

- **File sharing** ([Per-person credentials and ids](#per-person-credentials-and-ids-person_secret-person_id)):
  `person_secret` / `person_id` only on a router-less `custom` template with
  `group_access: true` and `access_group`; their fields as listed (wrong
  `hash`, `length` < 24 or not a multiple of 4, a list or non-file
  `delivery`, a missing or colliding `mount`, `revoke_on_leave` not `true`,
  `on_restore` not `void`, no hook on `mount.service` with
  `credential_change`, any scope field, an unknown `pool`,
  `self_visible` not `false` on `person_id`, a bad `username.pattern`, an
  `info` placeholder naming an unknown or ineligible option or port are
  refused); `uid_from` / `gid_from` name a `person_id` option, `gid_from`
  needs `uid_from` and `joins_group: template`; `requires_any` names
  existing instance options, not itself; `format: tsv` files get no secret
  (record secret fields included); `expand_members` only on file deliveries of `group` /
  `groups` options; `credential_change` is a valid `when`; the volume key
  `portcullis-hub-secrets` is refused (as a key, a volume source and in
  `volumes_from`); `${PORTCULLIS_LOCAL_NETWORKS}` only in exactly that form;
  `${PORTCULLIS_FOLDER_GID_<KEY>}` only in exactly that form, in
  `environment:` of the service a folder option `<KEY>` targets.

The validator also warns when a service reads a secrets file but runs
neither as root nor as `user: "10001"`.

---

## Complete example

A native-OIDC app with path settings, generated secrets and a Keycloak client:

```yaml
# yaml-language-server: $schema=../schema/manifest.schema.json
name: Jellyfin
description: Free and open-source media server -- movies, TV, music, live TV
icon: "\U0001F4FA"
category: media
tags: [media, movies, tv, music, streaming, opensource]
links:
  website: https://jellyfin.org/
  source: https://github.com/jellyfin/jellyfin

auth:
  method: native-oidc
  sso: true
  group_access: true
  group_admin: true
  access_group: users_jellyfin
  admin_group: admin_jellyfin
  notes: >
    SSO-Auth plugin with group enforcement. Users must be in access_group
    to log in. Members of admin_group get Jellyfin admin.

settings:
  sections: [Libraries]
  options:
    - key: libraries
      label: Libraries
      section: Libraries
      type: records
      max_items: 64
      applies: restart
      record:
        label: Library
        title: name
        fields:
          - {key: name, label: Name, type: string, required: true, max_len: 64}
          - key: folder
            label: Folder
            type: path
            required: true
            target: {service: jellyfin, mount: "/data/libraries/{id}"}
            folder: {access: read, runs_as: {uid: 0, gid: 0}}
            applies: restart

env:
  - key: JELLYFIN_ADMIN_PASSWORD
    description: Jellyfin admin password
    generate: random
  - key: JELLYFIN_OIDC_SECRET
    description: Jellyfin OIDC client secret
    generate: random

keycloak_clients:
  - client_id: jellyfin
    secret_env: JELLYFIN_OIDC_SECRET
    redirect_uris:
      - "https://media.{{DOMAIN}}/sso/OID/redirect/keycloak"
    name: Jellyfin

config_files: []

urls:
  - label: Jellyfin
    url: "https://media.{{DOMAIN}}"

ai:
  unsupported: "No official MCP server; community servers are small and not vetted by Portcullis"
```

A forward-auth app with host ports:

```yaml
name: Pi-hole
description: Network-wide ad blocking via DNS sinkhole
icon: "\U0001F6AB"
category: networking
tags: [dns, adblock, privacy, filtering]
links:
  website: https://pi-hole.net/
  source: https://github.com/pi-hole/pi-hole

auth:
  method: forward-auth
  sso: false
  group_access: true
  group_admin: false
  access_group: users_pihole
  admin_group: admin_pihole
  notes: No SSO support. Has its own web password. Access gated by group-gate middleware.

ports:
  - key: PIHOLE_DNS_TCP_HOST
    label: DNS (TCP)
    container: 53
    protocol: tcp
    default: 53
    required: true
    service: pihole
  - key: PIHOLE_DNS_UDP_HOST
    label: DNS (UDP)
    container: 53
    protocol: udp
    default: 53
    required: true
    service: pihole

env:
  - key: PIHOLE_WEBPASSWORD
    description: Pi-hole web interface password
    generate: random

keycloak_clients: []
config_files: []

urls:
  - label: Dashboard
    url: "https://pihole.{{DOMAIN}}/admin"

ai:
  unsupported: "No MCP server known, and every member of the access group is a full administrator of the app (no per-person rights to act with)"
```

The real manifests of every built-in template are rendered in the [App Catalog](../apps/index.md).
