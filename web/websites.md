---
title: "Websites"
area: "Web"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[data-model]]"
  - "[[server-infrastructure]]"
  - "[[overview]]"
tags:
  - guarda-rios
---

# Websites

## Summary

The project has **two public web properties**: the **institutional site `guarda-rios.pt`** (project story, mission, station, outreach, competitions, partners) and the **data portal `data.guarda-rios.pt`** (public, login-free Grafana dashboards of live/historical readings). Both are Next.js apps with a deliberate **brutalist / terminal / monospace, developer aesthetic** and are meant to be statically exportable and self-hostable. The websites are **one public-facing component** of the larger ecosystem — not the project itself.

## Details

### `guarda-rios.pt` — institutional site
- **Stack:** Next.js (App Router, TS), React. Content in **Portuguese**.
- **Routes / nav** (`content/site-config.ts`): `Início (/)`, `Ribalab (/ribalab)`, `Estação (/estacao)`, `Divulgação (/divulgacao)`, `Concursos (/concursos)`, `Parcerias (/parcerias)`, plus `/sobre` (Missão). Each page is a durable knowledge source:
  - **`/` Início** — hero mission, live-data teaser (illustrative gauges), section entries, GitHub CTA.
  - **`/sobre` Missão** — mission, ODS alignment, citizen science, biological (macroinvertebrate) parameters, team history. See [[team]].
  - **`/estacao` Estação** — **densest hardware page** (two-level architecture, part numbers, intervals, "river to cloud"). Feeds [[station-architecture]], [[main-pcb]], [[sensors]].
  - **`/ribalab`** — the Ribalab hackerspace and making process. See [[team]].
  - **`/concursos`** — Concurso Guarda-Rios + distinctions. See [[competitions]].
  - **`/divulgacao`** — outreach events. See [[competitions]].
  - **`/parcerias`** — partners. See [[partnerships]].
- **External links** (`site-config.ts`): portal `https://data.guarda-rios.pt`, GitHub `https://github.com/Projeto-Guarda-Rios`, Instagram `@projeto_guardarios`, email `guardarios@ribadouro.com`.
- **Brand assets:** `public/brand/PGR_Logo*.png`, `ribalab-logo.png`.

### `data.guarda-rios.pt` — data portal (current)
- **Stack:** **Next.js 15** (App Router, **static export** `output: "export"` → `/out`), React 19, TypeScript, Tailwind, **next-intl** (locales **pt** + **en**, default pt), next-themes (default **dark**), shadcn/Radix components.
- **Routing:** all routes locale-prefixed (`/pt/...`, `/en/...`); root `/` client-redirects to `/pt`. Station pages under `[locale]/dashboard/<slug>`.
- **Function:** embeds **Grafana** panels as themed, auto-refreshing iframes; every reading from every station is public, no login. Station/panel details in [[data-model]].
- **i18n rule:** all UI strings live only in `messages/{pt,en}.json`; keys identical across both. Always import `Link`/`usePathname` from `@/navigation`.
- **Served** by NGINX on the VPS; hosting details in [[server-infrastructure]].

### Historical / deprecated web notes
- The Obsidian server notes and the NGINX config describe the data site as a **"Vite + React"** app served from a `dist/` directory. That is the **earlier** data portal. The current one is the Next.js static export (`out/`). Mark Vite+React as **Historical**; verify the live NGINX root before deploying. See [[server-infrastructure]].
- An older static prototype also exists in the repo at `data.guarda-rios.pt/html/` (`index.html` + `style.css`).

## Current Status

- **Confirmed current:** two Next.js sites as above. Data portal = Next.js static export (not Vite).
- Some site content is intentionally **placeholder**: team photos ("arriving later"), the Concurso `regulamento.pdf` (linked but not yet published), and hero data values are illustrative examples.

## Related Notes

- [[data-model]] · [[server-infrastructure]] · [[competitions]] · [[partnerships]] · [[team]]

## Agent Notes

- Treat the institutional site as the tie-breaker for "current public framing," but remember its data numbers on the homepage are illustrative, not live readings.
- Two `CLAUDE.md` files govern the web repos (root `Websites/CLAUDE.md` + `data.guarda-rios.pt/CLAUDE.md`) — follow them when editing those repos (brutalist aesthetic, static export, i18n discipline).

## Open Questions

- Is `guarda-rios.pt` also statically exported, and where/how is it deployed vs the data portal?
- Confirmation that NGINX now serves the Next.js `out/` build for the data portal.

## Sources

- `Websites/CLAUDE.md`; `guarda-rios.pt/.../content/site-config.ts` + all `app/*/page.tsx`.
- `data.guarda-rios.pt/.../CLAUDE.md`, `README.md`, `src/**`, `messages/*.json`, `html/`.
- Obsidian `Server/Server Setup/Caminhos Gerais.md`, `NGINX Setup.md` (Vite+React/`dist` — historical).
