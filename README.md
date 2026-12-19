# Traefik Stack

Note for reproducing the Traefik stack on a fresh setup.

Layout:

- `compose.yaml` — infra stack: `traefik` + `herald` + `wud`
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
WUD_ADMIN_PASSWORD=<strong-password>
WUD_SESSION_SECRET=<at-least-32-random-characters>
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
- `wud` uses `WUD_ADMIN_PASSWORD` for the local `admin` login and `WUD_SESSION_SECRET` to keep sessions valid across updates (`openssl rand -hex 16` / `openssl rand -hex 32`).
- Each app stack reads `DOMAIN` from its own `.env` (Compose only loads `.env` from the project directory).

### Cloudflare DNS

- Create the apex record manually, DNS-only: `A <domain> <wan-ip>`.
- Keep public subdomains DNS-only; Traefik serves the Let's Encrypt certificates directly.
- `herald` creates DNS-only records for Traefik-labelled containers from their `nfrastack.herald.*` labels: `nfrastack.herald.target=${DOMAIN}` creates a CNAME (used by `traefik.<domain>`), while internal services use `nfrastack.herald.record.type=A` and `nfrastack.herald.target=${LAN_IP:-10.0.0.189}` (e.g. `slashokane.<domain>`, `wud.<domain>`).
- `herald.yml` is bind-mounted: after editing it, run `docker compose up -d --force-recreate herald`.

### Start

```sh
docker network create proxy
docker compose up -d
docker compose -f stacks/dekomori.cc/compose.yaml up -d
docker compose -f stacks/slashokane/compose.yaml up -d
```

- The `proxy` network is external to all stacks, so any stack can be brought down independently.
- First start: `herald` creates the public CNAMEs; Traefik solves DNS-01 and populates `acme.json`.

### WUD auto-updates

- WUD checks Compose-managed containers every 6 hours and auto-updates them via the Docker Compose trigger, rewriting the relevant `compose.yaml`, recreating services and pruning old images. Compose files are backed up as `*.back` first (ignored by git).
- Rollback is enabled: if a replacement has a healthcheck it must become healthy within 5 minutes; otherwise it must stay up for 30s. On failure the whole Compose project is reverted. WUD can also self-update via its helper container.
- WUD requires write access to `/var/run/docker.sock` and the whole `~/traefik` directory (mounted at `/stacks`), because it rewrites Compose files. That mount also exposes `.env`, `users` and `acme.json` to the container.
- Dashboard: `https://wud.<domain>`, LAN-only (A record points to `${LAN_IP:-10.0.0.189}` and route uses `internal-only@file`). WUD login `admin` / `WUD_ADMIN_PASSWORD`; no Traefik basic auth layer since WUD enforces its own authentication.
- To disable auto-updates temporarily, set `WUD_TRIGGER_DOCKERCOMPOSE_LOCAL_AUTO=false` and recreate WUD; updates can then be triggered manually from the UI.
- WUD uses the default `letsencrypt` DNS-01 resolver (like other LAN-only services) because its DNS record points to a LAN IP, which HTTP-01/TLS-ALPN cannot validate. DNS-01 propagation checks are disabled with a delay because DNS queries from this host return stale NXDOMAIN for `_acme-challenge` TXT records; Let's Encrypt still validates against public DNS.
- Useful commands:
  ```sh
  docker compose -f ~/traefik/compose.yaml logs -f wud
  docker compose -f ~/traefik/compose.yaml up -d --force-recreate wud
  ```
