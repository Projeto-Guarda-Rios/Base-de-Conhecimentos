---
title: "Source Map"
area: "Meta"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[README]]"
  - "[[open-questions]]"
tags:
  - guarda-rios
---

# Source Map

## Summary

Index of every source analyzed to build this vault, what it covers, its reliability, and known caveats. Use this to judge how much weight to give a fact and to know what still needs primary verification.

## Source inventory

### 1. Public website — `guarda-rios.pt` (Next.js 15 / React 19 / TS)
Path: `~/Projects/Guarda Rios/Websites/guarda-rios.pt/guarda-rios.pt/`
- `CLAUDE.md` (repo root of `Websites/`) — mission, open-source scope, licensing, build principles.
- `content/site-config.ts` — canonical external links (portal, GitHub, Instagram, email) and nav.
- `app/page.tsx` (Início) — hero mission, live-data teaser, "2 parameters", section entries.
- `app/sobre/page.tsx` (Missão) — mission text, team history (2022/2023 start, 4 students → dozens across 3 colleges), ODS alignment, macroinvertebrate biological parameters mention.
- `app/estacao/page.tsx` (Estação) — **densest hardware page**: two-level architecture, part numbers, sampling/transmission intervals, "river to cloud" flow, parameters.
- `app/ribalab/page.tsx` — Ribalab hackerspace, making process (PCB, 3D print ASA on Bambu Lab P1S, firmware, testing), Arduino Nano programmer.
- `app/concursos/page.tsx` — the Concurso Guarda-Rios (2026/2027) + distinctions list (Atlântico Júnior 2023, Mostra Nacional 2024, i-Fest 2025, FAQTOS 2025/26).
- `app/divulgacao/page.tsx` — outreach events (GreenFest 2025, Hackathon Ciência pelo Ambiente 2024).
- `app/parcerias/page.tsx` — partners (CEiiA, Águas e Energia do Porto, Laboratório da Paisagem) and their roles.
- `public/` images — competition/outreach/partner/brand photos.
- **Reliability:** High for public-facing facts and current framing. Public-marketing altitude; some values are illustrative (hero shows sample "14,8 ºC / 3 NTU").

### 2. Public data portal — `data.guarda-rios.pt` (Next.js 15 static export)
Path: `~/Projects/Guarda Rios/Websites/data.guarda-rios.pt/data.guarda-rios.pt/`
- `CLAUDE.md` — architecture, i18n (pt/en), Grafana embed base URL, how to add a station dashboard, critical rules.
- `src/components/grafana-chart.tsx` — Grafana embed URL, `orgId=2`, panel-ID scheme, 1-hour window, refresh logic.
- `src/components/sidebar.tsx` — nav; only **I-Fest²** exposed in the visible sidebar.
- `src/app/[locale]/dashboard/{geral,granja,ifest,mostra-2025}/page.tsx` — **station list + panel IDs per parameter** (see [[data-model]]).
- `messages/pt.json` / `en.json` — UI strings; states "Temperatura, Turbidez" as parameters.
- Also present: `html/` (older static prototype), `out/` (build output).
- **Reliability:** High for data-layer wiring. Note the older `html/` prototype and the pH/TDS panel discrepancy.

### 3. Obsidian vault — `Projeto Guarda Rios/`
Path: `~/Documents/Notes/Obsidian/Projeto Guarda Rios/`
- `PCB/AquaNode - PCB/Baud Rate.md` — RS-485 9600 baud recommendation (avoids 120 Ω terminators).
- `PCB/AquaNode - PCB/Schematic.md` — **empty**.
- `PCB/Charging Circuit/` — MCP73871-1CC solar charge-controller choice + datasheet/pin notes + images.
- `PCB/Components Placing Machine - ~200$.md` — a YouTube link (DIY pick-and-place idea).
- `Server/Server Setup/` — **primary server documentation**: `Caminhos Gerais.md` (paths), `NGINX Setup.md`, `WireGuard Setup.md`, `Grafana/` (`Grafana Setup.md`, `grafana.ini.md`), `InfluxDB Setup.md` (**empty**).
- `Server/Modifications.md` — `influxDBWrite.py` runs as a systemd service.
- `Server/Servidor a Fazer.md`, `To Do/To-Do.md` — TODO lists.
- `Ideias/Sensor de Leak.md` — proposed water-leak sensor inside the box.
- `Competitions/I-Fest/Final Presentation.md` — English pitch script.
- `Video Aprsentação/Concurso - RadioFrequências/Script.md` — presentation script.
- **Reliability:** Medium–High for infra/hardware intent. **Contains live secrets** (Grafana admin password, WireGuard private keys, `secret_key`, server public IP) — redacted in this vault. Some notes are empty or stale TODOs. Written mostly in Portuguese.

### 4. FAQtos 2026 final report (PDF, 18 pages, May 2026)
File: `Prémio FAQtos 2026_Relatório Final_Equipa Guarda Rios.pdf`
- Most authoritative single technical/narrative document. Sections: Resumo/Abstract, Introdução, Materiais e métodos (two-level hardware, part numbers, "why two boards", RS-485 up to 1200 m), Radiofrequências (LoRa→NB-IoT deep dive, 4th PCB revision, Ebyte E220 868 MHz, Raspberry Pi 4B gateway, SIM7028G/SIM7080G, NOS SIM cards), Alimentação e Caixa, Infraestrutura da Nuvem, Inovação, Resultados/Ponto de Situação, Divulgação, Agradecimentos, Referências.
- Names contributors and partner contacts (Eng.ª Filipa Fernandes / Águas do Porto; Eng.º Rui Gomes / CEiiA; Doutor Francisco Carvalho / Laboratório da Paisagem).
- **Reliability:** High and most current (May 2026). Authoritative for hardware, comms history, and status.

### 5. Provided project context (task prompt)
- Contributor names (Duarte, Tomas, Joao, Elsa); international **I-Fest in Tunisia**, **Gold Medal** + **Top 10 Prize**.
- **Reliability:** Medium. The Tunisia/Gold/Top-10 claim is **not corroborated** by any analyzed file (the files show "i-Fest 2025" as a Portuguese showcase). Flagged in [[open-questions]].

## Not yet analyzed / missing (would materially improve the vault)

- GitHub org repos (`Projeto-Guarda-Rios`) — actual firmware source, PCB/KiCad files, 3D models, server scripts (`influxDBWrite.py`), README licenses.
- Grafana dashboard JSON (defines what each panel #ID actually plots).
- The REST API / ingest service source.
- Concurso Guarda-Rios `regulamento.pdf` (linked but placeholder on the site).
- Any datasheet-level firmware constants (deep-sleep timings in code, AT command sequences).

## Related Notes

- [[README]] · [[open-questions]] · [[data-model]] · [[server-infrastructure]]

## Agent Notes

- When you consult a new source (a repo, a datasheet, a person), **add it here** with a reliability note, and update the relevant topic note's `## Sources`.
- Treat the FAQtos PDF as the tie-breaker for hardware/comms facts; treat the live sites as the tie-breaker for "what is public right now."

## Sources

- This note is a meta-index; sources are the files enumerated above.
