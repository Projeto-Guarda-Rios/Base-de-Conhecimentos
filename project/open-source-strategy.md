---
title: "Open-Source Strategy & Licensing"
area: "Project"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[overview]]"
  - "[[websites]]"
  - "[[team]]"
tags:
  - guarda-rios
---

# Open-Source Strategy & Licensing

## Summary

Being **100% open source** is a core differentiator, not an afterthought. Every layer is meant to be published so any school, institution, or individual can **replicate, adapt, or improve** a station: **PCB design, firmware, server config, websites, database schema, and 3D-print files**. Dual-licensed — **software under MIT**, **hardware under CERN-OHL-P v2**. Everything is intended to live in the GitHub org `Projeto-Guarda-Rios`.

## Details

### What's declared open
- Hardware designs (PCB / schematics), firmware source, 3D-print files, server configurations, website code, database schema. (Report "Inovação"; root `Websites/CLAUDE.md`.)
- Collected data is also public (after validation) via [[data-model]] / the data portal — no login.

### Licensing
- **Software: MIT.**
- **Hardware: CERN-OHL-P v2** (permissive open-hardware license).
- Stated on the institutional site, the data portal (`about3` string), and the Concurso rules summary.

### Channels
- **GitHub org:** `https://github.com/Projeto-Guarda-Rios`
- **Public data:** `https://data.guarda-rios.pt` (open Grafana dashboards)
- **Site:** `https://guarda-rios.pt`
- **Instagram:** `@projeto_guardarios`
- **Email:** `guardarios@ribadouro.com`

### Rationale
- Open-source + ultra-low cost is framed as the mechanism to build a **national river-monitoring network** through **citizen science** and replication. The goal is explicitly to have "others replicate our work."
- The Concurso Guarda-Rios requires submitted work under the same **MIT + CERN-OHL-P** licenses, propagating the model to participating schools. See [[competitions]].

## Current Status

- **Confirmed** as stated intent and policy across all sources.
- **Caveat / needs verification:** the analyzed material does **not** include the actual GitHub repositories, so *how complete* the published open-source material currently is (which repos exist, whether firmware/PCB/3D files are actually pushed, license files present) is **unverified here**. Treat "100% open" as the declared goal; confirm coverage against the live org. See [[open-questions]].

## Related Notes

- [[overview]] · [[websites]] · [[team]] · [[competitions]] · [[data-model]]

## Agent Notes

- Distinguish **stated open-source scope** (goal) from **actually-published artifacts** (unverified). When advising replication, check the GitHub org for what's really there.
- Keep dual-license facts (MIT software / CERN-OHL-P hardware) accurate — they appear in multiple public places and in the competition rules.

## Open Questions

- Which repositories exist in `Projeto-Guarda-Rios` and which project layers are actually published vs still private/local.
- Presence and correctness of LICENSE files per repo.

## Sources

- `Prémio FAQtos 2026...pdf` — "Inovação e Fatores Diferenciadores" (fully open source; GitHub), "Divulgação".
- `Websites/CLAUDE.md` (dual licensing, open scope); `guarda-rios.pt/.../content/site-config.ts` (links).
- `data.guarda-rios.pt/.../messages/pt.json` (`about3`: MIT + CERN-OHL-P v2); `app/concursos/page.tsx` (license requirement).
