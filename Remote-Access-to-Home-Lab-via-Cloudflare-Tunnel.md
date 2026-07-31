Publishing internal home lab services to the internet without opening inbound
ports, using Cloudflare Tunnel for transport and Cloudflare Access for
authentication.

**Status:** working — `pve.aymantech.net` reachable externally, protected by Access
**Date:** 2026-07-31
**Zone:** `aymantech.net` (Cloudflare)
**Plan:** Zero Trust Free

---

## 1. Why this approach

The home lab sits behind a Ziggo router on a dynamic IP. Traditional port
forwarding requires a static IP or dynamic DNS, exposes the service directly to
internet-wide scanning, and is not always possible on CGNAT connections.

Cloudflare Tunnel inverts this. A daemon (`cloudflared`) running inside the LAN
makes **outbound-only** connections to Cloudflare's edge. Requests arrive at
Cloudflare, are authenticated there, and are then pushed down the existing
tunnel to the origin.

Consequences:

- No inbound firewall rule, no port forward, no public IP requirement
- Origin IP is never exposed
- Authentication happens at the edge, before traffic reaches the LAN
- Outbound requirements are minimal: TCP/443 and UDP/7844 (QUIC)

### Architecture

```mermaid
flowchart TD
    device["Phone / laptop<br/>(internet)"]
    edge["Cloudflare edge<br/>(Access policy evaluated here — default deny)"]
    tunnel["cloudflared<br/>(LAN)"]
    proxmox["https://192.168.178.41:8006<br/>(Proxmox web UI)"]

    device --> edge
    edge --> tunnel
    tunnel --> proxmox
```

### When to use something else

For purely administrative access, a mesh VPN (Tailscale, Netbird, WireGuard) is
arguably a better primitive — no public hostname exists at all, so there is no
attack surface to protect in the first place.

Cloudflare Tunnel earns its place for things that should be genuinely public or
shared with others, or where a client install on the far end is undesirable. A
common pattern is running both: mesh VPN for the admin plane, Tunnel for the
published plane.

---

## 2. Prerequisites

- A domain on Cloudflare with an active zone (`aymantech.net`)
- Zero Trust enabled on the account
- A Linux host inside the LAN to run `cloudflared`
- Outbound TCP/443 and UDP/7844 permitted

### Plan selection

Choose **Zero Trust Free**, not Standard.

| | Free | Standard ($7/user/mo) |
|---|---|---|
| Users | up to 50 | unlimited |
| Tunnels, Access, WARP, posture | yes | yes |
| Log retention | 24 hours | 30 days |
| Support / SLA | community | supported |

Everything a home lab needs is in the free tier. Leave **Browser Isolation**
off — it is a separately billed add-on for rendering untrusted web content
remotely, unrelated to reaching your own services.

Seats are consumed by *authenticated users*, not devices. A single operator
uses one of fifty.

Data transfer on the free plan is capped (10 GB) with overage billed per GB, so
do not route backups or media through the tunnel.

---

## 3. Set the team name first

The Zero Trust team name becomes the authentication domain:

```
https://<team-name>.cloudflareaccess.org
```

Every Access login redirects there, and identity provider callback URLs are
built from it. Changing it later means re-registering those callbacks — so set
it before configuring anything else.

**Settings → team name**

Notes:

- The namespace is **global across all Cloudflare customers**, not per-account.
  `aymantech` was already claimed by someone else and had to be changed to a
  variant.
- If a desired name is taken, first check whether *you* hold it under a
  different Cloudflare account before picking an alternative.
- Lowercase alphanumerics and hyphens only.
- This only affects the login redirect. Services still live on your own domain
  (`pve.aymantech.net`), so a less-than-perfect team name is cosmetic.

---

## 4. Create the tunnel

### Do not use `cloudflared tunnel login`

The interactive browser flow writes a `cert.pem` into `~/.cloudflared/` after
you authorise a zone in a browser. On a headless server this is fragile — if
the browser was not already signed in to Cloudflare, the redirect drops the
callback parameters, nothing is authorised, and the terminal sits at
`INF Waiting for login...` indefinitely with an empty `~/.cloudflared/`.

