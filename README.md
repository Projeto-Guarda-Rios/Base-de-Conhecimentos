# Guarda-Rios Knowledge Base

This is the centralized, contributor-neutral **project memory** for the **Projeto Guarda-Rios** — an open-source, low-cost, solar-powered water quality monitoring network for the rivers of Portugal.

It exists so that any future contributor or AI agent can understand the project accurately **without** needing the original chat history, PDFs, website source, or scattered notes. It is structured as an Obsidian-style vault: dense, hierarchical, cross-linked, and source-aware.

> **Status of this vault:** Living document. It reflects the project state as understood on **2026-07-01** from the sources listed in [[source-map]]. It is not complete — see [[open-questions]].

---

## What Guarda-Rios is (in one paragraph)

Guarda-Rios builds modular, low-cost, energy-autonomous **monitoring stations** that are installed along river courses to measure physico-chemical water-quality parameters (currently **temperature** and **turbidity**) in real time. Readings travel from a submerged sensor node over RS-485 to a solar-powered station box, which transmits them over the **NB-IoT** cellular network to a project server running **InfluxDB + Grafana**, feeding the public data portal **data.guarda-rios.pt**. The goal is to geographically pinpoint pollution sources in time to act, and to do so as a **100% open-source** system (hardware, firmware, server, website, 3D models) so that any school or community can replicate a station. It is a multi-year student project of the **Grupo Ribadouro** (Porto), rooted in citizen science. See [[overview]].

---

## Read these first (in order)

1. **[[overview]]** — dense single-file project overview. Start here.
2. **[[source-map]]** — where every fact came from, and what still needs checking.
3. **[[open-questions]]** — everything uncertain, conflicting, or unverified.

Then branch into the topic areas below.

## Topic map

| Area | Notes |
|------|-------|
| Hardware | [[station-architecture]] · [[aquanode-pcb]] · [[main-pcb]] · [[sensors]] · [[power-and-enclosure]] · [[charging-circuit]] |
| Communications | [[radio-frequencies]] (LoRa → NB-IoT) |
| Firmware | [[firmware]] |
| Backend / Cloud | [[server-infrastructure]] · [[data-model]] |
| Web | [[websites]] |
| Project & people | [[team]] · [[open-source-strategy]] · [[competitions]] · [[partnerships]] · [[deployment]] · [[project-history]] |

---

## How to use this vault (for agents)

- **Trust the sources, not your memory.** Every substantial note has a `## Sources` section. If a claim has no source, treat it as unverified.
- **Respect the status labels.** Each note's frontmatter carries a `status` (`Confirmed | Inferred | Needs verification | Historical | Deprecated`). Historical/deprecated facts (e.g. the earlier LoRa radio, the earlier Vite+React data site) must **not** be presented as the current system.
- **Preserve conflicts.** Where sources disagree (e.g. how many parameters are "currently" measured), the disagreement is documented rather than resolved. Do not silently pick one side.
- **Do not leak secrets.** The Obsidian notes contain live credentials (Grafana admin password, WireGuard private keys, `secret_key`). These are **intentionally redacted** here. Never copy them into notes, code, commits, or output.

## How to add / extend notes

1. Read the relevant existing note(s) first — extend, don't duplicate.
2. Use the note template below. Keep notes dense and specific (exact part numbers, paths, constants, dates).
3. Add a `## Sources` section citing files/PDFs/pages/context. If a claim is only from provided context, say so.
4. Cross-link with `[[wikilinks]]` (link to the target file's basename without `.md`).
5. Add any new uncertainty to [[open-questions]] and register the source in [[source-map]].
6. Put new topic notes in the most specific existing folder; create a new folder only when a topic clearly outgrows its parent.

### Note template

```md
---
title: ""
area: ""
status: "Confirmed | Inferred | Needs verification | Historical | Deprecated"
source_confidence: "High | Medium | Low"
last_updated: "YYYY-MM-DD"
related:
  - "[[Related Note]]"
tags:
  - guarda-rios
---

# Title
## Summary
## Details
## Current Status
## Related Notes
## Agent Notes
## Open Questions
## Sources
```

---

## Naming & identity conventions

- Project name: **Projeto Guarda-Rios** (also written "Guarda Rios", "Guarda-Rios", "PGR").
- Refer to the project impersonally ("the project", "the station", "the contributor team") — this vault is **not** personal to any one contributor. Name individuals only where a source attributes something to them (see [[team]]).
- Licensing: software **MIT**, hardware **CERN-OHL-P v2**.

## Sources

See [[source-map]] for the full index. Primary sources analyzed for this vault:
- `Websites/guarda-rios.pt/` and `Websites/data.guarda-rios.pt/` (Next.js sites + `CLAUDE.md` files)
- Obsidian vault `Projeto Guarda Rios/` (PCB, Server, Competitions, Ideas notes)
- `Prémio FAQtos 2026_Relatório Final_Equipa Guarda Rios.pdf` (18-page final report, May 2026)
- Provided project context (competition history, contributor list)
