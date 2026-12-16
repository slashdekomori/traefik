# Traefik Stack

Traefik v3 reverse proxy managed with Docker Compose, using Cloudflare DNS-01 for Let's Encrypt certificates, automatic DNS records for public services, and router-local DNS for internal-only services.

## What runs here

- **traefik** — reverse proxy on ports 80/443
  - HTTP → HTTPS redirect on `:80`
  - Let's Encrypt via Cloudflare DNS-01 (no inbound port needed for certificate issuance)
  - Docker provider (`exposedByDefault: false`, network `proxy`)
  - File provider watching `./dynamic`
- **dekomori.cc** — public website (`https://dekomori.cc`)
- **whoami** — sample public service (`https://whoami.dekomori.cc`)
- **slashokane** — internal-only service (`https://slashokane.dekomori.cc`), reachable only from the LAN allowlist
- **cf-companion** — watches Docker labels and creates Cloudflare CNAME records for public routers

Internal-only services are routed through the file provider instead of Docker labels so that `cf-companion` does not publish public DNS records for them.

## Repository layout

```text
compose.yaml                  # services
traefik.yml                   # Traefik static config (entrypoints, providers, ACME)
dynamic/
  middlewares.yml             # auth, security headers, internal IP allowlist
  slashokane.yml              # internal-only router/service (file provider)
.env                          # ignored: DOMAIN, CF_TOKEN, CF_ZONE_ID
acme.json                     # ignored: ACME account and certificates (chmod 600)
users                         # ignored: basic-auth users for dashboard
data/                         # ignored: slashokane runtime database
```

Ignored files are listed in `.gitignore`. Back them up separately from git.

## Prerequisites

- Docker Engine and Docker Compose v2
- A server on the LAN with a static IP (examples use `10.0.0.189`)
- Router/firewall with port forwarding:
  - WAN TCP 80 → `10.0.0.189:80`
  - WAN TCP 443 → `10.0.0.189:443`
- A Cloudflare zone (`dekomori.cc` in examples) with an API token that has:
  - `Zone:Zone:Read`
  - `Zone:DNS:Edit`
- The Cloudflare Zone ID for the zone

## Fresh setup

### 1. Clone the repo and create local files

```sh
git clone <repo-url> traefik
cd traefik

# Secrets / runtime files are ignored by git and must be created manually:
install -m 600 /dev/null acme.json
mkdir -p data
```

`acme.json` must exist as a file with mode `600` **before** `docker compose up`. If it is missing, Docker creates a directory at that mount point and Traefik fails.

### 2. Create `.env`

```sh
cat > .env <<'EOF'
DOMAIN=example.com
CF_TOKEN=your_cloudflare_api_token
CF_ZONE_ID=your_cloudflare_zone_id
EOF
```

The same Cloudflare token is used by:
- `traefik` as `CF_DNS_API_TOKEN` for DNS-01 certificate challenges
- `cf-companion` to create/update public DNS records

### 3. Create the dashboard basic-auth file

The `users` file is mounted at `/etc/traefik/users` and used by the `auth@file` middleware.

```sh
htpasswd -Bbn admin 'change-this-password' > users
```

If `htpasswd` is not installed, use any tool that generates a bcrypt hash in `user:hash` format. Restrict permissions on the server:

```sh
chmod 600 users
```

### 4. Cloudflare DNS setup

Create the apex record manually (DNS-only / grey cloud):

```text
A  example.com  <your WAN public IP>  proxied: false
```

Public service subdomains (`traefik.example.com`, `whoami.example.com`) are created automatically by `cf-companion` as DNS-only CNAMEs pointing to the apex domain. Do **not** proxy them through Cloudflare — Traefik terminates TLS directly and serves the Let's Encrypt certificates.

`slashokane.example.com` must **not** exist in public DNS. It is resolved only by the router's dnsmasq.

### 5. Configure the router (OpenWrt example)

Port forwarding (`/etc/config/firewall`):

```text
config redirect
	option name 'http traefik'
	option src 'wan'
	option src_dport '80'
	option dest 'lan'
	option dest_ip '10.0.0.189'
	option dest_port '80'
	option target 'DNAT'

config redirect
	option name 'https traefik'
	option src 'wan'
	option src_dport '443'
	option dest 'lan'
	option dest_ip '10.0.0.189'
	option dest_port '443'
	option target 'DNAT'
```

