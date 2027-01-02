# Upgrading & Releases

Upgrade an installation from the core checkout with:

```bash
git pull
./portcullis upgrade
```

`upgrade` is safe to re-run. Every step it performs is idempotent, and it backs
up first.

## What `portcullis upgrade` does

1. **Fills in missing secrets.** It generates `HUB_PROXY_SECRET`,
   `FORWARD_AUTH_CLIENT_SECRET`, `FORWARD_AUTH_COOKIE_SECRET`,
   `LLDAP_JWT_SECRET` or `BACKUP_PASSWORD` if they are empty or missing. Nothing on disk depends on
   those. The database and admin passwords must already be in `.env`, and the
   command stops if one is missing.
2. **Checks the networks.** It validates the `portcullis-proxy` and
   `portcullis-auth` settings in `.env` against the existing Docker networks,
   and stops with instructions if they differ.
3. **Backs up** with `portcullis backup`, a consistent online backup: Vault
   raft snapshot, `pg_dump`, the LLDAP/Hub/ACME volumes, `.env`, `certs/` and
   `secrets/`. It goes to `backups/<timestamp>/`. Skip this with
   `--skip-backup`.
4. **Pulls images.** Core images are pinned by digest in `docker-compose.yml`,
   so the pull only changes something when the pins changed in the commit you
   pulled. The Hub image comes from `HUB_IMAGE` and the Keycloak image from
   `KEYCLOAK_IMAGE` (see below).
5. **Re-runs the setup steps.**
    - `vault init`: unseal, enroll AppRole and policy.
    - `pki setup`: rewrites the `client-cert` role, so a changed
      `CLIENT_CERT_TTL` applies to new certificates, and refreshes the Keycloak
      truststore and CRL settings. An existing CA is never replaced.
    - Rebuilds `certs/ca-bundle.crt`.
6. **Restarts the stack** with `docker compose up -d --build` and waits for
   Vault, PostgreSQL, LLDAP and Keycloak to be healthy. Traefik, forward-auth
   and Keycloak are restarted if the CA chain or truststore changed.
7. **Re-applies the identity config.** It runs `keycloak configure` (realm
   settings, X.509/CRL settings, scopes, LDAP bind) and `oidc register` (client
   secrets from `.env`), then recreates forward-auth so it picks up a newly
   generated client secret.
