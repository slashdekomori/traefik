# AGENTS.md

Repo-specific notes for this Traefik stack (Docker Compose). Environment/deployment specifics live in a gitignored local `LOCAL.md` when present; keep those out of tracked files.

## Layout

- `compose.yaml` — infra stack: `traefik`, `herald`, `wud`
- `traefik.yml` — static Traefik config (entrypoints, providers, ACME resolvers)
- `dynamic/middlewares.yml` — file-provider middlewares (`auth`, `secure-headers`, `internal-only`)
- `herald.yml` — Herald/Cloudflare DNS config
- `stacks/<app>/compose.yaml` — per-app stacks on the external `proxy` network; each reads its own `.env`
- `README.md` — setup/repro instructions

## Conventions

- Traefik providers: Docker (`exposedByDefault: false`, network `proxy`) and file (`dynamic/`).
- Public subdomains use a Herald CNAME:
  - `nfrastack.herald.target=${DOMAIN}` (default CNAME, e.g. `traefik.<domain>`)
  - Records stay DNS-only (not proxied); Traefik serves Let's Encrypt certs itself.
- LAN-only services use an A record to the LAN IP plus `internal-only@file`:
  - `nfrastack.herald.record.type=A`
  - `nfrastack.herald.target=<lan-ip>` (use `${LAN_IP:-<lan-ip>}` consistently with existing stacks)
  - `traefik.http.routers.<name>.middlewares=internal-only@file,secure-headers@file`
- LAN-only services must use the DNS-01 `letsencrypt` resolver: HTTP-01/TLS-ALPN cannot validate a private IP. Public services can use the same DNS-01 resolver.
- The `letsencrypt` DNS-01 resolver has propagation checks disabled with a 20s delay because host DNS can return stale NXDOMAIN for `_acme-challenge` TXT records. Do not remove this without testing a fresh certificate issuance (see `LOCAL.md` for the current environment details).
- Secrets/auth files (`.env`, `users`, `acme.json`) are gitignored; never print or commit them. `acme.json` and `users` may be root-owned/600; inspect `acme.json` via `docker exec traefik-traefik-1 cat /acme.json` rather than changing permissions.
- Bind-mounted config files do not trigger container recreation on `docker compose up -d`; force-recreate the affected service after editing `traefik.yml` or `herald.yml`.

## WUD notes

- WUD UI is LAN-only (`internal-only@file`) and uses its own `admin` login from `.env` (`WUD_ADMIN_PASSWORD`); do not add Traefik basic auth to this router (causes double login).
- WUD has read/write Docker socket access and mounts the whole repo at `/stacks` (needed to rewrite Compose files), exposing `.env`, `users`, and `acme.json` to the container. Keep WUD internal-only.
- Watches Compose-managed containers every 6 hours (`0 */6 * * *`), watches floating tags by digest, and auto-updates via the Docker Compose trigger with backup/prune/rollback/self-update.
- `traefik` service has `wud.watch.digest=true` because `traefik:v3` tag resolution logs a noisy warning otherwise.
- WUD backs up Compose files as `*.back` (gitignored). Auto-updates may rewrite tracked Compose files; check `git diff` after updates.
- Pause auto-updates with `WUD_TRIGGER_DOCKERCOMPOSE_LOCAL_AUTO=false` and recreate WUD.

## Change and deploy workflow

```sh
# edit files, then validate
docker compose config

# apply changes
docker compose up -d

# force recreation when only bind-mounted config changed
docker compose up -d --force-recreate traefik
docker compose up -d --force-recreate herald

# after recreating WUD, verify routing; if Traefik returns 404, restart it
docker compose up -d --force-recreate traefik

# commit and push when asked
git add <files>
git commit -m "..."
git push origin main
```

## Verification recipes

```sh
# container status
docker compose ps --format "{{.Name}}\t{{.Status}}"

# DNS
dig +short A <service>.<domain> @1.1.1.1

# certificate served for a hostname
echo | openssl s_client -connect 127.0.0.1:443 -servername <service>.<domain> 2>/dev/null \
  | openssl x509 -noout -subject -issuer -enddate

# LAN route test (run from a LAN source in the allowed subnet)
curl -sS -o /dev/null -w "%{http_code}\n" \
  --resolve <service>.<domain>:443:127.0.0.1 https://<service>.<domain>/

# expect 403 from a non-LAN source (e.g. inside the proxy Docker network)

# recent logs
docker logs --since 60s traefik-traefik-1
docker logs --since 60s traefik-wud-1
docker logs --since 60s traefik-herald-1
```
