---
title: "Main PCB / Station Box (Gateway + Power)"
area: "Hardware"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[station-architecture]]"
  - "[[radio-frequencies]]"
  - "[[power-and-enclosure]]"
  - "[[charging-circuit]]"
tags:
  - guarda-rios
---

# Main PCB / Station Box (Gateway + Power)

## Summary

The **Main PCB** is Level 2 of the station — the central hub housed in the weatherproof **station box**, out of the water. Built around an **ESP32-WROOM-32D**, it reads the latest sensor data from the [[aquanode-pcb]] over RS-485, transmits it over **NB-IoT** to the project server, and manages the station's battery and physical security. It is currently on its **4th revision**.

## Details

### Microcontroller — ESP32-WROOM-32D
- Programmed via **USB-C**. Acts as the station's CPU: orchestrates sensor-data collection, processing, and cellular connectivity.
- High processing speed, more memory than Arduino-class alternatives, low power, Wi-Fi + Bluetooth, many digital/analog pins, low cost.
- Runs an **aggressive deep-sleep schedule**: wakes ~every **5 min**, reads latest AquaNode data over RS-485, activates the NB-IoT modem, transmits to the cloud, then returns itself and the modem to deep sleep. **<1% duty cycle.**

### Four integrated subsystems

**a) NB-IoT communication — M5Stack NB-IoT2 (SIM7028 modem)**
- Narrowband IoT modem; compact, low power, integrated **SMA antenna** connector.
- Talks to the ESP32 over **UART**, controlled by standard **AT commands**.
- Chosen over LoRa/Wi-Fi for national cellular coverage with no dedicated gateway. Full history in [[radio-frequencies]]. (The report's RF section also references SIM7028G / SIM7080G modules with **NOS Comunicações** IoT SIM cards.)

**b) Physical security — limit switch (tamper)**
- A limit switch inside the enclosure triggers when the lid is opened, signaling the ESP32 to log and transmit a **tamper alert** to the cloud in real time. Low-cost physical-security layer with no extra circuitry.

**c) Battery management (BMS) + charger**
- Integrated BMS for safe charge/discharge of **two 18650 Li-ion cells (~6000 mAh total)**; protects against over-voltage, under-voltage, over-current. See [[charging-circuit]] for the MCP73871 charge-controller choice.

**d) Solar power input**
- USB-C solar panel → **USB-C breakout board** (bare +/- solder points, no logic) → Main PCB solar-input circuit, which feeds both operating rails and the battery charger. See [[power-and-enclosure]].

## Current Status

- **Confirmed**, implemented, tested end-to-end in lab. **4th PCB revision** (per the RF section, reflecting progressive hardware maturation).
- The radio module on this board is the component that changed between the LoRa era and the NB-IoT era — the rest of the station (AquaNode, RS-485 link) stayed the same.

## Related Notes

- [[station-architecture]] · [[radio-frequencies]] · [[power-and-enclosure]] · [[charging-circuit]] · [[firmware]]

## Agent Notes

- All comms and power/security logic lives here. When reasoning about the LoRa→NB-IoT migration or future radio changes, this is the only board affected.
- Note the two naming conventions in sources: website calls it "Caixa · PCB Principal"; report calls it "PCB Principal"; RF section calls its housing the "station box".

## Open Questions

- Exact modem in the *current* build: website/report headline the **M5Stack NB-IoT2 (SIM7028)**, while the RF deep-dive names bare **SIM7028G/SIM7080G**. Are these the same module family or a later bare-module revision? See [[open-questions]].
- What differs between PCB revisions 1–4.

## Sources

- `Prémio FAQtos 2026...pdf` — "Nível 2 — PCB Principal", subsystems a–d; "Radiofrequências" (4th revision, SIM7028G/SIM7080G, NOS SIMs).
- `guarda-rios.pt/.../app/estacao/page.tsx` — "Caixa · PCB Principal" spec card (ESP32-WROOM-32D, M5Stack NB-IoT2 (SIM7028), tamper, ~5 min).
