---
title: "Project History & Evolution"
area: "Project"
status: "Confirmed"
source_confidence: "Medium"
last_updated: "2026-07-01"
related:
  - "[[radio-frequencies]]"
  - "[[sensors]]"
  - "[[team]]"
  - "[[websites]]"
tags:
  - guarda-rios
---

# Project History & Evolution

## Summary

Guarda-Rios is a multi-year project (since 2022/2023) that has iterated substantially across hardware, communications, sensing, and software. This note is the **timeline + "what changed"** so historical facts aren't mistaken for the current system.

## Timeline

| When | Milestone |
|------|-----------|
| **2022/2023** | Project starts — 4 students, Colégio Ribadouro. See [[team]]. |
| **2023** | Presented at **Atlântico Júnior** (photo-highlighted distinction). |
| **2023/2024** | Grows to dozens of students across the three Grupo Ribadouro colleges. |
| **2024** | **Mostra Nacional de Ciência**; **Hackathon Ciência pelo Ambiente**. |
| **2024-11** | WireGuard server setup logs dated Nov 2024 (server infra being stood up). |
| **2025** | **i-Fest 2025**; **GreenFest 2025**; "Mostra 2025" station dashboard. |
| **2025/26** | **FAQTOS** entry. |
| **2026-05** | **FAQtos 2026 final report** (most current source): end-to-end lab success, NB-IoT, digital sensors, 4th PCB revision, sealing tests. |
| **2026/2027** | First edition of the **Concurso Guarda-Rios** (planned). |

## What changed (historical → current)

| Aspect | Earlier (Historical) | Current |
|--------|----------------------|---------|
| Station-box→infra radio | **LoRa** point-to-point, Ebyte E220 @ 868 MHz ISM, **Raspberry Pi 4B** gateway; ~400 m urban range | **NB-IoT** cellular (SIM70xx / M5Stack NB-IoT2, NOS SIMs), no gateway, national coverage. See [[radio-frequencies]]. |
| Sensors | **Analog** sensors (signal-conditioning issues outdoors) | **Digital** sensors w/ integrated protocols (SEN0554 Modbus RTU, DS18B20). See [[sensors]]. |
| Main PCB | Revisions 1–3 | **Revision 4** (current). |
| Data website | **Vite + React** (served from `dist/`) | **Next.js 15** static export (`out/`). See [[websites]]. |

## Current Status

- **Confirmed** direction of each change (all from the FAQtos report + code). Exact dates for some transitions are approximate/inferred.

## Related Notes

- [[radio-frequencies]] · [[sensors]] · [[main-pcb]] · [[websites]] · [[team]] · [[competitions]]

## Agent Notes

- Use this note to avoid the classic error of citing a **past** approach (LoRa, analog sensors, Vite site) as if it were current. When in doubt, prefer the newest source (FAQtos 2026, May 2026) and the live code.
- The project explicitly values modularity so subsystems can evolve on independent lifecycles — history here is a feature, not churn.

## Open Questions

- Precise dates of the LoRa→NB-IoT and analog→digital transitions.
- What changed between PCB revisions 1→4.
- When the data site migrated Vite→Next.js.

## Sources

- `Prémio FAQtos 2026...pdf` (May 2026; comms/sensor/PCB history).
- `guarda-rios.pt/.../app/{sobre,concursos,divulgacao}/page.tsx` (team growth, event years).
- Obsidian `Server/Server Setup/WireGuard Setup.md` (Nov 2024 logs), `Caminhos Gerais.md`/`NGINX Setup.md` (Vite+React historical).