Use a **remotely-managed tunnel** instead. It is created in the dashboard and
authenticated with a token, requiring no browser on the origin host.

### Steps

1. **Networks → Tunnels & Mesh → Create a tunnel**
2. Connector type: **Cloudflared**
3. Name it (e.g. `homelab`)
4. Select the OS/architecture — the dashboard produces an install command with
   an embedded token:

```bash
cloudflared service install eyJhIjoiNGY2M2Y4...
```

5. Run it as root on the origin host. It installs the binary, writes a systemd
   unit, and starts the service.

### Verify

```bash
systemctl status cloudflared
journalctl -u cloudflared -n 50
```

From `cloudflared` 2026.5.2 onward the binary runs connectivity pre-checks at
startup. A healthy start looks like:

```
INF |  SUMMARY: Environment is healthy. cloudflared will use 'quic' as primary protocol.  |
INF precheck component="DNS Resolution"    status=pass  target=region1.v2.argotunnel.com
INF precheck component="DNS Resolution"    status=pass  target=region2.v2.argotunnel.com
INF precheck component="UDP Connectivity"  status=pass  details="QUIC connection successful"
INF precheck component="TCP Connectivity"  status=pass  details="HTTP/2 connection successful"
INF precheck component="Cloudflare API"    status=pass  target=api.cloudflare.com:443
INF precheck complete hard_fail=false suggested_protocol=quic
```

`cloudflared tunnel diag` runs the same checks on demand.

The dashboard should show the tunnel **Healthy** with one connector listed,
including its data centre (e.g. `ams`), version, and origin IP. The origin IP
shown is your ISP-assigned WAN address — expected, and not a leak of anything
internal.

### Token handling

The install token is written to `/etc/cloudflared/token`. **This is the
credential for the tunnel.** Anyone holding it can register a connector and
receive traffic destined for your services.

```bash
chmod 600 /etc/cloudflared/token
chown root:root /etc/cloudflared/token
```

Back it up somewhere recoverable — it is needed to rebuild the connector.

---

## 5. Create the Access application

Do this **before** publishing the hostname. An Access application defines *who
may reach* a hostname; it does not create DNS or route traffic. Creating it
first means there is never a window where the service is live and unprotected.

**Access controls → Applications → Add an application → Self-hosted**

**Destinations → Public hostnames:**

| Field | Value |
|---|---|
| Subdomain | `pve` |
| Domain | `aymantech.net` |
| Path | *(empty)* |

Notes on the other destination types:

- **Private IPs / private hostnames** apply only to WARP-client access. If you
  are not using WARP, leave them empty — a private IP entry here is inert and
  makes the app's intent ambiguous.
- **Browser rendering** (browser-based SSH/VNC/RDP) is for non-HTTP protocols.
  Leave it off for a web UI.

### Policy — this is mandatory

Access policies are **default-deny**. An application saved with no policy
blocks everyone, including you.

| Field | Value |
|---|---|
| Action | Allow |
| Include | Emails → *your exact address* |

An `Include` rule is required. `Require` and `Exclude` narrow an existing match;
they cannot produce one on their own.

For non-interactive callers (automation, monitoring, Terraform hitting the
Proxmox API) add a second policy using **Service Auth** with a service token,
otherwise those clients receive the login page as HTML.

### Identity provider

One-time PIN over email is enabled by default and works without configuration.
Adding GitHub or Google under **Team & Resources** removes the per-session email
round trip. The callback URL is:

```
https://<team-name>.cloudflareaccess.org/cdn-cgi/access/callback
```

---

## 6. Publish the route

**Networks → Tunnels & Mesh → `homelab` → Published application routes → Add**

> **Navigation note.** There are two different "Routes" pages and they are easy
> to confuse:
>
> | Location | Purpose | Requires WARP? |
> |---|---|---|
> | Sidebar → Networks → Routes | Private CIDR routing | **Yes** |
> | Tunnel → CIDR routes | Private subnets | **Yes** |
> | Tunnel → Hostname routes (Beta) | Private hostname resolution | **Yes** |
> | Tunnel → **Published application routes** | **Public hostnames** | **No** |
>
> Only the last one creates a public DNS record. If the page shows a banner
> about traffic passing via Cloudflare Gateway, you are on a WARP-only page.

