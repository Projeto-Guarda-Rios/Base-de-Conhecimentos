---
title: "Open Questions & Conflicts"
area: "Meta"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[README]]"
  - "[[source-map]]"
tags:
  - guarda-rios
---

# Open Questions & Conflicts

## Summary

Consolidated list of everything **uncertain, unverified, conflicting, or missing** across the vault. Resolve items by consulting the sources named (often the GitHub org, the Grafana dashboard JSON, or newer material) and then update the relevant note **and** this list.

## Conflicts (sources disagree)

1. **How many parameters are measured "currently"?**
   - Site + FAQtos report: **temperature + turbidity** only (pH/DO/conductivity are modular/future).
   - Data portal: `geral` and `granja` dashboards define **pH** and **TDS** panels.
   - → Verify whether pH/TDS carry real data (Grafana panels #7/#8/#9/#10). See [[sensors]], [[data-model]].

2. **Which NB-IoT module ships in the current build?**
   - Site/report headline: **M5Stack NB-IoT2 (SIM7028)**.
   - RF deep-dive: bare **SIM7028G / SIM7080G**.
   - → Same family or a later bare-module revision? See [[main-pcb]], [[radio-frequencies]].

3. **Data website stack (current vs documented).**
   - Obsidian/NGINX notes: **Vite + React** served from `dist/`.
   - Actual repo: **Next.js 15** static export (`out/`).
   - → Confirm what NGINX serves live. See [[websites]], [[server-infrastructure]].

4. **I-Fest: Portuguese festival vs Tunisia gold medal.**
   - Files: "**i-Fest 2025**" = innovation/tech/entrepreneurship festival (no Tunisia, no medal).
   - Provided context: **international I-Fest in Tunisia**, **Gold Medal + Top 10 Prize**.
   - → Corroborate before stating as fact; determine year/edition. See [[competitions]].

## Unverified / needs primary confirmation

- **Open-source completeness:** which repos actually exist in `github.com/Projeto-Guarda-Rios` and which layers (firmware, PCB/KiCad, 3D, server scripts) are truly published + licensed. See [[open-source-strategy]].
- **Charger IC on current PCB:** MCP73871-1CC is the documented choice, but the report doesn't name the shipped charger; also implies 1S battery topology (2× 18650 in parallel) — confirm. See [[charging-circuit]].
- **Firmware specifics:** repo layout, frameworks (ESP-IDF vs Arduino; STM32 toolchain), exact deep-sleep timings, RS-485 protocol framing, NB-IoT AT flow, Arduino-Nano programmer wiring. See [[firmware]].
- **Grafana panel semantics:** what each `panelId` actually plots; InfluxDB schema (measurements/tags/fields, per-station tagging, retention). See [[data-model]].
- **REST API / ingest:** where it lives, language, port, how station payloads authenticate; relationship between the REST API and `influxDBWrite.py`. See [[server-infrastructure]].
- **Field deployment:** has any field/test station gone live since May 2026? Are `granja`/`mostra-2025` dashboards real field data or bench/demo? See [[deployment]].

## Missing details worth capturing later

- Exact solar panel model/wattage; 18650 cell model; battery pack topology.
- Number of AquaNodes per station box in practice (RF section implies possibly >1). See [[station-architecture]].
- Third college of Grupo Ribadouro (only Ribadouro + Camões named). See [[team]].
- FAQtos 2026 result / any prize awarded.
- Precise dates: LoRa→NB-IoT, analog→digital, Vite→Next.js, PCB rev 1→4. See [[project-history]].
- Concurso Guarda-Rios `regulamento.pdf` (linked but unpublished). See [[competitions]].

## Agent Notes

- When you resolve an item, edit the owning note (change its `status` if warranted), then strike/remove the item here with a one-line note on how it was resolved.
- New uncertainties discovered anywhere should be added here so this stays the single "what to verify next" list.

## Sources

- Cross-references to the notes above; underlying sources enumerated in [[source-map]].
