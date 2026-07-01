---
title: "Charging Circuit (MCP73871-1CC)"
area: "Hardware"
status: "Inferred"
source_confidence: "Medium"
last_updated: "2026-07-01"
related:
  - "[[power-and-enclosure]]"
  - "[[main-pcb]]"
tags:
  - guarda-rios
---

# Charging Circuit (MCP73871-1CC)

## Summary

The chosen solar charge controller for the station is the **Microchip MCP73871-1CC** — a linear Li-ion charge controller with **power-path (load-sharing)** management, so it can charge the battery **and** power the circuit simultaneously from a 5 V solar/USB source, with automatic switching between panel and battery. Documented in the Obsidian PCB notes as the deliberate chip choice.

## Details

### Why chosen
- **Automatic power-path:** powers the system directly from the panel when there's enough energy, and automatically supplements from the battery when there isn't — no relays or external switching.
- **Charges battery + powers load simultaneously.**
- **VPCC (Voltage Proportional Charge Control)** threshold **4.36 V**, tuned for **5 V solar panels** — the chip reduces charge current as sunlight drops, preventing panel-voltage collapse.
- Simple to integrate and safe: temperature sensing, current control, protection against overcharge and reverse discharge.

### Key specs (from datasheet notes)

| Parameter | Value |
|-----------|-------|
| Model | MCP73871-1CC |
| Input voltage (VIN) | 4.4 – 6.0 V |
| Charge/regulation voltage (VREG) | 4.20 V (standard Li-Ion/Li-Po) |
| VPCC threshold | 4.36 V (optimized for 5 V panels) |
| Programmable charge current | up to 1 A (limited by R_PROG + thermal) |
| Cells supported | 1 cell Li-Ion / Li-Po |
| Power-path (system load sharing) | Yes |
| Automatic input selection | Yes (external source ↔ battery) |
| Status interface | LEDs or MCU via STAT1/STAT2 pins |
| Protections | over-voltage, over-current, over-temperature, reverse discharge |
| Package | DFN-20 (4×4 mm) |

## Current Status

- **Inferred / Medium confidence.** The MCP73871-1CC is clearly the *chosen* charger in the Obsidian notes. The FAQtos report describes the power system as a "complete BMS" for 2× 18650 with solar input but does **not** name the charger IC, so cross-source confirmation that this exact part shipped on the current (4th) Main PCB revision is not available here.
- Note a nominal tension: MCP73871 is a **single-cell (1S)** power-path charger, while the station uses **two 18650 cells (~6000 mAh)**. This is consistent with a **2× parallel (1S2P)** pack (≈6000 mAh at ~3.7 V) rather than 2S — but the pack topology is not explicitly stated. See [[open-questions]].

## Related Notes

- [[power-and-enclosure]] · [[main-pcb]]

## Agent Notes

- Before asserting the charger IC in any BOM/replication guide, verify against the actual Main PCB schematic in the GitHub org.
- The 1S nature of the MCP73871 implies the two 18650s are in parallel, not series — relevant for anyone repacking the battery.

## Sources

- Obsidian `PCB/Charging Circuit/Charging Circuit Chip Choice.md`, `MCP73871 - Pin Info.md`, images.
- `Prémio FAQtos 2026...pdf` — BMS + 2× 18650 (~6000 mAh), USB-C solar input (charger IC unnamed).
