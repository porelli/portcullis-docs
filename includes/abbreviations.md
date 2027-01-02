*[Group Access]: Restricts an instance's hostnames to members of its access group via group-gate
*[Group access]: Restricts an instance's hostnames to members of its access group via group-gate
*[GROUP ACCESS]: Restricts an instance's hostnames to members of its access group via group-gate
*[group_access]: Manifest flag enabling group-gate restriction to the access group
*[Group Admin]: Maps the admin group to the app's admin role
*[Group admin]: Maps the admin group to the app's admin role
*[GROUP ADMIN]: Maps the admin group to the app's admin role
*[group_admin]: Manifest flag enabling admin group mapping
*[access_group]: LLDAP group required for app access (default instance: users_<app>; other instances: users_<instance-id>)
*[admin_group]: LLDAP group granting admin privileges (default instance: admin_<app>; other instances: admin_<instance-id>)
*[path_groups]: Per-path group requirements within an app
*[admin_paths]: App paths requiring admin group membership
*[forward-auth]: Auth method where Traefik delegates authentication to oauth2-proxy and authorization to group-gate
*[header-auth]: Auth method where apps trust identity headers from Traefik
*[native-oidc]: Auth method where apps implement OpenID Connect directly
*[native-OIDC]: Auth method where apps implement OpenID Connect directly
*[mtls]: Mutual TLS: the amr of a YubiKey certificate sign-in, and the auth method of apps whose sign-in is a certificate at the TLS handshake
*[mTLS]: Mutual TLS: a certificate presented at the TLS handshake (Portcullis calls them YubiKey and browser certificates)
*[LoA]: Keycloak's Level of Authentication; Portcullis doesn't use levels (sign-in templates decide)
*[acr]: OIDC Authentication Context Class Reference; Portcullis doesn't use it (amr and sign-in templates decide)
*[amr]: Authentication Methods Reference - the sign-in methods used in the session (pwd, otp, spk, dpk, hwk, mtls, file; inv for a setup link)
*[TOTP]: Time-based one-time password (RFC 6238): the 6-digit code of an authenticator app, Portcullis's totp sign-in method (amr otp)
*[hwk]: amr of a security key passkey (a YubiKey touch)
*[group-gate]: Per-request authorization middleware checking revocation, groups and path groups, then the sign-in template
*[LLDAP]: Light LDAP directory server storing users and groups
*[Keycloak]: Identity provider handling passkeys, YubiKey and browser certificates, and OIDC/SAML
*[Traefik]: Reverse proxy terminating TLS and routing requests by hostname
*[oauth2-proxy]: Forward authentication service redirecting to Keycloak for sign-in
*[OIDC]: OpenID Connect - authentication layer on top of OAuth 2.0
*[SAML]: Security Assertion Markup Language - XML-based SSO protocol
*[PIV]: Personal Identity Verification - YubiKey smartcard standard
*[WebAuthn]: Web Authentication API for FIDO2 passkeys
*[passkey]: FIDO2 credential — a YubiKey or another security key, used for passwordless sign-in
*[FIDO2]: Modern passwordless authentication standard
*[CRL]: Certificate Revocation List - lists revoked YubiKey or browser certificates (one per certificate authority)
*[delta CRL]: Incremental CRL containing only changes since the last full CRL
*[DNS-01]: ACME challenge proving domain control via DNS TXT records
*[ACME]: Automated Certificate Management Environment - protocol for issuing certificates
*[DNS plan]: The records Portcullis wants for a name (address, caa, nomail sets), their live values and status, and the zone's DNSSEC state (dns plan, the Hub's DNS panel)
*[CAA]: Certification Authority Authorization: DNS records naming which CA (and, with accounturi, which ACME account) may issue certificates for a name
*[DS record]: Delegation Signer: the digest of a zone's DNSSEC key, published at the parent zone through the registrar
*[DNSSEC]: DNS Security Extensions: signed DNS records that validating resolvers check
*[wildcard certificate]: TLS certificate valid for all subdomains (*.domain)
*[policy file]: JSON file (version 6) with the sign-in methods and templates, and full hostnames mapped to templates, groups and expiries
*[public exception]: Unauthenticated paths for share links (off by default)
*[public exceptions]: Unauthenticated paths for share links (off by default)
*[share token]: URL token granting anonymous access to a specific resource
*[share tokens]: URL tokens granting anonymous access to specific resources
*[step-up]: Asking for one more sign-in method (pc_method) when the session doesn't meet the app's template
*[setup link]: One-time invite URL for enrolling a user's first passkey
*[setup links]: One-time invite URLs for enrolling users' first passkeys
*[delegated permission]: Permission granted to non-admins to manage people (edit_details, invite, remove, sign_in_help)
*[delegated permissions]: Permissions granted to non-admins to manage people (edit_details, invite, remove, sign_in_help)
*[edit_details]: Delegated permission to update user profile fields
*[rule-based group]: Group whose membership is computed from user attributes
*[rule-based groups]: Groups whose membership is computed from user attributes
*[added by hand]: In a rule-based group whatever the rule says, through an entry with a reason (and an optional end) set on the group's page
*[kept out]: Left out of a rule-based group although the rule matches, through an entry with a reason (and an optional end) set on the group's page
*[group page]: A group's page on people.<domain> (#groups/<group>), the only place its membership changes
*[tombstone]: Deleted user record preventing name reuse
*[tombstones]: Deleted user records preventing name reuse
*[extra domain]: Additional domain served alongside the primary Portcullis domain
*[extra domains]: Additional domains served alongside the primary Portcullis domain
*[people page]: Users & Groups interface at people.<domain> (any signed-in user)
*[People page]: Users & Groups interface at people.<domain> (any signed-in user)
*[socket proxy]: Engine API gateway that exposes only the endpoints a service needs
*[socket proxies]: Engine API gateways that expose only the endpoints services need
*[instance]: An independent deployment of a template with its own data, settings, and groups
*[instances]: Independent deployments of a template with their own data, settings, and groups
*[default instance]: The instance of a template whose id equals the template id
*[main domain]: The primary Portcullis domain (PORTCULLIS_DOMAIN)
*[main-domain host]: A hostname under the main domain (<label>.<main domain>)
*[extra-domain host]: A hostname on an added domain
*[immutable host]: Host router whose hostname cannot be changed after instance creation
*[host router]: Traefik router with a Host() rule alone, defining an instance hostname
*[access role]: Keycloak client role enforcing access group membership for native-OIDC apps
*[My apps]: Tab on people.<domain> where each person sees their own app settings and enters their own values
*[person-entered]: A setting each person enters for themselves on My apps (scope person_entered)
*[data file]: JSON (or tsv) file the Hub writes for an app's settings and bind-mounts read-only into the app
*[data files]: JSON (or tsv) files the Hub writes for an app's settings and bind-mounts read-only into the app
*[privileged option]: A per-person setting that grants a privilege; per-group values only from groups delegates can't steer
*[privileged options]: Per-person settings that grant a privilege; per-group values only from groups delegates can't steer
*[fixer helper]: Short-lived container the Hub starts from its own image to scan or fix a shared folder's ownership (no network, only the mode's capabilities)
*[LAN only]: A template port that should be reachable only from the local networks; the Hub's doctor judges its binding
*[file-share password]: Per-person SMB password each person creates on My apps after a fresh sign-in; the Hub keeps only its NT hash
*[file-share passwords]: Per-person SMB passwords each person creates on My apps after a fresh sign-in; the Hub keeps only their NT hashes
*[fresh auth]: A new sign-in, with a method the governing template accepts, within the last 5 minutes, proven to the Hub with an ID token
*[router-less]: A custom-auth template with no Traefik router (no web page), such as the SMB file-sharing templates
*[secrets epoch]: Random value the Hub keeps both in state.yaml and on the hub_secrets volume; a mismatch voids every file-share password
*[records option]: A repeatable group of settings (type records): the admin adds, removes and reorders records, each a group of fields with a Hub-assigned id
*[setting address]: A record field's key, <option>/<record id>/<field> (e.g. shares/k3j2m7qa/folder)
*[MCP]: Model Context Protocol - how AI clients such as Claude call tools of an app
*[mcp-gate]: Core service that checks every MCP request (token, population, tool policy, limits, confirmations) and forwards it as the person
*[companion]: The MCP server of an app (built in, or the upstream's or a vetted community image) that the AI talks to through mcp-gate
*[companions]: The MCP servers of apps (built in, or upstream or vetted community images) that the AI talks to through mcp-gate
*[AI page]: An ai-chat instance (LibreChat): a chat app whose models come from the admin's providers and whose tools are "all my apps"
*[All my apps]: The one MCP endpoint (https://mcp.<domain>/mcp) that merges every app a person can use with AI, plus their Portcullis account
*[Portcullis MCP]: The Hub's own MCP server: hub.<domain>/mcp for administrators, people.<domain>/mcp for everyone
*[identity mode]: How a person's identity reaches an app's MCP companion: app_token, identity_headers or app_oauth
*[app_token]: AI identity mode: the Hub mints a per-person app credential that mcp-gate injects on every call
*[identity_headers]: AI identity mode: mcp-gate sends the person's identity headers plus a caller secret only the companion knows
*[app_oauth]: AI identity mode: the app is its own MCP OAuth server; mcp-gate is not in the path
*[revoke_all]: AI hook action revoking every Portcullis-minted AI credential of a companion, for every person
*[model provider]: An LLM endpoint (LiteLLM, OpenAI-compatible, Anthropic, OpenAI, Google, Azure OpenAI) an AI page sends chats to
*[PKCE]: Proof Key for Code Exchange - binds an OAuth authorization code to the client that asked for it
*[op record]: Operation record stored per instance (ops/<id>.json) with progress steps, what was created, and the outcome
*[point of no return]: The step after which an operation can no longer be stopped (only delete has one: the first volume removal)
*[sign-in method]: One of six ways to sign in (password, synced passkey, browser certificate, device-bound passkey, security key passkey, YubiKey certificate), switched on or off for the whole server
*[sign-in methods]: The six ways to sign in (password, synced passkey, browser certificate, device-bound passkey, security key passkey, YubiKey certificate), each switched on or off for the whole server
*[sign-in template]: A named rule over sign-in methods (all of / any of, nested), with a score out of 5
*[sign-in templates]: Named rules over sign-in methods (all of / any of, nested), each with a score out of 5
*[pc_method]: Step-up parameter naming the one sign-in method Keycloak should ask for
*[add-stronger]: Settings switch allowing a person to add a stronger sign-in method than the one they signed in with
*[sign_in_help]: Delegated permission to help people reset their sign-in: send a setup link, remove passkeys, revoke certificates (never a password)
*[Sign-in page]: Each person's page for their sign-in methods, certificates and sign-in history, at people.<domain>/signin
*[YubiKey certificate]: A sign-in certificate on a YubiKey (PIV), issued by the internal certificate authority's pki_int; amr mtls
*[YubiKey certificates]: Sign-in certificates on YubiKeys (PIV), issued by the internal certificate authority's pki_int; amr mtls
*[browser certificate]: A sign-in certificate in a .p12 file installed in a browser, issued by the internal certificate authority's pki_file; amr file
*[browser certificates]: Sign-in certificates in .p12 files installed in browsers, issued by the internal certificate authority's pki_file; amr file
*[pki_file]: Vault mount of the browser certificate CA (an intermediate of the internal certificate authority)
*[pki_int]: Vault mount of the YubiKey certificate CA (an intermediate of the internal certificate authority)
*[internal certificate authority]: Portcullis's own CA in Vault (root, pki_int, pki_file) that issues YubiKey and browser certificates
*[Internal certificate authority]: Portcullis's own CA in Vault (root, pki_int, pki_file) that issues YubiKey and browser certificates
*[website certificate]: The HTTPS certificate browsers check (Let's Encrypt), as opposed to YubiKey and browser certificates
*[sign-in history]: A person's sign-ins, step-ups, failures, apps opened, help received and impersonations, merged from Keycloak events, group-gate's opened log and the Hub's audit
*[added domain]: An extra domain added in Hub Settings → Domains (the domains service manages its records and website certificate)
*[added domains]: Extra domains added in Hub Settings → Domains (the domains service manages their records and website certificates)
*[impersonation]: An administrator signed in as another person (fresh YubiKey touch, typed reason, 30 minutes at most, banner, record and notice)
*[pc_imp]: Token claim of an impersonated session: the impersonation's id and end time
*[rootless Podman]: Podman run by an unprivileged account: container root is that account, not host root
*[Rootless Podman]: Podman run by an unprivileged account: container root is that account, not host root
*[engine socket]: The container engine's API socket (Docker's, or the operator's Podman socket), mounted only by the two socket proxies
*[VPN-only]: An app reachable only through a Portcullis-wired VPN and still behind sign-in, never from the internet
*[vpnsecure]: Traefik entrypoint for VPN traffic (port 8443, trust PROXY v2 from wg only)
*[built-in provider]: The people role of core's wg service: Portcullis's own WireGuard VPN, whose devices people add on its VPN page
*[wg service]: Core's userspace WireGuard service: the edge for every VPN provider and the built-in people VPN
*[VPN provider]: A path through which people's devices reach VPN-only apps: the built-in WireGuard VPN, or a Marketplace VPN app (Headscale) an admin wired on its VPN tab
*[VPN providers]: Paths through which people's devices reach VPN-only apps: the built-in WireGuard VPN, and Marketplace VPN apps (Headscale) an admin wired on their VPN tab
*[VPN edge]: The wg service's edge role: one TCP port per wired VPN provider; it checks every connection's address against that provider's ranges and fresh device list, then passes it to Traefik's vpnsecure with PROXY v2
*[edge port]: A wired VPN provider's own TCP port on the wg service (9001 + slot), reachable only from that provider's gateway
*[device binding]: group-gate's VPN check: the client's VPN address must be a current device of its provider, owned by the signed-in person
*[public set]: What stays on the internet in VPN server mode: the HTTP redirect, VPN UDP ports, VPN control routers, opted-in public links and (with public enrolment) the sign-in and enrolment pages
*[people role]: The wg service's built-in WireGuard VPN for people (UDP 51820, tunnel 10.213.0.0/22, split tunnel to Portcullis only)
*[k3s]: A small single-binary Kubernetes distribution; Portcullis's supported Kubernetes target, installed by ./portcullis init (embedded etcd, one node or a multi-node cluster)
*[ServiceLB]: k3s's built-in LoadBalancer: it publishes every port of a LoadBalancer Service on the node
*[PSA]: Pod Security Admission: Kubernetes's built-in pod security levels (privileged, baseline, restricted) per namespace
*[PVC]: PersistentVolumeClaim: a Kubernetes volume; Portcullis's take their owner, group and mode from annotations
*[PVCs]: PersistentVolumeClaims: Kubernetes volumes; Portcullis's take their owner, group and mode from annotations
*[NetworkPolicy]: A Kubernetes rule that says which pods may connect to which pods and ports
*[NetworkPolicies]: Kubernetes rules that say which pods may connect to which pods and ports
*[IngressRoute]: Traefik's Kubernetes object for one router (rule, entrypoints, middlewares, TLS options)
*[IngressRoutes]: Traefik's Kubernetes objects, one per router (rule, entrypoints, middlewares, TLS options)
*[helper pod]: A short-lived pod from the Hub's own image that copies a volume or runs the folder fixer over exec; no network (except the NetworkPolicy probe's pods), no token
*[helper pods]: Short-lived pods from the Hub's own image that copy volumes or run the folder fixer over exec; no network (except the NetworkPolicy probe's pods), no token
*[admission self-test]: The Hub's dry run of one forbidden object per admission binding: each must be denied by its own binding (portcullis-apps-guard-* or portcullis-edge-guard-routes), or every runtime operation is refused
*[cluster guard]: The Hub's checks on Kubernetes (apps namespace, exact Role, admission self-test, NetworkPolicy probe) at start, every 60 s and before every deploy; until they hold every runtime operation answers 503
*[Kubernetes baseline]: The capabilities an app may add on Kubernetes: AUDIT_WRITE, CHOWN, DAC_OVERRIDE, FOWNER, FSETID, KILL, MKNOD, NET_BIND_SERVICE, SETFCAP, SETGID, SETPCAP, SETUID, SYS_CHROOT
*[forbidden roots]: Host paths no shared folder or path setting may touch: Docker's data root, or on Kubernetes the containerd root and the volume storage directory
*[edge namespace]: portcullis-edge on Kubernetes: the only namespace Traefik watches; it holds every IngressRoute and Middleware and the apps' pinned ExternalName Services, never a Secret
*[params generation]: The hash of the admission params on Kubernetes: each change gets new params and bindings, proved live before the old ones are removed
*[Stalwart]: The first mail provider app (Marketplace template stalwart): SMTP, submission and IMAP, with a built-in spam filter
*[mailctl]: The Portcullis service that alone configures Stalwart: mailboxes, DNS records, DKIM keys, policies and checks
*[mail_users]: The Hub-managed group whose members get a mailbox
*[mail password]: A per-device password for mail apps only (IMAP and submission), created by the person on their Sign-in page, shown once
*[mail passwords]: Per-device passwords for mail apps only (IMAP and submission), created by each person on their Sign-in page, shown once
*[MX]: Mail exchanger: the DNS record naming the server that receives a domain's mail
*[SPF]: Sender Policy Framework: a TXT record listing who may send mail for a domain
*[DKIM]: DomainKeys Identified Mail: a signature on each message, checked against a public key in DNS
*[DMARC]: A DNS policy telling receivers what to do with mail that fails SPF and DKIM alignment (none, quarantine, reject)
*[MTA-STS]: Mail Transfer Agent Strict Transport Security: a policy telling other servers to deliver only over valid TLS
*[TLS-RPT]: SMTP TLS reporting: other servers send daily reports about TLS problems delivering to you
*[DANE]: DNS-based Authentication of Named Entities: TLSA records, trusted through DNSSEC, pinning a server's TLS key
*[TLSA]: The DNS record DANE uses to pin a TLS key (Portcullis publishes 3 1 1, the SPKI hash)
*[PTR]: Reverse DNS: the name an IP address points back to, set by whoever owns the address
*[GTUBE]: The standard spam test string: a message carrying it in the Subject must be refused
*[worker server]: A machine that runs app instances for the primary Portcullis server: only its agent and socket proxy, reached over the link tunnel it dials out
*[worker servers]: Machines that run app instances for the primary Portcullis server: only their agent and socket proxy, reached over the link tunnel they dial out
*[link role]: The third role of the wg service: the WireGuard server worker servers dial out to (UDP 51821, subnet 10.214.0.0/24)
*[join code]: A one-time secret from Settings → Servers, valid 15 minutes, shown once: pcj1.… for ./portcullis worker join (stdin), pcj2.… for a cluster node's join.sh (pasted when asked)
*[primary-only]: A template that can't run on a worker server (core volumes, TCP/UDP routers, AI, VPN providers, per-person secrets, …)
*[portcullis-agent]: The worker server's agent: serves the Hub's narrow API inside its own WireGuard tunnel and drives the engine through socket-proxy-agent
*[socket-proxy-agent]: The worker server's socket proxy: the only container there that mounts the engine socket, shared with the agent alone
*[mail slot]: The one place a mail server plugs into Portcullis: core's certificate, TLSA, networks and volumes plus the Hub's provider API client; open while PORTCULLIS_MAIL=on
*[mail provider]: The app instance wired into the mail slot (a Marketplace template with a mail: block, e.g. Stalwart); only the wired instance gets the slot's ports, secrets and certificate
*[mail providers]: App instances that can be wired into the mail slot (Marketplace templates with a mail: block, e.g. Stalwart); at most one is wired at a time
*[CNPG]: CloudNativePG: the Kubernetes operator that runs Portcullis's Postgres (one instance, or a primary with synchronous standbys in HA)
*[SNR]: Self Node Remediation (medik8s): resets an unhealthy node through its watchdog so its stateful pods can move safely (fencing)
*[NHC]: Node Healthcheck Operator (medik8s): installed with Self Node Remediation; Portcullis's nodeadm opens the remediations itself
*[PDB]: PodDisruptionBudget: how many pods of a set may be down at once; a drain respects it
*[N−1]: The check that every node's loss leaves room for what must keep running: green, yellow, red or unknown per node
*[nodeadm]: Portcullis's cluster node service: enrols, labels, removes and revokes nodes; the only holder of the k3s server token
*[nodeagent]: portcullis-nodeagent: the host service on every cluster node (the mesh, probes, k3s install), reached over pcmesh with mTLS
*[pcmesh]: The node mesh: kernel WireGuard between cluster nodes, UDP 51830, subnet 10.215.0.0/24
*[front door]: The domains service's role in HA that keeps one DNS address per healthy ingress node and orders the main domain's certificate
*[T_fence]: The fencing safe time, 150 s: after it a lost node is taken as reset and its volumes may move
*[Longhorn]: The replicated block storage in HA (2 replicas per volume) for the Hub's, domains' and wg's volumes
*[host care]: Opt-in upkeep of a server's operating system: security updates, announced reboots and health checks
*[Host care]: Opt-in upkeep of a server's operating system: security updates, announced reboots and health checks
*[hostcare]: Host care's one-shot root program on each server: it does every check, fix and reboot decision
*[boot-loop hold]: Host care's stop on every further reboot of a server that came back unhealthy; cleared on the server with host clear-hold
