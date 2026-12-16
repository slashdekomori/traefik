# Traefik Stack

Note for reproducing the Traefik stack on a fresh setup.

## Prerequisites

- Docker Engine + Docker Compose v2
- LAN server with static IP `<server-lan-ip>`
- Router port forwarding: WAN TCP 80 → `<server-lan-ip>:80`, WAN TCP 443 → `<server-lan-ip>:443`
- Cloudflare zone `<domain>` with API token (`Zone:Zone:Read`, `Zone:DNS:Edit`) and Zone ID

## Setup

### Files

```sh
git clone <repo-url> traefik
cd traefik
install -m 600 /dev/null acme.json
mkdir -p data

cat > .env <<'EOF'
DOMAIN=<domain>
CF_TOKEN=<cloudflare-api-token>
CF_ZONE_ID=<cloudflare-zone-id>
EOF

htpasswd -Bbn admin 'change-this-password' > users
chmod 600 users
```

- `acme.json` must be a `600` file before `docker compose up`; if missing, Docker creates a directory and Traefik fails.
- `users` is the basic-auth file for the dashboard.
- `traefik` uses `CF_TOKEN` as `CF_DNS_API_TOKEN` for DNS-01; `cf-companion` uses it for DNS records.

### Cloudflare DNS

- Create the apex record manually, DNS-only: `A <domain> <wan-ip>`.
- Keep public subdomains DNS-only; Traefik serves the Let's Encrypt certificates directly.
- `cf-companion` creates DNS-only CNAMEs for `traefik.<domain>` and `whoami.<domain>`.
- Do not create a public DNS record for `slashokane.<domain>`.

### Start

```sh
docker compose up -d
docker compose ps
docker compose logs -f traefik cf-companion
```

- First start: `cf-companion` creates the public CNAMEs; Traefik solves DNS-01 and populates `acme.json`.
