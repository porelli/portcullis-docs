# 📂 Samba

> File sharing over SMB, a home folder per person and shared folders with their own readers, writers and Time Machine backups, each person with their own file-share password

**Category:** storage  
**Tags:** `files`, `smb`, `samba`, `nas`, `file-sharing`  
**Website:** <https://github.com/ServerContainers/samba>  
**Source:** <https://github.com/ServerContainers/samba>

## About

<div class="app-long-description">
<p>Samba shares folders over SMB, the file-sharing protocol of Windows, macOS and Linux. Each person gets a home folder, and as many shared folders as you add can be given to groups to read or to write. A share can be a Time Machine destination for Macs, with a private backup folder for each person.</p>
<p>There is no web page. Each member of the access group sets their own file-share password on My apps.</p>
</div>

## Authentication

| Property | Value |
|----------|-------|
| **Method** | `custom` |
| **SSO** | :x: No |
| **Group Access** | :white_check_mark: |
| **Group Admin** | :x: |
| **Access Group** | `users_samba` |

<div class="admonition info">
<p class="admonition-title">Auth Notes</p>
<p>No web page: file sharing over SMB. Each member of <code>users_samba</code> creates their own file-share password on My apps and gets a Home share plus the shared folders their groups allow.</p>
<p><strong>People and shares:</strong></p>
<ul>
<li>Each member of <code>users_samba</code> creates their own file-share password on My apps (<code>people.&lt;domain&gt;</code>) after a fresh passkey sign-in, and gets the share <strong>Home</strong>: their own folder <code>&lt;homes&gt;/&lt;username&gt;</code> (owned by their Hub uid, mode 0700).</li>
<li>Shared folders: the admin adds a share (as many as needed, up to 64), picks its shared folder, gives it a name and reader and writer groups. Readers can read, writers can also write, nobody else in the instance can open it. Each share can be read-only (mounted read-only), hidden, limited to some of the Local networks, written as the folder's owning app, or a Time Machine destination (each person backs up into their own private subfolder, with an optional size limit).</li>
<li>Files land as <code>&lt;the person's uid&gt;:&lt;the folder's gid&gt;</code> (force group), mode 0660, directories 2770.</li>
<li>To share a folder with everyone who has access, pick <code>users_samba</code> as its reader group.</li>
</ul>
<p><strong>Passwords:</strong> the password is shown once. The Hub keeps only its NT hash on the <code>hub_secrets</code> volume, mounted read-only here, never in a backup. Someone who leaves the access group, or whose account is deleted, loses the password at once, and someone who leaves a share's groups loses that share at once: the Hub's hook removes the account or the share and ends their open sessions within seconds (a change made directly in LLDAP within about a minute).</p>
<p><strong>Image:</strong> ServerContainers samba (smbd-only, Samba 4.23 on Alpine). Its <code>/container/scripts/entrypoint.sh</code> never runs, so none of its <code>ACCOUNT_*</code>, <code>GROUP_*</code>, <code>SAMBA_*</code> or <code>AVAHI_*</code> variables does anything (setting one is ignored; an <code>ACCOUNT_*</code> would only put a password in <code>docker inspect</code>). The container starts with <code>portcullis-sync --boot</code>, which writes the whole <code>smb.conf</code>, the passdb (smbpasswd on tmpfs) and the Unix accounts from the Hub's people file and hash files; then runit supervises smbd alone (no nmbd, avahi or wsdd2). The image has no default account.</p>
<p><strong>SMB is hardened and verified:</strong> SMB3 only (3.1.1), encryption and signing required, NTLMv2 only, no guest or anonymous access, no NetBIOS, port 445 only, <code>hosts allow</code> = the Hub's Local networks (an empty list keeps the instance from starting). <code>testparm</code> must show exactly these values or smbd doesn't start. Publish 445 on the LAN or VPN only (<code>lan_only</code>); Docker's published ports bypass ufw.</p>
<p><strong>Capabilities:</strong> <code>cap_drop: ALL</code>, then:</p>
<ul>
<li><code>CHOWN</code>: a new person's home folder is created and given to their uid.</li>
<li><code>SETUID</code> and <code>SETGID</code>: smbd acts as each person with the folder's group; the Hub's files and each folder's size are read as their owner, a privilege drop with runit's <code>chpst</code> instead of <code>DAC_OVERRIDE</code> / <code>DAC_READ_SEARCH</code>, which this container never has.</li>
<li><code>NET_BIND_SERVICE</code>: port 445.</li>
</ul>
<p><code>no-new-privileges</code>. The root filesystem isn't read-only: <code>portcullis-sync</code> writes <code>/etc/passwd</code>, <code>/etc/group</code> and <code>/etc/shadow</code> (each person's Unix account, the <code>pfg&lt;gid&gt;</code> group of each shared folder and the <code>pfu&lt;uid&gt;</code> account of a folder's owning app) and the start writes runit's service directory (<code>/run/portcullis-sv</code>). The hashes, the passdb and Samba's state are on tmpfs, and <code>/shares</code> is a small tmpfs: each share's folder is mounted at <code>/shares/&lt;id&gt;</code>, so a share without one has nothing to serve. A healthcheck reports unhealthy while <code>smb.conf</code> no longer verifies or smbd isn't running.</p>
<p><strong>Checks the doctor shows:</strong></p>
<ul>
<li>A home folder that belongs to a former account (an account deleted and created again gets a new uid) is never served; the File sharing tab and the doctor show it.</li>
<li>Share names are refused, case-insensitively, when Samba reserves them (<code>global</code>, <code>homes</code>, <code>printers</code>, <code>print$</code>, <code>ipc$</code>, <code>home</code>) or another share has the same name; a share the script can't serve (no folder, no allowed network inside Local networks, an owner it can't use) is reported; the doctor shows it.</li>
<li><strong>Allowed networks are not a security boundary</strong> while Docker's userland proxy hides client addresses (the default): every client then reaches Samba from the container's gateway, and the doctor warns (<code>share_filter_ineffective</code>). Who can reach port 445 is decided by its bind address and the host firewall.</li>
</ul>
<p><strong>Bonjour</strong> is off by default: people connect with the <code>smb://</code> address shown on My apps (Finder → Go → Connect to Server). Bonjour opt-in mounts the host's Avahi services directory at <code>/portcullis/avahi</code> and writes <code>portcullis-&lt;instance&gt;.service</code> there, not the image's fixed <code>samba.service</code> (two instances would overwrite each other); Time Machine shares are advertised as backup disks.</p>
<p><strong>Updates:</strong> upstream tags name the Alpine and Samba versions (<code>smbd-only-a&lt;alpine&gt;-s&lt;samba&gt;-r&lt;n&gt;</code>); Dependabot follows them.</p>
</div>