| Field | Value |
|---|---|
| Subdomain | `pve` |
| Domain | `aymantech.net` |
| Path | *(empty — matches all paths)* |
| Type | `HTTPS` |
| URL | `192.168.178.41:8006` |

### Origin configuration — required for Proxmox

Expand **Additional application settings**:

- **TLS → No TLS Verify: On** — Proxmox serves a self-signed certificate on
  8006. Without this the TLS handshake fails and requests return 502 or 526.
- **Connection → Connect timeout: `30s`**
- **Connection → Keep alive timeout: `90s`**

The timeouts matter for the noVNC and xterm.js consoles, which hold long-lived
WebSocket connections and drop out at defaults.

The route list shows an **Origin configurations** count. If it reads `0`, no
custom settings were saved and No TLS Verify is not active.

### Catch-all rule

Leave the `http_status:404` catch-all in place. Requests arriving on unmapped
hostnames get a 404 rather than falling through to a real service.

### DNS

Saving the route creates the CNAME automatically:

```
pve  CNAME  <tunnel-uuid>.cfargotunnel.com   (proxied)
```

**If it errors with "A DNS record with this name already exists":** something
already owns that name in the zone. Go to the main dashboard → `aymantech.net`
→ DNS → Records, find it, and either delete it or repoint it manually to
`<tunnel-uuid>.cfargotunnel.com` with the **orange cloud (proxied)** enabled. A
grey cloud breaks the tunnel.

Common cause: a pre-existing A record pointing the name at a private address
(e.g. `192.168.178.41`) for LAN convenience. Private addresses in public DNS
leak internal topology and should live on a local resolver instead.

---

## 7. Verification

Test from a phone on **mobile data**, not the LAN — testing from inside the
network can succeed for the wrong reasons or fail on router hairpinning.

Expected sequence:

1. Cloudflare Access login page
2. Enter email address
3. One-time PIN delivered by email
4. Proxmox login page

The tunnel's **Live logs** tab shows requests in real time and is faster
feedback than inferring from browser behaviour.

DNS check — run this from a machine with a working resolver:

```bash
dig +short pve.aymantech.net
```

Expect Cloudflare anycast addresses (`104.21.x.x`, `172.67.x.x`), not the
origin IP.

---

## 8. Troubleshooting

### Symptom table

| Symptom | Cause |
|---|---|
| `INF Waiting for login...` forever, empty `~/.cloudflared/` | Zone authorisation never completed in browser. Use a token-based tunnel instead. |
| Error 1033 | Hostname not routed to a running tunnel — route missing or connector down |
| Error 502 / 1016 | Tunnel up but cannot reach origin — wrong service type (HTTP vs HTTPS) or origin down |
| Error 526 | TLS verification failing — **No TLS Verify** not enabled |
| `DNS_PROBE` / cannot resolve | CNAME missing, or client-side DNS cache |
| Service loads with no auth prompt | Access application domain does not match the published hostname |
| Cloudflare login succeeds, then "account does not have access" | Authentication worked, authorisation failed — policy issue |
| Spins then times out | Still on LAN with router hairpin problem — confirm mobile data |

### "Your account does not have access"

This is the healthy failure mode: transport, DNS, and enforcement are all
working, and only the policy is wrong. Access is default-deny.

1. **Insights & Logs → Access authentication logs** — find the blocked entry
2. Expand the row to reveal the **full, untruncated** email address Cloudflare
   received
3. Compare it character by character against the policy's `Include` rule
4. Paste rather than retype

Mismatch causes seen in practice:

- The application has no policy at all
- Policy exists but has only `Require`/`Exclude`, no `Include`
- Gmail alias variance (`name+tag@`, `@googlemail.com` vs `@gmail.com`)
- The Cloudflare login address differs from the one assumed

Use the **Policy tester** tab on the application to confirm an Allow decision
before retesting on a device.

Retest in an **incognito window** — a denied session leaves a cookie that keeps
serving the same block.

### Origin host cannot resolve DNS

