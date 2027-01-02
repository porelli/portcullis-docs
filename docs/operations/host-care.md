# Host care

Host care looks after the server's operating system. It installs updates,
removes old kernels, reboots in a window you choose, checks the server's
health after a reboot, and stops further reboots after a bad boot. It also
reports disk space, the clock, failed services, kernel errors and the
distribution's end of life.

Host care is **optional and off by default**. Portcullis runs the same with it
off, and nothing is written for it while it is off. It never upgrades the
distribution to a new release.

The commands are in the [CLI reference](cli.md#host-care). The root program,
its files and what the Hub can do through them are in
[Security & Hardening](hardening.md#host-care). The metrics and alerts are in
[Monitoring](monitoring.md#host-care-metrics). The exact interfaces are in
[contracts §21](../guides/integration-contracts.md#21-host-care-new-host-care).

## Where it runs

Each server is turned on by itself, on that server. The Hub can change the
settings and ask for a reboot, but it can never turn host care on.

| Server | Turn it on with | What runs it | Settings come from |
|--------|-----------------|--------------|--------------------|
| Single server or primary | `./portcullis host enable` on it | A systemd timer, hourly | `enable`'s options, then the [Hub](hub.md#host-care) |
| [Worker](servers.md#host-care-on-worker-servers) | `./portcullis host enable` on the worker | The same systemd timer | `enable`'s options, then the Hub, through the worker's agent |
| [Kubernetes](#host-care-on-kubernetes) node | On the node itself | `nodeagent`, hourly | One set for the whole cluster, changed in the Hub |

It needs systemd and one of these distributions: Debian 12 or 13, Ubuntu
24.04 or 26.04, Fedora 44 or 45, or RHEL, AlmaLinux or Rocky Linux 9 or 10.
Anything else is refused with nothing installed.

## Settings

| Setting | Default | Meaning |
|---------|---------|---------|
| Mode | `C` | When a pending reboot happens (below) |
| Window | `sun@03:00+120` | The days, start time and length (60 to 360 minutes) in which automatic reboots start, in the server's time zone |
| Grace | 14 days | 1 to 90 days. How long a pending reboot waits in mode `C`, or before mode `B` warns |
| Updates | security only | Security updates only, or all updates |

The defaults apply to the first `./portcullis host enable`. Running `enable`
again on a server where host care is on keeps its settings and changes only the
options you give, on a single server, primary, worker and Kubernetes install
host alike ([`host enable`](cli.md#host-enable)).

| Mode | When a pending reboot happens |
|------|-------------------------------|
| `A` | In the first window at least 24 h after it is announced |
| `B` | Never by itself. You ask for it; after the grace period it is reported as a warning |
| `C` (default) | In the first window after the grace period, announced at least 24 h before |

A **window** is written `<days>@<HH:MM>[+<minutes>]`: `daily`, or a comma list
of `mon` … `sun`. Examples: `sun@03:00+120`, `daily@04:30`,
`sat,sun@02:00+180`.

## What enable changes

`enable` first records every file and unit it is about to change, in a
root-only `prior.json`. Then it installs what is missing and changes:

| Distribution | Changes |
|--------------|---------|
| Debian, Ubuntu | Installs `unattended-upgrades` and `needrestart` if missing. Adds `/etc/apt/apt.conf.d/52portcullis-hostcare` (automatic updates, no automatic reboot or kernel removal, runtime packages held) and `/etc/needrestart/conf.d/50-portcullis-hostcare.conf`, which lists services instead of restarting them. Enables `apt-daily.timer` and `apt-daily-upgrade.timer` |
| RHEL family (dnf4) | Installs `dnf-automatic` and `dnf-plugins-core` if missing, rewrites `/etc/dnf/automatic.conf` (apply updates, never reboot, runtime packages excluded) and enables `dnf-automatic.timer` |
| Fedora (dnf5) | Installs `dnf5-plugin-automatic` and `dnf5-plugins` if missing, writes `/etc/dnf/automatic.conf.d/zz-portcullis-hostcare.conf` with the same settings and enables `dnf5-automatic.timer` |

On a single server, primary or worker it also installs the root-owned
`hostcare` program, taken from core's signed `portcullis-hostcare` image for
this checkout ([Core images](hardening.md#core-images-signed-and-pulled-by-digest);
built from the checkout with `PORTCULLIS_CORE_IMAGES=local`), and installs four systemd units
(`portcullis-host.timer`, `portcullis-host.service`,
`portcullis-host-request.path` and `portcullis-host-boot.service`). A single
server or primary then recreates the Hub with host care's folder. Kubernetes
nodes get no units: `nodeagent` runs host care.

[`disable`](cli.md#host-disable) puts every recorded file (content, mode and
owner) and unit back and removes only the packages `enable` installed.

!!! warning "Edits made while host care is on are lost"
    `disable` restores the files it recorded at `enable`. Copy any later change
    of yours to one of the files above before you turn host care off.

## When it reboots

Updates that need a reboot wait for it. So do upgrades of the container
runtime: Docker, containerd, Podman, k3s and their helpers, the moby packages
and the distributions' own Docker packages. The automatic updates never
install them, because that stops every container, sign-in included. Host care
installs them right before a reboot.

Automatic reboots and "next window" requests start only inside the window.
A "now" request doesn't wait for it, except on Kubernetes (below). A reboot
starts only when each step passes, in this order:

1. No hold is set.
2. No reboot by host care in the last 24 h. This covers automatic reboots and
   requests from the Hub. A [`host reboot`](cli.md#host-reboot) is not held
   back by this limit, but it counts toward it.
3. No Portcullis operation is running, and no `./portcullis` command holds its
   lock. If that can't be told, it counts as running. From here on host care
   holds the CLI lock itself.
4. On a server that holds the core, `./portcullis backup` succeeds, run as the
   operator.
5. On Kubernetes, the cluster grants the node a maintenance window.
6. The running containers with a restart policy are noted (single server,
   primary and worker).
7. The held runtime upgrades are installed.
8. Steps 3 and 5 are checked again, then the server reboots.

A failed step postpones the reboot to the next window and raises an alert.
If the runtime upgrade ran and a later step failed, the containers it stopped
are started again as soon as no operation is running.

**After the reboot**, host care checks the server's health for up to 15
minutes: `./portcullis status` (or `worker status` on a worker) as the
operator, and every noted container running and healthy. A noted container
that stays stopped is started once. If the check fails, a **hold** stops all
further reboots until you [clear it](#a-boot-loop-hold).

## Host care on Kubernetes

[Kubernetes](kubernetes.md) is experimental. Host care is turned on per node,
on the node itself, never from the Hub:

| Node | Command |
|------|---------|
| The install host | `./portcullis host enable` |
| A node already joined | `sudo /usr/local/lib/portcullis/nodeagent hostcare enable` |
| A new node | End the join command [`node add`](cli.md#node-add) prints with `\| sudo sh -s -- --hostcare` |

The full path is needed because `sudo`'s `secure_path` doesn't include
`/usr/local/lib/portcullis`. `nodeagent` downloads the `hostcare` program from
the cluster and checks its sha256 against the sum the cluster gives. With
`--hostcare`, `join.sh` downloads it once, checks it against the sum in the
join code and stages it. If host care can't be turned on, the node still
joins, and `join.sh` says to run the `enable` command on it.

**The settings are cluster-wide.** One set, stored in nodeadm, applies to every
node. Change it in the [Hub](hub.md#host-care). `./portcullis host enable` on
the install host sends settings only when you give options, or when the
cluster has none yet: the options you give are laid over the cluster's
settings, and the rest are kept. Each node's window uses the time zone pinned
from that node's first report.

**Turning it off.** From the Hub (**Turn host care off** on a node's card), from
the install host (`./portcullis host disable`, `--node ID` or `--all-nodes`),
or on the node itself (`sudo /usr/local/lib/portcullis/nodeagent hostcare
disable`). An off from the Hub or the install host reaches the node at its next
poll, within 5 minutes; the command doesn't wait for it.

**One node at a time.** A node reboots only in a maintenance window nodeadm
grants:

- only inside the host-care window, or while a reboot request from the Hub is
  pending for that node;
- at most once per node in 24 hours;
- never while an operation runs, a database upgrade runs, a node is being
  removed, or another node is in maintenance or cordoned;
- on a server node, only while every other server is Ready and an etcd member,
  so the cluster keeps its quorum.

Each node is drained first. A single-node cluster reboots without a drain, and
sign-in is down meanwhile. The Hub lists the windows host care opened on each
node. An admin's `./portcullis ha maintenance` works as before
([High availability](high-availability.md)).

A `./portcullis host reboot --at now` on Kubernetes still waits for nodeadm's
window: inside the host-care window, once per 24 h. It can expire (after 6 h)
before a window starts, so use `--at window` unless the window starts within
6 h.

After a reboot, `nodeagent` checks that the node is Ready within 15 minutes
and tells host care the result.

Without [high availability](high-availability.md), node metrics and their
alerts don't reach Prometheus ([Monitoring](monitoring.md#host-care-metrics)).
Use the Hub or `./portcullis host status` there.

## Troubleshooting

### A boot-loop hold

If a server came back unhealthy after a reboot by host care, no further reboot
starts, not even a requested one. [`host status`](cli.md#host-status) and the
Hub show why. Fix the cause, then clear the hold on that server:

- single server, primary, worker or the Kubernetes install host:
  `./portcullis host clear-hold`;
- another Kubernetes node:
  `sudo /usr/local/lib/portcullis/hostcare clear-hold --actor <you>`.

The clear is stored and applied by the next run. The Hub can't clear a hold.

### A reboot that is always postponed

The reason is in [`host status`](cli.md#host-status), the Hub and the
`PortcullisHostRebootPostponed` alert's `reason` label. The usual ones:

| Reason | What to do |
|--------|------------|
| `operation_running`, `cli_lock_held`, `nodeadm_busy` | Wait for the operation or command to finish. The next window retries |
| `ops_file_stale` | The Hub hasn't written its list of running operations for over 10 minutes: check that the Hub runs |
| `backup_failed` | Run `./portcullis backup` and fix what it says |
| `rate_limited` | Host care rebooted in the last 24 h |
| `hold` | [A boot-loop hold](#a-boot-loop-hold) |
| `maintenance_refused` | nodeadm refused the maintenance window: see [Host care on Kubernetes](#host-care-on-kubernetes) |
| `reboot_missed` | The reboot was started but didn't happen within an hour: check the journal |

### An interrupted disable

`disable` never stops a running host-care run; it waits up to an hour for it.
If `disable` itself is interrupted (Ctrl-C, a dropped ssh session), it fails
closed: the host-care units stay disabled, and the package manager's
configuration is either still host care's (runtime packages held, as long as
`prior.json` is there) or already back as before `enable`. The message says
which. Run `./portcullis host disable` again to finish. Until then the
runtime packages stay held.

If `disable` says a unit is in a state it can't restore (for example
`enabled-runtime` or `linked`), set that unit to enabled, disabled or masked
with `systemctl`, then run `disable` again. Nothing was changed.

If `prior.json` is missing, `disable` removes host care but can't restore the
package manager's configuration: check the files in
[What enable changes](#what-enable-changes) by hand.

### Settings seq exhausted

Every settings save gets a number one higher than the last. On Kubernetes the
Hub refuses a save with "host-care settings seq is exhausted" once the
cluster's number reached its bound (2^53 − 1). Normal saves can't get there;
if it happens anyway, reset it on the install host:

1. Turn host care off on every node: `./portcullis host disable --all-nodes`.
   Each node's disable removes the number it applied, so no node refuses the
   fresh number 1.
2. Clear the cluster's settings from nodeadm's state, with jq 1.7 or later
   (jq 1.6 rounds integers above 2^53), as the CLI's own Kubernetes identity:

    ```bash
    kubectl --context "$PORTCULLIS_KUBE_CONTEXT" -n portcullis get secret nodeadm-state -o json \
      | jq '.data["state.json"] |= (@base64d | fromjson | .hostcare.settings = null | tojson | @base64)' \
      | kubectl --context "$PORTCULLIS_KUBE_CONTEXT" replace -f -
    ```

    The Secret only goes through the pipe. If nodeadm wrote it in between,
    `replace` fails with a conflict: run it again.

3. Restart the Hub, which keeps its last number in memory:
   `kubectl --context "$PORTCULLIS_KUBE_CONTEXT" -n portcullis rollout restart deploy/hub`.
4. Save the settings again (the number restarts at 1), then turn host care on
   again on each node.
