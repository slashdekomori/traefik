# AGENTS.md

Repo for the Traefik stack, deployed on `ssh traefik` at `~/traefik` (Docker Compose). Edit and deploy there; the local workspace may be empty.

## Layout

- `compose.yaml` — infra stack: `traefik`, `herald`, `wud`
- `traefik.yml` — static Traefik config (entrypoints, providers, ACME resolvers)
- `dynamic/middlewares.yml` — file-provider middlewares (`auth`, `secure-headers`, `internal-only`)
- `herald.yml` — Herald/Cloudflare DNS config
- `stacks/<app>/compose.yaml` — per-app stacks on the external `proxy` network; each reads its own `.env`
- `README.md` — setup/repro instructions

## Environment

- Server LAN IP: `10.0.0.189` (in `10.0.0.0/24`, router default routes via VPN)
- `10.0.1.0/24` is the non-VPN subnet; `internal-only@file` allows both (`10.0.0.0/23`)
- Router: `10.0.0.1`; inbound WAN 80/443 is port-forwarded to `10.0.0.189`
- Keep the server in `10.0.0.0/24`: it needs VPN egress for Docker Hub/GHCR, Let's Encrypt, Cloudflare API, and GitHub. Do not move it to the non-VPN subnet without testing direct egress for all of those first.
- Secrets live in root `.env` (`DOMAIN`, `CF_TOKEN`, `CF_ZONE_ID`, `WUD_ADMIN_PASSWORD`, `WUD_SESSION_SECRET`; mode 600). Never print or commit secrets.
- `acme.json` and `users` are root-owned, gitignored, and store certificate keys/auth hashes.

## DNS and TLS conventions

- Apex `<domain>` is a manual DNS-only Cloudflare `A` record to the WAN IP.
- Public subdomains use a CNAME via Herald:
  - `nfrastack.herald.target=${DOMAIN}` (default CNAME, e.g. `traefik.<domain>`)
  - Traefik serves Let's Encrypt certs itself; records stay DNS-only (not proxied).
- LAN-only services use an A record to the LAN IP plus `internal-only@file`:
  - `nfrastack.herald.record.type=A`
  - `nfrastack.herald.target=${LAN_IP:-10.0.0.189}`
  - `traefik.http.routers.<name>.middlewares=internal-only@file,secure-headers@file`
  - Examples: `slashokane.<domain>`, `wud.<domain>`.
- Because LAN-only DNS points to a private IP, TLS must use DNS-01 (`letsencrypt` resolver). HTTP-01/TLS-ALPN cannot validate a private IP.
- The `letsencrypt` DNS-01 resolver disables local propagation checks with a 20s delay (`propagation.disableChecks: true`, `delayBeforeChecks: 20s`). DNS queries from this host return stale NXDOMAIN for `_acme-challenge` TXT records even when Cloudflare has them; Let's Encrypt validates fine against public DNS. Do not remove this without testing a fresh cert issuance.

## WUD notes

- WUD UI: `https://wud.<domain>`, LAN-only (`internal-only@file`), WUD's own `admin` login (`WUD_ADMIN_PASSWORD` in `.env`). No Traefik basic auth on this router; it caused double-login confusion.
- WUD has read/write Docker socket access and mounts the whole repo at `/stacks` (needed to rewrite Compose files); that exposes `.env`, `users`, and `acme.json` to the container. Keep it LAN-only.
- Watches Compose-managed containers every 6 hours (`0 */6 * * *`), includes digest watching for floating tags, and auto-updates via Docker Compose trigger with backup/prune/rollback/self-update.
- `traefik` service has `wud.watch.digest=true` because `traefik:v3` tag resolution logs a noisy warning otherwise.
- WUD backs up Compose files as `*.back` (gitignored). Auto-updates may rewrite tracked Compose files; check `git diff` after updates.
- Pause auto-updates by setting `WUD_TRIGGER_DOCKERCOMPOSE_LOCAL_AUTO=false` and recreating WUD.

## Change and deploy workflow

```sh
ssh traefik
cd ~/traefik

# edit files, then validate
docker compose config

# apply changes
docker compose up -d

# config bind mounts do not trigger recreation — force if needed
docker compose up -d --force-recreate traefik
docker compose up -d --force-recreate herald   # after herald.yml edits
```

- After recreating `wud`, Traefik occasionally returns 404 for `wud.<domain>` until `traefik` is restarted/recreated: `docker compose up -d --force-recreate traefik`.
- Commit and push changes to `origin/main` when asked:
  ```sh
  git add <files>
  git commit -m "..."
  git push origin main
  ```

## Verification recipes

```sh
# container status
docker compose ps --format "{{.Name}}\t{{.Status}}"

# DNS (should be 10.0.0.189 for LAN-only services)
dig +short A wud.dekomori.cc @1.1.1.1

# certificate served for a hostname
echo | openssl s_client -connect 127.0.0.1:443 -servername wud.dekomori.cc 2>/dev/null \
  | openssl x509 -noout -subject -issuer -enddate

# LAN route test from the server (source must be in 10.0.0.0/23)
curl -sS -o /dev/null -w "%{http_code}\n" \
  --interface 10.0.0.189 --resolve wud.dekomori.cc:443:10.0.0.189 \
  https://wud.dekomori.cc/

# expect 403 from a non-LAN source (e.g. inside the proxy Docker network)

# inspect ACME store without touching root-owned acme.json
docker exec traefik-traefik-1 cat /acme.json

# recent logs
docker logs --since 60s traefik-traefik-1
docker logs --since 60s traefik-wud-1
docker logs --since 60s traefik-herald-1
```