Encountered during this build: all configured resolvers timed out for `dig`,
while ICMP to the same resolver succeeded and the tunnel stayed connected over
QUIC. That combination indicates **outbound UDP/53 being dropped**, not
resolver failure.

Confirm:

```bash
dig +tcp +short example.com @1.1.1.1        # TCP works, UDP does not
```

Query over DoH to get an answer regardless:

```bash
curl -s -H 'accept: application/dns-json' \
  'https://1.1.1.1/dns-query?name=pve.aymantech.net&type=A' | jq
```

Candidate causes:

```bash
# conntrack exhaustion — classic "UDP dies, established TCP survives"
dmesg -T | tail -30 | grep -i conntrack
cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max

# host firewall
pve-firewall status
iptables -L -n -v | grep -i 53
```

Also check upstream firewall policy or DNS filtering profiles covering the
origin's address, and whether other LAN hosts resolve normally — if they do,
the fault is local to the host.

This does not affect tunnel operation, but it will mislead every subsequent
diagnostic run from that host.

---

## 9. Known limitations

- **100 MB request body limit** on the free plan. ISO uploads to Proxmox
  through the tunnel will fail — upload on-LAN or via WARP.
- **Non-HTTP protocols** (SSH, RDP, SMB, Postgres) require a client on the far
  end: `cloudflared access` or the WARP client. The exception is Access's
  browser-rendered SSH/VNC/RDP.
- **Cloudflare ToS §2.8** restricts serving large volumes of non-HTML content
  through the proxy. Fine for dashboards and admin UIs; not a media server.
- **24-hour log retention** on the free plan. Diagnose while it is fresh.
- **WebSockets** work by default but are sensitive to idle timeouts — hence the
  keep-alive settings above.

---

## 10. Outstanding / next steps

- [ ] **Move `cloudflared` off the Proxmox host into a dedicated LXC.** A
      minimal Debian container with 1 vCPU / 512 MB is sufficient. Keeping the
      connector off the hypervisor means a compromise of the tunnel process
      does not land on the host. Migration is: install in the container, run
      the same `service install <token>` command, confirm two connectors
      healthy, then stop and disable the service on the host.
- [ ] Fix outbound UDP/53 on the origin host.
- [ ] Add a second connector replica for redundancy — Cloudflare load-balances
      across replicas of the same tunnel automatically.
- [ ] Add a real identity provider (GitHub/Google) to replace one-time PIN.
- [ ] Add service token policies for any automation that needs API access.
- [ ] Audit the DNS zone for other records pointing at `192.168.178.x`.
- [ ] Consider splitting `/api2/json` into its own Access application if the
      Proxmox API needs to be reachable by automation while the UI stays behind
      SSO.
- [ ] Evaluate WARP + private network routing as an alternative for the admin
      plane — it scales better than adding a published route per service, and
      avoids publishing admin interfaces at all.

---

## Appendix: equivalent local configuration

The dashboard-managed approach above stores configuration server-side, which is
not version-controllable. For a locally-managed tunnel — created with
`cloudflared tunnel create` after a successful `cloudflared tunnel login` — the
equivalent lives in `/etc/cloudflared/config.yml`:

```yaml
tunnel: <TUNNEL-UUID>
credentials-file: /etc/cloudflared/<TUNNEL-UUID>.json

ingress:
  - hostname: pve.aymantech.net
    service: https://192.168.178.41:8006
    originRequest:
      noTLSVerify: true
      connectTimeout: 30s
      keepAliveTimeout: 90s

  - hostname: grafana.aymantech.net
    service: http://192.168.178.60:3000

  - hostname: ssh.aymantech.net
    service: ssh://192.168.178.50:22

  # required catch-all
  - service: http_status:404
```

```bash
cloudflared tunnel ingress validate
cloudflared tunnel route dns homelab pve.aymantech.net
```

If the browser login flow fails on a headless host, run
`cloudflared tunnel login` on a workstation and copy the result across — the
certificate is account-scoped, not host-scoped:

```bash
scp ~/.cloudflared/cert.pem root@pve:/root/.cloudflared/
```

### SSH via tunnel

Client-side, no VPN:

```
# ~/.ssh/config
Host ssh.aymantech.net
  ProxyCommand cloudflared access ssh --hostname %h
```