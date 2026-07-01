---
title: "Station Architecture (Two-Level)"
area: "Hardware"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[aquanode-pcb]]"
  - "[[main-pcb]]"
  - "[[radio-frequencies]]"
  - "[[power-and-enclosure]]"
tags:
  - guarda-rios
---

# Station Architecture (Two-Level)

## Summary

A Guarda-Rios station is organized as a **two-level hardware architecture** that deliberately separates **data acquisition (sensors)** from **wireless communication + power management**. Each level is its own dedicated PCB, so each can be developed, tested, and replaced independently. This modularity is a first-class design decision, not incidental: it made the LoRa→NB-IoT radio swap possible without touching the sensing subsystem.

## Details

### The two levels

| Level | Board | Core MCU | Job | Location |
|-------|-------|----------|-----|----------|
| 1 · Sensor node | **AquaNode PCB** | STM32L053R8 (ARM Cortex-M0+) | Read sensors, package readings, send over RS-485 | Submerged sensor compartment |
| 2 · Gateway + power | **Main PCB** (station box) | ESP32-WROOM-32D | Read AquaNode data, transmit over NB-IoT, manage battery + physical security | Weatherproof box, out of water |

- The two boards are joined by a potentially long cable (**"alarm cable"**) carrying **RS-485** differential serial. RS-485 is chosen for noise immunity over long runs — the report cites reliable transmission up to **1200 m** with no signal degradation.
- The submerged unit is called the **aquanode** / sensor compartment; the out-of-water unit is the **station box**.

### Data flow (river → cloud)

1. AquaNode's STM32 polls turbidity + temperature **every 2 s**, bundles them into a compact, error-checked dataset.
2. Data sent over **RS-485** to the Main PCB.
3. ESP32 wakes from deep sleep **~every 5 min**, reads the latest AquaNode data, powers up the NB-IoT modem, transmits to the project server, then returns itself and the modem to deep sleep. **Duty cycle < 1%** active time — this is what makes solar-only operation viable.
4. Server: custom **REST API** → **InfluxDB v2** → **Grafana** → public portal **data.guarda-rios.pt**. See [[server-infrastructure]].

### Why two separate boards (design rationale)

The report gives four reasons:
1. **Ultra-low power:** the STM32L053R8 was chosen for its extremely low consumption; isolating acquisition on a dedicated low-power chip lets it sample continuously while the ESP32 sleeps.
2. **Simplified sensor wiring:** the AquaNode consolidates all sensor signals into one RS-485 data stream, so fewer cables pass between the submerged compartment and the electronics box — reducing water-ingress risk.
3. **Reliable long-distance comms:** RS-485 differential signaling tolerates long cable runs between the submerged node and the weatherproof box.
4. **Independent development/maintenance:** a sensor-interface revision needs no change to the comms/power board, and vice versa — aligned with the modular, open-source philosophy.

## Current Status

- **Confirmed** design, implemented and tested end-to-end in a development/lab environment (FAQtos 2026 report). Main PCB is on its **4th revision**.
- Not yet permanently field-deployed. See [[deployment]].

## Related Notes

- [[aquanode-pcb]] · [[main-pcb]] · [[sensors]] · [[radio-frequencies]] · [[power-and-enclosure]] · [[firmware]]

## Agent Notes

- Keep the level boundary crisp when reasoning about changes: sensor/acquisition changes live on the AquaNode; comms/power/security changes live on the Main PCB.
- "station box" (out of water) vs "aquanode" (submerged) is the report's terminology — reuse it.

## Open Questions

- Exact RS-485 cable length used in practice (1200 m is the standard's ceiling, not necessarily the deployed length).
- How many AquaNodes per station box in practice? The RF section says "a set of aquanodes" per site, implying potentially >1. See [[open-questions]].

## Sources

- `Prémio FAQtos 2026...pdf` — "Materiais e métodos" (two-level architecture, "Porque utilizar duas placas separadas?"), "Radiofrequências" (aquanode/station box terminology, 4th revision).
- `guarda-rios.pt/.../app/estacao/page.tsx` — architecture cards, intervals, "river to cloud".
