# Upgrading a database

Apps that bundle a database server (PostgreSQL, MariaDB, MySQL, MongoDB) or a search index (Elasticsearch) sometimes move to a new major version of it: a template update changes `postgres:17` to `postgres:18`. A database server can't simply start on data written by an older major, so Portcullis upgrades the data for you, as one guided operation in the Hub. This page explains what you see and what happens. The rules are in the [integration contracts, §13.19](../guides/integration-contracts.md#1319-databases-and-major-upgrades-new-database-upgrades).

## What you see

Every instance whose template declares its databases has a **Database** card on its page (Apps → the instance → Overview): each database service, the major its data is in, the major its template runs, and its state.

| State | Meaning |
|---|---|
| up to date | The data is in the template's major. |
| no data yet | Nothing written yet: the first start creates it in the template's major. |
| **upgrade available** | The data is older, and the app still works with it. The app keeps running on its **old** database server (the Hub pins it) until you upgrade. Nothing breaks in the meantime. |
| **upgrade needed** | The data is older, and the app's new version no longer works with it. The instance keeps its **previous template version** — the whole template, not only the database — until you upgrade. Other instances and the catalog move on. |
| **held** | The instance won't start until its database is upgraded or a backup restored: its data is newer than the template (a major is never lowered), or the new template version can't upgrade it, or the old server's image isn't known. Running containers are left alone; disable, backup, restore and delete still work. |
| **rollback failed** | An upgrade failed and putting the database back failed too. The reason names the backup to restore (Backups tab), then start the instance. |

The doctor reports the same as `db_upgrade_pending`, `db_upgrade_kept` (warnings), `db_upgrade_held` and `db_upgrade_failed` (problems), with a link to the instance.

If a new template version **can't** upgrade an enabled instance's data at all (it doesn't list that major in `upgrade_from`), the source sync keeps the **previous commit** of the whole template source and says why on Settings → Templates, as it does for a version without a valid template.

**Security updates continue while an upgrade waits.** An "upgrade available" database keeps running its current major, but not frozen on the image that last ran it: it gets its own major's newest patch release (the Hub's engine catalogue, kept current), in the same image flavour (for example `-alpine`), never another major. If the Hub has no newer image of that major in that flavour, the doctor says "security updates stopped for PostgreSQL 15: upgrade recommended".

## Running an upgrade

Press **Upgrade the database…** on the Database card. The dialog shows the plan — each service and its hop, for example `vikunja-db: PostgreSQL 17 → 18`, the steps, and anything that stops it from running now. To start it:

1. Choose the backup when the template offers a choice (big apps such as Immich or Nextcloud can back up only their database volumes, for a shorter downtime; the default is always the whole instance).
2. Type the plan line exactly as shown, for example `upgrade vikunja vikunja-db postgres 17 to 18`.
3. Press **Upgrade now** and sign in again with your security key.

The operation then runs in the background with the usual progress panel:

| Step | What happens |
|---|---|
| Preflight | The data's version is read from the data itself; the plan must still be the one you saw. |
| Downloading the images | The upgrade helper and the new server image are pulled first, so nothing is downloaded while the app is down. The step shows each image's progress ("… — 312 of 690 MB"); a large image may take minutes, with no time limit: **Stop** cancels it. |
| Backup | **The app stops here and stays down.** A backup is taken (reason `db_upgrade`). It can't be skipped — not from the dialog, the API or the AI — and it is never deleted by the upgrade. |
| Verify the backup | Every file of the archive is checked against its checksum, and the **old** database server is started on a scratch copy of the backed-up data, to prove the backup really restores. |
| Upgrade | PostgreSQL: its own `pg_upgrade` runs in Portcullis's helper image (the two majors, official binaries), without network access, as the database's own user. It checks the data (`pg_amcheck`) before and after. One finding is repaired on its own: indexes on `char` columns built before PostgreSQL's November 2026 patch releases (16.16, 17.12, 18.7) carry a "deduplication is safe" flag the new release disagrees with; the upgrade rebuilds exactly those indexes on the old database first (`REINDEX`, as the release notes advise — the table data doesn't change), checks again, and the upgrade step lists them. Any other finding stops the upgrade, which is undone, and the step shows `pg_amcheck`'s first findings. MariaDB and MySQL: the new server's own upgrade (MariaDB's `mariadb-upgrade`, MySQL's upgrade at start) runs in the official image, without network access and without any password; then every table is checked (`CHECK TABLE`) and the list of tables must be the same as in the backup. A path of several release series (MariaDB 11.4 → 11.8 → 12.3) runs one step per series. |
| Start, healthy | The app starts on the new server. |
| Verify | The final check: from inside its container the server must answer a query as the app's own database user and report the target version, and keep running for 12 seconds without a restart (else the upgrade fails and rolls back, with the container's last log lines in the error). Then the template's own checks (`db_upgraded` hooks). |
| Finish | The old database files are removed. From here on there is no Stop. |

