---
title: "Firmware"
area: "Firmware"
status: "Inferred"
source_confidence: "Medium"
last_updated: "2026-07-01"
related:
  - "[[aquanode-pcb]]"
  - "[[main-pcb]]"
  - "[[radio-frequencies]]"
tags:
  - guarda-rios
---

# Firmware

## Summary

Two firmware targets, one per board. **AquaNode (STM32L053R8):** bare-metal **C**, no OS, tight control over timing and power; polls sensors every 2 s and ships readings over RS-485. **Main PCB (ESP32-WROOM-32D):** manages the deep-sleep cycle (wake ~every 5 min), reads AquaNode data, drives the NB-IoT modem via UART/AT commands, transmits to the server, handles the tamper switch, and returns to deep sleep. Field firmware updates use a **custom low-cost Arduino-Nano-based programmer**.

## Details

### AquaNode firmware (STM32)
- **Bare-metal C**, no operating system — chosen for full control over timing and power on the ultra-low-power STM32L053R8.
- Polls **both sensors every 2 s**; bundles readings into a compact **error-checked** dataset via a custom protocol; transmits over **RS-485** (see [[aquanode-pcb]]).

### Main PCB firmware (ESP32)
- Orchestrates the whole station. **Deep-sleep duty cycle < 1%:** wake ~every 5 min → read latest AquaNode data over RS-485 → power up NB-IoT modem → transmit → sleep.
- NB-IoT modem controlled over **UART with standard AT commands**.
- Handles **tamper alert** from the limit switch (logs + transmits on lid-open).
- Deep-sleep optimization applied across **both MCUs and the NB-IoT modem** (PSM/eDRX on the modem — see [[radio-frequencies]]).

### Field programming tool
- A **custom firmware programmer built from an Arduino Nano** enables in-field firmware updates, avoiding expensive commercial debug probes. Listed as a differentiating innovation in the report.

## Current Status

- **Inferred / Medium confidence.** Behavior is well-described across sources, but the **actual firmware source was not analyzed** (expected in the GitHub org, not in the provided files). Timing constants (exact sleep durations, AT sequences, protocol framing) are described narratively, not read from code.
- Obsidian TODO lists "Reprogramar o ESP" ("reprogram the ESP") — indicates active firmware work around the report period.

## Related Notes

- [[aquanode-pcb]] · [[main-pcb]] · [[radio-frequencies]]

## Agent Notes

- To do real firmware work, pull the actual repos from `github.com/Projeto-Guarda-Rios` first — this note captures intent/behavior, not the code.
- Preserve the <1% duty cycle constraint: it is what makes solar operation work (see [[power-and-enclosure]]).

## Open Questions

- Repo layout / language split (STM32 C toolchain? ESP-IDF vs Arduino framework on the ESP32?).
- Exact deep-sleep timings, RS-485 protocol framing, and NB-IoT AT command flow.
- How the Arduino-Nano programmer is wired and used (SWD? UART bootloader?).

## Sources

- `Prémio FAQtos 2026...pdf` — bare-metal C on STM32, ESP32 deep-sleep cycle, AT commands over UART, tamper handling, Arduino-Nano programmer.
- `guarda-rios.pt/.../app/ribalab/page.tsx` — "Código bare-metal em C para o STM32 e firmware para o ESP32 — com um programador ... a partir de um Arduino Nano."
- Obsidian `To Do/To-Do.md` ("Reprogramar o ESP").
