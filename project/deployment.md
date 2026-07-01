---
title: "Deployment Status & Field Sites"
area: "Project"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[partnerships]]"
  - "[[power-and-enclosure]]"
  - "[[overview]]"
tags:
  - guarda-rios
---

# Deployment Status & Field Sites

## Summary

As of the newest source (**FAQtos 2026 final report, May 2026**), the station works **end-to-end in a lab/development environment** but has **no confirmed permanent field deployment**. Waterproofing/sealing validation was in progress toward building a field **test** station. First field sites are being defined with partners: **Ribeira da Granja** (Porto) and a watercourse near the **Laboratório da Paisagem** (Guimarães).

## Details

### Where things stand (report "Resultados e Ponto de Situação Atual")
- **End-to-end data flow achieved** (sensors → cloud visualization) in a **development environment**; demo station assembled for lab testing.
- Key reliability wins validated: analog→digital sensors; LoRa→NB-IoT (national coverage vs ~400 m urban LoRa range). See [[sensors]], [[radio-frequencies]].
- **Waterproofing / sealing tests ongoing** — testing sealing products to prevent water ingress before a field test station.

### Planned rollout (staged)
1. First field **test** stations at partner-validated sites:
   - **Ribeira da Granja** (with Águas e Energia do Porto) — chosen for recurrent contamination + manageable size; establish acceptable parameter ranges + sensor calibration plan; municipal manual sampling as validation reference.
   - **Watercourse near Laboratório da Paisagem** (Guimarães) — a monitored, manageable watercourse enabling data comparison/validation.
2. Later: deploy **multiple stations along one watercourse** and monitor over a prolonged period (the core "locate the pollution source" use case).
3. Ultimate goal: broad replication → a **national monitoring network** via open-source + citizen science.

### Related station names in the data portal
- The portal has dashboards named `granja`, `ifest`, `mostra-2025`, `geral`. These are context/event stations (candidate site, i-Fest showcase, 2025 science fair, aggregate), **not** confirmation of permanent field installations. See [[data-model]].

## Current Status

- **Confirmed:** lab/dev validated; **no confirmed permanent field station** as of May 2026.
- Field **test** stations = **planned**, pending waterproofing validation and site agreements.

## Related Notes

- [[partnerships]] · [[power-and-enclosure]] · [[data-model]] · [[overview]]

## Agent Notes

- **Do not present the project as field-deployed.** The strongest supported claim is "validated end-to-end in the lab; first field test sites being arranged." If newer evidence shows a live field station, update this note and [[overview]].
- Ribeira da Granja is the most concrete first-site candidate — but "candidate," not installed.

## Open Questions

- Has any field/test station gone live since May 2026?
- Are the `granja` / `mostra-2025` dashboards backed by real field data or bench/demo data?

## Sources

- `Prémio FAQtos 2026...pdf` — "Resultados e Ponto de Situação Atual" (lab success, sealing tests, Ribeira da Granja, Laboratório da Paisagem, staged rollout, national-network goal).
- `guarda-rios.pt/.../app/parcerias/page.tsx` (test-site framing).
- `data.guarda-rios.pt/.../dashboard/*` (station dashboard names).
