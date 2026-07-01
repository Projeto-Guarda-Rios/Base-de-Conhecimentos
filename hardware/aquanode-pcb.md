---
title: "AquaNode PCB (Sensor Node)"
area: "Hardware"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[station-architecture]]"
  - "[[sensors]]"
  - "[[main-pcb]]"
  - "[[firmware]]"
tags:
  - guarda-rios
---

# AquaNode PCB (Sensor Node)

## Summary

The **AquaNode** is Level 1 of the station: the submerged sensor-interface board. Its core is an **STM32L053R8** MCU running **bare-metal C** (no OS) that polls the water sensors every 2 seconds, packages the readings with error-checking, and sends them to the Main PCB over an **RS-485** bus. It exists to consolidate all sensor wiring into one robust digital link, minimizing cables into the submerged compartment and keeping power draw ultra-low.

## Details

### Microcontroller — STM32L053R8
- ARM **Cortex-M0+**, low-power line.
- **64 KB flash**, **8 KB RAM**.
- Runs **bare-metal C**, no operating system — full control over timing and power.
- Chosen specifically for **extremely low power consumption** (station is solar/battery only). Stays active sampling while the ESP32 sleeps.

### Interfaces
- **Turbidity sensor** connector — DFRobot SEN0554 (Modbus RTU). See [[sensors]].
- **Temperature sensor** connector — DS18B20 (1-Wire digital). See [[sensors]].
- **RS-485 output** — 4-pin connector to the Main PCB.

### Behavior
- Polls **both sensors every 2 s**.
- Bundles readings into a **compact, error-checked dataset** using a custom protocol.
- Transmits over **RS-485** — differential signaling for noise immunity over long cable runs (up to ~1200 m).

### Comms detail — baud rate
Obsidian note recommends **9600 baud** on the RS-485 link specifically so that **120 Ω termination resistors are not required** at each cable end (AquaNode side and mainboard side). This is a practical simplification trade-off (lower baud → shorter effective clean length, but avoids terminators).

## Current Status

- **Confirmed** and implemented (report describes it as built and tested end-to-end in the lab).
- The Obsidian `Schematic.md` for the AquaNode is **empty** — the authoritative schematic/PCB files are expected in the GitHub org, not captured here.

## Related Notes

- [[station-architecture]] · [[sensors]] · [[main-pcb]] · [[firmware]] · [[radio-frequencies]]

## Agent Notes

- The AquaNode is the **only** board that should change when adding/altering a sensor. The report explicitly frames extra sensors (pH, DO, conductivity) as integrable "without modifying the main board."
- Firmware here is bare-metal C for STM32; field updates use a low-cost Arduino-Nano-based programmer. See [[firmware]].

## Open Questions

- Exact custom RS-485 framing/protocol used between AquaNode and Main PCB.
- Whether the 9600-baud/no-terminator recommendation is what shipped on the current revision.

## Sources

- `Prémio FAQtos 2026...pdf` — "Nível 1 — PCB AquaNode", STM32 specs (64 KB flash / 8 KB RAM), 2 s polling, RS-485.
- `guarda-rios.pt/.../app/estacao/page.tsx` — "AquaNode PCB" spec card.
- Obsidian `PCB/AquaNode - PCB/Baud Rate.md` (9600 baud / 120 Ω note); `Schematic.md` (empty).
