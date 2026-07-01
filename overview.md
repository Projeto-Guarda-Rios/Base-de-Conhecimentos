---
title: "Project Overview"
area: "Overview"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[station-architecture]]"
  - "[[server-infrastructure]]"
  - "[[open-source-strategy]]"
  - "[[team]]"
  - "[[competitions]]"
tags:
  - guarda-rios
---

# Project Overview

## Summary

**Projeto Guarda-Rios** is a fully open-source initiative that designs and builds **low-cost, low-power, solar-powered water quality monitoring stations** to be deployed along river courses. Each station autonomously measures physico-chemical parameters of the water in real time and publishes the readings to a public web portal, with the goal of **geographically identifying pollution sources in time to act** — replacing slow, expensive manual sampling with continuous, event-driven monitoring. Every component is open (PCB, firmware, server, websites, database schema, 3D models) so that "anyone can replicate a station." It is a multi-year student project of the **Grupo Ribadouro** in Porto, Portugal, framed as **citizen science** and aligned with the UN Sustainable Development Goals (ODS).

## Mission & problem statement

- **Problem:** Freshwater bodies face rising contamination (urban development, agriculture, industry). Traditional monitoring relies on periodic manual sampling — expensive, labor-intensive, and too slow: by the time lab results arrive, contamination may already have caused irreversible ecological damage.
- **Founding question (from the FAQtos report):** *"What if anyone could monitor river health in real time, continuously, and cheaply compared to conventional methods?"*
- **Answer:** A modular, solar-powered station that autonomously measures water-quality parameters and publishes the data online for public consultation, fully open-source so anyone can replicate/adapt/improve it.
- **Mission (website "Sobre"):** Promote awareness of the importance of conserving water quality and natural ecosystems using **citizen science** as the central tool; involve school and non-school communities and local institutions; build a **national river-monitoring network**.

## Technical scope (the station, end to end)

A **two-level hardware architecture** that cleanly separates data acquisition from communication + power management. See [[station-architecture]].

1. **AquaNode PCB** (Level 1, submerged sensor node) — an **STM32L053R8** running bare-metal C polls the sensors every 2 s and sends readings over **RS-485** to the main board. Sensors: **DFRobot SEN0554** turbidity (Modbus RTU) and **DS18B20** temperature. See [[aquanode-pcb]], [[sensors]].
2. **Main PCB / station box** (Level 2, gateway + power) — an **ESP32-WROOM-32D** wakes ~every 5 min, reads the latest AquaNode data over RS-485, transmits over **NB-IoT** (M5Stack NB-IoT2 / SIM7028), then returns to deep sleep (<1% duty cycle). Also handles battery management (2× 18650) and a tamper limit switch. Currently on its **4th PCB revision**. See [[main-pcb]], [[radio-frequencies]].
3. **Power & enclosure** — USB-C solar panel (~500 mA @ 5 V measured) + 2× 18650 Li-ion (~6000 mAh); 3D-printed **ASA** enclosure (Fusion 360, Bambu Lab P1S). See [[power-and-enclosure]], [[charging-circuit]].
4. **Cloud** — readings hit a custom **REST API** → **InfluxDB v2** (time-series DB) → **Grafana** dashboards → public portal **data.guarda-rios.pt**, no login required. See [[server-infrastructure]], [[data-model]].

## Open-source scope

100% open across **hardware (PCB), firmware, server config, websites, database schema, 3D models**. Dual-licensed: **software MIT**, **hardware CERN-OHL-P v2**. GitHub org: `https://github.com/Projeto-Guarda-Rios`. See [[open-source-strategy]].

## Team & context

Developed by students of the **Grupo Ribadouro** (Porto), supported by teachers and specialists. Started in the **2022/2023** school year with 4 students at Colégio Ribadouro; grew to dozens across the group's three colleges. The FAQtos 2026 report names: **Duarte S. Brito** and **Tomás M. S. C. C. Lopes** (developers), **Elsa C. S. Oliveira** (supervisor/orientadora), **João M. Alves** (technical accompaniment). The physical maker space is the **Ribalab** hackerspace. See [[team]].

## Recognition

Presented/distinguished at multiple science & tech showcases: **Atlântico Júnior 2023**, **Mostra Nacional de Ciência 2024**, **i-Fest 2025**, **FAQTOS 2025/26** (Prémio FAQtos 2026 final report). Provided context additionally states an **international I-Fest in Tunisia** with a **Gold Medal** and a **Top 10 Prize** — not corroborated in the analyzed files; see [[competitions]] and [[open-questions]].

## Current known state (as of the FAQtos 2026 report, May 2026)

- End-to-end data flow (sensor → cloud visualization) **implemented and successfully tested in a development/lab environment**.
- Migrated from **analog to digital sensors** (better reliability) and from **LoRa to NB-IoT** (national coverage vs. ~400 m urban range of the LoRa prototype). See [[radio-frequencies]].
- Currently doing **waterproofing / sealing tests** before building a field test station.
- **No confirmed permanent field deployment yet.** First field sites being defined with partners: **Ribeira da Granja** (with Águas e Energia do Porto) and a watercourse near the **Laboratório da Paisagem** (Guimarães). See [[deployment]], [[partnerships]].

## Parameters measured — note the conflict

- Public site + FAQtos report: **currently temperature + turbidity**; pH, dissolved oxygen, conductivity are **modular/planned** additions.
- The **data portal** dashboards, however, already define **pH** and **TDS** panels for the `geral` and `granja` stations. This is an unresolved discrepancy — see [[data-model]] and [[open-questions]].

## Related Notes

- [[station-architecture]] · [[radio-frequencies]] · [[server-infrastructure]] · [[websites]] · [[team]] · [[competitions]] · [[deployment]] · [[open-source-strategy]] · [[project-history]]

## Agent Notes

- This note is the canonical entry point after [[README]]. Keep it synchronized when deeper notes change, but keep details in the deeper notes — this file should stay a dense index, not absorb everything.
- Do not present lab/development status as field deployment. As of the newest source (May 2026) there is no confirmed permanent installation.

## Open Questions

Consolidated in [[open-questions]]. Highlights: exact number of currently-active parameters; the Tunisia/I-Fest Gold Medal claim; whether any field station is now live; current firmware repo layout.

## Sources

- `Websites/guarda-rios.pt/CLAUDE.md`; site pages `app/page.tsx`, `app/sobre/page.tsx`, `app/estacao/page.tsx`
- `Websites/data.guarda-rios.pt/data.guarda-rios.pt/CLAUDE.md`; dashboard pages + `messages/pt.json`
- `Prémio FAQtos 2026_Relatório Final_Equipa Guarda Rios.pdf` (RESUMO, Introdução, Materiais e métodos, Resultados)
- Obsidian vault `Projeto Guarda Rios/` (Server, PCB notes)
- Provided project context (contributor list; I-Fest Tunisia Gold Medal + Top 10)
