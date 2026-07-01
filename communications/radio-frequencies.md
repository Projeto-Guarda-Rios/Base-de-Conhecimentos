---
title: "Radio Frequencies (LoRa → NB-IoT)"
area: "Communications"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[main-pcb]]"
  - "[[station-architecture]]"
  - "[[server-infrastructure]]"
tags:
  - guarda-rios
---

# Radio Frequencies (LoRa → NB-IoT)

## Summary

Communication is split into two hops: **AquaNode ↔ station box** over a wired **RS-485** link (unchanged across the project's life), and **station box → central infrastructure** over **radio**. The radio hop evolved through two LPWAN technologies: **Phase 1 — LoRa point-to-point** (868 MHz ISM, own gateway) → **Phase 2 — NB-IoT cellular** (licensed band, no gateway). The migration was driven by the network expanding across geographically dispersed river basins, which made maintaining LoRa gateways in many remote sites unsustainable.

## Details

### The two hops
- **AquaNode ↔ station box:** asynchronous serial over **RS-485** on "alarm cable." Never changed. The ESP32 in the station box handles both acquisition and the cellular/radio uplink.
- **Station box → infrastructure:** the only true RF hop. Both technologies used belong to the **LPWAN** family (low power, wide area, low bandwidth) — a good fit for low-volume, low-cadence, latency-tolerant sensor data.

### Phase 1 — LoRa point-to-point (Historical)
- Modules: **Ebyte E220** on the **868 MHz ISM** band, integrated on the station-box PCB.
- Central gateway: **Raspberry Pi 4B**, point-to-point.
- LoRa = Chirp Spread Spectrum (CSS); high noise immunity, recovers signal even at negative SNR. Trades throughput (hundreds of bps to a few kbps) for range (several km line-of-sight at hundreds of mW).
- **Real-world result:** limited to **~400 m in dense urban areas** (report's "Resultados" section).
- Advantages: full independence from carriers, zero marginal cost per message, battery/solar-friendly.
- **Limitations that drove the switch:**
  1. **Duty-cycle restrictions** on the 868 MHz ISM band (regulatory) limit messages/hour.
  2. Requires installing + maintaining **your own gateway** (power, internet, weather exposure) in every coverage zone.

### Phase 2 — NB-IoT cellular (Current)
- Replaced the radio module on the station-box PCB with an **NB-IoT** solution. Report names modules **SIM7028G / SIM7080G** with **NOS Comunicações IoT SIM cards**. The website/report headline the packaged **M5Stack NB-IoT2 (SIM7028)** module. (See [[main-pcb]] open question on which exact module ships now.)
- NB-IoT: 3GPP-standardized (Release 13), part of LTE, run by the same mobile operators as 4G/5G. Designed from scratch for IoT: low throughput, severe power constraints, deep coverage.
- Occupies only **180 kHz** (one LTE resource block) vs 1.4–20 MHz for normal 4G carriers. Simplified modulation (**QPSK uplink, BPSK possible single-tone**) → cheaper, more power-efficient radios.
- Power-saving mechanisms: **PSM (Power Saving Mode)** and **eDRX (extended Discontinuous Reception)** — module stays in residual-consumption states, waking only in agreed windows.
- Architecture win: **no own gateway** — each station box talks directly to operator base stations; data routes over the public internet to the **InfluxDB** instance feeding **Grafana**. See [[server-infrastructure]].
- Costs of the switch: (a) dependence on operator **NB-IoT coverage** at the site (national coverage in Portugal is already significant and growing); (b) recurring **SIM card** cost (IoT plans are cheap, sized for this traffic).

### Comparative analysis (report's framing)
- **LoRa** remains technically sound and sometimes preferable: geographically concentrated deployments, no adequate cellular coverage, or a desire to eliminate any operator dependence.
- **NB-IoT** suits networks spread across multiple river basins, where own-gateway operation would be prohibitive and existing cellular reliability is an advantage.
- The **aquanode/station-box separation** was decisive: because the whole radio chain lives in one component (the ESP32 station-box PCB), swapping LoRa→NB-IoT was a natural hardware evolution with **zero change to the sensing subsystem**. This modularity was a design decision from the first PCB revision, validated across the **4 revisions**.

## Current Status

- **Current transport: NB-IoT.** LoRa point-to-point is **Historical** (earlier prototype). Do not describe LoRa/Raspberry-Pi-gateway as the current system.

## Related Notes

- [[main-pcb]] · [[station-architecture]] · [[server-infrastructure]] · [[project-history]]

## Agent Notes

- **Historical vs current:** LoRa (E220, 868 MHz, RPi 4B gateway) = past. NB-IoT (SIM70xx, NOS SIMs) = present. RS-485 AquaNode↔box hop = unchanged in both eras.
- There is a dedicated presentation script `Video Aprsentação/Concurso - RadioFrequências/Script.md` in the Obsidian vault (not fully transcribed here) — a good source if deeper RF narrative is needed.

## Open Questions

- Exact NB-IoT module in the current build (packaged M5Stack NB-IoT2 vs bare SIM7028G/SIM7080G).
- Whether any LoRa station remains in use as a fallback anywhere.

## Sources

- `Prémio FAQtos 2026...pdf` — "Radiofrequências no nosso projeto" (full LoRa→NB-IoT narrative, E220/868 MHz, RPi 4B, SIM7028G/SIM7080G, NOS, PSM/eDRX, 180 kHz, 4 revisions) and "Resultados" (~400 m LoRa urban range).
- `guarda-rios.pt/.../app/estacao/page.tsx` — NB-IoT rationale, M5Stack NB-IoT2 (SIM7028).
- Obsidian `Video Aprsentação/Concurso - RadioFrequências/Script.md` (presentation script).
