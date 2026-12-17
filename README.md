# Traefik Stack

Note for reproducing the Traefik stack on a fresh setup.

Layout:

- `compose.yaml` — infra stack: `traefik` + `herald`
- `stacks/<app>/compose.yaml` — one stack per app, joined to the external `proxy` network
- `dynamic/middlewares.yml` — shared file-provider middlewares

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
mkdir -p stacks/slashokane/data

cat > .env <<'EOF'
DOMAIN=<domain>
CF_TOKEN=<cloudflare-api-token>
CF_ZONE_ID=<cloudflare-zone-id>
EOF

for app in dekomori.cc slashokane; do
  cp "stacks/$app/.env.example" "stacks/$app/.env"
done

htpasswd -Bbn admin 'change-this-password' > users
chmod 600 users
```

- `acme.json` must be a `600` file before `docker compose up`; if missing, Docker creates a directory and Traefik fails.
- `users` is the basic-auth file for the dashboard.
- `traefik` uses `CF_TOKEN` as `CF_DNS_API_TOKEN` for DNS-01; `herald` uses it (via `herald.yml`) for DNS records.
- Each app stack reads `DOMAIN` from its own `.env` (Compose only loads `.env` from the project directory).

### Cloudflare DNS

- Create the apex record manually, DNS-only: `A <domain> <wan-ip>`.
- Keep public subdomains DNS-only; Traefik serves the Let's Encrypt certificates directly.
- `herald` creates DNS-only CNAMEs pointing at `<domain>` for labelled routers (`traefik.<domain>`); apex is excluded.
- Internal services add `nfrastack.herald.record.type=A` and `nfrastack.herald.target=${LAN_IP:-10.0.0.189}` labels to get an A record pointing at the LAN IP instead (e.g. `slashokane.<domain>`).
- Do not create a public DNS record for `slashokane.<domain>`.

### Start

```sh
docker network create proxy
docker compose up -d
docker compose -f stacks/dekomori.cc/compose.yaml up -d
docker compose -f stacks/slashokane/compose.yaml up -d
```

- The `proxy` network is external to all stacks, so any stack can be brought down independently.
- First start: `herald` creates the public CNAMEs; Traefik solves DNS-01 and populates `acme.json`.
