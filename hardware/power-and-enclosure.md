---
title: "Power & Enclosure"
area: "Hardware"
status: "Confirmed"
source_confidence: "High"
last_updated: "2026-07-01"
related:
  - "[[main-pcb]]"
  - "[[charging-circuit]]"
  - "[[station-architecture]]"
tags:
  - guarda-rios
---

# Power & Enclosure

## Summary

The station is **energy-autonomous**: a USB-C solar panel charges two 18650 Li-ion cells and powers the electronics, managed by the [[main-pcb]]'s BMS/charger. The electronics live in a 3D-printed **ASA** weatherproof enclosure (station box) with a separate submerged sensor compartment. Deep-sleep on both MCUs and the NB-IoT modem keeps average draw well under the solar budget, giving "several days" of autonomy even without sun.

## Details

### Power chain
- **Solar panel:** USB-C solar panel mounted on the outside of the box for maximum sun exposure.
- **USB-C breakout board:** minimalist adapter exposing the panel's +/- lines as solder points, wired directly to the Main PCB's solar-input circuit. No logic/components — deliberately simple.
- **Battery:** **2× 18650 Li-ion**, **~6000 mAh total**.
- **Charger/BMS:** on the Main PCB. Charge-controller chip choice documented in [[charging-circuit]] (Microchip **MCP73871-1CC**, solar power-path controller). BMS protects against over/under-voltage and over-current.

### Measured energy budget
- Under **direct sunlight**: ~**500 mA @ 5 V** measured from the panel.
- **Average system draw**: **< 100 mA**.
- Headroom → several days of autonomy without solar exposure. Combined with the **<1% duty cycle** deep-sleep strategy, this makes true energy independence viable even in limited-sun locations.

### Enclosure
- **Station box** (electronics, out of water) + **sensor compartment / aquanode** (submerged).
- Designed in **Fusion 360**, printed on a **Bambu Lab P1S** in **ASA filament** — chosen for resistance to UV radiation, rain, and temperature extremes.
- Design evolved through multiple iterations improving waterproofing, cable routing, and maintainability.
- Solar panel enters through a **sealed cable gland** to preserve weatherproofing.
- **Sealing/waterproofing tests were in progress** as of the May 2026 report (testing sealing products to prevent water ingress).

### Related idea (not confirmed built)
- Obsidian "Sensor de Leak" idea: put a sensor inside the box to detect water intrusion / submersion. Status: **idea only**.

## Current Status

- **Confirmed** power design and enclosure approach; enclosure on "most recent version" per report figures.
- Waterproofing validation ongoing before field test station — see [[deployment]].

## Related Notes

- [[main-pcb]] · [[charging-circuit]] · [[station-architecture]] · [[deployment]]

## Agent Notes

- The <1% duty cycle is the linchpin of the whole power story — any firmware change that increases wake time directly threatens solar autonomy.
- ASA (not PLA/PETG) is the deliberate material choice for outdoor durability; preserve that when discussing enclosure work.

## Open Questions

- Exact solar panel wattage/model and 18650 cell model.
- Whether the leak sensor idea was ever implemented.

## Sources

- `Prémio FAQtos 2026...pdf` — "Alimentação e Caixa de Proteção", solar-input section, 500 mA/<100 mA figures, ASA/Fusion 360/Bambu Lab P1S, sealing tests.
- `guarda-rios.pt/.../app/estacao/page.tsx` + `app/ribalab/page.tsx` — ASA, Bambu Lab P1S, 2× 18650.
- Obsidian `Ideias/Sensor de Leak.md`.
