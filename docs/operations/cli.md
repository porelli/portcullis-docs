# CLI Reference

Everything an operator does on the Portcullis host goes through one command in
the core checkout: `./portcullis`. There are no other scripts.

```bash
./portcullis help              # list every command
./portcullis <command> --help  # options of one command
```

`--help` works without `.env` or Docker. Argument errors exit with status 2.

!!! note "Generated from the real help text"
    This page restates the output of `./portcullis help` and
    `./portcullis <command> --help` in the core repo. If the two ever disagree,
    the CLI is right.

## Conventions

- **`.env` is parsed, never sourced.** Variables in your shell environment win
  over `.env`, the same way docker compose resolves them.
- **Secrets never go on the command line.** DNS credentials are read from the
  environment or a hidden prompt. The Vault admin token comes from `VAULT_TOKEN`
  or from `secrets/vault-init.json`.
- **The container runtime is fixed at `init`.** `.env` says
  `CONTAINER_RUNTIME=docker`, `CONTAINER_RUNTIME=podman`
  ([Rootless Podman](rootless-podman.md)) or `CONTAINER_RUNTIME=kubernetes`
  ([Kubernetes](kubernetes.md), experimental). Every command that talks to the
  engine refuses to run while it is missing or empty, naming the variable,
  and fails when the engine that answers contradicts it (for example a
  `DOCKER_HOST` that points at Podman on a Docker install). `init` writes it;
  no other command ever adds or changes it. Under Podman the CLI points the
  Docker CLI at the operator's Podman socket itself, so every command below
  works the same on both runtimes. Under Kubernetes every `kubectl` and
  `helm` call names `PORTCULLIS_KUBE_CONTEXT` from `.env`: the current
  context is never used.
- **One changing command at a time.** `up`, `down`, `upgrade`, `restore`,
  `backup`, `mail enable|disable|rotate|cert` and `ha enable|repair-replicas` take an exclusive lock on
  `.portcullis.lock` in the checkout (shared with the backup and mail
  timers; `--help` never locks). Another one waits up to
  `PORTCULLIS_LOCK_WAIT` seconds (default 1800), saying "Waiting for another
  ./portcullis command (a backup or mail timer?) to finish...", then
  refuses. Needs `flock` (util-linux).
- **Every setup step is idempotent.** `init`, `upgrade`, `vault init`,
  `pki setup`, `keycloak configure` and `oidc register` can be re-run safely.

## Command overview