Local-only DNS via declarative dnsmasq config directory:

In `/etc/config/dhcp`, in the `config dnsmasq` section:

```text
option confdir '/etc/dnsmasq.d'
```

`/etc/dnsmasq.d/slashokane.conf`:

```conf
# Local-only DNS record (not published in Cloudflare)
host-record=slashokane.dekomori.cc,10.0.0.189
```

Preserve it across OpenWrt upgrades in `/etc/sysupgrade.conf`:

```text
/etc/dnsmasq.d/
```

Reload dnsmasq:

```sh
/etc/init.d/dnsmasq restart
```

Important: use `host-record=` for hosts that use DNS-01 certificates. `address=/example.com/10.0.0.189` matches all subdomains (including `_acme-challenge.*`), which intercepts TXT queries and breaks DNS-01. If you need wildcard internal DNS, use an internal CA instead of public Let's Encrypt for those names.

### 6. Start the stack

```sh
docker compose up -d
docker compose ps
docker compose logs -f traefik cf-companion
```

Expected on first start:
- `cf-companion` creates CNAME records for `traefik.<DOMAIN>` and `whoami.<DOMAIN>`
- Traefik obtains Let's Encrypt certificates via Cloudflare DNS-01 (creates temporary `_acme-challenge` TXT records and removes them)
- `acme.json` is populated

### 7. Verify

```sh
curl -I https://example.com
curl -I https://whoami.example.com
curl -I https://traefik.example.com          # 401 from basic auth (expected)
curl -I https://slashokane.example.com       # from LAN only: 200
```

From the public internet, `https://slashokane.example.com` is unavailable:
- no public DNS record exists
- if forced to the WAN IP with a spoofed `Host` header, the `internal-only` allowlist returns `403`

## Adding a public service

Attach it to the `proxy` network and add labels (no host ports needed):

```yaml
services:
  myapp:
    image: myapp:latest
    restart: unless-stopped
    networks: [proxy]
    labels:
      - traefik.enable=true
      - traefik.http.routers.myapp.rule=Host(`myapp.${DOMAIN}`)
      - traefik.http.routers.myapp.entrypoints=websecure
      - traefik.http.routers.myapp.middlewares=secure-headers@file
```

`cf-companion` will notice the label and create a public DNS CNAME automatically. Traefik will obtain a certificate on the next router reload.

## Adding an internal-only service

Do **not** put Traefik router labels on the container, otherwise `cf-companion` will create a public DNS record. Instead:

1. Keep the container on the `proxy` network with no published ports.
2. Add a file-provider route in `dynamic/<name>.yml`:

```yaml
http:
  routers:
    myapp:
      rule: Host(`myapp.dekomori.cc`)
      entryPoints: [websecure]
      service: myapp
      middlewares: [internal-only@file, secure-headers@file]
      tls:
        certResolver: letsencrypt

  services:
    myapp:
      loadBalancer:
        servers:
          - url: http://myapp:8080
```

3. Add the hostname to router-local DNS:

```conf
# /etc/dnsmasq.d/myapp.conf
host-record=myapp.dekomori.cc,10.0.0.189
```

4. Adjust `internal-only` in `dynamic/middlewares.yml` if clients come from other subnets (e.g. VPN):

```yaml
    internal-only:
      ipAllowList:
        sourceRange:
          - 10.0.0.0/23
          # - 10.x.x.x/24  # VPN subnet
```

The certificate is still issued via Cloudflare DNS-01 without any public DNS record. Note that Let's Encrypt certificates are logged in Certificate Transparency logs, so the hostname is publicly visible even though the service is not reachable.

## LAN clients using custom DNS

Any client that ignores the router's DHCP DNS (e.g. a desktop set to use `1.1.1.1` or running its own resolver) will not resolve internal-only names. Either:
- make the client use the router (`10.0.0.1`) for DNS, or
- add a static entry on that client:

```text
# /etc/hosts
10.0.0.189 slashokane.dekomori.cc
```

## Notes

- `cf-companion` (`tiredofit/traefik-cloudflare-companion`) is end-of-life; its successor is `nfrastack/herald`. It continues to work for now but should be migrated eventually.
- Traefik warnings about encoded characters, alias headers, and post-quantum key exchange are non-fatal defaults/advice.
- Sensitive files (`.env`, `acme.json`, `users`, `data/`) are ignored by git. Never commit them.
