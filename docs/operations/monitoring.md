# Monitoring

The opt-in compose profile `monitoring` adds Prometheus, Alertmanager, Grafana
and two small exporters to the core stack. Grafana is at
`https://metrics.<domain>`, for `lldap_admin` only, and nothing else is
published. `./portcullis status` works the same with or without the profile.

## Enable

```bash
# .env
COMPOSE_PROFILES=monitoring
# Optional: where alerts go (default: nowhere; they are only visible in Grafana)
ALERT_NTFY_URL=https://ntfy.sh/<your-topic>
```

```bash
./portcullis up
```

`./portcullis up` generates the files the containers read into
`secrets/monitoring/`, and so do `init`, `upgrade`, `restore` and
`vault init`. `vault init` also creates the Vault metrics token. Always go
through the CLI.

- **DNS.** Add a record for `metrics.<domain>` if you don't use a wildcard.
- **Backup and certificate metrics.** Schedule the backup with
  `./portcullis backup schedule --systemd` (see [Backups](backups.md#schedule-systemd-timer)).
  It runs `portcullis backup` and `portcullis status --textfile`, which write
  those metrics.

## Components

| Service | Image | Networks | Purpose |
|---------|-------|----------|---------|
| prometheus | `prom/prometheus` | `monitoring`, `portcullis` | Scrapes everything below and evaluates `monitoring/prometheus/alerts.yml`. Retention `PROMETHEUS_RETENTION` (default `30d`) |
| alertmanager | `prom/alertmanager` | `monitoring`, `alerting` | Routes alerts to the receivers configured in `.env`. `alerting` is its only network with egress |
| grafana | `grafana/grafana` | `monitoring`, `portcullis-proxy` | Provisioned read-only dashboard "Portcullis", datasources Prometheus + Alertmanager |
| blackbox | `prom/blackbox-exporter` | `monitoring`, `portcullis` | HTTP/TCP liveness probes, Vault seal probe, TLS probe of the public certificate |
| textfile-exporter | `prom/node-exporter` (textfile collector only, no host metrics or mounts) | `monitoring` | Serves `monitoring/textfile/*.prom`, written by `./portcullis` |

All images:

- are pinned `tag@sha256`
- run as non-root (65534; Grafana 472) with read-only root filesystems
- have `no-new-privileges`, no capabilities, and memory/pid limits

`monitoring` is an `internal` network.

## What is scraped

| Job | Target | Notes |
|-----|--------|-------|
| `traefik` | `traefik:8082/metrics` | Internal `metrics` entrypoint, not published, no routers |
| `vault` | `vault:8200/v1/sys/metrics?format=prometheus` | Uses a token with policy `portcullis-metrics` (`vault/policies/metrics.hcl`, read `sys/metrics` only); details below |
| `group-gate` | `group-gate:8080/metrics` | Decisions by endpoint/result (`allow`, `deny`, and the sign-in pages `stepup`, `needs_stronger`, `present_certificate`), denials and sign-in pages by reason, policy load errors, CRL last fetch and `nextUpdate`, revoked-serial counts, `group_gate_panics_total` (a panic in decision code answered 500 `internal error`; request handlers that panicked) |
| `keycloak` | `keycloak:9000/metrics` | Management port (`--metrics-enabled`), not routed. Refused password attempts for `admin` / `portcullis-hub` (password sign-in is never available for them, contract §8.1 "Passwords") still appear as Keycloak `LOGIN_ERROR` events (`invalid_user_credentials`, with the account's user id) although brute-force protection counts nothing: don't alert on them as a lockout |
| `prometheus`, `alertmanager`, `grafana` | self | |
| `portcullis` | `textfile-exporter:9100` | `backup_local.prom` / `backup_offsite.prom` (from `portcullis backup`), `backup_config.prom` (offsite configured, the backup timer's next run; from every recorded backup — `portcullis backup` and the one `upgrade` takes — and `status --textfile`) and `status.prom` (from `portcullis status --textfile`: service health, Vault active, CA expiry of the root and both intermediates, the newest YubiKey and browser certificate per person and kind, and the [DNS checks](#dns-metrics)) |
| `vault_health` | blackbox → `http://vault:8200/v1/sys/health` | 200 only when initialised, unsealed and active |
| `services`, `services_tcp` | blackbox → enroll, forward-auth, Hub, LLDAP (HTTP); Postgres, LLDAP LDAP (TCP) | Services without a metrics endpoint |
| `wg` | `wg-metrics:9100` (file discovery `secrets/monitoring/prometheus/wg-targets.json`) | Only while the `wg` profile is on (an empty target list otherwise, so no `TargetDown`); over the internal network `portcullis-metrics-wg` (exactly `wg` and Prometheus). The [VPN](vpn.md) edge: `wg_edge_accepted_total{provider}`, `wg_edge_rejected_total{provider,reason}`, `wg_edge_closed_total{provider,reason}`, `wg_provider_stale{provider}`, `wg_role_up{role}`, `wg_people_peers` (configured built-in peers), `wg_mode_restricted`. Also from `wg` itself: `wg_panics_total{task}` (panics it caught and recovered from, by task; absent until the first one, and any value is a bug worth reporting with `wg`'s log), `wg_governor_bytes{role}`, `wg_governor_shared_bytes` and `wg_governor_refused_total{role}` (the [memory bounds](hardening.md#vpn-wg-the-edge-and-gateways); `role` is `link`, `people` or `edge`) and `wg_netstack_refused_total{reason="per_source"}` (absent until a refusal) |
| `link` | `wg-metrics:9100` (the same target as `wg`, which drops these families) | Only while the `wg` profile is on. [Multiple servers](servers.md): link's own `wg_link_peer_handshake_age_seconds{server}`, `wg_link_peer_rx_bytes_total{server}`, `wg_link_peer_tx_bytes_total{server}` and `wg_link_connect_rejected_total{path,reason}`, plus every ready worker agent's `GET /v1/metrics`, fetched by `wg` over the tunnel with the `link.control` certificate and labelled `server="<id>"`: `portcullis_agent_info{version,runtime}`, `portcullis_agent_ready`, `portcullis_agent_link_handshake_age_seconds`, `portcullis_agent_disk_free_bytes` / `_disk_total_bytes` (the engine's data root), `portcullis_agent_data_free_bytes` / `_data_total_bytes` (the agent's data directory) and `portcullis_agent_container_unhealthy{app,service}` (`app` is the instance id), and with [host care](#host-care-metrics) on there, `portcullis_host_*` |
| `mail-provider`, `mail-provider-server` | The wired [mail provider](../setup/mail.md)'s metrics (`mail-provider-metrics:<port>`) and, when its `mail:` block has `server_metrics`, its mail server's own (`mail-provider-server-metrics:<port>` at the block's path), both with Basic auth `prometheus` and the password file `/mail-slot/metrics-secret`. File discovery `/mail-slot/mail-targets.json` (the `mail_slot` volume, written by the Hub on every wire, unwire and Hub start; labels `service="provider"` / `service="server"`) | `[]` with nothing wired (so no `TargetDown`), over the internal `portcullis-metrics-mail` network. The provider's: `portcullis_mail_check{check}` (1 ok, 0 not), `portcullis_mail_dkim_stage{domain,stage}`, `portcullis_mail_queue_messages`, `portcullis_mail_queue_deferred_ratio`. Core's own `portcullis_mail_cert_expiry_seconds` comes from `./portcullis mail rotate` / `mail cert` through the textfile exporter (`mail_cert.prom`, removed by `mail disable`). See [Mail operations](mail.md) |
| `hub-usage` | `hub-metrics:9100` | The Hub's [usage history](#usage-history), over the internal network `portcullis-metrics-hub` (exactly the Hub and Prometheus) |
| `tls` | blackbox → `auth.<domain>:443` | Goes through the host's published port, so it sees the certificate browsers see. Verified against the system roots |

### DNS metrics

`status --textfile` writes two gauges per name (the main domain and every
added domain), from the same plans as the
[status DNS block](cli.md#status):

| Metric | Labels | Value |
|--------|--------|-------|
| `portcullis_dns_check` | `name`, `check` (`address`, `caa`, `dnssec`, `foreign`) | `1` when that check of the name has no Warning or Problem, else `0`. `caa` is also `0` when the CA wouldn't issue to the pinned account; `dnssec` is `1` only for `secure` or `unsigned` |
| `portcullis_dnssec_state` | `name`, `state` (`secure`, `unsigned`, `ds_missing`, `ds_mismatch`, `bogus`, `insecure`, `unknown`) | `1` for the name's current state; absent for a name with no plan yet |

Both are absent while the DNS checks are unavailable (the domains service
not running). No alert rule uses them yet; a DNS Problem already counts in
`PortcullisStatusProblems`.

The Vault metrics token is an orphan token without the default policy, with a
10-year TTL. It lives in `secrets/monitoring/prometheus/vault-token`.
`vault init` recreates it when less than a year is left (it raises the
`token/` mount's max TTL to allow this).

### Host care metrics

[Host care](host-care.md) is optional, and Portcullis runs the same with it
off. While it is off on a server, that server has no `portcullis_host_*`
series. While it is on, the server's figures reach Prometheus by one of three
paths, each labelled `server`:

| Server | Source | Job | `server` label |
|--------|--------|-----|----------------|
| Single server or primary | `monitoring/textfile/host.prom`, written by each host care run | `portcullis` (textfile exporter) | `primary` |
| [Worker](servers.md) | The agent's `GET /v1/metrics`, fetched by `wg` over the tunnel | `link` | the server id |
| [Kubernetes](kubernetes.md) node | nodeadm's `:9105`, from each node's last report | `nodeadm` | the node name |

The `link` job keeps `wg_link_.*`, `portcullis_agent_.*` and
`portcullis_host_.*`, and drops any host series whose `server` label is empty
or `primary`, so a worker can't pose as the primary. The `wg` job drops all of
these (and any series that carries its own `server` label).

Prometheus scrapes `nodeadm` only with
[high availability](high-availability.md) on. On Kubernetes without it, node
figures and their alerts don't reach Prometheus: use the Hub or
[`./portcullis host status`](cli.md#host-status) there.

| Metric | Labels | Value |
|--------|--------|-------|
| `portcullis_host_info` | `server`, `carrier` (`primary`, `worker`, `kubernetes`), `os` (id and version), `version` | 1 |
| `portcullis_host_status_timestamp_seconds` | `server` | When the last report was written |
| `portcullis_host_run_ok` | `server` | 1 when the last run's `run` check is ok |
| `portcullis_host_updates_pending` | `server`, `kind` (`security`, `other`, `held`) | Count |
| `portcullis_host_reboot_required` | `server` | 0 or 1 |
| `portcullis_host_reboot_required_since_timestamp_seconds` | `server` | Since when; absent when no reboot is required |
| `portcullis_host_reboot_mode` | `server`, `mode` | 1; absent without settings |
| `portcullis_host_reboot_grace_seconds` | `server` | Grace period; absent without settings |
| `portcullis_host_reboot_scheduled_timestamp_seconds` | `server`, `kind` (`auto`, `requested`) | When; absent when none is scheduled |
| `portcullis_host_reboot_postponed` | `server`, `reason` | 1; absent when not postponed |
| `portcullis_host_reboot_hold` | `server` | 0 or 1 |
| `portcullis_host_check_severity` | `server`, `check` | 0 ok, 1 note, 2 warning, 3 critical |
| `portcullis_host_kernel_error_last_timestamp_seconds` | `server`, `category`, `severity` | Newest kernel error of that category and severity |
| `portcullis_host_os_eol_timestamp_seconds` | `server` | End of life of the distribution release; absent when unknown |

`check` is one of `run`, `disk_root`, `disk_data`, `boot_space`, `time_sync`,
`failed_units`, `os_eol`, `reboot_pending`, `updates_tool`. `category` is one
of `io_error`, `fs_readonly`, `oom_kill`, `machine_check`, `segfault`.

### Front-door metrics (high availability)

The front door (`domains frontdoor`) serves on `:9106`:

| Metric | Meaning |
|--------|---------|
| `portcullis_frontdoor_addresses{name}` | Addresses the name's set publishes |
| `portcullis_frontdoor_unhealthy_published_seconds{name,address}` | How long a published address has been unhealthy (0 while healthy) |
| `portcullis_frontdoor_site_healthy{site}` | 1 while an ingress node of the site is ok, else 0; a site that leaves the cluster loses its series |
| `portcullis_frontdoor_blind_probers{site}` | Probers of the site whose last counted round was blind (their uplink lost) |
| `portcullis_frontdoor_snapshot_ok` | 1 when the last round read nodeadm's snapshot; at 0 the site series are the last good round's (stale) |
| `portcullis_frontdoor_certificate_expiry_timestamp_seconds` | When the main domain's certificate in `frontdoor-cert` expires (Unix seconds; 0 = none yet or unreadable). The leader renews it with 30 days left |

Prometheus scrapes it as job `frontdoor` (the Service `frontdoor` :9106; file_sd `frontdoor-targets.json`, written by `./portcullis`: empty outside HA, so no TargetDown). Alert **`PortcullisFrontdoorCertExpiring`** (critical): the certificate expires in under 14 days, or there is none, for 1 h — the leader renews only a certificate of its current account, so a pending `ACME_STAGING` flip or a missing first order shows here (and in `./portcullis status`).

The added domains follow the front door through the domains service: its
problems (a stale or refused `frontdoor-status`, records it keeps) are
Warning items of the domains' DNS plans and of the main domain's plan.

## Usage history

The Hub's [Usage](hub.md#usage) page keeps one hour in memory. With the
monitoring profile on, Prometheus scrapes the same figures from the Hub
(job `hub-usage`, `hub-metrics:9100`, set by core as `HUB_METRICS_ADDR`) and
Grafana shows them on the provisioned dashboard **Portcullis usage** (uid
`portcullis-usage`): CPU and working set per app, memory against its limit
per container, storage per app volume and folder, and each filesystem's
use. The Usage page links to it ("History in Grafana ↗") once Prometheus
has scraped the Hub in the last 5 minutes.

| Series | Labels | Value |
|--------|--------|-------|
| `portcullis_container_cpu_seconds_total` | `app`, `service`, `number` | CPU time (counter) |
| `portcullis_container_memory_working_set_bytes`, `portcullis_container_memory_limit_bytes` | the same | Working set and limit |
| `portcullis_container_pids`, `portcullis_container_oom_killed` | the same | Processes; 1 after an OOM kill |
| `portcullis_container_network_receive_bytes_total`, `…_transmit_bytes_total`, `portcullis_container_blkio_read_bytes_total`, `…_write_bytes_total` | the same | Counters |
| `portcullis_storage_alloc_bytes`, `portcullis_storage_measured_timestamp_seconds` | `app`, `kind`, `target` (a volume name, folder id, service or image, never a host path: binds are `bind:<n>`) | Last measured size and when |
| `portcullis_filesystem_free_bytes`, `portcullis_filesystem_total_bytes` | `dev` | Per filesystem |
| `portcullis_usage_sampler_last_success_timestamp_seconds` | — | The sampler's last good sweep |

`app` is the instance id, or `core` (`instance` stays Prometheus' own label, the target `hub-metrics:9100`). A figure the Hub doesn't have is
left out, never exported as 0. **Retention:** the existing
`PROMETHEUS_RETENTION` (default 30 days). Rough cost: 30 containers × 10
series × 2 samples/min × 30 d ≈ 26 M samples, about 40 MB.

## Alerts

| Alert | Fires when | Severity |
|-------|-----------|----------|
| `VaultSealedOrDown` | `/v1/sys/health` ≠ 200 for 2 min | critical |
| `TargetDown` | A scrape target is down for 5 min | warning |
| `ServiceProbeFailed` | A liveness probe fails for 5 min | warning |
| `PublicCertExpiringSoon` | The public (ACME) certificate expires in < 14 days | critical |
| `PublicCertProbeFailed` | TLS to `auth.<domain>` fails for 30 min | warning |
| `CrlStale` | group-gate has no CRL newer than 10 min, or it is past `nextUpdate` | critical |
| `RevocationListUnreadable` | group-gate cannot read `revoked-serials.txt` (it then denies every request that presents a certificate) | critical |
| `GroupGateDenySpike` | > 0.5 denials/s for 10 min | warning |
| `GroupGatePolicyErrors` | The Hub policy file is invalid (group-gate fails closed) | warning |
| `BackupTooOld` | The last successful local or off-host backup is > 36 h old | warning |
| `BackupNeverRan` | No backup metric at all for 6 h | warning |
| `ClientCertExpiring` | A person's newest YubiKey or browser certificate (label `kind`: `yubikey` / `browser`) expires in < 7 days (renew the YubiKey certificate, or make a new browser certificate, on the Sign-in page, `https://people.<domain>/signin`) | info |
| `CaExpiring` | The root, the YubiKey certificate CA (`ca="intermediate"`) or the browser certificate CA (`ca="browser"`) expires in < 90 days | critical |
| `PortcullisVPNDown` | The VPN mode is `admin` or `server` (`portcullis_vpn_mode_restricted == 1`, from `status --textfile`) and `wg` can't be scraped, for 2 min: the VPN-only core surfaces are unreachable. Break-glass: `./portcullis vpn mode apps` | critical |
| `PortcullisVPNProviderStale` | A VPN provider's device list is stale (`wg_provider_stale == 1`) for 5 min: its devices are denied (the identity hook fails or the gateway is down; see the instance's VPN tab) | warning |
| `MailQueueHigh` | More than 100 messages wait in the mail queue for 30 min | warning |
| `MailDeferralsHigh` | More than a fifth of the queued mail is deferred for 1 h (often: outbound port 25 blocked, or a blocklist) | warning |
| `MailCertExpiring` | The mail certificate expires within 14 days, or is missing, for 10 min (check `portcullis-mail.timer`; `./portcullis mail cert`) | warning |
| `MailBlocklisted` | The mail server's address is on a blocklist, or a list refused the query, for 10 min | critical |
| `MailDKIMStuck` | A new DKIM key has waited more than 24 h for DNS, for 10 min | warning |
| `MailCheckFailing` | Any other mail check fails for 1 h (`./portcullis mail status`, or the Hub's doctor) | warning |
| `PortcullisAppMemoryNearLimit` | A container's working set is above 90 % of its memory limit for 10 min (the doctor's `memory_near_limit`) | warning |
| `PortcullisDiskNearlyFull` | A filesystem with Portcullis data has less than 10 % or 5 GiB free for 30 min (the doctor's warning band) | warning |
| `PortcullisDiskAlmostFull` | Less than 3 % or 1 GiB free for 10 min (the doctor's problem band) | critical |
| `PortcullisUsageSamplerStale` | The Hub's usage sampler has had no good sweep for 10 min while the Hub is up | warning |
| `PortcullisUsageSamplerNeverRan` | The Hub has been scraped for 15 min and its sampler has never had a good sweep | warning |
| `PortcullisServerDown` | A worker server has had no tunnel handshake for 5 minutes (`wg_link_peer_handshake_age_seconds > 300`, for 1 min): its apps are unreachable, their containers keep running. Also fires for a server added but never joined | critical |
| `PortcullisServerDiskLow` | Less than 10 % free on a worker's engine data root or the agent's data directory, for 15 min | warning |
| `PortcullisServerContainerUnhealthy` | A worker app's container (`app`, `service`) has failed its healthcheck for 5 min | warning |
| `PortcullisStatusStale` / `PortcullisStatusProblems` | `status --textfile` did not run for 36 h / reported problems for 1 h | warning |

The high-availability alerts are [below](#high-availability-alerts).

Core CI runs `promtool test rules monitoring/prometheus/tests/alerts_test.yml`,
which covers the main rules.

### Host care alerts

These fire only for servers with [host care](host-care.md) on, and only where
Prometheus gets their [metrics](#host-care-metrics). Each names the server,
and its description says on which server to act ("as root or with sudo on a
worker"). Notes (severity 1) never alert.

| Alert | Fires when | `for` | Severity | What to do |
|-------|-----------|-------|----------|------------|
| `PortcullisHostFilesystemReadOnly` | The kernel reported a filesystem error or read-only remount in the last 7 days | 0m | critical | Check the disk and the filesystem |
| `PortcullisHostHardwareError` | The kernel reported a machine check (hardware error) in the last 7 days | 0m | critical | Check the hardware |
| `PortcullisHostRebootSoon` | An automatic reboot is less than 24 h away | 0m | critical | Expect downtime. Mode `B` stops automatic reboots |
| `PortcullisHostRebootPostponed` | A due reboot was postponed (label `reason`) | 0m | critical | Read the reason in [`./portcullis host status`](cli.md#host-status) or the Hub ([A reboot that is always postponed](host-care.md#a-reboot-that-is-always-postponed)) |
| `PortcullisHostRebootHold` | A server came back unhealthy after a reboot; reboots are stopped | 0m | critical | Fix the cause, then [clear the hold](host-care.md#a-boot-loop-hold) on it |
| `PortcullisHostBootSpaceLow` | `/boot` has less than 20 % or 100 MiB free | 15m | critical | Free space in `/boot` |
| `PortcullisHostOSPastEndOfLife` | The distribution release is past its end of life | 1h | critical | Upgrade the distribution (host care does not) |
| `PortcullisHostRebootOverdue` | Mode `B`, and a reboot has been pending longer than the grace period | 1h | warning | Ask for a reboot: [`./portcullis host reboot`](cli.md#host-reboot) |
| `PortcullisHostDiskLow` | Less than 10 % free on `/` or on the engine's data disk | 15m | warning | Free space |
| `PortcullisHostClockNotSynced` | The clock is not synchronised | 30m | warning | Fix time synchronisation |
| `PortcullisHostFailedUnits` | A systemd unit has failed | 30m | warning | `systemctl --failed` on the server |
| `PortcullisHostDiskErrors` | The kernel reported an I/O error in the last 24 h (one alert per server, whatever the severity) | 0m | warning | Check the disk; replace it if it is failing |
| `PortcullisHostCareStale` | No new report for over 3 h | 15m | warning | Run [`./portcullis host status`](cli.md#host-status) and check that the hourly run works |
| `PortcullisHostFilesystemErrorsRecorded` | A filesystem has errors recorded earlier (ext4's first-error record), seen in the last 7 days | 0m | warning | Check the filesystem at the next maintenance |

`PortcullisHostCareStale` needs a last report to judge. A server that stops
being scraped has no series, so this alert stays quiet. For a worker,
`PortcullisServerDown` covers that.

## High availability alerts

With [high availability](high-availability.md) on, Prometheus also scrapes
**`nodeadm`** (job `nodeadm`, `:9105`, file_sd `nodeadm-targets.json`) and
the front door (job `frontdoor`, [above](#front-door-metrics-high-availability)).
Both target lists are `[]` outside HA, so nothing here fires there.
Alertmanager runs as **two meshed replicas**, so alerts survive any one
node.

nodeadm's gauges:

| Metric | Meaning |
|--------|---------|
| `portcullis_node_ready{node}` | 1 while the node is Ready |
| `portcullis_quorum_voters{system,state}` | etcd, Vault and Sentinel voters, `state` `total` or `healthy` |
| `portcullis_volume_robustness{volume}` | a replicated volume: 0 healthy, 1 degraded, 2 faulted, 3 unknown |
| `portcullis_pg_sync_standbys` | Postgres' synchronous standbys |
| `portcullis_fencing_ready{node}` | 1 while the node's fencing (watchdog, Self Node Remediation) is ready |
| `portcullis_failover_total{kind}` | failovers seen (a new primary or leader) |
| `portcullis_vault_active` | 1 while a Vault voter is active |
| `portcullis_node_class{node,class}`, `portcullis_node_pressure{node,condition}`, `portcullis_node_allocatable_memory_bytes{node}`, `portcullis_node_requested_memory_bytes{node}` | the small-node pressure inputs |
| `portcullis_nodeadm_snapshot_age_seconds`, `portcullis_nodeadm_start_time_seconds` | nodeadm itself |

nodeadm drops its cluster gauges after a failed snapshot (absent, never
stale-healthy). The Hub adds `portcullis_mesh_rtt_ms{from,to}` (job
`hub-usage`), and `status --textfile` `portcullis_kube_stuck_replicas` and
`portcullis_kube_stuck_replica{set,pod,node}` (replicas stuck on a gone
server's local volume).

| Alert | Fires when | Severity |
|-------|-----------|----------|
| `PortcullisNodeDown` | A node is NotReady for 1 min | warning |
| `PortcullisQuorumAtRisk` | etcd, Vault or the Sentinels (2 or more voters configured) have exactly the healthy voters their majority needs, for 5 min: one more failure stops it | warning |
| `PortcullisQuorumLost` | Fewer healthy voters than a majority, or nodeadm can't be scraped, for 2 min. `ha enable` says it may fire while the new voters start | critical |
| `PortcullisVolumeDegraded` | A replicated volume is degraded or faulted for 10 min | warning |
| `PortcullisPostgresNotSynchronous` | Postgres has no synchronous standby for 5 min: one more failure may lose the last writes | warning |
| `PortcullisFailover` | A failover happened in the last 5 min (as designed) | info |
| `PortcullisDNSFailoverStuck` | The front door has kept an unhealthy address published for 5 min | warning |
| `PortcullisBackupStale` | No successful offsite backup for 26 h (HA only) | warning |
| `PortcullisVaultNoActive` | No Vault voter is active for 2 min: no certificate is signed and new sign-in setups fail | critical |
| `PortcullisSmallNodePressure` | A small node reports memory, disk or PID pressure, or its pods request more than 90 % of its memory, for 5 min | warning |
| `PortcullisNodeadmBlind` | nodeadm's snapshots fail for over 90 s, or it started 3 times in 10 min, for 1 min: the other HA alerts can't fire (etcd without quorum looks like this) | critical |
| `PortcullisFrontdoorCertExpiring` | [above](#front-door-metrics-high-availability) | critical |

The 5-minute holds keep a planned rolling restart from raising warnings.
An Alertmanager inhibit rule keeps `TargetDown` quiet for nodeadm while
`PortcullisQuorumLost` says it is down.

**Dashboard.** Grafana provisions **Portcullis HA Cluster** (uid
`portcullis-ha-cluster`, folder Portcullis): nodes, quorum voters, volume
health, Postgres' synchronous standbys, failovers, the sites (healthy,
blind probers, mesh round trips) and the published addresses.

**Dead-man's switch.** The `Watchdog` alert always fires. Set
`ALERT_WATCHDOG_URL` ([Receivers](#receivers)) and Alertmanager calls it
every minute; a service such as healthchecks.io (or your own) then tells
you when the pings stop, which is the only way to notice from outside that
the whole cluster is down. It is off by default: Portcullis makes no
outbound call you didn't configure.

## Receivers

Receivers are set in `.env`. `./portcullis up` writes
`secrets/monitoring/alertmanager/alertmanager.yml` from them, JSON-encoding the
values so any character is safe. You can set several at once.

| Variables | Receiver |
|-----------|----------|
| `ALERT_WEBHOOK_URL` | Generic webhook (Alertmanager JSON payload) |
| `ALERT_NTFY_URL` | [ntfy](https://ntfy.sh) topic URL, sent with `?template=alertmanager` so ntfy formats the alert |
| `ALERT_WATCHDOG_URL` | Dead-man's switch: the always-firing `Watchdog` alert is sent there every minute (and nothing else); unset = no call |
| `ALERT_SMTP_SMARTHOST` (`host:port`), `ALERT_SMTP_TO`, optional `ALERT_SMTP_FROM` (default `portcullis@<domain>`), `ALERT_SMTP_USERNAME`, `ALERT_SMTP_PASSWORD`, `ALERT_SMTP_REQUIRE_TLS` (`true`) | Email |

After changing them, run `./portcullis up`. It regenerates the file, and a
running Alertmanager reloads it.

## Access and trust

- **`metrics.<domain>` is a core subdomain** in group-gate, like `hub` and
  `traefik`. It always requires `lldap_admin`, and the Hub's policy file can't
  change that. The router uses
  `client-headers@file,portcullis-auth@docker,portcullis-groups@docker`.
- **Grafana trusts only Traefik.** It logs users in from `X-Forwarded-User`
  (the LLDAP **username**) only, never by email (LLDAP email is
  user-editable and Grafana can link accounts by email). The header is
  accepted only from Traefik's fixed IP
  (`GF_AUTH_PROXY_WHITELIST=${PORTCULLIS_TRAEFIK_IP}`). Its login form and basic
  auth are off. Everyone who gets through is an `lldap_admin`, so everyone is a
  Grafana Admin.
- **Prometheus, Alertmanager and the exporters have no route.** To look at
  Prometheus directly, use Grafana's Explore view or
  `docker compose exec prometheus wget -qO- 'http://127.0.0.1:9090/api/v1/alerts'`.
- **Internal metrics endpoints are unauthenticated.** That covers Traefik
  `:8082`, group-gate `/metrics` and Keycloak `:9000`, all on the internal
  `portcullis` network, which only core services join. The Vault metrics token
  can only read `sys/metrics`.