| Area | Command | What it does |
|------|---------|--------------|
| Setup and lifecycle | [`init`](#init) | First-time setup: `.env` and secrets, Vault, PKI, Keycloak, start |
| | [`up`](#up) | Start or update the core stack and wait until it is healthy |
| | [`down`](#down) | Stop the core stack. Volumes and secrets are kept |
| | [`upgrade`](#upgrade) | Back up, pull, re-run the idempotent setup steps, restart |
| | [`db status`](#db-status) | Core's PostgreSQL: the data's major, compose's, the pin |
| | [`db upgrade`](#db-upgrade) | Upgrade core's PostgreSQL to compose's major (backup, pg_upgrade, checks, rollback) |
| | [`status`](#status) | Health overview (`--json` for machines, `--textfile` for Prometheus) |
| | [`version`](#version) | Core version and the Hub and Keycloak images in use |
| Backups | [`backup`](#backup) | Consistent backup to `backups/` (`--offsite`: also restic, encrypted) |
| | [`backup verify`](#backup-verify) | `restic check` + restore + sanity checks (or `--local`) |
| | [`backup schedule`](#backup-schedule) | systemd timer for daily backups |
| | [`backup destination`](#backup-destination) | Kubernetes: the one S3 backup destination (`set`, `show`, `test`, `unset`) |
| | [`restore`](#restore) | Restore a local or off-host (`--from-offsite`) backup |
| Configuration | [`config apply`](#config-apply) | Apply `ACME_STAGING`, rebuild the CA bundle |
| | [`config init`](#config-init) | Keep your settings in `config/`, a separate git repo |
| | [`dns plan`](#dns-plan) | The domain's DNS plan: records, CAA pin, DNSSEC (changes nothing) |
| | [`dns setup`](#dns-setup) | Write the planned records (A/AAAA, CAA) through the DNS provider |
| | [`dns check`](#dns-check) | Public DNS checks only (no credentials); exit 1 on a problem |
| Vault and PKI | [`vault init`](#vault-init) | Initialise and unseal Vault, set up the enroll AppRole |
| | [`vault unseal`](#vault-unseal) | Unseal Vault and wait until it is active |
| | [`vault rotate-enroll-secret`](#vault-rotate-enroll-secret) | Issue a new enroll AppRole secret-id |
| | [`pki setup`](#pki-setup) | Create the internal certificate authority: YubiKey and browser certificate CAs (idempotent) |
| Identity | [`keycloak configure`](#keycloak-configure) | Import or patch the `portcullis` realm |
| | [`oidc register`](#oidc-register) | Create the core OIDC clients and push their secrets from `.env` |
| | [`invite`](#invite) | One-time setup link: register a passkey, signed in (no password) |
| | [`lldap-ui`](#lldap-ui) | Break-glass SSH tunnel to LLDAP's own web UI (server only) |
| | [`signin reset-core`](#signin-reset-core) | Locked out of the Hub: put the Hub and people pages back on Standard |
| YubiKey and browser certificates | [`cert enroll`](#cert-enroll) | New key and YubiKey certificate on a YubiKey |
| | [`cert renew`](#cert-renew) | New YubiKey certificate for the key already on the YubiKey |
| | [`cert revoke`](#cert-revoke) | Revoke a YubiKey or browser certificate (enforced by group-gate) |
| | [`cert list`](#cert-list) | List issued YubiKey and browser certificates |
| | [`cert sync`](#cert-sync) | Rewrite the revoked-serial list from Vault |
| VPN | [`vpn init`](#vpn-init) | Set up the VPN service (`wg`) and the built-in WireGuard VPN |
| | [`vpn mode`](#vpn-mode) | Which core surfaces are VPN-only: `apps`, `admin` or `server` (break-glass: `apps`) |
| | [`vpn builtin`](#vpn-builtin) | Switch the built-in VPN on or off |
| | [`vpn add-device`](#vpn-add-device) | Make a built-in VPN device for a person (config + QR, shown once) |
| | [`vpn devices`](#vpn-devices) | List VPN devices of every provider |
| | [`vpn revoke`](#vpn-revoke) | Remove a built-in VPN device |
| Servers | [`link init`](#link-init) | Set up the link role: the tunnel worker servers dial out to |
| | [`link status`](#link-status) | The link role and each worker server's last handshake |
| | [`worker join`](#worker-join) | Join this host to a primary as a worker server (the code on stdin) |
| | [`worker status`](#worker-status) | The worker's agent and containers |
| | [`worker upgrade`](#worker-upgrade) | Pull and restart the worker's agent |
| | [`worker leave`](#worker-leave) | Take this worker's apps down and wipe its identity |
| | [`worker stop`](#worker-stop-worker-start) | Stop one app instance on this worker (break-glass) |
| | [`worker start`](#worker-stop-worker-start) | Start an app instance on this worker again |
| Mail | [`mail enable`](#mail-enable) | Open the mail slot (certificate) and wire the mail provider |
| | [`mail disable`](#mail-disable) | Unwire the provider (drains every domain first) and close the slot |
| | [`mail status`](#mail-status) | Mail status: the provider, its checks, the certificate, TLSA, the timer |
| | [`mail test`](#mail-test) | Send a signed test message |
| | [`mail dkim rotate`](#mail-dkim-rotate) | A new DKIM key pair for a domain now |
| | [`mail cert`](#mail-cert) | Issue or renew the mail certificate |
| | [`mail rotate`](#mail-rotate) | The daily step: certificate, TLSA, the main domain's records |
| | [`mail schedule`](#mail-schedule) | Install the daily mail timer (`--systemd`) |
| | [`mail export`](#mail-export) | Export a former account's mailbox as mbox |
| | [`mail restore-hold clear`](#mail-restore-hold-clear) | Lift a core restore's stale hold on the provider |
| SSH | [`ssh enroll-self`](#ssh-enroll-self) | Enrol this server as a managed SSH host |
| | [`ssh breakglass-cert`](#ssh-breakglass-cert) | Sign an emergency SSH certificate in Vault when the Hub is down |
| Host care | [`host enable`](#host-enable) | Turn host care on: updates, reboot policy, checks |
| | [`host disable`](#host-disable) | Turn it off and restore the package manager's configuration |
| | [`host status`](#host-status) | Updates, reboot pending or scheduled, kernel errors, checks |
| | [`host run`](#host-run) | Run the hourly check now |
| | [`host reboot`](#host-reboot) | Ask for a reboot now or in the next window |
| | [`host clear-hold`](#host-clear-hold) | Clear the hold set after an unhealthy reboot |
| Kubernetes | [`kube check`](#kube-check) | Refresh the cluster check the Hub reads (`init`'s timer: every 6 h) |
| | [`kube params-sync`](#kube-params-sync) | Rewrite the admission params from the cluster addresses (its timer: every 30 s) |
| | [`node add`](#node-add) | A join code for a new cluster node (the code on stdout, once) |
| | [`node list`](#node-list) | The cluster's nodes, as the Hub lists them |
| | [`node remove`](#node-remove) | Drain and remove a cluster node (asks for its typed id) |
| | [`node revoke`](#node-revoke) | Cut a lost or compromised node off now (asks for its typed id) |
| | [`ha status`](#ha-status) | High availability: the checklist, quorum, nodes and guarantee |
| | [`ha enable`](#ha-enable) | Turn high availability on (experimental; resumable) |
| | [`ha repair-replicas`](#ha-repair-replicas) | Remake replicas stuck on a gone server's local volume |
| | [`ha maintenance`](#ha-maintenance) | A planned reboot of one node: maintenance on / off |

---

## Setup and lifecycle

### init

```
portcullis init [--domain DOMAIN] [--email EMAIL] [--dns-provider NAME]
                [--runtime docker|podman|kubernetes] [--kube-context CTX]
                [--non-interactive] [--env-only]
                [--skip-dns] [--no-config-repo]
```

First-time setup. It creates `.env` (mode `0600`) with every secret randomly
generated: the Postgres password, the Keycloak admin password, the LLDAP admin
password and JWT secret, the forward-auth client and cookie secrets, the two
forward-auth session-store passwords (`FORWARD_AUTH_REDIS_PASSWORD`,
`FORWARD_AUTH_EXT_REDIS_PASSWORD`), `HUB_PROXY_SECRET`, and `BACKUP_PASSWORD`
for off-host backups. Then it runs these steps in order:

1. DNS records (`dns setup`)
2. Vault init, unseal and enroll AppRole (`vault init`)
3. CA bundle
4. `docker compose up`
5. Vault PKI, including a self-signed wildcard server cert for local use (`pki setup --with-server-cert`)
6. Keycloak realm (`keycloak configure`)
7. OIDC clients (`oidc register`)
8. `config/` repo (`config init`)

At its end it reads Traefik's ACME account and pins the main domain's CAA
to it, as [`up`](#up) does.

If `.env` already exists it is kept, and only empty or missing secrets are
generated. Every step is idempotent, so you can re-run `init` after a failure.

**The runtime.** `init` writes `CONTAINER_RUNTIME` into `.env`, and under
Podman also `PORTCULLIS_ENGINE_SOCKET` (the operator's
`$XDG_RUNTIME_DIR/podman/podman.sock`, or `/run/user/<uid>/podman/podman.sock`
when `XDG_RUNTIME_DIR` is unset). It picks the runtime in this order:

1. `--runtime`, or `CONTAINER_RUNTIME` in the environment;
2. a Docker engine that answers on `/var/run/docker.sock` (or `DOCKER_HOST`)
   and isn't Podman → `docker`;
3. Podman installed, the operator not root, and the operator's Podman socket
   answering → `podman`;
4. otherwise it fails with the host preparation steps.

When both answer, Docker wins unless you pass `--runtime podman`. Podman as
root is refused: only rootless Podman is supported. `--env-only` with no
`--runtime`, no `CONTAINER_RUNTIME` in the environment and no engine
answering is refused (`no container engine answers: pass --runtime docker|podman`).
`kubernetes` is never detected: name it with `--runtime kubernetes`
(`--kube-context` without `--runtime kubernetes` is refused). With
`--kube-context <ctx>` it uses that existing cluster. **Without it, this
Linux host becomes the cluster's first node:** after the host checks and
one confirmation, `init` installs the node mesh `pcmesh` (10.215.0.1, UDP
51830) and the pinned k3s with embedded etcd on it (context `portcullis`
in `secrets/kube/kubeconfig`); the node's class label is suggested from
its RAM (small below 3.5 GiB) and `PORTCULLIS_PUBLIC_IPV4` (cloud when that
address is on the host), and `PORTCULLIS_NODE_CLASS=small|home|cloud` sets
it. A half-finished install of `init`'s own is resumed by running `init`
again ([Kubernetes → Host preparation](kubernetes.md#when-init-installs-k3s)).
With `--env-only` and no `--kube-context` it still installs `pcmesh` and
k3s first: `.env` holds the cluster's networks. `init` then detects the cluster's pod
and service CIDRs and API endpoints, refuses a dual-stack or IPv6 cluster,
and writes the `PORTCULLIS_KUBE_*`, namespace, CIDR and fixed ClusterIP keys
([Kubernetes → Install](kubernetes.md#install)). An existing `.env` can't
become a Kubernetes one (`CONTAINER_RUNTIME=kubernetes needs a fresh .env`),
and on a Kubernetes `.env` a different `--kube-context` is refused: edit
`PORTCULLIS_KUBE_CONTEXT` there.
An existing `.env` without the key gets the detected value, with an info line.
An existing `.env` with the other runtime is refused: the runtime is never
switched (backup → fresh `init` → `restore`, see
[Rootless Podman → Moving between runtimes](rootless-podman.md#moving-between-runtimes)).

Under Podman, `init`, `up`, `upgrade` and `restore` first run the host
checks of [Rootless Podman → Host preparation](rootless-podman.md#host-preparation)
and refuse while a required one fails, listing every failure. Under
Kubernetes they run the cluster checks of
[Kubernetes → Install](kubernetes.md#install) the same way, then the
cluster setup and the NetworkPolicy probe, before anything is deployed.

| Option | Meaning |
|--------|---------|
| `--domain DOMAIN` | Base domain (default: `$PORTCULLIS_DOMAIN`, otherwise a prompt) |
| `--email EMAIL` | Let's Encrypt account email (default: `admin@DOMAIN`) |
| `--dns-provider NAME` | `cloudflare`, `porkbun`, `route53`, `digitalocean`, `hetzner`, `hetzner-cloud`, `none`, or another lego provider name (default: `cloudflare`) |
| `--runtime docker\|podman\|kubernetes` | Container runtime, written to `.env` as `CONTAINER_RUNTIME` and never changed afterwards (default: detected, see above; `kubernetes` is never detected) |
| `--kube-context CTX` | The kubeconfig context of an existing cluster (with `--runtime kubernetes`; written to `.env` as `PORTCULLIS_KUBE_CONTEXT`: the current context is never used). Without it, this Linux host becomes the cluster's first node (above) |
| `--non-interactive` | Never prompt. DNS credentials must be in the environment (e.g. `CLOUDFLARE_API_TOKEN=...`) |
| `--env-only` | Only write or complete `.env`, then stop |
| `--skip-dns` | Do not create DNS records |
| `--no-config-repo` | Do not create the `config/` git repo |

DNS provider credentials are read from the environment or a hidden prompt,
never from the command line. See [Quick Start](../setup/quickstart.md).

### up

```
portcullis up
```

Starts or updates the core stack. It checks `.env` and the `portcullis-proxy`
network settings, creates the bind-mount sources, and rebuilds
`certs/ca-bundle.crt`. Then it runs `docker compose up -d --build` and waits
for vault, postgres, lldap and keycloak to be healthy. Vault unseals itself on
start. Under Podman it builds core's local images with `podman build` first
and runs `docker compose up -d --no-build`, so nothing reaches the engine's
build endpoint (the socket proxies deny it). Under Kubernetes it resolves
every image to a digest, syncs `.env`, the secrets and the config files into
Secrets and ConfigMaps, re-runs the cluster setup and the NetworkPolicy
probe, runs `helm upgrade --install --wait` (up to 10 minutes) and then
writes the cluster check the Hub reads
([Kubernetes → Day to day](kubernetes.md#day-to-day)).

Then it reads Traefik's ACME account URI (a helper container with the ACME
volume read-only and no network prints only the URI), writes it to
`secrets/domains/main-domain.env` (restarting `domains` when it changed), and,
with an automated provider and `DNS_CAA=true`, pins the main domain's CAA to
that account when the live pin differs. It waits up to 3 minutes for a first
registration. A failure only warns: `up` never fails because of it. See
[DNS Configuration → CAA](../setup/dns.md#caa).

Every `init`, `up`, `upgrade` and `restore` also writes the session store's
config, `secrets/sessions/valkey.conf` (its users and the SHA-256 of the two
`FORWARD_AUTH*_REDIS_PASSWORD`s, never the passwords; 0640, group 1000). When
it changed (a password was rotated) and the store is running, the store is
restarted before `docker compose up`: it keeps sessions in memory only, so
everyone signs in again once. See
[Security & Hardening](hardening.md#session-store-sessions).

After `docker compose up`, services are restarted if their bind-mounted config
files changed since the last start (e.g. after `git pull`). Affected files:
`oauth2-proxy/alpha.yaml` (forward-auth services), `group-gate/group-gate-map.conf`
(group-gate, enroll), `keycloak/themes/portcullis` (keycloak), monitoring
configs (prometheus, blackbox). Services that re-read their config automatically
(Traefik's dynamic file provider, group-gate's policy file) or apply config
through other commands (Keycloak's realm export via `keycloak configure`) are
not restarted.

### down

```
portcullis down
```

Stops and removes the core containers (`docker compose down`). Volumes and
`secrets/` are kept. Apps enabled in the Hub run as their own compose projects
and are not touched. Under Kubernetes it scales every Deployment of the core
and apps namespaces to 0, apps included; the release, its PVCs and its
Secrets stay (never `helm uninstall`).

### upgrade

```
portcullis upgrade [--skip-backup] [--yes]
```

Updates a running installation after `git pull`:

0. **With [host care](#host-care) on** (Docker or rootless Podman), before
   anything else: builds the checkout's `hostcare` program, checks it
   supports this server and, when it (or one of its units) differs from the
   installed one, installs it as root (directly, `sudo -n`, an interactive
   `sudo`, else the root commands printed and exit 1 with nothing changed).
   A host-care run that is going is never stopped: host care's timer and
   request path are stopped, the upgrade waits for the run, at most an hour,
   then installs the program and starts them again. Past the hour, on an
   interrupt or a state it can't read, it keeps the old program, starts them
   again and exits 1 ("… run ./portcullis upgrade again"). Host care's
   settings and `config.json` are kept: no option goes back to its default.
   With host care off nothing is built or created.
1. Generates any missing `HUB_PROXY_SECRET`, `FORWARD_AUTH_*` (incl. the session-store passwords `FORWARD_AUTH_REDIS_PASSWORD` / `FORWARD_AUTH_EXT_REDIS_PASSWORD`), `LLDAP_JWT_SECRET` or `BACKUP_PASSWORD`. Other secrets must already be in `.env`.
2. Creates a local backup (`portcullis backup`: Vault snapshot, `pg_dump`, volumes, `.env`, `certs/`, `secrets/`).
3. Pulls images.
4. Re-runs the idempotent setup steps: `vault init`, `pki setup` (both CAs, the `client-cert` and `browser-cert` roles incl. `CLIENT_CERT_TTL`, Keycloak truststore) and the CA bundle.
5. Runs `docker compose up -d --build` and waits for health.
6. Restarts services whose bind-mounted config files changed (see [`up`](#up) for the list).
7. Runs `keycloak configure` and `oidc register`.
8. Pins the main domain's CAA to Traefik's ACME account, as [`up`](#up) does.
9. **A new PostgreSQL major** in `docker-compose.yml` (read against the data's own major before anything changes): asks "upgrade it now?" and runs [`db upgrade`](#db-upgrade) at the end; declined (or no terminal without `--yes`), postgres stays on its old major, pinned, until `./portcullis db upgrade`. `--skip-backup` is refused then. On Kubernetes the same for `charts/portcullis/kube-images.json`'s CloudNativePG image: the release keeps the Cluster's running image until `db upgrade` (the chart refuses any other major).

| Option | Meaning |
|--------|---------|
| `--skip-backup` | Do not create a backup first (refused with a new PostgreSQL major) |
| `--yes` | Upgrade a new PostgreSQL major without asking |

### db status

```
portcullis db status
```

Core's PostgreSQL: the data's major (read by the Hub from `PG_VERSION`), an upgrade that stopped part-way, the major `docker-compose.yml` runs, and the pin (`.portcullis-db-pin.yml`) that keeps postgres on its old major until it is upgraded. Kubernetes: the data's major as CloudNativePG records it (`pgDataImageInfo`) and its phase, the major `charts/portcullis/kube-images.json` runs, the Cluster's image, a pending upgrade and one under way.

### db upgrade

```
portcullis db upgrade [--yes] [--no-data-check] [--resume]
```

Upgrades core's PostgreSQL to `docker-compose.yml`'s major ([contracts §13.19](../guides/integration-contracts.md), "Core databases"): Keycloak stopped (**sign-in is down** until the end), a full backup and its dump's trial restore into a throwaway old-major server, PostgreSQL stopped, `pg_upgrade` in the Hub's pinned helper (as the apps' upgrades; `pg_amcheck` before and after), PostgreSQL and Keycloak started and checked, `keycloak configure`, the old cluster's files removed. Any failure rolls back: the helper's own undo before the new server started, otherwise the volume recreated on the old major and the dump restored; the backup is kept.

**Kubernetes (CloudNativePG, high availability included)** upgrades to `charts/portcullis/kube-images.json`'s major with CloudNativePG's own in-place upgrade (`pg_upgrade --link` in its `<primary>-major-upgrade` Job; the replicas are re-cloned after). In order:

1. In HA, nodeadm's **database-upgrade hold** (its op lock, recorded: no drain, maintenance window, cordon, label change or node removal until it ends; a revocation is never held up). nodeadm refuses it while a revocation is under way or a certificate still waits to be revoked, a node is being removed, or a node is in a maintenance window. The descheduler is paused.
2. **Refused, with nothing changed**, unless: the Cluster is healthy with every instance ready and the primary its target, no upgrade is under way, the new image is the same CloudNativePG flavour and repository as the running one, no extension besides `plpgsql` is installed, the primary's volume has 256 MiB + 10 % of the data free, the archive (when on) is archiving, and CloudNativePG's operator runs its pinned image. In HA also: every main server Ready, as many instances as the chart wants, each on a Ready, schedulable, non-small server at the primary site (servers only, one per server), and enough such servers for every re-clone.
3. Keycloak and LLDAP stopped (**sign-in and directory changes are down**; signing out everyone or a person — sessions in Valkey — keeps working), `pg_amcheck`, the restore point — `pg_dump` of `keycloak` and `lldap` into `backups/db-upgrade/<time>/` (not a whole `./portcullis backup`: nothing else changes) —, both dumps checked with `pg_restore --list` and restored into a throwaway PostgreSQL of the old image (a pod in `cnpg-system` with no network); with the backup destination on, a base backup that completes first.
4. One change: the Cluster's `imageName` and, with the archive on, its `serverName` → `portcullis-pg-<id>-pg<new>` (a new archive per major: PITR doesn't cross majors, and the old one stays intact). The upgrade is watched; the hold is renewed meanwhile.
5. After it: `ANALYZE` (`vacuumdb --missing-stats-only`), the re-cloned replicas, the version, `pg_amcheck`, `up` (Keycloak and LLDAP back; the first base backup of the new archive), `keycloak configure`, LLDAP's people the same as before, and in HA a synchronous standby back.

A failure **before CloudNativePG's Job completed** (the Job failed, it ran out of time, or a main server went NotReady) is rolled back the way CloudNativePG supports: the old image and `serverName` set back, the operator deletes the Job and starts the old major on its untouched data. A failure **after** it (the new major runs but a check fails) restores the backup's dumps into the upgraded cluster (the databases before that kept as `<db>_pre_restore` until it is healthy). The backup is kept either way. An upgrade the CLI didn't see to its end (it was interrupted) is recorded in `secrets/kube/db-upgrade.json`; `--resume` watches it again from where it is, then finishes or rolls back.

| Option | Meaning |
|--------|---------|
| `--yes` | Don't ask (scripts / CI); without a terminal it is required |
| `--no-data-check` | Skip `pg_amcheck` (very big databases) |
| `--resume` | Undo an upgrade that stopped part-way, start PostgreSQL (pinned) and Keycloak again; Kubernetes: watch an interrupted upgrade to its end (or roll it back) and release nodeadm's hold |

See [Upgrading](upgrading.md).

### status

```
portcullis status [--json | --textfile]
```

Prints a health overview:

- the runtime: `runtime: docker <version>`, or under Podman
  `runtime: podman <version> rootless, uid <uid>, subuid <start>+<count>, ports ≥ <port start>`,
  followed under Podman by one line per host check
  ([Rootless Podman → Host preparation](rootless-podman.md#host-preparation)),
  or under Kubernetes `runtime: kubernetes <version> (context <ctx>)` and
  each cluster check that warns or fails ([Kubernetes → Install](kubernetes.md#install)).
  A failed required check is a failing line. Under Kubernetes status also
  fails while the NetworkPolicy probe isn't proven, an admission binding is
  missing, an app Service is named like a core one, or a Deployment of the
  core or apps namespace is crashing (a container in `CrashLoopBackOff`,
  `Error` or an image-pull backoff, or restarted in the last 10 minutes and
  not ready again; the line names the `kubectl logs --previous` command; a
  pod list it can't read fails closed). It also reports the cluster check
  the Hub reads ([`kube check`](#kube-check)): a warning once it is 20 h
  old, and a failing line when it is missing, failed or 24 h old; `--json` adds `netpol`,
  `netpol_proven_at`, `admission`, `kube_api_public` and `crashing` (`null`
  when the pods can't be read). With a [backup destination](#backup-destination)
  set it reports the Postgres archive and Longhorn's backup target (a
  failing line while archiving has stopped). With high availability on
  (`PORTCULLIS_HA=on`) it adds the front door's certificate, and warnings
  (never failures): each replica stuck on a gone server's local volume
  ("<set>'s <pod> is stuck: its volume <claim> is on <node>, a server that's
  gone (./portcullis ha repair-replicas)"), fewer than 3 Ready servers
  ("kubernetes: <n> Ready server(s): below 3 servers there is no fault
  tolerance…"), two members of a StatefulSet keeping their local volumes
  on one server ("kubernetes: <set>'s <a> and <b> keep their local volumes
  on one server, <node> (made before the free-server rule)…"; detection
  only), and Vault's raft autopilot not dropping dead voters;
  `--json` adds `stuck_replicas`, `vault_autopilot`, `ha_servers` and
  `colocated_volumes`
- compose services
- Vault: sealed/active, CA expiry (root, YubiKey certificate CA, browser certificate CA), issued certs (both mounts), and YubiKey and browser certificates expiring within `CERT_EXPIRY_WARN_DAYS` (default 7) days (each person's newest of each kind; renewed or replaced on the Sign-in page)
- Keycloak: realm, users, forward-auth client, and the passkey policy: the
  realm's passwordless WebAuthn policy must be attestation `direct`, any
  attachment, resident key and user verification required, with
  `webauthn-register-passwordless` enabled and the two-factor
  `webauthn-register` disabled. Anything else (or a realm or action that
  can't be read) is a failing line such as
  `✗ passkey policy: attestation none (wanted direct) — new passkeys can't be told apart; run ./portcullis keycloak configure`:
  with any other conveyance browsers send no attestation and every new
  passkey, a YubiKey included, counts as synced
- Keycloak's authenticator-code policy, next to the passkey policy: the
  realm OTP policy (HmacSHA1, 6 digits, 30 s, look-ahead 1, codes not
  reusable, initial counter 0) and a 300 s `max_auth_age` on the
  `CONFIGURE_TOTP` and `delete_credential` required actions. When they hold
  the line reads
  `authenticator codes: HmacSHA1, 6 digits, 30 s, one step of drift, no reuse; 5-minute sign-in to add or remove`;
  otherwise it is a failing line naming each differing setting (run
  `./portcullis keycloak configure`). `--json`: `keycloak.otp_policy`
  `{ok, problems}`; `--textfile`: `portcullis_keycloak_otp_policy_ok`
- the host clock: whether it is synchronised (`timedatectl show -p
  NTPSynchronized`, else a `chronyc tracking` offset under 5 s), a warning
  when it isn't, since authenticator codes fail when the server is more than
  about 30 s off. `--json`: `system.clock_synced` (`true`, `false` or
  `"unknown"`); `--textfile`: `portcullis_system_clock_synced` (absent when
  unknown)
- LLDAP and Traefik
- containers on `portcullis-proxy` answering to a core service name or an AI
  companion name they don't own ([hardening](hardening.md#ai-support-mcp-gate))
- **VPN** ([VPN-only access](vpn.md)): the mode (with the break-glass
  `./portcullis vpn mode apps` whenever it isn't `apps`), whether `wg` is set
  up and up (its edge, and the built-in VPN's port, subnet and peers), and per
  provider its label, ranges, devices and map age; a stale provider is a
  failing line ("its devices are denied"). With a mode other than `apps`,
  `wg` down is a Problem: the VPN-only core surfaces are unreachable
- **Servers** ([Multiple servers](servers.md)), once `link init` has run:
  whether link is up and on which UDP port, and each worker server's
  tunnel address and last handshake. Link down, or a server silent for more
  than 3 minutes ("offline: nothing routes to its apps"), is a Problem; a
  server that never shook hands is a warning. `--json`: `servers{}`. On a
  worker, `status` shows [`worker status`](#worker-status) instead
- mcp-gate refusing every AI request (`503`) and why, for example AI
  credentials it can't decrypt with `secrets/mcp-gate/age.key`
  ([AI support → Residuals](ai.md#residuals))
- **DNS**, for the main domain and every added domain, from the domains
  service's plans (`domains report`, over its loopback API): A/AAAA point at
  this server, the CAA as planned, the DNSSEC state, and records under the
  name that aren't Portcullis'. For the main domain it also compares the CAA
  pin with Traefik's current ACME account: when the CA wouldn't issue to it,
  or `main-domain.env` names another account, it fails with
  `CAA allows another ACME account than Traefik's — fix: ./portcullis dns setup`
  (a missing `main-domain.env` is only a warning). When the server's addresses
  couldn't be detected (and `.env` sets no `PORTCULLIS_PUBLIC_IPV4`), the main
  domain's A/AAAA are `unknown`: a warning line, not a failure.
  A DNSSEC state `bogus` or `ds_mismatch` fails too; `insecure` (signed
  under a parent zone that isn't validated) is a ✓ line. While the domains
  service isn't running the block is one line, "DNS checks unavailable".
  The main domain's plan is rebuilt for each `status` (public lookups only;
  at most once per 30 s, and `status` waits at most 20 s for it), so a CAA
  changed outside Portcullis — at the provider, or through the dns tool —
  shows at once, not after the hourly recheck. If the rebuild fails,
  `status` shows the cached plan with a warning that it may be stale ("the
  lines below are from <time>"), and each of that domain's ✓ lines says
  "(as of <time>, may be stale)"; `--json` has `dns.main.fresh` and
  `dns.main.checked_at`. A running domains image older than the CLI (it
  refuses the refresh) is named: "the domains image is older than this CLI
  (run ./portcullis up)", with the cached plan marked stale. `status --textfile` runs once after each scheduled
  backup, so this adds no steady lookups
- **Host**: the [host care](host-care.md) block, as
  [`host status`](#host-status) prints it with at most 5 kernel groups, or
  one line while host care is off. `--json`: `host{}`. It never changes the
  exit code.

Exits 1 if a host check fails, if a core service is down or unhealthy, if Vault is not active, if
the passkey policy drifted, if such a container exists, if mcp-gate
refuses every AI request, or if a DNS check is a Problem, or if `wg` is down while the VPN mode isn't `apps`, or if link is down or a worker server is offline.
Otherwise it exits 0.

| Option | Meaning |
|--------|---------|
| `--json` | Machine-readable output (same exit status). The runtime is in `runtime` (`{name, version, rootless, uid, subuid_start, subuid_count, subgid_start, subgid_count, port_start, checks: [{status, text}]}`). Expiring certs are in `vault.certs_expiring` (each with `kind`: `yubikey` / `browser`), name takeovers in `dns_shadows` (`container`, `name`), the VPN in `vpn` (`{enabled, mode, public_enrol, builtin, port, subnet, up, status, providers, problem}`: `status` is `wg`'s `status.json` while it is fresh, `providers` its provider view), mcp-gate's refusal in `mcp_gate.refusing` (`null` while it serves), the passkey policy in `keycloak.passkey_policy` (`{ok, problems}`, `null` when Keycloak's admin API couldn't be used), the DNS block in `dns` (`{main, domains: {<name>: …}}`, each `{name, address_ok, address_unknown, caa_ok, would_issue, dnssec, foreign, problems, checks}` (`address_unknown`: the address set couldn't be judged — e.g. the server's IPv4 isn't known — a warning, never a problem), the main domain also `lost_account`; `null` while the DNS checks are unavailable) |
| `--textfile` | Write the same data as Prometheus metrics to `monitoring/textfile/status.prom` for the [monitoring profile](monitoring.md): service health, Vault active, the passkey policy (`portcullis_keycloak_passkey_policy_ok`, absent when not checked), CA expiry and per-person YubiKey / browser certificate expiry (label `kind`), the DNS checks (`portcullis_dns_check`, `portcullis_dnssec_state`), and `portcullis_vpn_mode_restricted` (1 in the `admin` and `server` modes; the [`PortcullisVPNDown`](monitoring.md#alerts) alert reads it). Run it after every scheduled backup (the systemd unit does). Also writes `backup_config.prom`: whether offsite (restic) is configured and `portcullis-backup.timer`'s next run |

### version

```
portcullis version [--json]
```

Prints the core version and the Hub and Keycloak images in use:

- **Core version.** The `VERSION` file of a release tarball, else `git describe` of the checkout.
- **Hub image.** `HUB_IMAGE` from `.env` or the environment, else the default in `docker-compose.yml`, plus the image of the running Hub container if there is one.
- **Keycloak image.** `KEYCLOAK_IMAGE` from `.env` or the environment, else the default in `docker-compose.yml`, plus the image of the running Keycloak container if there is one.
- **Runtime.** With an `.env`, `CONTAINER_RUNTIME` and the engine's version (`runtime docker (engine not reachable)` when the engine doesn't answer). A missing `CONTAINER_RUNTIME` is refused, and an engine that contradicts it fails, as for every other command. Without an `.env` no runtime is printed.

`--json` prints `version`, `hub_image`, `hub_image_source` (`HUB_IMAGE` or `default`), `hub_running`, `keycloak_image`, `keycloak_image_source` (`KEYCLOAK_IMAGE` or `default`) and `keycloak_running` (`null` when the container isn't running), plus `runtime` and `runtime_version` when there is an `.env`.

| Option | Meaning |
|--------|---------|
| `--json` | Machine-readable output |

---

## Backups

See [Backups](backups.md) for the full picture.

### backup

```
portcullis backup [--offsite] [--with-app-backups] [--list [--json]]
```

Creates a consistent backup in `backups/<timestamp>/` (mode `0700`) while
everything keeps running. It contains:

- a Vault raft snapshot
- a `pg_dump` of the Keycloak database
- the LLDAP, Hub and ACME volumes (SQLite via its online backup API), the Hub's without its app instance backups (`backups/`; on Kubernetes the `hub-backups` volume) but the mail provider's archive this run takes
- `.env`, `certs/`, `secrets/`, `config/` and the config files
- `MANIFEST.json` with the sha256 of every file, the backup's `name`, `app_backups` (whether the instance backups are inside) and the runtime it was taken on (`runtime: {name, version}`)

It prints one line saying the instance backups were left out and how to
include them ([Backups → App backups](backups.md#app-backups-and-the-core-backup)).

It keeps the newest `BACKUP_KEEP_LOCAL` (default 7) local backups.

It records the run in `monitoring/textfile/backup_local.prom` (and
`backup_offsite.prom`; `portcullis_backup_app_backups_included` says whether
that run held the instance backups), and whether offsite is configured and the backup
timer's next run in `backup_config.prom` (the Hub's
[Backups tab](hub.md#backups-tab) reads them).

!!! danger "The backup contains the Vault root token and unseal key"
    It can decrypt the CA and every secret. Protect it like the keys.

| Option | Meaning |
|--------|---------|
| `--offsite` | Also upload it to the restic repository `BACKUP_REPOSITORY`, encrypted with `BACKUP_PASSWORD`: first the Hub's instance backups as their own snapshot (tag `portcullis-app-backups`, paired with the core one by `backup=<name>` and `domain=<domain>`; restic dedups the unchanged archives), then the backup. If either upload fails, `--offsite` fails and the run's snapshots are forgotten, so a core snapshot always has its pair. Then the retention `BACKUP_KEEP_DAILY/WEEKLY/MONTHLY` (7/4/6) applies to the core series, and app snapshots whose core is gone are forgotten. Keep that password **offline**: without it the off-host copies are useless, with it they are the keys to everything |
| `--with-app-backups` | Keep the Hub's instance backups inside the backup (`hub_data.tar.gz`; Kubernetes: `hub_backups.tar.gz`), as before: slow with large ones. `--offsite` then uploads no separate snapshot |
| `--list` | List local backups. With `--offsite`, list the restic snapshots; `--json` prints restic's JSON |

### backup verify

```
portcullis backup verify [--snapshot ID]
portcullis backup verify --local [DIR]
```

**Off-host (default).** Runs `restic check`, reading
`BACKUP_VERIFY_READ_DATA` (default 10%) of the pack data. Then it restores the
latest snapshot (or `ID`) into a temporary directory and checks it.

**`--local`.** Checks a local backup instead: `DIR`, by default the newest in
`backups/`.

The checks:

- every file matches `MANIFEST.json`, and `.env` / `secrets/` are complete
- `vault.snap` is a raft snapshot (`meta.json`, `state.bin`, `SHA256SUMS` ok)
- `postgres.dump` restores into a throwaway Postgres container (no network) and contains the Keycloak realms
- the LLDAP database opens, passes `integrity_check` and has users
- every volume archive is readable

Exits non-zero if anything fails.

### backup schedule

```
portcullis backup schedule --systemd [--on-calendar SPEC] [--output DIR]
```

Prints, or writes to `DIR`, a systemd service and timer. They run
`portcullis backup --offsite` (just `backup` while `BACKUP_REPOSITORY` is
unset) as the current user, followed by `portcullis status --textfile`. The
user must be able to run docker. It needs an `.env` with `CONTAINER_RUNTIME`,
because the units depend on the runtime:

- **Docker:** system units (`/etc/systemd/system`) with `User=` set to the
  current user.
- **Podman:** **user** units for the operator's own systemd manager
  (`~/.config/systemd/user`), with `Requires=` and `After=podman.socket`,
  `WantedBy=default.target` and no `User=`. They run while the operator isn't
  logged in because lingering is on (a host preparation step). Install them
  with `systemctl --user daemon-reload` and
  `systemctl --user enable --now portcullis-backup.timer`.
- **Kubernetes:** the Docker units, which still require `docker.service`.
  On a host without Docker, run `./portcullis backup --offsite` from your
  own timer for now.

| Option | Meaning |
|--------|---------|
| `--systemd` | Generate systemd units (the only scheduler supported) |
| `--on-calendar SPEC` | systemd `OnCalendar` (default `*-*-* 03:15:00`, plus up to 30 minutes random delay) |
| `--output DIR` | Write `portcullis-backup.service` / `.timer` into `DIR` and print the install commands |

### backup destination

```
portcullis backup destination set [--allow-rotating-addresses] <url> < credentials
portcullis backup destination show
portcullis backup destination test
portcullis backup destination unset
```

Kubernetes only: the install's one backup destination, an S3-compatible
bucket outside the cluster. Every core mechanism writes there, each under
its own prefix of `<url>`:

- `core/`: the `backup --offsite` archive (restic; `BACKUP_REPOSITORY` must
  then be unset or equal `s3:<url>/core`);
- `cnpg/`: Postgres WAL and base backups (CloudNativePG's barman-cloud
  plugin, in HA);
- `longhorn/`: Longhorn backups of the replicated volumes (in HA).

[High availability](high-availability.md) can't be turned on without it.

`<url>` is the bucket, path-style: `https://<endpoint>[:port]/<bucket>[/<prefix>]`
(AWS: `https://s3.<region>.amazonaws.com/<bucket>/...`). No credentials,
query or fragment in it.

`set` reads the credentials from **stdin only** (never an argument), one per
line: `AWS_ACCESS_KEY_ID=...`, `AWS_SECRET_ACCESS_KEY=...` and optionally
`AWS_DEFAULT_REGION=...` (default `us-east-1`). It writes
`PORTCULLIS_BACKUP_S3_URL` into `.env` and the credentials into
`secrets/backup-destination.env` (0600; backed up with `secrets/`), runs
`test`, then syncs them to the cluster (Secret `backup-destination` in
`cnpg-system` and, with Longhorn, in `longhorn-system`). For example:

```bash
printf 'AWS_ACCESS_KEY_ID=%s\nAWS_SECRET_ACCESS_KEY=%s\n' "$K" "$S" \
  | ./portcullis backup destination set https://s3.example.org/bucket/portcullis
```

Then `./portcullis up` applies it to the release.

The backup pods (Postgres' instances, Longhorn's manager and instance
managers) may reach only the destination: `set`, `test` and every `up`
resolve its name 5 times. Stable addresses: exactly those, on its port.
Addresses that rotate between lookups (AWS S3, R2, B2 and most CDN-fronted
S3) are refused unless `set` was given `--allow-rotating-addresses` (`.env`
`PORTCULLIS_BACKUP_ALLOW_ROTATING=true`): then the backup pods reach any
public address on TCP 443 (never private, CGNAT, link-local or the
cluster's ranges), and `status` says so. An IPv4 address in the URL is
always stable.

| Subcommand | What it does |
|------------|--------------|
| `show` | The URL, its parts, the region and whether credentials are set (never a key) |
| `test` | Writes one object under `<url>/` and deletes it again (curl SigV4, curl 7.75 or later; the key pair on curl's stdin) |
| `unset` | Removes the URL, the credentials file and the cluster's copies (the bucket's contents are kept) |

[Backups → The backup destination](backups.md#the-backup-destination-kubernetes)
has what each prefix holds.

### restore

```
portcullis restore [--yes] [--allow-empty-lldap] <backup-dir>
portcullis restore [--yes] [--allow-empty-lldap] [--without-app-backups] --from-offsite [SNAPSHOT]
portcullis restore --from-offsite [SNAPSHOT] --app-backups-only
portcullis restore --list [--offsite]
```

Stops Portcullis and restores a backup made by `portcullis backup` or
`upgrade`:

- `.env`, `certs/`, `secrets/` and the config files
- the Vault data: the raft snapshot is restored into a fresh Vault, which then unseals with the backed-up key
- the Keycloak database: `pg_restore` into a fresh Postgres
- the LLDAP, Hub and ACME volumes; the Hub's instance backups are only added: none already on the host is deleted or rewritten (an archive of the same name is kept), and they are written as the Hub, never through a link

The local images are built on both runtimes (Docker and rootless Podman), then
everything is started again — unless LLDAP has no users while the restored
Keycloak database has some: then it stops with Postgres and Vault up
(Keycloak would delete those users' copies and passkeys at their next lookup;
see [Backups](backups.md#restore)). The backup's checksums are verified first.
The current `.env`, `secrets/` and `certs/` are saved to
`backups/pre-restore-<timestamp>/`.
A successful restore ends with a reminder that authenticator apps and
passkeys removed after the backup's date work again, so the ones reported
lost since then must be removed again on People → person → Sign-in
([Backups](backups.md#restore)).

`--from-offsite` restores `SNAPSHOT` (default: latest) from
`BACKUP_REPOSITORY`, then adds its paired instance-backups snapshot to the
Hub's instance backups. A missing pair is a warning (the core restore goes
on); restic failing on it is an error (the core restore goes on, the command
exits 1). Both name `portcullis restore --from-offsite <core snapshot>
--app-backups-only`, which adds only that pair's files and touches nothing
else (the stack keeps running). `--without-app-backups` skips the pair (a
fast core-only restore; only with `--from-offsite`). On a new host without `.env`, export `BACKUP_REPOSITORY`,
`BACKUP_PASSWORD` and the provider credentials first. The `.env` comes from
the backup.

**The runtime keys stay the host's.** `CONTAINER_RUNTIME` and
`PORTCULLIS_ENGINE_SOCKET` are never taken from the backup: the restore reads
them from the `.env` it replaces and writes them back into the restored one
(under Docker it removes a `PORTCULLIS_ENGINE_SOCKET` the backup carried).
`restore --from-offsite` without a current `.env` (a new host) detects the
runtime as `init` does, before its first engine call, and writes the detected
keys. A directory restore needs `init` first. So a backup taken on Docker
restores onto a Podman host and the other way round; see
[Rootless Podman → Moving between runtimes](rootless-podman.md#moving-between-runtimes).
Under Kubernetes the restore also keeps this host's `PORTCULLIS_KUBE_*`,
namespace, CIDR and fixed ClusterIP keys, and a restore without an `.env`
never detects Kubernetes: run `init --runtime kubernetes` first
([Backups → Kubernetes](backups.md#kubernetes)).

| Option | Meaning |
|--------|---------|
| `-y`, `--yes` | Do not ask for confirmation |
| `--allow-empty-lldap` | Start even if LLDAP has no users (their Keycloak copies and passkeys are then removed) |
| `--from-offsite` | Restore from the restic repository |
| `--without-app-backups` | With `--from-offsite`: don't restore the paired instance-backups snapshot |
| `--app-backups-only` | With `--from-offsite`: restore only `SNAPSHOT`'s paired instance-backups snapshot, adding files (nothing else is restored or stopped). Refused, with nothing added, if they don't fit ([the room check](backups.md)) |
| `--list` | List local backups (`--offsite`: restic snapshots) |

---

## Configuration

### config apply

```
portcullis config apply [--bundle-only]
```

Applies the ACME toggle in `.env` and rebuilds `certs/ca-bundle.crt`:

| Variable | Default | Effect |
|----------|---------|--------|
| `ACME_STAGING=true\|false` | `false` | Let's Encrypt staging vs production. Sets `ACME_CA_SERVER` in `.env`. On a flip where Portcullis manages the CAA (`DNS_CAA=true` and an automated provider with its credentials) it first rebuilds the domains image (so the dns tool matches the CLI), relaxes the main domain's CAA to CA-only **while Traefik keeps running** (CA-only lets its current account renew) and waits until no cache can still hold the old pin: the TTL caches got (the stored or the served one, whichever is longer) + 1 minute, at most 15 minutes per run (Porkbun: about 11). Only then it stops Traefik, clears its `acme.json`, writes the new CA server and starts Traefik again if it was running, so Traefik registers a new account. Interrupted after the stop, it starts Traefik again. The settle point is saved before the first write and moved to the tool's own point the moment the write is accepted (`secrets/domains/relax/acme-relax.env`, 0644: timestamps only; read as the later of its NOT_BEFORE and WRITTEN_AT + OLD_TTL + 60 s; never backed up, and a `restore` keeps the live one: it describes DNS caches, not the host): a rerun waits for it, and never settles earlier because it only sees the CA-only records. A TTL that can't be read, or that the provider reports as 0 / 1 ("auto", the zone default) and no nameserver serves, refuses the relax before anything is written (exit 1, nothing changed): set an explicit CAA TTL at the provider. With a saved point that exists but can't be read, or with none saved while the CAA is already CA-only (or has none of Portcullis' entries), how long caches may hold the old pin can't be known: it assumes 24 h from now and says until when (so a first flip of a domain that was never pinned — Traefik never registered — waits a day; the message says so and when it can go ahead). When `main-domain.env` never held an account URI (Portcullis never pinned), there is no old pin to wait out and no 24 h point. Where Portcullis doesn't manage the CAA (`DNS_CAA=false`, `DNS_PROVIDER=none` or a manual provider, or no credentials) a flip does no relax, no settle and no wait. **Every flip**, managed or not, first runs a public, credential-free check — would the new CA let a *new* account order at every resolver? — and refuses before anything changes when it wouldn't (it names the live pin; for an unmanaged setup: remove that pin at the provider, or run `dns setup` with `DNS_CAA=false`, then run it again after its TTL), when the lookup fails, or when a saved settle point is still in the future. A Traefik with no container at all (after `down`) needs no stop. The saved point is deleted only once a flip has finished: ACME_STAGING reverted mid-flip keeps it, and a pin written again (`up`'s tighten, `dns setup`) only moves it later (now + the old pin's TTL + 1 min), since caches may still hold the original pin. A stale point can delay a later flip, never hurry it. Traefik that won't stop fails the flip before the clear. The CA bundle is built before Traefik stops; the sentinel (`certs/.acme-staging-last`) is written only once Traefik runs on the new CA server, so any failure or interrupt (INT, TERM, HUP) before that starts Traefik again and leaves the flip pending. If the relax fails, hasn't settled, or the clear fails, it stops fail safe (exit 1, the flip stays pending, Traefik runs on its old account) and says when to run it again; an old pin stored with a TTL above 15 minutes is named as the cause, with the time after which a rerun goes through (or lower the CAA TTL at the provider first). **High availability** (`PORTCULLIS_HA=on`): Traefik has no ACME account; the flip is the front door's account switch in the same order: the relax, its settle and the public check first, with the front door's CA and account untouched (anything short of settled stops there, nothing changed); then the new CA goes into `.env` with a pending mark (`certs/.acme-ha-flip-pending`), and the next `./portcullis up` (or `upgrade`) moves the front door onto it through the chart, has it order with its new account and pins the CAA, then writes the sentinel. Reverting `ACME_STAGING` before that is a flip back: the same settle, then the next `up` finishes for the old CA (its account and certificate are kept, one per CA: an order or nothing, then the re-pin). The current certificate stays served throughout; nothing touches Traefik. `config apply` runs under the CLI lock |

It also writes `ACME_DNS_PROVIDER` (Traefik's lego provider: `hetzner-cloud`
becomes lego's `hetzner`), and refuses `DNS_PROVIDER=hetzner` with
`HETZNER_API_TOKEN` set or `hetzner-cloud` with `HETZNER_API_KEY` set
([DNS Configuration → Hetzner](../setup/dns.md#hetzner-legacy-dns-and-hetzner-cloud)).

It never writes `traefik/dynamic/tls.yml`: that file is static, and which apps
ask for a YubiKey or browser certificate follows the sign-in methods and templates in the
Hub ([TLS tier](auth-policies.md#traefik-tls-tier)).

Run `portcullis up` afterwards. It restarts Traefik and, when the bundle
changed, the two forward-auth services, which read it only at start-up (the
sha256 they last started with is kept in `certs/.ca-bundle.loaded`). See
[Certificates](../setup/certificates.md).

| Option | Meaning |
|--------|---------|
| `--bundle-only` | Only rebuild `certs/ca-bundle.crt` (system CAs + internal PKI chain + the LE staging root if `ACME_STAGING=true`) |

### config init

```
portcullis config init [--remote URL | --from URL]
```

Creates `config/`, a separate git repo for this instance's settings. It moves
`.env`, `docker-compose.override.yml` and `traefik/dynamic/local/*.yml` into
it and symlinks them back, so a `git pull` of Portcullis never conflicts with
your settings. Re-running it only refreshes the symlinks.

| Option | Meaning |
|--------|---------|
| `--remote URL` | Set `config/`'s git remote. Push it to a **private** repo: `.env` holds secrets |
| `--from URL` | Clone an existing config repo into `config/` (new machine) |

### dns plan

`portcullis dns --help`:

```
Usage: portcullis dns plan|setup|check [options]

  plan      Show the main domain's DNS plan: wanted vs live records, CAA, DNSSEC
  setup     Show the plan, confirm, write the records through the provider API
  check     Public checks only (no credentials); exit 1 on any problem
```

```
portcullis dns plan [--json]
```

The DNS plan of `PORTCULLIS_DOMAIN`: every record Portcullis wants
(`address`: A/AAAA for `<domain>` and `*.<domain>`; `caa`: `issue` +
`issuewild` for the ACME CA, pinned to Traefik's ACME account, DNS-01 only;
`nomail` with `DNS_NOMAIL=true`), what the provider holds and the public
resolvers (1.1.1.1, 8.8.8.8) answer, records under the domain that aren't
Portcullis', whether the CA would issue, and the DNSSEC state with the steps
left. Changes nothing.

| Option | Meaning |
|--------|---------|
| `--json` | The plan object ([contract §12.2](../guides/integration-contracts.md#122-api)) |

The output is a table (set, name, type, wanted, live, status), the steps
left under it (`→ …`), then a `CAA:` line (issuer, account or "CA-only (no
Traefik account yet)", "would issue: yes / NO") and a `DNSSEC:` line (state,
zone, the DS values). With an automated provider the plan also reads the
provider's records; otherwise it uses the public resolvers only. If Traefik's
ACME account exists but can't be read, it warns and shows the CA-only pin.

### dns setup

```
portcullis dns setup [--yes] [--dnssec] [--only address|caa|nomail|mail]
```

Shows the plan, asks to apply it (`--yes`: don't ask; required without a
terminal), writes the record sets through `DNS_PROVIDER`'s API with its
credentials from `.env`, waits until the public resolvers show the new
records **stably**, then runs [`dns check`](#dns-check). Each public
resolver is a pool of caches, so one clean answer isn't enough: the wait
ends when both resolvers showed the new records in 4 rounds in a row (10 s
apart, so at least 30 s) and every remaining TTL a resolver reported for an
old CAA answer has run out. It is bounded by the TTL the provider actually
stored (Porkbun raises 300 s to 600 s): up to that TTL + 1 minute, longer
while a resolver's answer shows it caches the old records longer, at most
15 minutes. When the bound is hit, the records **were written**: the
warning says "written; not yet stable at <resolver>", how long it may still
serve the old records and until when; `dns setup` then skips the check (a
stale cache would report Problems for records that are fine), says when to
run `dns check`, and exits 0. A failed write is a separate error (exit 1).
Right after the write it prints how long it will wait at most ("written;
waiting up to 11m0s for 1.1.1.1:53, 8.8.8.8:53 (TTL 600 s)"). When it
writes the caa set over a live Portcullis pin — removing it with
`DNS_CAA=false`, or replacing it — it saves a settle point
(`secrets/domains/relax/acme-relax.env`: the write + the old pin's TTL + 1 min,
never earlier than a saved one) that every later `ACME_STAGING` flip waits
for. Only then does it read the caa set's TTL first (the other sets'
TTLs say nothing about a pin, and its message is shown); when it can't
(a pin made by hand with an "auto" or zone-default TTL, or the read
failed), it saves 24 hours from now instead, and says so. That point is
saved before the write: if the write then fails, the flip still waits
it out; when no pin was actually replaced (check with `./portcullis dns
plan`), you may delete `secrets/domains/relax/acme-relax.env` by hand. The providers and their variables:

| Provider | Variables |
|----------|-----------|
| `cloudflare` | `CLOUDFLARE_API_TOKEN` |
| `porkbun` | `PORKBUN_API_KEY`, `PORKBUN_SECRET_API_KEY` |
| `route53` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_HOSTED_ZONE_ID` (optional) |
| `digitalocean` | `DO_AUTH_TOKEN` |
| `hetzner` | `HETZNER_API_KEY` (the legacy dns.hetzner.com API) |
| `hetzner-cloud` | `HETZNER_API_TOKEN` (DNS in the Hetzner Cloud API) |

Other providers (or `none`): it prints the records to create by hand and
exits 0. The credentials reach the domains image's dns tool on its stdin
only. A required variable that is empty fails before the tool starts, naming
the variable (never its value).

| Option | Meaning |
|--------|---------|
| `--yes` | Apply without asking |
| `--dnssec` | Also turn on DNSSEC signing (the whole zone; `cloudflare` only; others print the steps). Signing is never turned off |
| `--only SET` | Apply one record set: `address`, `caa`, `nomail` or `mail` (the wired mail provider's records through the Hub; mail must be on) |

Without `--only` it applies `address` and `caa`, plus `nomail` with
`DNS_NOMAIL=true`, plus `mail` while the mail slot is open: `dns plan`,
`dns setup` and `mail rotate` read the main domain's mail records and their
rules from the Hub (`hub mail dns-main`: the wired provider's records, as
the Hub validated them) and pass them to the dns tool on its stdin with
`MAIL_HOSTNAME` and the TLSA keys; the tool checks them again and adds
core's HELO SPF and, while the zone is `secure`, the TLSA record. With
nothing wired, the Hub failing or the TLSA state unreadable, `plan` /
`setup` leave the mail set out with a line saying why, and `--only mail` is
refused ("no mail provider is wired: nothing to write for --only mail"). With `DNS_CAA=false` the `caa` step removes the CAA
entries Portcullis wrote. If Traefik's ACME account can't be read, the live
CAA is left alone (`--only caa` is refused). There is no `--check` option:
use `dns check`.

### dns check

```
portcullis dns check [--json]
```

The plan from the public resolvers only (no credentials needed): A/AAAA,
the CAA pin (would the CA issue for Traefik's account?) and DNSSEC. Exits
1 when an item or the DNSSEC state is a problem.

| Option | Meaning |
|--------|---------|
| `--json` | The plan object ([contract §12.2](../guides/integration-contracts.md#122-api)) |

See [DNS Configuration](../setup/dns.md) for the record sets, CAA and DNSSEC.

---

## Vault and PKI

### vault init

```
portcullis vault init
```

Idempotent. It is run by `portcullis init`, `upgrade` and `restore`.

1. Starts the vault container if it is not running.
2. If Vault is uninitialised, runs `vault operator init` with **one** key share. The output goes to `secrets/vault-init.json` (`0600`). The unseal key goes to `secrets/vault-unseal/unseal-key` (`0640`, group of the vault user). That file is mounted read-only into vault, which auto-unseals on every start.
3. Unseals Vault if it is sealed and waits until the raft node is active.
4. Enables AppRole and writes the `portcullis-enroll` policy (`vault/policies/enroll.hcl`) and role. The enroll role-id and secret-id go to `secrets/enroll/` (`0640`, group 10002 = the enroll user), which is mounted read-only into enroll.
5. Writes the `portcullis-metrics` policy (`vault/policies/metrics.hcl`: read `sys/metrics`) and keeps a token with only that policy in `secrets/monitoring/prometheus/vault-token` for Prometheus ([monitoring profile](monitoring.md)). The token is recreated when it has less than a year left.

!!! warning "Keep an offline copy of `secrets/vault-init.json`"
    Losing it together with the host means losing the CA.

### vault unseal

```
portcullis vault unseal
```

Unseals Vault with `secrets/vault-unseal/unseal-key` if it is sealed. Vault
normally does this itself on every container start. Then it waits until Vault
is the active raft node, and exits non-zero if that doesn't happen.

### vault rotate-enroll-secret

```
portcullis vault rotate-enroll-secret
```

Same as `portcullis vault init`, but it always issues a new enroll AppRole
secret-id (`secrets/enroll/secret-id`) and destroys every previous one. The
enroll service picks it up on its next login.

### pki setup

```
portcullis pki setup [--force] [--with-server-cert]
```

Creates the internal certificate authority in Vault
([Certificates](../setup/certificates.md#internal-certificate-authority)):

- the root CA (10 years, `pki`) and two intermediates signed by it, 5 years each: the YubiKey certificate CA (`pki_int`) and the browser certificate CA (`pki_file`, CN `<domain> Browser Certificate CA`)
- the `client-cert` role on `pki_int` and the `browser-cert` role on `pki_file`, both with lifetime `CLIENT_CERT_TTL` (default `720h` = 30 days). The CN is taken from the caller, never from the CSR

It writes `certs/root-ca.crt`, `intermediate-ca.crt`, `yubikey-ca.crt`,
`browser-ca.crt`, `ca-chain.crt` (root + both intermediates: Traefik's
`protected-any` and `default` options), `ca-chain-yubikey.crt` (the
YubiKey CA alone, no root: Traefik's `protected` option; Go trusts every CA
in it as an anchor, so a root would also admit browser certificates) and Keycloak's
truststore (`certs/truststore/portcullis-ca-chain.pem`,
`portcullis-yubikey-ca.pem`, `portcullis-browser-ca.pem`), and enables CRL
auto-rebuild and delta CRLs on both intermediates.

It is idempotent:

- An existing CA is never replaced.
- Both roles are rewritten, so a new `CLIENT_CERT_TTL` applies to certificates issued from then on.
- Missing pieces (the browser certificate CA, CA files, truststore, server cert) are recreated. When the browser certificate CA is created or either chain file on disk is out of date, it rewrites both chain files and the truststore, and the next `up` restarts Traefik and Keycloak.
- A partial earlier run is redone.
- It refuses (exit 1) when the two intermediates would have the same CN.

If Vault has no CA but `certs/ca-chain.crt` exists (Vault data lost), it
refuses to create a new CA. Restore a backup, or use `--force`.

| Option | Meaning |
|--------|---------|
| `--force` | **Destroy** both CAs and create new ones. Every YubiKey and browser certificate stops working |
| `--with-server-cert` | Also issue a self-signed `*.<domain>` server cert (`certs/server.crt`, `server.key` `0640` group 0) for local dev and CI |

Admin token: `VAULT_TOKEN` if set, else the root token in
`secrets/vault-init.json`.

---

## Identity

### keycloak configure

```
portcullis keycloak configure [--wipe-realm]
```

Idempotent configuration of the `portcullis` realm after start, through the
admin API on `127.0.0.1:8080` (override with `KEYCLOAK_URL`):

- imports `keycloak/realm-export.json` if the realm does not exist
- points the LDAP federation at LLDAP (`LLDAP_BASE_DN`, `LLDAP_ADMIN_PASSWORD`); users and groups deleted in LLDAP are removed from Keycloak (hourly sync, `removeInvalidUsersEnabled`, the group mapper drops missing groups)
- sets `sslRequired=external`, `browserFlow=portcullis-universal`, an empty `acr.loa.map` (sign-in is decided by [templates](auth-policies.md), not levels), brute-force protection (10 failures, then 60 s more per failure up to 15 min, never permanent) and the passkey policy (direct attestation, any attachment, resident key and user verification required), then reads the realm back and fails when the passkey policy still differs (Keycloak keeps the old policy, answering success, when an update lacks `webAuthnPolicyPasswordlessRpEntityName`)
- offline sessions at most 30 days idle / 90 days total (the Hub sets shorter values on its AI clients); refresh-token rotation off
- rebuilds every top-level flow of the file whose tree changed: the browser flow with the sign-in extension's methods and template check ([Sign-in flows](auth-policies.md#sign-in-flows-in-keycloak)), the invite identity provider's first-login and post-login flows
- keeps `webauthn-register-passwordless` enabled and the two-factor `webauthn-register` disabled
- pushes the realm OTP policy for [authenticator apps](auth-policies.md#authenticator-app) (`totp`, `HmacSHA1`, 6 digits, 30 s, look-ahead 1, codes not reusable, initial counter 0), registers the `CONFIGURE_TOTP` and `delete_credential` required actions when the realm lacks them, enables them and sets their `max_auth_age` to 300 s, then reads everything back and fails on any difference
- the invite identity provider `portcullis-invite` (enroll; URLs and client secret from `secrets/enroll/invite-client-secret`) and the service-account client `portcullis-enroll` (view-users, manage-users)
- `lldap_admin` = realm-admin of the `portcullis` realm (realm console)
- pushes each certificate step's settings from the file onto its `portcullis-x509` execution, by alias: `x509-config` (YubiKey certificate, Vault's `pki_int` CRLs) and `x509-browser-config` (browser certificate, `pki_file` CRLs), with trust re-validation and the `clientAuth` EKU
- never touches the realm's events config (the Hub owns it: sign-in history)
- checks the sign-in executions' AMR reference values (max age 10 h), ensures the `amr` mapper and the sign-in extension's impersonation mapper (both on the `acr` scope; it fails unless exactly one `portcullis-impersonation` mapper is there) and the `groups` scope
- enables the `portcullis-impersonation-notice` required action (the person's notice after an administrator signed in as them); it fails when the realm lacks it (a fresh realm import has it) or it can't be enabled
- registers (when the realm lacks it) and enables the `portcullis-let-through` required action, last of all required actions (the "Let through" page with the gate rising after a sign-in); a failure only warns: people then go straight on to the app
- ensures the `email-unverified` scope (`email` claim, no `email_verified`) that Hub templates opt into with `keycloak_clients[].email_verified_claim: false`
- `portcullis-forward-auth`: the `acr`/`groups` scopes, no default acr, requires PKCE S256, the `auth.<domain>` callback (keeps the Hub's extra-domain callbacks), and the `portcullis-invite-client` scope (setup links work only through it; removed from every other client)
- applies the `PORTAL_DISPLAY_NAME` branding; it creates no user (every person comes from LLDAP)
- binds the realm's direct grant and reset-credentials flows to `portcullis-direct-grant` / `portcullis-reset-credentials` and turns direct access grants (the password grant) off on every client of the realm
- last, checks every way in and fails, naming each one, unless all refuse Keycloak-local accounts: the realm's browser, direct grant and reset-credentials flows; every identity provider's two flows (`portcullis-invite` must exist); every client's `browser` and `direct_grant` flow override; and no client with CIBA or standard token exchange on ([contracts §8.1](../guides/integration-contracts.md), "Directory people only"). An identity provider whose flows lack the check is disabled; `portcullis-invite` is enabled only once its flows are verified
- never touches the Hub's AI clients (`portcullis.hub.template` = `portcullis-ai`) or its `mcp:*` client scopes

| Option | Meaning |
|--------|---------|
| `--wipe-realm` | Delete the realm first and re-import it from the file (users' passkeys are lost; clients must then be re-registered with `portcullis oidc register`). Flow changes don't need it: they are rebuilt on every run |

### oidc register

```
portcullis oidc register
```

Creates the `portcullis-forward-auth` client. It also creates `headscale`,
`headplane` and `netbird-dashboard` when their `*_OIDC_CLIENT_SECRET` is set in
`.env`. Each client's secret in Keycloak is set to the value in `.env`, so
oauth2-proxy and Keycloak always agree. Idempotent.

After changing `FORWARD_AUTH_CLIENT_SECRET`, run this, then `portcullis up`.

---

### invite

```
portcullis invite <user> [--ttl DURATION] [--to hub|portal|URL] [--replace-keys] [--json]
```

Prints a one-time setup link for an LLDAP user. Opening it lets the user
register a passkey or security key (YubiKey) and signs them in: no password,
no other step. The link is single use, expires after `--ttl` (default 72h,
max 168h) and replaces the user's previous links. Pending links do not
survive a restart of the enroll container.

This is also how the bootstrap `admin` gets (or recovers) its key: the Hub
refuses invites for `admin`; only the server can issue them.

| Option | Meaning |
|--------|---------|
| `--ttl DURATION` | Go duration, e.g. `30m`, `24h` |
| `--to` | Where to land afterwards: `hub` (`https://hub.<domain>/`), `portal` (`https://<domain>/`, default) or an https URL on the domain |
| `--replace-keys` | Lost devices: first delete all of the user's passkeys, security keys and authenticator apps in Keycloak (every passkey kind: synced, device-bound and security key, and every `otp` credential) and sign them out everywhere. Without it the new key is added next to the old ones (a spare key) |
| `--json` | Print enroll's JSON (`{"url","expires_at"}`) |

---

### lldap-ui

```
portcullis lldap-ui
```

Break-glass access to LLDAP's own web UI. `directory.<domain>` redirects to
`people.<domain>` (LLDAP has no single sign-on), so LLDAP's UI is
reachable only from the server. The command prints the SSH tunnel to run on
your machine; then open `http://localhost:17170` and sign in as the LLDAP
admin (`LLDAP_ADMIN_PASSWORD` in `.env`). Under Kubernetes it is a
`kubectl port-forward` to LLDAP's Service on the server's loopback (port
`LLDAP_UI_PORT`, default 17170); it still checks that the `docker` command
exists. Use it for recovery only:
day-to-day, people and groups are managed in the Hub at `hub.<domain>` (admins) or `people.<domain>` (everyone, with per-request permission checks). Manual changes to rule-based groups in LLDAP are reverted by the Hub's evaluator and audited.

---

### signin reset-core

```
portcullis signin reset-core [--yes]
```

Recovery when no administrator can sign in to the Hub any more (a method
switched off, a template edited, or the Hub moved to a template nobody meets;
the Hub refuses such saves, but this covers the rest). It stops the Hub, runs
the Hub's own `hub signin reset-core` against its data in a one-off container
of the Hub's image, as the image's user (uid 10001, so nothing in the Hub's
data ends up owned by root), and starts the Hub again. The reset:

- puts the Hub and people.&lt;domain&gt; core pages on **Standard**;
- restores the built-in Standard rule (any passkey or any certificate) and
  enables it;
- switches Standard's methods back on (the passkey kinds and the YubiKey
  certificate);
- is audited `signin.reset_core` (actor `cli`) and prints what it changed.

Everything else (other templates, apps' picks, passwords) is kept. The
one-off container never becomes a Traefik target (`traefik.enable=false`). If
the reset fails, or the Hub can't be stopped, or you interrupt the command, the
CLI starts the Hub again; a failed reset then exits 1 with the Hub's exit
status, its own message and "the Hub was started again". Check its output and
the audit log for what, if anything, was saved.

Without `--yes` it asks you to type `reset`; with no terminal and no `--yes`
it refuses (exit 2). See
[Sign-in methods → Locked out of the Hub](auth-policies.md#locked-out-of-the-hub).

| Option | Meaning |
|--------|---------|
| `--yes` | Don't ask (for scripts and CI) |

---

## YubiKey and browser certificates

`cert revoke`, `cert list` and `cert sync` cover both kinds: YubiKey
certificates (the internal certificate authority's `pki_int`) and browser
certificates (`pki_file`). People create browser certificates themselves on
the [Sign-in page](auth-policies.md#browser-certificates); there is no CLI
command for them. `cert enroll` and `cert renew` need `ykman`, `openssl`,
`jq` and Vault access. Run them on the Portcullis host, or export
`VAULT_ADDR`/`VAULT_TOKEN`. The certificate CN is `<username>`.

| Environment | Meaning |
|-------------|---------|
| `PIV_PIN` | YubiKey PIV PIN. If unset, `ykman` prompts for it. Prompting is preferred, because a PIN given here appears on the `ykman` command line |
| `VAULT_TOKEN` | Admin token (default: root token from `secrets/vault-init.json`) |
| `VAULT_ADDR` | Default `http://127.0.0.1:8200` |

### cert enroll

```
portcullis cert enroll [--slot SLOT] [--ttl TTL] <username> [email]
```

Generates a new ECCP256 key pair on the YubiKey, overwriting the slot. It then
creates a CSR, has Vault sign it, and imports the YubiKey certificate into the
slot. It ends by naming the Sign-in page, `https://people.<domain>/signin`,
where the person renews it later.

| Option | Meaning |
|--------|---------|
| `--slot SLOT` | PIV slot (default: `$PIV_SLOT` or `9a`, Authentication) |
| `--ttl TTL` | Certificate lifetime (default: `$CLIENT_CERT_TTL` or `720h`). The Vault role caps it at `CLIENT_CERT_TTL` as of the last `pki setup` |

### cert renew

```
portcullis cert renew [--slot SLOT] [--ttl TTL] <username> [email]
```

Keeps the key already on the YubiKey and issues a fresh YubiKey certificate
for it. Same options as `cert enroll`. People can also renew their own on the
Sign-in page (see
[Certificates](../setup/certificates.md#lifetime-and-renewal)).

### cert revoke

```
portcullis cert revoke [--yes] <serial>
```

Revokes a YubiKey or browser certificate in Vault (it finds which CA issued
the serial), rotates that CA's CRL and rewrites the revoked-serial list that
group-gate checks on every request. Find serials with `portcullis cert list`,
on the person's Sign-in tab in the Hub, or on their Sign-in page. This is how
an administrator's certificate is revoked: the Hub refuses it.

| Option | Meaning |
|--------|---------|
| `-y`, `--yes` | Do not ask for confirmation |

### cert list

```
portcullis cert list [--all]
```

Lists issued YubiKey and browser certificates: serial, KIND (`YubiKey` or
`Browser`), CN, status and expiry. `expiring` means fewer than
`CERT_EXPIRY_WARN_DAYS` (default 7) days are left.

| Option | Meaning |
|--------|---------|
| `--all` | Include revoked certificates |

### cert sync

```
portcullis cert sync
```

Rewrites `certs/revocation/revoked-serials.txt` atomically from Vault's lists
of revoked serials of both CAs (`pki_int` and `pki_file`, the union). If
either cannot be queried (sealed, bad token, unreachable),
the file is left unchanged and the command fails. It never "un-revokes" by
writing an empty list.

---

## VPN

The VPN service `wg` and the built-in WireGuard VPN, the VPN mode of the
core pages, and built-in devices from the host. The guide is
[VPN-only access](vpn.md); the interfaces are in
[contracts §16](../guides/integration-contracts.md#16-vpn-and-the-wg-service-new-vpn).

```
Usage: portcullis vpn <subcommand>

  init          Set up the VPN service (wg) and the built-in VPN
  mode          Which core surfaces are VPN-only: apps, admin or server
  builtin       Switch the built-in VPN on or off (the edge keeps running)
  add-device    Make a built-in VPN device for a person (config + QR here)
  devices       List VPN devices (every provider)
  revoke        Remove a built-in VPN device
```

`vpn init`, `vpn mode admin|server` without `--force`, `vpn add-device`,
`vpn devices` and `vpn revoke` talk to the Hub (inside the Hub container, over its control socket; the audit actor is
`host`). It waits up to 120 s for a Hub that was just restarted to answer,
refuses at once a Hub that is missing, stopped or unhealthy, and changes
nothing when the Hub never answers.

### vpn init

```
portcullis vpn init [--builtin on|off] [--port N] [--subnet CIDR]
```

Sets up the VPN service (compose profile `wg`): the edge that wired VPN
providers reach Traefik through, and the built-in WireGuard VPN for people
(userspace WireGuard: no capability, no TUN device). Adds `wg` to
`COMPOSE_PROFILES`, writes `PORTCULLIS_VPN_BUILTIN`, `PORTCULLIS_VPN_PORT`
and `PORTCULLIS_VPN_SUBNET`, generates the built-in VPN's key (once;
`secrets/wg/people.key`, never printed) and starts `wg`, Traefik and the Hub.
The Hub must be running (`./portcullis up` first): it answers which Local
networks and provider ranges the subnet must not overlap. `vpn init` waits up
to 120 s for that answer (a Hub that just restarted), and refuses, writing
nothing, when it doesn't come.

The subnet must not overlap a Docker network, Docker's default address pools
`172.16.0.0/12` and `192.168.0.0/16` (Docker allocates networks, app
instances' too, from them), under rootless Podman Podman's pools
`10.88.0.0/16` and `10.89.0.0/16`, Portcullis' core and VPN networks, the
reserved link subnet `10.214.0.0/24`, a Local network you entered in the Hub
or a wired provider's range; a free /22 in `10.213.0.0/16` is suggested
(`Try: ./portcullis vpn init --subnet …`). A subnet inside the Hub's default
Local networks only warns: those never count for VPN-only access.

| Option | Meaning |
|--------|---------|
| `--builtin on\|off` | The built-in VPN (default `on`) |
| `--port N` | Its UDP port (default `51820`; open it in your firewall) |
| `--subnet CIDR` | Its tunnel network (default `10.213.0.0/22`; an IPv4 network /8–/30 without host bits) |

Re-running it is safe: the key is generated only when the key file is
empty, and the current port and subnet are kept unless you pass new ones.

### vpn mode

```
portcullis vpn mode apps|admin|server [--force] [--public-enrol true|false]
```

Which core surfaces answer only over the VPN (Traefik's `vpnsecure`):

| Mode | VPN-only |
|------|----------|
| `apps` | none (the default; apps choose per instance in the Hub) |
| `admin` | the Hub, Keycloak's console, LLDAP, the Traefik dashboard, Grafana and the MCP endpoints |
| `server` | everything but the enrolment surfaces (sign-in pages, setup links, people.&lt;domain&gt;/vpn/), and those too with `--public-enrol false` |

Writes `PORTCULLIS_VPN_MODE`, `PORTCULLIS_VPN_PUBLIC_ENROL` and the routers'
entrypoint classes (`PORTCULLIS_EP_*` and `PORTCULLIS_WEB_*`), then recreates
core. A VPN-only core page answers `/vpn-required` on the internet. `admin`
and `server` refuse unless an administrator's VPN device was online in the
last 10 minutes (the Hub checks; on the built-in VPN or a hook provider);
`--force` skips that check. Without `--public-enrol` the current value is kept
(default `true`).

`vpn mode apps` is the break-glass: it works with `wg`, every VPN provider and
the Hub down. See [VPN-only access → Break-glass](vpn.md#break-glass-and-the-lock-out-guard).

| Option | Meaning |
|--------|---------|
| `--force` | Skip the check for an administrator's device |
| `--public-enrol true\|false` | In `server` mode, keep the enrolment surfaces on the internet (still behind sign-in) |

### vpn builtin

```
portcullis vpn builtin on|off
```

Switches the built-in VPN on (a key is generated if there is none) or off
(the key file is emptied: its devices stop working). The edge, and every
wired VPN provider, keeps running. Recreates and restarts `wg`. Refused
before `vpn init` ("the VPN service isn't set up").

### vpn add-device

```
portcullis vpn add-device <user> <name>
```

Makes a built-in VPN device for `<user>` named `<name>` (one line of 1–64
characters): the key pair is generated in the `wg` container, only the public
key goes to the Hub (which assigns the address), and the WireGuard config and
a QR code are printed here, once. The private key is never stored and never
on a command line. The person must be an enabled person in the VPN users
group, under the devices-per-person limit; the device expires after the
Hub's device expiry. `wg` must be running.

### vpn devices

```
portcullis vpn devices [--user U] [--json]
```

Lists VPN devices of every provider (or one person's), with no key material:
ID, user, name, provider, address, last seen and expiry. `--json` prints the
Hub's answer as is.

### vpn revoke

```
portcullis vpn revoke <device-id>
```

Removes a built-in VPN device; `wg` drops its peer at once and closes its
open connections. Its address is quarantined for 7 days. Marketplace devices
are removed in their app.

## Servers

The link role on the primary and the `worker …` commands on a worker
server. The guide is [Multiple servers](servers.md); the interfaces are in
[contracts §17](../guides/integration-contracts.md#17-servers-new-multiple-servers).

```
Usage: portcullis link <subcommand>

  init          Set up the link role: the tunnel worker servers dial out to
  status        The link role and each worker server's last handshake
```

```
Usage: portcullis worker <subcommand>

  join          Join this host to a primary as a worker server (the code on stdin)
  status        The agent's state and its containers
  upgrade       Pull the agent's images and restart it
  leave         Take this worker's apps down and wipe its identity
  stop          Stop one app instance here (break-glass)
  start         Start one app instance here again
```

`link …` runs on the primary; `worker …` on a primary is refused. On a
worker (`PORTCULLIS_ROLE=worker` in `.env`) every command except `worker …`,
`help`, `version`, `status` (which shows `worker status` there) and
`--help` refuses: "this host is a Portcullis worker: use ./portcullis
worker …".

### link init

```
portcullis link init [--port N]
```

Sets up the link role of the VPN service (compose profile `wg`): the
WireGuard server worker servers connect out to, on its own UDP port and the
fixed tunnel subnet `10.214.0.0/24`. Adds `wg` to `COMPOSE_PROFILES`, writes
`PORTCULLIS_LINK=on` and `PORTCULLIS_LINK_PORT`, generates the link's
WireGuard key and TLS key (once; `secrets/wg/link.key` and `link-tls.key`,
never printed), has Vault sign its `link.control` certificate (`pki_node`;
renewed by `up` and `upgrade` at a third of its life left) and starts `wg`,
Traefik and the Hub. Then add servers in the Hub (Settings → Servers) and
run `./portcullis worker join` on each.

The Hub must be running (`./portcullis up` first): `link init` refuses when
`10.214.0.0/24` overlaps the built-in VPN's subnet, a Portcullis core
network, a Docker network, a Local network you entered in the Hub or a wired
provider's range (the Hub's default Local networks only warn). It also
refuses the built-in VPN's port. Not available on Kubernetes ("servers need
a Docker or Podman primary").

| Option | Meaning |
|--------|---------|
| `--port N` | Its UDP port (default `51821`; open it in your firewall) |

Re-running it is safe: the keys and the certificate are made once.

### link status

```
portcullis link status [--json]
```

The link role (up, port) and each worker server's tunnel address and last
handshake; a server silent for more than 3 minutes is offline (exit 1). A
server that never shook hands (still enrolling) is a warning. The same lines
are the **Servers** block of [`status`](#status) (`servers{}` in `--json`).

### worker join

```
portcullis worker join [--runtime docker|podman] [--force]
```

Joins this host to a primary as a worker server. Get a join code in the
primary's Hub (Settings → Servers → Add server), then paste it when asked,
or pipe it in:

```bash
./portcullis worker join < code.txt
```

The code is a secret and valid for 15 minutes, once: it is never accepted
as an argument (exit 2: "the join code is a secret: paste it when asked, or
pipe it in"). `join` writes `.env` (`PORTCULLIS_ROLE=worker`, the runtime,
`PORTCULLIS_WORKER_DATA` = this checkout's `worker-data/`), starts the agent
and its socket proxy (project `portcullis-worker`) and waits up to 5 minutes
for the primary to enrol it. The worker needs no inbound port: it dials out
to the primary's link port (UDP).

Refused, before anything is written: on a primary, on Kubernetes, when this
worker already has an identity (pass `--force` to join again), when a
folder root (`PORTCULLIS_WORKER_BIND_ROOTS`, default `/srv:/mnt:/media`)
doesn't exist, and when the checkout is inside a folder root or under
`/root` (the agent, uid 10008, can't traverse it: use e.g.
`/opt/portcullis`).

| Option | Meaning |
|--------|---------|
| `--runtime docker\|podman` | The container runtime (default: Docker if its engine answers, else rootless Podman) |
| `--force` | Join again over an existing identity |

### worker status

```
portcullis worker status [--json]
```

The agent's state (`enrolling`, `ready`, …), its server id and tunnel
address, and the worker's containers. Exit 1 unless the agent is ready and
healthy.

### worker upgrade

```
portcullis worker upgrade
```

Pulls the agent's images (`AGENT_IMAGE`) and restarts it; the folder-root
binds and the host facts the agent reads are written again. With host care
on, it first puts the checkout's `hostcare` program in place, as
[`upgrade`](#upgrade) does on a primary (step 0), keeping host care's
settings; a refusal there names `./portcullis worker upgrade`. The Hub never
upgrades an agent remotely; it accepts an agent of its own minor version or
one behind (doctor `server_agent_outdated`), and refuses lifecycle calls to
any other (`server_agent_incompatible`).

### worker leave

```
portcullis worker leave [--yes]
```

Takes every app instance placed here down (their volumes stay), wipes the
worker's identity, takes the agent down and removes `worker-data/` (after
you type `leave`; `--yes` skips it). Remove or revoke the server in the
primary's Hub too.

`leave` doesn't touch [host care](host-care.md). If it is still on, `leave`
warns "host care is still on on this host (its units, config and state
remain): run ./portcullis host disable" and still exits 0.

### worker stop, worker start

```
portcullis worker stop <instance>
portcullis worker start <instance>
```

Break-glass on the worker: stop one app instance (compose project
`portcullis-<instance>`), and start it again. The primary keeps routing to
it, and nothing changes in the Hub.

## Mail

The [mail slot](../setup/mail.md) and its wired provider. Day-to-day work is
on [Mail operations](mail.md); the interfaces are in
[contracts §19](../guides/integration-contracts.md#19-mail-provider-api-new-mail-provider).
Every `mail` command refuses on Kubernetes ("mail isn't available on
Kubernetes yet (Docker or rootless Podman only)"). `status`, `test`, `dkim`,
`cert`, `rotate` and `export` refuse while the slot is closed ("mail is off:
./portcullis mail enable"); `disable` then says "Mail is already off.". The provider is driven through the Hub (`hub mail <command>` in
the Hub container, on its host control socket): the CLI execs into no mail
container except for `mail export`. A command that starts a Hub operation
(install and wire, unwire, a provider restore) waits for it to end
(`MAIL_OP_WAIT` seconds, default 1800) and succeeds only when it did.

```
Usage: portcullis mail <subcommand>

  enable        Open the mail slot (certificate) and wire the mail provider
  disable       Unwire the provider (drains every domain first) and close the slot
  status        Mail status: the provider, its checks, the certificate, TLSA, the timer
  test          Send a signed test message from the postmaster account
  dkim          dkim rotate <domain>: a new DKIM key now
  cert          Issue or renew the mail certificate (below 30 days)
  rotate        The daily step: certificate, TLSA, the main domain's records
  schedule      schedule --systemd: install the daily timer
  export        Export a former account's mailbox as mbox
  restore-hold  restore-hold clear: lift a core restore's stale hold on the provider
```

### mail enable

```
portcullis mail enable [--hostname H] [--lan-only true|false] [--provider stalwart|none] [--yes]
```

Opens the mail slot ([contracts §19.1](../guides/integration-contracts.md#191-the-slot-networks-volumes-files-and-the-override)):
writes `PORTCULLIS_MAIL=on`, `MAIL_HOSTNAME` (default `mail.<domain>`) and
`MAIL_SUBMISSION_LAN_ONLY`, issues the mail certificate through your DNS
provider (`mail-cert`), restarts the Hub (and the domains service) with the
slot open, then, unless `--provider none`, prints what the provider may do
(the warning of [Setup → Turn mail on](../setup/mail.md#turn-mail-on)) and
installs and wires it (default `stalwart`, from the default source) once you
type its instance id: "Type the instance id (stalwart) to make it the mail
server:" (`--yes` accepts it; without a terminal and without `--yes` it
refuses: "type the instance id to confirm: run this on a terminal, or pass
--yes"). An instance that is already the wired provider is left alone
("stalwart is already this server's mail provider."). Idempotent. It ends
with "Mail is on. DNS: ./portcullis dns setup (&lt;host&gt;'s address now;
the mail records once the provider has its first document, then the daily
timer keeps them); status: ./portcullis mail status" and offers to install
the daily timer.

| Option | Meaning |
|--------|---------|
| `--hostname H` | The mail server's name (a lowercase host name, e.g. `mail.example.com`). A change is recorded (`secrets/mail/former-hostnames`): only recorded former names are cleaned up in DNS |
| `--lan-only true\|false` | Mail passwords work only from the Hub's Local networks (refused under rootless Podman: "LAN-only needs the real client address; rootless Podman rewrites it") |
| `--provider stalwart\|none` | The provider to install and wire (default `stalwart`); `none` opens the slot only: wire one in the Hub (the instance's Mail tab) |
| `--yes` | Accept the typed confirmation and install the daily timer without asking |

Refused with a DNS provider Portcullis can't write ("mail needs a DNS
provider Portcullis can write (see setup/mail.md): DNS_PROVIDER=&lt;name&gt;"),
with `MAIL_IPV6` in `.env` ("MAIL_IPV6 isn't supported yet: remove it from
.env"), and on rootless Podman unless `net.ipv4.ip_unprivileged_port_start`
is at most 25 (the message gives the `sysctl -w` line). `up` and `upgrade`
apply the same refusals while the slot is open, and issue the mail
certificate when `mail_tls` has none.

### mail disable

```
portcullis mail disable [--yes] [--force]
```

Unwires the mail provider through the Hub (it asks first; `--yes` doesn't):
every mail domain drains first (MTA-STS mode none for its `max_age`, then
the MX goes), and the command says "Every mail domain is draining: …" and
"Run ./portcullis mail disable again once ./portcullis mail status says
every domain is off." Run it again then: once the Hub reports every domain
off, it withdraws the main domain's mail records (with `DNS_NOMAIL=true` the
null-mail records come back in the same run), closes the slot
(`PORTCULLIS_MAIL=off`), removes the certificate metric and restarts the
Hub. `--force` unwires now (senders with a cached MTA-STS policy may bounce
mail). Nothing wired is "already unwired". The provider instance and its
data are kept, and so are `MAIL_HOSTNAME`'s A record and its CAA pin (a
known limitation: delete them by hand), the slot's networks and
`mail_slot`; it reminds you to disable the daily timer.

### mail status

```
portcullis mail status [--json]
```

Mail status: the provider and its checks (the Hub), the certificate, TLSA,
the timer, the client-address mode. In order: the wired provider (instance,
label, version) or "no mail provider is wired: wire one in the Hub (Settings
→ Mail)"; a void owed or a hold; "the mail provider isn't reachable"; "the
Hub's document: generation N, applied M"; every provider check that isn't
ok; the certificate's expiry (from the metric `mail rotate` writes); the
TLSA phase and the keys it publishes (and a step due at the next `mail
rotate`); the daily timer; whether client addresses are preserved or
rewritten; LAN-only. Exit status 1 on a problem (the Hub not answering,
nothing wired, a void owed, a hold, the provider unreachable, the expiry
unknown, a Problem check). `./portcullis status` shows the same block
("Mail"; `--json` key `mail`, absent with the slot closed).

### mail test

```
portcullis mail test --to <address>
```

Sends a DKIM-signed test message from the first postmaster account
(`<user>@<primary domain>`, the provider's `test` action) and prints its
queue id; open its headers and check `Authentication-Results`
([Testing your install](mail.md#testing-your-install)).

### mail dkim rotate

```
portcullis mail dkim rotate <domain>
```

Makes a new DKIM key pair for the domain now (the provider's `dkim-rotate`
action). It goes active once both public resolvers serve it: for the main
domain at the next `mail rotate` (or `dns setup --only mail`), for an added
domain when the Hub publishes it.

### mail cert

```
portcullis mail cert
```

Issues or renews the mail certificate (renewal below 30 days); on a change
the Hub gets the keys and reloads the provider.

### mail rotate

```
portcullis mail rotate [--next-key]
```

The daily timer's step: certificate, the TLSA rollover, the main domain's
mail records. `--next-key` starts a mail key rollover (both TLSA records
published; the timer switches after 2×TTL + 1 day). In order:

1. `mail-cert` (renewal below 30 days);
2. the TLSA rollover step that is due. The **switch** to the next key waits
   until its TLSA record has been seen on every authoritative server of the
   zone for at least the TTL (with a DNS provider Portcullis can't write,
   until you have published it); the **drop** of the old key waits for a
   serving provider that confirms it serves the key that stays ("The TLSA
   drop waits for a serving mail provider (it must confirm the key that
   stays).");
3. the certificate metric;
4. the main domain's mail set through the dns tool, from the Hub's validated
   records; with nothing wired the main domain's mail records are withdrawn
   ("No mail provider is wired: the main domain's mail records are
   withdrawn."), and any other Hub failure fails the step and leaves the
   published records as they are;
5. the keys to the Hub, which reloads a serving provider ("No mail provider
   is serving: its keys reach it when it is." otherwise).

### mail schedule

```
portcullis mail schedule --systemd [--out DIR]
```

Writes `portcullis-mail.service` and `portcullis-mail.timer` (daily, up to an
hour's random delay, catching up after downtime) to `backups/systemd/` (or
`DIR`) and prints how to install them: system units as root under Docker,
user units (lingering on) under rootless Podman.

### mail export

```
portcullis mail export <former-id> [--out FILE]
```

Exports a former account's mailbox (`former-<uuid>`) as mbox, mode 0600,
under `backups/mail-export/` (or `FILE`, which must not exist): the wired
provider's export command from its `mail:` block, run in its container with
`{former_id}` replaced (never through a shell). Refused with "no mail
provider is wired" or "the mail provider has no export". Nothing is left
behind when it fails.

### mail restore-hold clear

```
portcullis mail restore-hold clear [--yes]
```

A core restore holds the mail provider (`hub_data/mail-restore-pending`:
the Hub refuses to start it) until `hub mail restore` restored it from the
backup's archive. When that restore can't run, this lifts the hold. It
starts nothing: the provider stays stopped until you start it (its Mail
tab's Retry), and then runs on what its volumes hold now, maybe nothing.
Type `clear` to confirm (`--yes`: no prompt, for scripts). Logged (on stdout
and in the system log). With no hold it says "No mail restore hold." See
[Backups → Restore](backups.md#restore).

## SSH

SSH access ([SSH Access](ssh-access.md)) needs two Vault mounts, `ssh_user`
(user certificates, capped at 12 h) and `ssh_host` (host certificates, 90
days). [`vault init`](#vault-init) and [`pki setup`](#pki-setup) create
them (idempotent); an existing mount with another cap or CA key type stops
`pki setup` with its name instead of being re-created. [`status`](#status)
shows an SSH block: the mounts and caps, both CA fingerprints and the
managed hosts with their last sync (`--json`: `ssh{}`; the textfile metric
`portcullis_ssh_ca_ok`). `HUB_CLI_PROXY_SECRET`, the CLI router's own proxy
secret, is generated by `init` and rotated like `HUB_PROXY_SECRET` (empty it
in `.env`, then `./portcullis upgrade`).

### ssh enroll-self

```
./portcullis ssh enroll-self [--no-ssh] [--ca-file <pem>] < code.txt
```

Makes this Portcullis server a managed SSH host. First add it in **Hub → SSH
access → Hosts → Add host** (any host group) and save the one-time code in a
file. The command copies the `portcullis` binary out of the running Hub
container (nothing downloaded), installs it root-owned as
`/usr/local/bin/portcullis` (`sudo`; the root service it sets up refuses any
binary a non-root user could replace) and runs `portcullis host enroll` with
the code on standard input. The code is never a command-line argument.
`--ca-file` trusts an extra CA for `people.<domain>` (a test server on
staging certificates). `--no-ssh` does nothing and exits 0 (for scripts that
call it unconditionally).

### ssh breakglass-cert

```
./portcullis ssh breakglass-cert (--user <name> | --account <name>) --host-group <hg> --ttl 1h --key <pub file> [--note <text>]
```

For when the Hub is down and Vault is up: signs a user certificate for a
person's own account (`--user`: principal `u:<name>@<hg>`) or a shared
account (`--account`: `s:<name>@<hg>`) directly on `ssh_user/sign/hg-<hg>`
with the root token from `secrets/vault-init.json` (or `VAULT_TOKEN`; handed
to the Vault container by name in its environment, never on a command line),
key id `pc-breakglass:<note>` (default `breakglass`), and prints it. `--ttl`
is 5m to 12h; the principal must be in the host group's Vault role (the Hub
writes the roles from its grants). The key file is one public key line
(ed25519, ECDSA P-256 or their security-key forms). Every use is appended to
`secrets/ssh/breakglass.jsonl` (0640, group 10001); the Hub records it in its
audit (`ssh.certificate.breakglass`) and raises a doctor warning at its next
start.

## Host care

[Host care](host-care.md) is optional and off by default: OS updates, the
reboot policy and health checks of this server. Each server is turned on by
itself, on that server; a worker too.

`./portcullis host` runs as the operator (the account that runs
`./portcullis`) and does the root steps through `sudo`. When there is no root
(not root, `sudo -n` refused, no terminal for a password), `enable` and
`disable` change nothing, print the exact commands to run, and exit 1. Run as
root, the other commands do the root steps directly, but **`enable` refuses
to run as root**: host care runs `./portcullis` as the operator and records
that account. Argument errors exit 2; `--help` works without `.env`.

On a worker, the status is in the agent's `worker-data/hostcare`, which only
root can read: `host status` and `status` read it through `hostcare status
--json`, as root or with `sudo -n` (never a password prompt).

### host enable

```
./portcullis host enable [--mode A|B|C] [--window SPEC] [--grace DAYS] [--all-updates | --security-only]
```

Turns host care on for this host. It needs systemd and a
[supported distribution](host-care.md#where-it-runs).

| Option | Default | Meaning |
|--------|---------|---------|
| `--mode A\|B\|C` | `C` | A: reboot in the window. B: never on its own, remind. C: remind, then reboot in the first window after the grace period ([When it reboots](host-care.md#when-it-reboots)) |
| `--window SPEC` | `sun@03:00+120` | `<days>@<HH:MM>[+<minutes>]`, in the server's time zone. `<days>`: `daily` or a comma list of `mon` … `sun`; minutes 60–360 (default 120). Examples: `daily@04:30`, `sat,sun@02:00+180` |
| `--grace DAYS` | `14` | 1–90 |
| `--security-only` | yes | Install security updates only |
| `--all-updates` | | Install all updates |

On a single server, primary or worker, the options set this server's
settings; an option you leave out gets its default, also when you run
`enable` again. A later change in the Hub replaces them. To move host care to
a new checkout's program you don't need `enable` again:
[`upgrade`](#upgrade) (and [`worker upgrade`](#worker-upgrade)) replace it
and keep the settings. `enable` builds the
`hostcare` program from the checkout, records and changes the package
manager's configuration ([What enable changes](host-care.md#what-enable-changes)),
runs host care once, enables the units, and on a single server or primary
recreates the Hub with host care's folder. It ends with "Host care is on:
mode …, window …, grace … days, … updates".

- **A failed first `enable`** puts back everything it changed and removes
  host care again, or, when it can't tell that nothing was changed, keeps its
  record and says to run `./portcullis host disable`.
- **A failed second `enable`** (host care already on) rolls nothing back:
  host care stays on, and the first record is kept, so a later `disable`
  still restores the server as it was before the first `enable`.

On the Kubernetes install host, `enable` turns this node on through
`nodeagent`, and the options go to the cluster's settings
([Host care on Kubernetes](host-care.md#host-care-on-kubernetes)). On a node
that is already on it prints "host care is already on" and changes nothing.
Exit 6 means a host-care run or another enable or disable was still going:
nothing was removed. Another Kubernetes node is turned on on that node itself;
`--node` is refused here.

### host disable

```
./portcullis host disable [--node ID | --all-nodes]
./portcullis host disable --hub-only
```

Turns host care off and restores the package manager's configuration exactly.
On a single server, primary or worker, in this order:

1. It stops the timer and the request path, so no new run starts, and waits
   for a run that is going, at most an hour. **A run is never stopped**: past
   the hour, on an interrupt or a state it can't read, it starts the timer
   and path again and exits 1 with nothing else changed. Then it disables
   the units.
2. A single server or primary recreates the Hub without host care's folder
   (on a stopped stack this starts the Hub alone).
3. `hostcare disable` puts back the recorded units with every timer kept
   stopped, waits (at most an hour) until the distribution's automatic
   update service is idle, and only then restores the files, removes the
   packages `enable` installed, starts the timers that were active, and
   removes host care's folders and state.
4. It removes the program, its configuration and the units.

It ends with "Host care is off; the package-manager configuration is as it
was before enable". With nothing left it prints "host care is already off".

If it stops on the way, run it again: it continues with what is left. An
interrupted `disable` leaves the units disabled and says whether the package
manager's configuration is still host care's or already restored
([An interrupted disable](host-care.md#an-interrupted-disable)). If the record
of the old configuration is damaged, it stops and says what to fix; if the
record is gone, it removes host care, says the configuration was not
restored, and exits 1.

| Option | Meaning |
|--------|---------|
| `--node ID` | Kubernetes install host: turn host care off on that node. It acts at its next poll, within 5 minutes; the command doesn't wait |
| `--all-nodes` | Kubernetes install host: turn it off on every node, this one included. It doesn't wait either: check with `host status` |
| `--hub-only` | Single server or primary only, no root: recreate the Hub without host care's folder. The operator's step when `sudo` fails and the root commands are printed; allowed only while host care is being turned off or is off |

On the Kubernetes install host, plain `disable` turns this node off: first
through the Hub (nodeadm records who and when, bounded at 60 s), then on the
node itself. If the Hub's off fails, the local disable still runs and the
command exits 1 at the end. If a host-care run is still going on the node,
it exits 1 and says to wait for it (`journalctl -u
portcullis-nodeagent-hostcare`) and run `disable` again. On another node run
`sudo /usr/local/lib/portcullis/nodeagent hostcare disable` there.

`--node` and `--all-nodes` together, or either one off the Kubernetes install
host, exit 2.

### host status

```
./portcullis host status [--json]
```

Prints the Host block: mode, window and grace, pending and held updates, the
reboot (scheduled, postponed with the reason, or held), every kernel error
group and every check that isn't ok. A report more than 2 h old is marked
stale. An installed program older than (or different from) the checkout's
is a problem line naming `./portcullis upgrade` (`./portcullis worker
upgrade` on a worker). While host care is off it is one line saying so. On
the Kubernetes install host it shows every node, this one first.

[`status`](#status) shows the same block, with at most 5 kernel groups. Host
care's findings never change the exit code of `./portcullis status`.

| Option | Meaning |
|--------|---------|
| `--json` | `{"enabled", "status", "stale", "problems"}`; on the Kubernetes install host `{"nodes": [{"node", "enabled", "status", "last_off"}]}` from the Hub |

### host run

```
./portcullis host run
```

Runs host care's hourly check now (root through `sudo`). A run can reboot the
server if a reboot is due. The exit code is `hostcare`'s: 0 the run finished
(findings are in the status), 1 a step failed, 6 "a host care run is already
going". With host care off it exits 1: "host care is off (./portcullis host
enable)".

### host reboot

```
./portcullis host reboot [--at window|now]
```

Asks for a reboot, also in mode `B` (root through `sudo`).

| Option | Meaning |
|--------|---------|
| `--at window` | In the next window (default). The request expires at the end of the first window that starts after it |
| `--at now` | At once, without waiting for the window. The request expires after 6 h |

A reboot asked here is never held by host care's own 24 h limit, and needs no
24 h announcement; every other [step](host-care.md#when-it-reboots) applies.
It counts as the last reboot, so a later automatic or Hub-requested one waits
24 h. On a single server, primary or worker the run starts at once. On the
Kubernetes install host it still waits for nodeadm's maintenance window and
its once-per-24 h limit, and `nodeagent` acts on it at its next round. Any
failure exits 1.

### host clear-hold

```
./portcullis host clear-hold
```

Clears a boot-loop hold after an unhealthy reboot (root through `sudo`). Find
and fix the cause first: [`host status`](#host-status) shows why the hold was
set. The clear is stored, and the next run applies it; with no hold it prints
"no hold is set". On a Kubernetes node other than the install host, run
`sudo /usr/local/lib/portcullis/hostcare clear-hold --actor <you>`. Any
failure exits 1.

### The hostcare program

`/usr/local/lib/portcullis/hostcare` is the root program the commands above
drive. You need it directly only on a Kubernetes node that isn't the install
host.

| Exit | Meaning |
|------|---------|
| 0 | Done |
| 1 | Failed (it says what) |
| 2 | Usage |
| 3 | Unsupported host |
| 4 | Not root |
| 5 | Its configuration is missing or invalid |
| 6 | Another `hostcare` is running |

`hostcare status` exits 1 when there is no status yet or it can't be read, and
never 5. `request` and `clear-hold` only store a request for the next run, so
they never wait for a run that is going.

## Kubernetes

### kube check

```
portcullis kube check
```

Kubernetes only ([Kubernetes](kubernetes.md), experimental). Re-checks the
apps namespace's Pod Security labels and the thirteen admission bindings, and
writes the result into the ConfigMap `portcullis-cluster-check`
(`checked_at`, `ok`, `why`), which the Hub reads. The Hub refuses every
runtime operation while the check failed or is more than 24 h old. `up`
writes it too.

`init` installs `portcullis-kube-check.timer`, which runs this every 6 h
(system units in `/etc/systemd/system`, as root or through `sudo`; the
service runs as the operator and, when this host runs k3s, after and
requiring `k3s.service`). Without systemd, or when the install fails,
`init` warns and prints the manual steps: then run `kube check` at least
every 20 h yourself. [`status`](#status) warns once the check is 20 h old.

Exit status: 0 the check passed, 1 it failed (the reason is printed and
recorded for the Hub). On another runtime it exits 1.

### kube params-sync

```
portcullis kube params-sync
```

Kubernetes only. Turns the cluster addresses `nodeadm` writes (ConfigMap
`portcullis-cluster-addresses`: every node, pending node and node being
removed) into the admission params: when the computed params generation
differs from the active one, it runs the create-before-delete swap and its
probe, then records the proven generation in `portcullis-admission-active`,
which `nodeadm` reads before it gives a joining node its k3s material. It is
the only writer of the admission params besides `up` / `upgrade`;
`portcullis-kube-params.timer` runs it every 30 s on the install host, so
joins wait while that timer is down. A document that doesn't parse, a node
without a mesh address or an address outside the mesh changes nothing
(exit 1).

### node add

```
portcullis node add <id> [--role server|agent] [--class small|home|cloud] [--site <site>]
                         [--public-endpoint <ip>:<port>]
```

Kubernetes only. Has the Hub make a join code for the cluster node `<id>`
(its Kubernetes name, `^[a-z][a-z0-9-]{0,30}$`): the same as **Servers →
Add server** in the Hub, audited as `server.add` by actor `host` (the Hub's host control socket, like every host twin). Role and
class default to the Hub's suggestion, site to `main`.

`--public-endpoint`: the node is behind NAT and its router forwards a UDP
port to its UDP 51830 (the node mesh): the router's public IPv4 address and
that port. The first node of a site needs one reachable on UDP 51830 (a
cloud node, or one forwarded port); the Hub offers this endpoint to the
other sites and keeps it once a handshake from another site proves it.
Without the flag, the first node of a new site has the address it connects
from checked at its enrolment (a challenge on UDP 51830 from a node at
another site); unanswered, its join stops naming this flag. A
name that was revoked can't be used again (its old kubelet certificate still
names it): pick another id.

The join code alone goes to stdout (redirect it to a 0600 file if you need
to carry it); the one-liner to run on the new machine and the rest go to
stderr. The code is a secret, valid 15 minutes and used once: on the new
machine, run the printed `curl … | sudo sh` and paste the code when asked
(it is never typed on a command line). **Joining as a server gives that
machine full control of the cluster.** See
[High Availability → Adding nodes](high-availability.md#adding-nodes).

To turn [host care](host-care.md#host-care-on-kubernetes) on as the node
joins, end the printed command with `| sudo sh -s -- --hostcare` (`node add`
says so). The Hub's **Add server** dialog shows only the plain command.

### node list

```
portcullis node list [--json]
```

Kubernetes only. The servers the Hub lists (the cluster's nodes, joining
ones included): id, role, class, site, mesh address and state. A revoked
node shows `revoked` (with "goes on" while `nodeadm` finishes it, or the
parked reason) until the Hub drops it. `--json` prints the Hub's answer as
it is. Needs `column` (util-linux / bsdextrautils).

### node remove

```
portcullis node remove <id>
```

Kubernetes only. Removes the cluster node `<id>` cooperatively, as the Hub's
**Remove**: cordon, drain (the replica and quorum minimums apply), Longhorn's
replicas moved, its etcd member removed (a server), its Node deleted and its
certificate revoked. Asks for the node's id, typed (read from stdin), and
refuses on a mismatch. Waits for the Hub's operation and prints its outcome.
A server is refused while 3 or fewer servers are healthy ("removing <id>
would leave fewer than 3 servers"): add one first.

### node revoke

```
portcullis node revoke <id>
```

Kubernetes only. Revokes the cluster node `<id>` at once, as the Hub's
**Revoke** (a lost or compromised machine): its certificate revoked, its
tokens deleted, the cluster's k3s tokens rotated, its Node and etcd member
removed; no drain. Asks for the node's id, typed (read from stdin), and
refuses on a mismatch. While etcd lacks quorum the removal is parked (the
security steps done) and the Hub finishes it later. Once the surviving
servers took the new token, `nodeadm` itself cuts the node off the mesh (its
WireGuard peers dropped on every other node; no Hub needed: the Hub may have
run on that node). Its Node (a server's or an agent's) is put out of
service (its volumes detached) before it goes, but only once `nodeadm` has
seen it cut off for `T_fence` (150 s) in a row: NotReady, its Node lease
stale, and no WireGuard peer on any other Ready node. Until then the revoke
says "waiting for <id> to be cut off": power that machine off (or cut its
network) and `nodeadm` finishes on its own. Waits for the Hub at most
10 min in all (`NODE_REVOKE_WAIT`, seconds), then says what is still
pending and exits 1 (`nodeadm` finishes the revoke on its own). See
[High Availability → Revoking a node](high-availability.md#revoking-a-node).

### ha status

```
portcullis ha status [--json]
```

Kubernetes only. Prints whether high availability is on, how far
`ha enable` got (its record, `secrets/kube/ha-enable.json`), and the Hub's
HA view (`hub ha checklist`, as **Settings → Servers → High availability**
shows it): the checklist `ha enable` needs all green, the Postgres
guarantee, the etcd, Vault and Sentinel quorums, each node (role, class,
site, ready, fencing, N−1) and the warnings. While `ha enable` has the Hub
stopped (its volumes copied, before the switch) it says so. In HA it asks
the Vault voters itself and says "no active Vault" when every voter
answered and none leads, or "couldn't ask the Vault voters" when some
didn't answer (also while the Hub's view is unreadable). `--json` prints
`{ha, enable, vault_active, vault, hub, hub_error}`: `vault_active`
true / false, null without HA or when the voters couldn't all be asked;
`vault` `{state: active|no_active|unasked, answered, voters}`, null without
HA.

With HA on it also prints `Servers: <n> Ready (of <m>): below 3 servers
there is no fault tolerance…` below three Ready servers, and **Not spread**:
each core component whose replicas all run on one node, with the command
that moves one.

### ha enable

```
portcullis ha enable [--yes]
```

Kubernetes only; **EXPERIMENTAL**. Turns this cluster's single-node shape
into high availability, step by step, each step recorded in
`secrets/kube/ha-enable.json` once it succeeded; run it again after a
refusal, a failure or Stop (Ctrl-C) and it resumes at the first step not
recorded:

1. the checklist all green (nothing changes on a red item; each is named);
2. one confirmation (it names the sign-in downtime and the CAA wait);
3. Longhorn, fencing, the snapshot controller, cert-manager, the backup plugin;
4. the Hub, domains and wg stopped; their volumes copied to the replicated
   tier and checked;
5. the switch: the front door's credentials and the current certificate,
   `PORTCULLIS_HA=on`, `./portcullis up` (Traefik moves to the ingress
   nodes: sign-in is down for a few minutes);
6. Postgres: its instances and a synchronous standby;
7. Vault: 3 raft voters;
8. the session store: its replica and 3 Sentinels;
9. the CAA account switch to the front door's ACME account (waits until no
   cache can hold the old pin; if longer than one run waits, run it again
   later), then the old Traefik volume deleted;
10. `ha status` all green.

There is no `ha disable`: leaving HA is `backup`, `init`, `restore`.

| Option | Meaning |
|--------|---------|
| `--yes` | Don't ask (scripts); without a terminal `--yes` is required |

The confirmation is the typed word `enable`. Before the switch the N−1 item
is only shown (the single-node shape can't be green); step 10 requires it.
During step 5 it prints "Monitoring may raise PortcullisQuorumLost until the
new voters are ready." Details: [High Availability → Turning HA
on](high-availability.md#turning-ha-on).

### ha maintenance

```
portcullis ha maintenance <node> on|off [--confirm]
```

Kubernetes, high availability. A planned reboot of one node, through the
Hub (`hub ha maintenance` in its pod; audited `ha.maintenance`, actor
`host`). **On**: the node is cordoned, the Postgres primary moved off it,
its pods drained under their disruption budgets, and its Longhorn copies
evicted when every one of them has another storage node to go to. While
the window holds, nodeadm never fences the node. **Off**: uncordoned, the
eviction lifted. The window ends on its own 2 hours after it started
(audited `ha.maintenance.expired`). Refused for a server when the Ready
servers left would lose etcd's majority (the last server included); below
3 servers left only with `--confirm`. Prints the window's end and what
happened to Postgres and the storage. On the node nodeadm runs on, nodeadm
finishes everything first, answers, and only then moves to another server;
the command waits until the new nodeadm shows the window. An answer cut off
(the Hub's own pod was on that node, or nodeadm moved) is asked again of
the Hub that answers now, for up to 10 minutes: both directions can be run
again safely. Details: [High Availability →
Planned reboots and
maintenance](high-availability.md#planned-reboots-and-maintenance).

### ha repair-replicas

```
portcullis ha repair-replicas [--yes]
```

Kubernetes, high availability. A StatefulSet member (Vault, group-gate,
mcp-gate, ...) on a local-path volume runs only on the server that holds the
volume. Once that server is gone for good (its Node absent, or revoked or
removed), the member stays Pending and the set keeps fewer replicas;
`portcullis status` warns about each. This lists them, asks you to type
`repair`, then for each: removes Vault's raft peer of that member (vault
only), deletes its claim, the Pending pod and the volume, so the StatefulSet
makes them again on a live server. That member's own copy of its data is
lost (the set re-syncs; the files on the gone machine are left alone).
Refused, and named: a volume that isn't local-path (a replicated one is
never deleted) and a set with no Ready member. Each repair is appended to
`secrets/kube/ha-repair.jsonl`. Nothing is ever deleted without this
command.

Postgres instances too (CloudNativePG's `portcullis-pg`): an instance whose
volume is pinned to a server the API no longer lists (gone, not merely
NotReady) has its claim, its Pending pod and the volume deleted, CNPG's
documented replacement: the operator makes a new instance, which re-syncs
from the primary. Never the primary (re-checked right before acting), only
while the primary is Ready and at least two instances are, one at a time:
each new instance ready (up to 10 min) before the next. The same for a
Postgres replica crash-looping on a live server (its `postgres` container in
CrashLoopBackOff after 5 restarts or more, `HA_PG_CRASHLOOP_RESTARTS`): its
claim, pod and volume deleted, so CNPG re-clones it from the primary; never
the primary or the target primary, under the same checks. With **only the
primary ready**, a crash-looping replica is re-cloned only when its previous
`postgres` container's log shows a failed recovery as a standby
(`pg_controldata` "shut down in recovery" or "in archive recovery", and a
PANIC or FATAL from the startup process) and its own server (where its
volume is) is Ready; this is read again right before acting. An instance
on a gone server is then repaired in the same run, first, without waiting
for its replacement: CNPG makes new instances only once every instance
answers, so the run's last repair waits for all of them. While that
instance is refused (no free server), the re-clone is refused as well,
named and recorded ("waits for <instance>"), with exit 3: deleting it then
would leave Postgres a member short with nothing to come back.

And for an instance that **can't rejoin because its pg_rewind keeps
failing**: running on a live server but never Ready, its running `postgres`
container's log showing CNPG's "Failed to execute pg_rewind" at least 8
times (`HA_PG_REWIND_FAILS`) over 5 minutes or more (`HA_PG_REWIND_STUCK_S`,
seconds), the last within 5 minutes of the log's newest line, the
pg_rewind error before it "could not find common ancestor of the source
and target cluster's timelines" (never a connection error: a re-clone
would meet the same network), with no pg_rewind "Done!" after it. Seen when a former primary's server restarted
while its pg_rewind was copying: every pg_rewind after that failed with
"could not find common ancestor of the source and target cluster's
timelines", and CNPG retries it forever without restarting the container.
The re-clone discards only what a successful pg_rewind would have (the old
primary's own writes after the failover); it needs the primary and one
more instance ready (no primary-only re-clone) and is re-checked right
before acting. `status` names it ("can't rejoin: its pg_rewind keeps
failing").

A member is re-made only while a live, schedulable server holds no member
of its set (checked again right before acting): two members' local volumes
on one server would lose both with it. Without one, the member is refused
("refused: add a server first, then repair"), nothing of it deleted; add a
server (`./portcullis node add`), then run this again. A Postgres instance
on a gone server is refused the same way while every live server Postgres
may run on already holds an instance (CNPG keeps one per server). When the
only refusals are these, it prints `refused: add a server first, then
repair: ...` and exits 3, never `ERROR`.

Before it plans, it brings the webhooks' allowed sources up to date: the
network policies of Longhorn's webhook and instance managers and of the
CloudNativePG and cert-manager webhooks name each server's addresses, so a
server that joined after HA was turned on (or came back under a new name)
is let in. Without that, Longhorn refuses its API server and a volume never
gets its third copy back there. Every `./portcullis up` with HA on does the
same.

| Option | Meaning |
|--------|---------|
| `--yes` | Don't ask (scripts); without a terminal `--yes` is required |

| Exit status | Meaning |
|-------------|---------|
| 0 | Every allowed member repaired (or nothing stuck) |
| 1 | A repair failed, or nothing allowed to repair (see the refusals) |
| 2 | Usage error |
| 3 | Refused: add a server first (no failure; at least one member had no free server; the others were repaired) |

**Safety rules beyond the help text** (from the code):

- **A free server for every re-made member.** A StatefulSet member is re-made
  only while a server exists that is Ready, not cordoned, not removed,
  matches the member's node affinity, tolerates its taints and holds **no
  other member of that set**. Without one it refuses, at the plan and again
  right before acting: `<set>/<pod>: no free server for it (every live,
  schedulable server holds a member of <set>): add a server first, then
  repair`, and records `refused: no free server (add a server first, then
  repair)`. So right after a lost server's revoke in a 3-server cluster,
  Vault's member is refused until a new server joins. When such refusals
  are all that's left (nothing failed), the run ends with `refused: add a
  server first, then repair: <set>/<pod>, …` on stderr, no `ERROR:` line,
  and exit status 3; a real failure next to them is still `ERROR: a repair
  failed` and exit 1.
- **Postgres:** refused for the current or the target primary ("it is
  Postgres's primary (never repaired: CNPG fails it over first)") and with
  fewer than two ready instances; re-checked right before acting (a failover
  in between leaves it untouched, a node listed by the API again too). It
  also needs CNPG's phase to be exactly `Cluster in healthy state` or
  `Waiting for the instances to become active`, and CNPG not moving the
  primary (its target primary is the current one); any other or unknown
  phase refuses: `postgres/<pod>: the Cluster isn't settled (phase <phase>):
  nothing of it deleted`. A failed instance stops the rest.
- Everything is re-read live before each deletion; an unreadable list
  deletes nothing. It holds the CLI's operation lock.
- Each line of `secrets/kube/ha-repair.jsonl` (0600) has the time, the
  operator, the set, pod, claim, volume, node and result.

Exit status: 0 repaired (or nothing stuck), 1 a repair failed, nothing
allowed was left to repair (only refusals), or high availability is off;
2 without a terminal and without `--yes`. See
[High Availability → A lost server](high-availability.md#a-lost-server).
