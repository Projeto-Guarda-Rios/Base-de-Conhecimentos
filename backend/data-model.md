---
title: "Data Model, Stations & Grafana Panels"
area: "Backend"
status: "Confirmed"
source_confidence: "Medium"
last_updated: "2026-07-01"
related:
  - "[[server-infrastructure]]"
  - "[[sensors]]"
  - "[[websites]]"
tags:
  - guarda-rios
---

# Data Model, Stations & Grafana Panels

## Summary

All station readings land in a single InfluxDB v2 store and are surfaced through **one Grafana dashboard** (`pgr-all-data`, uid `ae9l1138nc5xce`, `orgId=2`). The public data portal builds per-**station** pages, each embedding a set of Grafana **panels** addressed by integer `panelId`. Four station dashboards exist in the portal today: **`geral`**, **`granja`**, **`ifest`**, **`mostra-2025`**. Panel IDs map to parameters (temperature, turbidity, pH, TDS, overall quality indicator).

## Details

### Grafana source
- Base embed URL: `https://data.guarda-rios.pt/grafic-embed/d-solo/ae9l1138nc5xce/pgr-all-data`
- Query params used by the portal: `orgId=2`, `from`/`to` = last **1 hour** window (regenerated on refresh), `timezone=browser`, `refresh=auto`, `panelId=<n>`, `theme=<dark|light>`, `__feature.dashboardSceneSolo`.
- Each portal chart is one solo Grafana panel in an iframe (350 px tall). Auto-refresh interval per dashboard.

### Station dashboards & panel map (from portal source)

| Station page (`/dashboard/<slug>`) | Refresh | Panels (`panelId` → parameter) |
|---|---|---|
| **`geral`** (Gráfico Geral / overview of all sensors) | 30 s | 1 → overall quality · 5 → temperature · 6 → turbidity · 8 → **pH** · 7 → **TDS** · 24 → quality indicator |
| **`granja`** (Ribeira da Granja) | 5 min | 2 → overview · 11 → temperature · 12 → turbidity · 9 → **pH** · 10 → **TDS** · 21 → quality indicator |
| **`ifest`** (I-Fest²) | 5 min | 31 → temperature · 32 → turbidity |
| **`mostra-2025`** (Mostra 2025) | 5 min | 25 → overview · 26 → temperature · 28 → turbidity |

- Parameter chart keys (from `messages/pt.json`): `temperatura`, `turbidez`, `ph` ("pH"), `tds` ("TDS (sólidos dissolvidos)"), `indicadorQualidade`, `visaoGeral`/`qualidadeGeral`.
- Station names reflect **contexts/events**, not necessarily permanent river sites: `granja` = Ribeira da Granja (candidate field site); `ifest` = the i-Fest showcase station; `mostra-2025` = the 2025 science-fair station; `geral` = aggregate view.
- Only **I-Fest²** is exposed in the portal's visible sidebar nav; the other dashboards exist as routes but aren't linked in the sidebar.

## Current Status — the pH/TDS conflict

- The `geral` and `granja` dashboards **define pH and TDS panels**, implying that data (or at least panels) for those parameters exists in Grafana. But the public site and the FAQtos report say the station **currently measures only temperature + turbidity** (pH/DO/conductivity are modular/future). See [[sensors]] and [[open-questions]].
- Likely explanations (unverified): pH/TDS panels are placeholders/empty; or a prototype/demo station once logged pH/TDS; or these come from a bench sensor not in the current field design. **Do not assert pH/TDS are live** without checking the actual panels/data.

## Related Notes

- [[server-infrastructure]] · [[sensors]] · [[websites]]

## Agent Notes

- To add a station dashboard: create `src/app/[locale]/dashboard/<slug>/page.tsx` using `DashboardPage`, add pt+en translations under `dashboard.<key>`, optionally add a sidebar nav item. Panels come from the shared `pgr-all-data` Grafana dashboard by `panelId` — get the integer IDs from Grafana. (See data-portal `CLAUDE.md`.)
- Panel-ID→parameter mapping above is inferred from the code's chart labels, not from Grafana's dashboard JSON. Confirm against Grafana before relying on a specific ID.

## Open Questions

- What each panel #ID actually plots (needs the Grafana dashboard JSON).
- Whether pH/TDS panels carry real data for any station.
- InfluxDB schema: measurement/tag/field names, how stations are distinguished (tag per station?), retention policy.

## Sources

- `data.guarda-rios.pt/.../src/components/grafana-chart.tsx` (embed URL, params).
- `data.guarda-rios.pt/.../src/app/[locale]/dashboard/{geral,granja,ifest,mostra-2025}/page.tsx` (panel maps, refresh intervals).
- `.../messages/pt.json` (labels, station descriptions), `.../src/components/sidebar.tsx` (nav).
