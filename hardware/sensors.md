---
title: "Sensors & Measured Parameters"
area: "Hardware"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[aquanode-pcb]]"
  - "[[data-model]]"
tags:
  - guarda-rios
---

# Sensors & Measured Parameters

## Summary

The station currently measures **two physico-chemical parameters — water temperature and turbidity** — using **digital** sensors wired to the [[aquanode-pcb]]. The move from analog to digital sensors (with integrated protocols) is cited as a key reliability improvement, eliminating signal-conditioning problems seen in earlier outdoor tests. The system is explicitly **modular**: pH, dissolved oxygen, and conductivity can be added without changing the Main PCB or cloud infrastructure.

## Details

### Currently deployed sensors

| Parameter | Sensor | Interface | Notes |
|-----------|--------|-----------|-------|
| **Turbidity** | **DFRobot SEN0554** | **Modbus RTU** (digital, self-validated) | Waterproof optical sensor; infrared light detects suspended particles. High turbidity can indicate pollutants, sediment runoff, or decaying organic matter. Measured in **NTU**. |
| **Temperature** | **DS18B20** | 1-Wire (digital) | Waterproof probe, high resolution. Temperature drives oxygen solubility, organism metabolism, and reaction rates. |

- Both are polled by the STM32 **every 2 s**.

### Parameter significance (from the website "Estação" page)
- **Temperature:** determines the water's capacity to hold dissolved gases (e.g. oxygen). Poikilothermic organisms are very sensitive to it. Max admissible for human consumption cited as **25 ºC**; elevated readings can indicate industrial warm-water discharges.
- **Turbidity:** amount of suspended solids; affects light penetration and thus photosynthesis and the food chain. A good (if indirect) water-quality indicator; measured in NTU.

### Modular / planned parameters
- Report and website: **pH, dissolved oxygen, conductivity** can be integrated without modifying the main board or cloud stack.
- The website "Sobre" page also mentions complementing physico-chemical data with **biological parameters** (study of benthic macroinvertebrate communities) for a more integrated ecological approach.
- The RF section lists example aquanode parameters as "temperature, conductivity or turbidity" — conductivity appears as an intended/example parameter.

## Current Status — parameter-count conflict

- **Public site + FAQtos report (May 2026):** currently **temperature + turbidity** only; others are modular/future.
- **Data portal dashboards:** the `geral` and `granja` station pages already define **pH** and **TDS** chart panels (see [[data-model]]). This suggests pH/TDS data exists or existed in Grafana for at least one station, contradicting the "only 2 parameters" framing.
- **Resolution:** unresolved. Treat temperature + turbidity as the confirmed current parameters; treat pH/TDS/conductivity/DO as **needs verification** (planned, prototype, or station-specific). See [[open-questions]].

## Related Notes

- [[aquanode-pcb]] · [[data-model]] · [[deployment]]

## Agent Notes

- Do not state pH/TDS/conductivity/DO as "currently measured" without checking the Grafana dashboard JSON and the live station data. The safest confirmed claim is **temperature + turbidity**.
- Adding a sensor is an AquaNode-level change; the report guarantees main-board/cloud stability.

## Open Questions

- Are pH and TDS actually flowing for any station, or are those panels placeholders? (Check Grafana panels #8/#9/#10/#7/#21.)
- Which sensors are used for pH / DO / conductivity when added?

## Sources

- `Prémio FAQtos 2026...pdf` — SEN0554 (Modbus RTU), DS18B20, analog→digital reliability, modular sensors.
- `guarda-rios.pt/.../app/estacao/page.tsx` — parameter descriptions, spec cards, modularity.
- `data.guarda-rios.pt/.../dashboard/{geral,granja}/page.tsx` — pH/TDS panels; `messages/pt.json` ("Temperatura, Turbidez").