## AI support

**No AI support:** Serves files to people's computers over SMB; there is no app API for an AI to act through.

## Images

Pinned by version tag and digest; Dependabot proposes updates.

| Service | Image | Digest |
|---------|-------|--------|
| `samba` | `ghcr.io/servercontainers/samba:smbd-only-a3.24.3-s4.23.8-r0` | `sha256:04fb3bd3da74…` |

## Settings

Options an admin sets in the Hub's [settings panel](../operations/hub.md#app-settings) (person-entered ones: each person, on [My apps](../operations/hub.md#my-apps)). **Scope** and **Applies** are explained in the [Manifest Reference](../guides/manifest-reference.md#settings).

| Setting | Type | Scope | Applies | Description |
|---------|------|-------|---------|-------------|
| **File-share password** | `person_secret` | per person | `live` | Each person's own password for their Home share and the shared folders they may use, created on My apps. The Hub keeps only its NT hash. |
| **File owner id** | `person_id` | per person | `restart` |  |
| **Home folders** | `path` | instance | `restart` | Host directory holding every person's home folder (&lt;username&gt;, owned by their uid, mode 0700), shared as Home. Empty = a Docker volume. Mounted at `/homes` (rw). Per-person folders: writes as each person's own uid (`uid`) and private group (`uid`); one `<username>` folder per person, mode `0700` (it can't be a [shared folder](../operations/hub.md#shared-folders)). [Doctor](../operations/hub.md#doctor) check: the filesystem needs `xattr` and not on `nfs`, `cifs`, `fuse` (macOS clients store metadata in extended attributes). |
| **Shared folders** | `records` | instance | `live` | Folders shared over SMB, each with its own readers and writers and options. Add as many as you need; a share isn't served until it has a shared folder, a name and a reader or writer group. Removing a share never deletes a file. |
| **Shared folders › Folder** | `path` | instance | `live` | The shared folder this share serves (pick it here, or under Settings → Storage). Files are written as each person's uid with the folder's group. Required. Mounted at `/shares/<id>` (rw). [Shared folder](../operations/hub.md#shared-folders) ready: writes as each person's own uid (`uid`) with the folder's group; joins the folder's group itself, from `PORTCULLIS_FOLDER_GID_FOLDER`. [Doctor](../operations/hub.md#doctor) check: the filesystem needs `xattr`, `acl` and not on `nfs`, `cifs`, `fuse` (macOS clients store metadata in extended attributes; the folder's group needs ACLs). |
| **Shared folders › Share name** | `string` | instance | `live` | The name people see (smb://&lt;address&gt;/&lt;name&gt;). Not global, homes, printers, print$, ipc$ or home, and not another share's name (compared case-insensitively). Required. |
| **Shared folders › Comment** | `string` | instance | `live` | Shown next to the share in file browsers. |
| **Shared folders › Readers** | `groups` | instance | `live` | Groups whose members can read the share. |
| **Shared folders › Writers** | `groups` | instance | `live` | Groups whose members can read and write the share. |
| **Shared folders › Read-only** | `bool` | instance | `live` | Mount the folder read-only for this share: nobody can write, writers included (a write fails at the filesystem). Default: `false`. |
| **Shared folders › File owner** | `enum` | instance | `live` | Each person: files belong to the person who wrote them. The app that owns the folder: every file written over SMB belongs to the app that owns the shared folder (e.g. Nextcloud), so people can't tell who wrote what; only when an app owns the folder. Choices: `person`, `folder_owner`. Default: `person`. |
| **Shared folders › Time Machine** | `bool` | instance | `live` | Make the share a Time Machine destination: each person backs up into their own subfolder, which nobody else can read. Default: `false`. |
| **Shared folders › Backup size limit (per person)** | `size` | instance | `live` | Time Machine prunes old backups to stay under it. Cooperative, not a hard quota. Only for a Time Machine share. Default: `unlimited`. |
| **Shared folders › Allowed networks** | `list` of `string` | instance | `live` | Narrow the share to these networks (each inside your Local networks; empty = all of them). Takes effect only when the server sees client addresses (Docker's userland proxy off, or a direct VPN route): who can reach port 445 is decided by its bind address and your firewall. |
| **Shared folders › Hidden** | `bool` | instance | `live` | Not listed when people browse the server. Default: `false`. |
| **Address people connect to** | `string` | instance | `live` | The server's name or IP address on your network, shown on My apps. |
| **Host Avahi services directory (Bonjour)** | `path` | instance | `restart` | For Bonjour advertising: the host's Avahi services directory (usually /etc/avahi/services, writable by root). Empty = no advertising. Turn Advertise off before clearing this setting, or the file stays there. Mounted at `/portcullis/avahi` (rw). [Shared folder](../operations/hub.md#shared-folders) ready: writes as root; the Hub adds the folder's group (`group_add`). |
| **Advertise with Bonjour** | `bool` | instance | `live` | Writes portcullis-&lt;instance&gt;.service into the Avahi directory above so Macs see the server in Finder. Advertising shows the server to everyone on the local network. Turn it off before clearing the directory. Default: `false`. |

## Host Ports

Ports this app binds on the host. Collisions with other enabled apps block enable; each binding can be rebound or disabled from the Hub UI.

| Port | Protocol | Default | Container | Required | Notes |
|------|----------|---------|-----------|----------|-------|
| **SMB** | `tcp` | `445` | `445` | :x: | [LAN only](../operations/hub.md#local-networks): the doctor warns when it is reachable from outside the local networks |
