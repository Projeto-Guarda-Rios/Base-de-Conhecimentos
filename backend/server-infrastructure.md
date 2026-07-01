---
title: "Server Infrastructure"
area: "Backend"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[data-model]]"
  - "[[websites]]"
  - "[[radio-frequencies]]"
tags:
  - guarda-rios
---

# Server Infrastructure

## Summary

Stations transmit readings over NB-IoT **directly to the project server** (no intermediate gateway or local processing). A custom **REST API** validates and routes each payload into **InfluxDB v2** (time-series DB). **Grafana** reads InfluxDB and renders the dashboards that back the public portal **data.guarda-rios.pt** — open to anyone, no login. The server is a single Linux VPS running these services (Grafana in Docker), fronted by **NGINX** (Let's Encrypt/Certbot TLS), with admin access over a **WireGuard** VPN.

## Details

### Data ingestion pipeline
1. Station (NB-IoT) → **custom REST API** on the server: validates + routes each payload.
2. API → **InfluxDB v2** — time-series store built for high-frequency timestamped sensor data.
3. A Python writer runs the ingest side: **`influxDBWrite.py`** is registered as a **systemd service** so it runs continuously (Obsidian `Server/Modifications.md`).
4. **Grafana** queries InfluxDB and renders panels. Grafana↔InfluxDB use a shared Docker network; connection URL `http://influxdb:8086`.

### Grafana (Docker)
- Runs as a Docker container (`grafana/grafana:latest`), `docker-compose.yml` under `~/docker/grafana/`, config volume-mounted from `~/docker/grafana/config/grafana.ini`, TLS certs (copied from Certbot) under `~/docker/grafana/certs/`.
- Serves under sub-path **`/grafic-embed`** (`root_url = https://data.guarda-rios.pt:4563/grafic-embed`, `serve_from_sub_path = true`), HTTPS on port **4563** (also exposes 3000).
- **Anonymous access enabled** (`[auth.anonymous] enabled = true`, org `Projeto Guarda Rios`, role `Viewer`) — this is what allows public, login-free dashboards.
- **Embedding enabled** (`allow_embedding = true`, `cookie_samesite = none`) so panels can be iframed by the data portal.
- Embed base for panels: `https://data.guarda-rios.pt/grafic-embed/d-solo/ae9l1138nc5xce/pgr-all-data` with `orgId=2`. See [[data-model]].

### NGINX
- Reverse proxy on the VPS. Site config at `/etc/nginx/sites-available/data.guarda-rios.pt` (symlinked into `sites-enabled`).
- Serves the data site's static build and proxies **`/grafana/`** → `https://localhost:3000`, with a rule allowing shared dashboard paths (`/grafana/d/<id>`).
- TLS via **Certbot / Let's Encrypt** (`/etc/letsencrypt/live/data.guarda-rios.pt/`). HTTP→HTTPS 301 redirect.
- **Historical detail:** the NGINX `root` in the notes points at `.../data.guarda-rios.pt/dist` — a **Vite build output**, matching the *older* Vite+React data site, not the current Next.js `out/` export. See [[websites]] and "Deprecated/Historical" below.

### WireGuard (admin VPN)
- VPN tunnel for administering the VPS. Server interface `wg0` at **10.0.0.1/24**, listen port **51820/udp**, IPv4 forwarding + iptables NAT/MASQUERADE via `PostUp`/`PostDown`.
- UFW firewall: allow 51820/udp, 22/tcp, and traffic on `wg0`.
- Server reachable at a public IP / endpoint on port 51820 (a WireGuard `.canvas` diagram also exists in the vault).

### Hosting
- Single Linux VPS (Debian/Ubuntu-family; `apt`). Home user directory is `/home/dauwt`. Web root under `/var/www/data.guarda-rios.pt/`.

## Current Status

- **Confirmed** current stack: **REST API → InfluxDB v2 → Grafana → data.guarda-rios.pt**, publicly accessible without login (report "Infraestrutura da Nuvem"; Grafana anonymous auth).
- **Historical/Deprecated:** the NGINX `root .../dist` and the Obsidian "Vite + React" description reflect the **earlier** data site. The current data portal is **Next.js 15 static export** (`out/`). Verify the live NGINX root before deploying. See [[websites]].

## Related Notes

- [[data-model]] · [[websites]] · [[radio-frequencies]] · [[deployment]]

## Agent Notes

- **SECURITY — do not propagate secrets.** The Obsidian server notes contain a live Grafana admin password, WireGuard **private** keys, a `secret_key`, and the server's public IP/endpoint. These are intentionally **omitted** here. Never copy them into notes, code, commits, or chat. If you touch server config, treat those values as compromised-by-documentation and recommend rotating them.
- The Grafana sub-path is `/grafic-embed` (intentional, not a typo) — the data portal embed URLs depend on it.
- Ports differ across sources (grafana.ini says 4563; NGINX proxies to 3000; docker exposes both). Confirm against the live server before changing anything.

## Open Questions

- Where the custom REST API lives (repo, language, port) and how it authenticates station payloads.
- InfluxDB org/bucket names, retention, and the exact `influxDBWrite.py` role vs the REST API.
- Whether NGINX now serves the Next.js `out/` build or still the old Vite `dist/`.
- VPS provider and exact domain/IP mapping (kept out of this note deliberately).

## Sources

- `Prémio FAQtos 2026...pdf` — "Infraestrutura da Nuvem e Visualização de Dados" (REST API, InfluxDB v2, Grafana, no gateway, public no-login).
- Obsidian `Server/Server Setup/` — `Caminhos Gerais.md`, `NGINX Setup.md`, `WireGuard Setup.md`, `Grafana/Grafana Setup.md`, `Grafana/grafana.ini.md`; `Server/Modifications.md` (systemd `influxDBWrite.py`).
- `data.guarda-rios.pt/.../CLAUDE.md` + `grafana-chart.tsx` (embed base, sub-path).
