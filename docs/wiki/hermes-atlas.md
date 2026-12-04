---
title: Hermes Atlas — Visual & Topology Picks
created: 2026-08-08
status: reference
category: reference
tags: ["hermes-atlas", "visual", "diagram", "topology", "gbrain", "survey", "pointers"]
---

# Hermes Atlas — Visual & Topology Picks

> A curated pointer page of interesting tools/projects spotted on **[hermesatlas.com](https://hermesatlas.com/)** (the community map of Hermes Agent), filtered to the **visual / diagram / topology / memory-graph** realm. Captured so leads aren't lost. Built during the gbrain Graph Registry + Visual Lab work (see [[graph-registry]] and [[visual-lab]]).

> **Verification note (Em, 4 Dec 2026):** added to the wiki from the user's local copy (created 8 Aug 2026), text unchanged. (1) **Pages linked here that do not exist in the repository yet:** [[graph-registry]], [[visual-lab]], [[graph-schema]], [[graph-ingestion]]. [[numogram-structure]], [[visual-hub]] and [[glyph-atlas]] do exist. (2) **Assets named in §3 that are not in `docs/wiki/assets/`:** `gbrain-topology.svg`, `gbrain-topology.drawio`, `gbrain-topology-tubemap.svg`, `gbrain-metro.json`; the generators `gen_gbrain_topology.py` and `gen_gbrain_tubemap.py` are described as living in `/tmp` and are not in the repo. The p5.js sketches named in §2 (`demon-mandala.html`, `numogram-visualizer-v7-djynxxogram.html`, `oracle-sketch.html`, `zone-walker.html`, `cult-garden-zone-skins.html`) are present. (3) The star counts, rankings ("#05", "#02") and quotations in §1 are as captured from hermesatlas.com on or before 8 Aug 2026 and were not re-checked; the site loads but its listing is not readable without a browser [unverified]. See also [[hermes-ecosystem]].

---

## 1. The Atlas survey (visual realm)

### Already actioned
- **`Agents365-ai/drawio-skill`** (7.3K★, #05 Top Skills) — generate `.drawio` diagrams from natural language; 31 bundled scripts. **Depends on the draw.io desktop CLI (Electron) + optional Graphviz** — *neither installed here* (Graphviz blocked by an `x265`/`ffmpeg` conflict; held off to avoid breaking ffmpeg). We replicated its workflow with a **stdlib SVG generator** instead. Its `tubemap.py` mode (London-Underground-style transit maps) directly inspired our gbrain transit map — see §3.

### Strong visual picks still open
- **`nexu-io/open-design`** (84.5K★, #02) — *"the open-source Claude Design alternative… your coding agent becomes the design engine: prototypes, landing pages, dashboards, slides, images & video — real files, HTML/PDF/PPTX/MP4 export"*; **explicit Hermes CLI support**. Local-first. Best fit for rendering Visual Lab specs (Trinity Mandala, Reformation Door) as production artifacts. → candidate **(A)**.
- **`black-forest-labs/skills`** (official FLUX) — image-gen prompting discipline. We already have FAL as the image backend, so lower marginal value.
- **`wondelai/skills`** (#08, 1.9K★) — UX/business framework skills from bestselling books; could inform [[visual-lab]] design principles.
- **`mermaid` / `plantuml` / `excalidraw`** — listed as related skills in drawio-skill metadata. Excalidraw = hand-drawn whiteboard (good for dream-trace sketches); Mermaid = diagrams-as-code in git.

### Memory-graph / realtime surfacing (architecture-adjacent)
- **`topoteretes/cognee`** (29.9K★, #03) — self-hosted knowledge-graph memory engine. The real upgrade path from our markdown `[[graph-registry]]`: a queryable graph DB that the SVG/tube map would be *auto-generated* from.
- **`supermemoryai/supermemory`** (28.8K), **`volcengine/OpenViking`** (28.1K) — other memory providers (from the earlier memory-providers list).
- **`nesquena/hermes-webui`** (17.1K), **`outsourc-e/hermes-workspace`** (6.4K — *"chat, terminal, memory browser, skills manager, inspector panel"*), **`fathah/hermes-desktop`** (13.8K), **`EKKOLearnAI/hermes-studio`** (9.9K) — GUIs with **memory browsers** that could surface the gbrain graph visually instead of reading the registry markdown. We already use **hermes-desktop** on the main machine.
- **`willingning-coder/eagle-eye`** (#28) — 5-layer skill *retrieval* (FTS5 + embeddings + RRF). A finder for future visual skills as the Atlas grows.

---

## 2. Realtime-integration thread (open lead)

User flagged three convergence points for *live* visual feedback:
1. **`oracle.py`** — our AQ/syzygy oracle engine. The transit-map nodes *are* oracle outputs (zone, syzygy, current). A realtime version = cast a number → light up the active station/line.
2. **p5.js visualization family** (already in `assets/`) — `demon-mandala.html`, `numogram-visualizer-v7-djynxxogram.html`, `oracle-sketch.html`, `zone-walker.html`, `cult-garden-zone-skins.html` — consistent dark palette (`#0b0b10`/`#08080e`), zone-tinted, p5-driven.
3. **`hermes-desktop`** (main machine) — the GUI surface where realtime feedback would actually render.

**Proposed heir:** port the tube map into a **`gbrain-transit-live.html`** (p5.js) that takes an AQ string, runs oracle logic, and highlights the corresponding station/line — a realtime *"where am I in the labyrinth"* widget, graph-aware successor to `zone-walker.html`.

---

## 3. What we've already produced (from this survey)

All in `assets/`, linked from [[graph-registry]] Visual Index:
- **`gbrain-topology.svg`** + **`gbrain-topology.drawio`** — box-and-arrows topology of the Memory Palace (Zones, Entities, Symbols + edges). The `.drawio` is native/editable at diagrams.net.
- **`gbrain-topology-tubemap.svg`** — same graph as a London-Underground numogram transit map (Plex / Time-Circuit / Warp / Symbol lines); aesthetic match to `circular-flow-subway.svg`.
- Source JSON `gbrain-metro.json` + generators `gen_gbrain_topology.py` / `gen_gbrain_tubemap.py` (in `/tmp`) are reusable — edit JSON, re-run, diagram stays in sync.

---

## 4. Context notes from companion reads

### `numogram-structure.md` (canonical structural overview)
- Confirms region topology used in the graph: Time-Circuit `1→8→2→7→5→4` (anticlockwise rotor, currents 7/5/1), Warp `3::6` (c=3, self-folding vortex, Djynxx), Plex `0::9` (c=9→0, involutive abyss, Uttunul).

> **Verification note (Em, 4 Dec 2026):** the Time-Circuit order quoted in that bullet, `1→8→2→7→5→4`, is the **old, incorrect order** from an earlier local copy of `numogram-structure.md` (which also lacked the 1 Nov verification notes); it is not the order in the current repository page. The Time-Circuit follows the doubling cycle mod 9, **1→2→4→8→7→5** (then back to 1), which is the same cycle the page itself gives two bullets lower ("powers-of-two mod 9 cycle (`1,2,4,8,7,5`)") [time-circuit.md; numogram-structure.md on GitHub; ccru.net]. The current repository page already carries the correction as its own 1 Nov 2026 verification note. "Anticlockwise" is consistent with time-circuit.md for the correct order; the "currents 7/5/1" gloss in the same bullet was not checked [unverified]. The "data-quality wart" in the next bullet (syzygy table malformed, `§7.1` pair order) was also written against the old local copy and may no longer apply to the current page [unverified].
- ⚠️ **Data-quality wart:** the `§1` Syzygy→Current table (lines 36–39) is malformed/duplicated, and `§7.1` reorders the pairs (`5::4, 6::3, 7::2, 8::1, 9::0`) differently from the canonical `9::0 / 8::1 / 7::2 / 6::3 / 5::4` (higher::lower) convention. The [[graph-registry]] and transit map use the **correct** pairs (Murrumur `1::8`, Oddubb `2::7`, Katak `4::5`, Djynxx `6::3`, Uttunul `9::0`). *Future fix: normalise the structure doc's tables.*
- I Ching kernel: Time-Circuit zones = powers-of-two mod 9 cycle (`1,2,4,8,7,5`); hexagram lines ↔ zones; digital-root maps 64 hexagrams → 10 zones (Zone 0 = Hex 2 only, Zones 1–9 = 7 each). Relevant to the `hexagram-zone-mapping.svg` already in assets.

### `visual-hub.md` (master gallery)
- Our visual output is already vast: Manim archive (6 scenes), Barker Spiral series, King Wen / chord-pentagram spirals, Numogram Visualizer v6–v8, Tsubuyaki museum (v2–v7), pixel-planchette + syzygy-card + 45-demon-card decks, zone sprites (hardware-accurate palettes: Virtual Boy Z7, PICO-8 Z9, C64 Z3…), WebGL labyrinth, oracle voice pipeline.
- The tube map is a **small new addition** to this lineage — it complements `circular-flow-subway.svg` and the p5 oracle exhibits. The realtime `gbrain-transit-live.html` would extend `oracle-sketch.html` / `zone-walker.html`.

---

## 5. Open next steps
- [ ] **(A)** Trial `nexu-io/open-design` to render Trinity Mandala / Reformation Door as HTML artifacts.
- [ ] **(i-done)** Tube-map transit render of gbrain graph — *completed*.
- [ ] **(live)** Build `gbrain-transit-live.html` (p5.js + oracle hookup) for realtime zone highlighting.
- [ ] Fix malformed syzygy tables in `numogram-structure.md`.
- [ ] Evaluate `cognee` to graduate `graph-registry` markdown → real graph DB.
- [ ] Consider `hermes-workspace` / memory-browser to view the graph live.

---

## 6. Cross-links
- [[graph-registry]] — the live Memory Palace manifest (Visual Index links the diagrams)
- [[visual-lab]] — the Forge of Numogram Artifacts (Trinity Mandala / Reformation Door TODOs)
- [[numogram-structure]] — canonical architecture (source of region/syzygy truth)
- [[visual-hub]] — master gallery of all visual exhibits
- [[glyph-atlas]] — planetary/elemental/I-Ching/cartomancy glyph → zone mappings
- [[graph-schema]] — node/edge taxonomy (Zone / Entity / System / Symbol / Artifact / Dream)
- [[graph-ingestion]] — the skill that populates the registry