**Downtime** is the backup's copy (the biggest part for large instances), the trial start, and the upgrade itself — seconds to minutes for PostgreSQL's link mode; for MariaDB and MySQL about two starts of the server plus the table check, which reads every table.

**MongoDB** upgrades one major at a time (6.0 → 7.0 → 8.0), each step with its own server image, raising the feature compatibility version after each. MongoDB 8 and 9 don't run on Linux kernels 6.19 to 7.0.13 (7.0.14 is the first fixed kernel): on such a host the upgrade to 8 or 9 is refused until the kernel is updated.

**Elasticsearch** (Nextcloud's full-text search) holds only an index the app rebuilds: its upgrade empties the index and the new server starts on it; Nextcloud's indexer then rebuilds it (search finds files again as it goes, which can take hours on a large instance).

**PostgreSQL 19.** The templates that bundle PostgreSQL move to 19 (from 18, and straight from 16 or 17 for older data: one step). Nextcloud stays on 18 until a Nextcloud release lists 19 as supported. Portcullis's own database moves with `./portcullis db upgrade` (Docker / Podman and Kubernetes alike).

**MariaDB and MySQL release series.** Their "major" is the release series (11.8, 8.4). MariaDB upgrades to the next series, or from one long-term release (LTS) to the next (11.8 → 12.3); MySQL from one LTS to the next (8.4 → 9.7), never skipping one.

**If anything fails**, or you press **Stop**, everything is put back as it was: for PostgreSQL, before the new server has started on the data, the helper undoes its own work (the original files were never changed); after that — and for MariaDB and MySQL from the moment the new server touched the data, since neither can go back — the database volumes are refilled from the backup. The old server starts again and the instance is "upgrade available" (or "upgrade needed") as before. The backup is kept either way.

**Very big databases** (20 GiB and more, as measured on the Usage page) may skip the data check, with a warning: a corruption would then go unnoticed. The AI can never skip it.

## From the AI

An administrator's AI client can preview an upgrade (`preview_database_upgrade`) and start one (`upgrade_database`). Starting one always needs your confirmation in the browser, where you type the full plan line and sign in again. The AI can't skip the backup or the data check.

## Where it runs

Docker and rootless Podman on the primary server, and **Kubernetes**: there the upgrade's jobs are pods in the apps namespace — the instance's own claim, the database's user (never root), no network, a read-only root, no ServiceAccount token, no capability — and the backup's trial start uses a scratch claim of the instance's own (`<instance>--dbtrial-…`), removed after it. On Kubernetes an older database keeps the previous template version until it is upgraded (there is no pin).

**Worker servers:** the upgrade is refused for an instance placed on a worker. A worker's agent re-checks every container the Hub asks it for against the instance's bundle, and an upgrade job (its helper image, script and mount) isn't part of one: letting the Hub name them would widen what a stolen Hub certificate could run on a worker. Move the instance to the primary (Servers → the instance → Move; its data moves with it), upgrade it there, then move it back.

**Core's own PostgreSQL** (Keycloak's, and LLDAP's on Kubernetes) is upgraded by `./portcullis upgrade` or `./portcullis db upgrade` ([CLI](cli.md#db-upgrade)): on Docker and Podman with the same helper, on Kubernetes with CloudNativePG's own upgrade, high availability included (nodeadm's hold, the HA checks, a new archive name per major, the rollback by the image).

## Restoring the backup by hand

The upgrade's backup is a normal backup (Backups tab, reason `db_upgrade`). Restoring it puts the data — and the instance's recorded database versions — back. A **database-only** backup restores only its database volumes: the instance's other volumes (uploaded files, for example) are kept as they are.