8. **Refreshes the Hub's templates.** It has the Hub sync its template sources
   (`SIGHUP`; the Hub also syncs at every start, so a recreated Hub has already
   done it) and prints each source's result: up to date, updated to
   `<commit>`, or not updated and why. A newer Hub rejects template versions it
   no longer accepts and denies their apps (fail closed); this step makes sure
   it judges the current templates, not the checkout of the previous run. A
   failed pull keeps the previous checkout, and a version that would take an
   enabled app's template away is reset to the previous one — nothing is
   opened. Apps still without a valid template are named, with the fix. An
   older Hub image (one that doesn't report syncs) gets a warning instead:
   press **Sync All Sources** in the Hub's Settings → Template sources. See
   [Template sources](hub.md#template-sources).

It also checks the Hub image: before the upgrade it warns when `HUB_IMAGE` is
pinned (in `.env` or the environment: a pinned Hub doesn't move with core),
and likewise when `KEYCLOAK_IMAGE` is pinned (this core's realm needs the
sign-in extension of a matching Keycloak image), and after the start it
compares the Hub's policy file version with the one group-gate serves (and
looks for group-gate's "is not supported" log line). On a mismatch it prints
the fix — drop or align `HUB_IMAGE`, then `./portcullis up` — and never fails
the run: until then group-gate denies every app request (the Hub and core must
be upgraded together).

Check the result with `./portcullis status`.

Apps enabled in the Hub are separate compose projects. `upgrade` does not
restart them. The Hub reconciles them on start and reports anything that is
not running as [drift](hub.md#drift-detection).

**Host care.** While [host care](host-care.md) is on, `upgrade` on a single
server or primary, and [`worker upgrade`](cli.md#worker-upgrade) on a
worker, first replace the installed program
(`/usr/local/lib/portcullis/hostcare`) with the checkout's build. They build
it, check it supports this server, and install it as root the way
`host enable` does (directly, with `sudo`, or by printing the root commands
and exiting 1 with nothing changed). Host care's settings and configuration
are kept as they are, so you don't need `host enable` again. A host-care run
that is going is never interrupted: the upgrade waits for it, at most an
hour. Past that, on an interrupt, or if it can't read the units' state, it
keeps the old program, restarts host care's timer, and exits 1 before
anything else changed: run the upgrade again later. When the build is
already installed this step does nothing; with host care off it does
nothing at all. On Kubernetes, `up` replaces the install host's copy, and
each `nodeagent` upgrade replaces its node's copy, only where host care is
on.

## Backups and rollback

The backup made by `upgrade` is a normal local backup (see [Backups](backups.md)).
It contains the Vault unseal key and root token, so it can decrypt the CA.
Protect it like the keys themselves. `upgrade` does not upload it off-host:
run `./portcullis backup --offsite` first if you want an off-host copy of the
pre-upgrade state.

To roll back, check out the previous core commit (or release) and restore the
backup:

```bash
./portcullis restore --list
./portcullis restore backups/<timestamp>
```

`restore` saves the current `.env`, `secrets/` and `certs/` to
`backups/pre-restore-<timestamp>/` before overwriting them.

## Versions and releases

How the five repositories are versioned is defined in
[Integration Contracts §1](../guides/integration-contracts.md#1-versions-and-releases):

- **Tags.** Every repo uses semver tags `vMAJOR.MINOR.PATCH`. A breaking change
  to an integration contract bumps MAJOR in every repo it affects.
- **Core images** are pinned `tag@sha256:digest` in every compose file and
  profile, so a core commit fully determines which Traefik, Vault, LLDAP,
  oauth2-proxy, PostgreSQL, socket-proxy and monitoring versions run. The Hub
  and Keycloak images are the exception on core `main` (`edge`, below).
  Dependabot proposes updates weekly; CI fails on anything unpinned.
- **Templates.** The Hub tracks the default branch of each template source;
  it pulls updates at every start, during `./portcullis upgrade` and with
  **Sync All Sources** in the Hub. The templates CI tests against the
  core ref in its `.core-ref`.

Check what you run:

```bash
./portcullis version          # core version (VERSION file or git describe) + Hub and Keycloak images
./portcullis version --json
```

### Core releases

A core release is a `vX.Y.Z` tag. `.github/workflows/release.yml` publishes it
only if all of the following holds:

1. **Tag and changelog.** The tag is `vMAJOR.MINOR.PATCH`, and `CHANGELOG.md`
   ([Keep a Changelog](https://keepachangelog.com/en/1.1.0/)) has a
   `## [X.Y.Z]` section.
2. **Pinned Hub.** The `HUB_IMAGE` default in `docker-compose.yml` is a
   **released** Hub tag pinned by digest
   (`ghcr.io/porelli/portcullis-hub:A.B.C@sha256:…`). That tag must be a
   published, non-prerelease Hub release that still resolves to that digest.
   The `KEYCLOAK_IMAGE` default is pinned the same way, to a released
   `ghcr.io/porelli/portcullis-keycloak` tag and its digest: that tag must be
   a published, non-prerelease GitHub release of `porelli/portcullis-keycloak`
   that still resolves to that digest. A core release therefore needs
   published releases of both portcullis-hub and portcullis-keycloak.
3. **CI.** The full core CI (`ci.yml`, called as a reusable workflow) passes on
   the tagged commit.

Then it publishes:

- release notes: the changelog section, the pinned Hub and Keycloak images, and GitHub's
  generated notes
- `portcullis-X.Y.Z.tar.gz`: the checkout without `.git`, plus a `VERSION`
  file. The tarball is reproducible: sorted, numeric owner, commit time
- `portcullis-X.Y.Z.tar.gz.sha256`

Install or upgrade from a release tarball:

```bash
sha256sum -c portcullis-X.Y.Z.tar.gz.sha256
tar -xzf portcullis-X.Y.Z.tar.gz && cd portcullis-X.Y.Z
```

Or check out the tag in your git checkout: `git fetch --tags && git checkout vX.Y.Z`.

### Hub image

`HUB_IMAGE` selects the Hub:

- **On core `main`** the default is `ghcr.io/porelli/portcullis-hub:edge`,
  the latest build of the Hub's `main`.
- **A core release** pins a released Hub tag by digest, as described above.
- **Overriding it in `.env`?** Use a released tag **and** its digest, never
  `edge` in production:

    ```bash
    HUB_IMAGE=ghcr.io/porelli/portcullis-hub:1.2.3@sha256:<digest>
    ```

Hub releases are published as `X.Y.Z`, `X.Y`, `X` and `sha-<short>`. There is
no `latest` tag. Each image is signed with cosign (keyless, GitHub OIDC).
Verify it before you pin it:

```bash
cosign verify ghcr.io/porelli/portcullis-hub:1.2.3 \
  --certificate-identity-regexp '^https://github.com/porelli/portcullis-hub/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
docker buildx imagetools inspect ghcr.io/porelli/portcullis-hub:1.2.3   # top-level Digest:
```

### Keycloak image

`KEYCLOAK_IMAGE` selects Keycloak. It follows the Hub's pattern exactly: the
image `ghcr.io/porelli/portcullis-keycloak` (repository
[porelli/portcullis-keycloak](https://github.com/porelli/portcullis-keycloak))
is the official Keycloak, pinned by digest, plus Portcullis's sign-in extension
([Sign-in methods](auth-policies.md)).

- **On core `main`** the default is `ghcr.io/porelli/portcullis-keycloak:edge`,
  the latest build of that repository's `main`.
- **A core release** pins a released tag by digest, like `HUB_IMAGE`.
- **Overriding it in `.env`?** Use a released tag **and** its digest:

    ```bash
    KEYCLOAK_IMAGE=ghcr.io/porelli/portcullis-keycloak:1.2.3@sha256:<digest>
    ```

Releases are published as `X.Y.Z`, `X.Y`, `X` and `sha-<short>`, with no
`latest` tag. The Keycloak image, the Hub and core must match: group-gate,
the Hub and the extension read the same sign-in files.

!!! note "No releases yet"
    No repository has been tagged yet. Core `main` therefore runs the Hub's
    and the Keycloak image's `edge`, and the templates CI tests against core `main`. `CHANGELOG.md`
    collects everything under `[Unreleased]`.

## Upgrade notes

Changes that need an admin action when you upgrade. The templates repo keeps
the same notes in its `CHANGELOG.md`.

### App instances and extra domains (Hub v5, core v5, templates contract v2)

- **Nextcloud admins must be in `users_nextcloud`.** The Nextcloud template
  now sets [`keycloak_access_role`](../guides/manifest-reference.md#auth):
  Keycloak lets only members of the instance's access group (`users_nextcloud`
  for the default instance, `users_<instance-id>` for others) sign in. A member
  of `admin_nextcloud` who isn't also in `users_nextcloud` could sign in before
  (user_oidc's group whitelist) and is now denied. Before you upgrade, add every
  Nextcloud admin to `users_nextcloud` (Hub → Users & Groups).
- Paperless-ngx, Vaultwarden and GitLab set `keycloak_access_role` too; their
  sign-in already required the access group, so nothing changes for their
  users.
- **Vaultwarden** runs with `SSO_ONLY`: the email + master password login is
  off; the master password only decrypts the vault after the SSO login.
- **Jellyfin**: the local `admin` account loses its password login (setup moves
  it to the SSO plugin's provider). Administrators sign in through SSO
  (`admin_jellyfin`).
- **Guacamole**: header logins as `guacadmin*` are refused (403). Databases
  created from now on name the built-in administrator
  `guacadmin-<generated suffix>`.
- The Hub and core must be upgraded together (policy file version 5, see
  above).
- **Missing app groups.** Enabling an app now creates its missing
  `users_<id>` / `admin_<id>` groups as the enabling admin. Apps enabled
  earlier whose groups don't exist (e.g. `users_headscale`,
  `users_vaultwarden`, `users_actual-budget` deleted in LLDAP) let nobody sign
  in: the Apps page shows them in a **Missing groups** banner — click
  **Create missing groups**, then add the people who need access
  ([Missing groups](hub.md#missing-groups)).
- **Keycloak forgets users and groups deleted in LLDAP.** `keycloak configure`
  (run by `upgrade`) sets the LDAP federation to remove its copy of a user
  LLDAP no longer has (at the user's next lookup — the Hub lists all users
  every 15 minutes; Keycloak's LDAP sync itself never removes users) and to
  drop Keycloak groups LLDAP no longer has at the next sync (hourly).
  Copies left by earlier deletions go within about 15 minutes
  (users) or an hour (groups) after the upgrade. Nothing is removed while
  LLDAP is unreachable. Core's own accounts are not affected: the federation
  is read-only (Keycloak never writes LLDAP), local Keycloak users and the
  master realm's admin are never checked against LDAP, and the Hub's service
  account `portcullis-hub` is filtered out of the federation on purpose.
  **Never start the stack with an empty or wrong LLDAP database** (a lost
  `lldap_data` volume): Keycloak would then remove every user's copy,
  passkeys included, at their next sign-in attempt. Restore LLDAP from a
  backup first ([Backups](backups.md#restore): `restore` refuses to start
  Keycloak over an empty LLDAP). The Hub's cleanup pauses itself when LLDAP
  looks wrong ([Stale Keycloak records](hub.md#stale-keycloak-records-admins-only)).
- **Failed hostname changes are not re-applied.** The Hub now keeps the last
  hostname change in its own record. A hostname change that failed under an
  older Hub isn't re-applied after the upgrade: repeat it once (save the same
  hostnames again).

### Sign-in methods (Hub, core v6, portcullis-keycloak)

- There are no installs to migrate: an older `state.yaml` loads with every
  app's sign-in reset to the default template and its native-login choices
  dropped.

### Rootless Podman support (Hub, core, templates)

- **Add `CONTAINER_RUNTIME=docker` to `.env` before you upgrade.** Core now
  runs on Docker or on [rootless Podman](rootless-podman.md), and `.env`
  must say which. `./portcullis init` writes the key on new installs, but no
  other command ever adds it, and every command that talks to the engine
  refuses while it is missing (`CONTAINER_RUNTIME is not set in .env`). An
  install made before rootless support adds it once, by hand, after
  `git pull` and before `./portcullis upgrade`:

    ```bash
    grep -c '^CONTAINER_RUNTIME=' .env || printf 'CONTAINER_RUNTIME=docker\n' >> .env
    ./portcullis upgrade
    ```

- The compose file also changes on Docker: the Hub's `/home/hub` tmpfs
  becomes `mode=1777` (Podman's compat API refuses uid=/gid=), keycloak's
  and group-gate's healthchecks become CMD-SHELL (Podman's compat API
  re-splits exec-form arguments with whitespace), and every image name is
  fully qualified (so Podman never depends on `registries.conf` short names).
  The Hub stores instance backups re-encoded in the `data/...` form (the
  internal archive layout; cross-runtime restores work). No file is relabelled.
- The Hub refuses to start without `HUB_CONTAINER_RUNTIME`, which core's
  compose sets from `CONTAINER_RUNTIME`: upgrade the Hub and core together.

### Sign-in gate (Hub, portcullis-keycloak)

- The Hub and the portcullis-keycloak image must be upgraded together: `signin-keycloak.json` gains the required `app_hosts`, and a Keycloak image or Hub on either side of the change refuses the other's file, so nobody signs in until both match (only a concern if you pin `HUB_IMAGE` or `KEYCLOAK_IMAGE` yourself; a release pins both).

### Kubernetes support (Hub, core, templates)

- Postgres's health start period is now 300 s on every runtime, so a Postgres that has really failed is reported unhealthy later (after up to five minutes instead of one).

## Changing settings during an upgrade

| You changed | Run |
|-------------|-----|
| `ACME_STAGING` | `./portcullis config apply && ./portcullis up` |
| `CLIENT_CERT_TTL` | `./portcullis upgrade` (or `./portcullis pki setup`); only new certificates are affected |
| `FORWARD_AUTH_CLIENT_SECRET` | `./portcullis oidc register && ./portcullis up` |
| An empty rotatable secret (to rotate it) | `./portcullis upgrade` generates a new one |
| `HUB_IMAGE` or `KEYCLOAK_IMAGE` | `./portcullis up` |
| Network ranges | See [Security & Hardening → Networks](hardening.md#networks). Docker can't change an existing network in place |
