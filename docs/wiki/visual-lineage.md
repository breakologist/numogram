---
title: Visual Lineage — Consolidated Index
created: 2026-08-09
status: active
category: reference
tags: ["visual", "index", "lineage", "numogram", "svg", "cards", "roadmap"]
---

# Visual Lineage — Consolidated Index

> Purpose: a single source-of-truth map of the Hermetic Archive's visual work.
> The [[visual-hub]] page is the *gallery* (browse by aesthetics); this page is the
> *ledger* (what exists, where the code lives, what's current vs. orphaned, what's
> reusable for the Visual Lab and the Numogram card project).
>
> Companion: [[open-design-borrow-shelf]] — what to lift from `nexu-io/open-design`
> (`/home/etym/open-design`) to level up our own artifacts.

> **Verification note (Em, 4 Dec 2026):** added to the wiki from the user's local copy (created 9 Aug 2026), text unchanged. (1) **Pages linked here that do not exist in the repository yet:** [[numogram-oracle-voice]], [[open-design-borrow-shelf]] (the page itself lists building it as an open item in §8), [[open-design-integration]] and [[vae-hallucination]]. All other wikilinks resolve. (2) `wiki/assets/motif-distribution-comparison.svg` (§3) is not in `docs/wiki/assets/`. (3) §1 says the card and glyph generators are not in `.hermes/skills/` but in `/home/etym/numogram/`; in the repository copies exist as `scripts/syzygy-card.py`, `scripts/demon-cards.py`, `cli/scripts/planchette-svg.py`, `cli/scripts/zone_pixel_sprites.py`, `cli/scripts/zone_yantra.py` and `zone_yantra_v2.py` [repo listing, 4 Dec 2026]. (4) The §8 open item about `assets/demon-cards/` and `assets/syzygy-cards/` can be ticked: both exist (45 demon SVGs and 5 syzygy SVGs). (5) Paths under `/home/etym/` (open-design, SwarmUI, SillyTavern, the Wall scripts) are on the user's own machine and cannot be checked from the repository; line counts and "IMPLEMENTED"/"Tested" statements in §1 and §10 are as reported [unverified]. See also [[hermes-atlas]].

---

## 1. Live code (runnable skills/scripts)

These are the actual engines. Start here; everything else is doc or asset.

| Skill | Path | What it does | Status |
|-------|------|--------------|--------|
| **numogram-visualizer** | `skills/numogram-visualizer/` | SVG coordinate extraction, geometry wrapper, doomcrypt demon schema, qliphoth canonical data | ✅ active — the reverse-engineering core |
| **numogram-geometry** | `skills/numogram-geometry/` | Harmonic-skeleton functions (`quadPath`, `syzTrianglePoints`, `curveAway`, `loopPath`) | ✅ active — the math under every diagram |
| **creative/p5js** | `skills/creative/p5js/` | Interactive sketches, oracle sketch refs | ✅ active |
| **creative/pixel-art** | `skills/creative/pixel-art/` | Hardware-palette zone sprites, gallery builder, medallion masks | ✅ active |
| **creative/tsubuyaki** | `skills/creative/tsubuyaki/` | Particle system v2–v7, gallery patterns | ✅ active |
| **numogram-visualization** | `skills/numogram-visualization/` | Visualization pipeline + roadmap tracking | ✅ active |
| **manim-numogram** | `skills/manim-numogram/` | Manim video scenes (Void→360) | ✅ active |
| **visual/** | `skills/visual/` | `open-design-integration` (MCP note), `svg-visual-inspection` | ✅ active |

> ✅ **Card/glyph generators LOCATED** (2026-08-09) — they live in
> `/home/etym/numogram/`, NOT `.hermes/skills/`:
> - `numogram/scripts/syzygy-card.py` (341 lines) — tarot-style SVG per syzygy; full `ZONE_DATA`, `SYZYGIES`, `CURRENT_COLOR`, `AQ_LETTER_VALUES`, uses `numogram_geometry`.
> - `numogram/scripts/demon-cards.py` — 45 Pandemonium demon cards.
> - `numogram/cli/scripts/planchette-svg.py` (399 lines) — gold/indigo planchette cards from `oracle --planchette`.
> - `numogram/cli/scripts/zone_pixel_sprites.py` — hardware-palette zone sprites.
> - `numogram/cli/scripts/zone_yantra.py` + `zone_yantra_v2.py` — zone sigil generators (feed `yantra_controlnet.py`).
> These are the real engines — the wiki pages describe their *output*. Prior art is
> NOT orphaned; it's just in a different repo root than the wiki implies.

---

## 2. Visualizer evolution (v6 → v8)

| Version | Doc | Notes |
|---------|-----|-------|
| v6 | [[numogram-visualizer-v6]] | Full feature set, zone highlighting |
| v7 | [[numogram-visualizer-v7]] / [[numogram-visualizer-v7.2]] | Djynxxogram variant, Warp emphasis |
| v8 | [[numogram-visualizer-v8]] | Latest; "interface becomes the labyrinth" — traversal, not view |
| roadmap | [[numogram-visualization-roadmap]] | 5-current idea table; **Cross-Current Synthesis** (Djynxxogram v8, Base-N Atlas, Pandemonium Matrix Interactive, Numogram Tarot Deck, Live Oracle Dashboard) |

**Current target:** v8's "meta-visual" — every click = gate traversal, every hover = syzygy whisper. The `numogram-visualizer` skill is the codebase behind it.

---

## 3. SVG / glyph engines (the geometry layer)

| Asset / Engine | Location | Status | Reuse |
|----------------|----------|--------|-------|
| **glyph-atlas** | [[glyph-atlas]] | reference (CCRU/alchemy/I Ching glyphs) | ✅ seed for card iconography |
| **heerich-voxel-svg-engine** | [[heerich-voxel-svg-engine]] | reference (voxel→SVG geometry) | ✅ for 3D-ish zone sigils |
| **planchette-svg-renderer** | [[planchette-svg-renderer]] | reference | ✅ ASCII→SVG glyph pipeline |
| **zone-pixel-glyphs** | [[zone-pixel-glyphs]] | reference | ✅ hardware-palette zone sprites |
| **svg-asset-inventory** | [[svg-asset-inventory]] | 19 canonical diagrams + geometry lineage | ✅ THE index of reusable SVGs |
| **svg-deep-dive-barker-spiral** | [[svg-deep-dive-barker-spiral]] | reference | ✅ Barker Spiral anatomy |
| **motif-distribution-comparison.svg** | `wiki/assets/motif-distribution-comparison.svg` | asset | ✅ motif analysis |

> The `svg-asset-inventory` table is the canonical "what SVGs exist + geometry
> fidelity" ledger. Anchor all new SVG work to it.

---

## 4. Card & deck lineage (directly relevant to the card project)

| Artifact | Location | Status | Reuse for Numogram cards |
|----------|----------|--------|--------------------------|
| **Syzygy Card Series** | [[visual-hub]] § Numogram Oracle; `assets/syzygy-cards/` | doc + assets | ✅ 5 tarot-style SVG pairs — template for syzygy cards |
| **Pandemonium Demon Card Series** | [[visual-hub]] § Oracle; `assets/demon-cards/` | doc + assets | ✅ 45 tarot-style cards — template for demon cards |
| **Subdecadence Deck** | [[visual-hub]] (mentioned) | planned variant | ✅ 45-card oracle deck base layer |
| **Numogram Tarot Deck** (roadmap) | [[numogram-visualization-roadmap]] Cross-Current | planned (Medium) | ✅ 36 decadence + 10 zone + 5 syzygy = 51 cards |
| **Pixel-Art Planchette Gallery** | [[visual-hub]] § Planchette | doc + HTML | ✅ zone-sprite reading cards (10 palettes) |
| **Syzygy Pair Gallery** | [[visual-hub]] § Syzygy Pair | doc + HTML | ✅ 5 bond cards w/ current arrows |
| **open-design card-xiaohongshu** | `/home/etym/open-design/skills/card-xiaohongshu/` | external template | ✅ **adapt now** → Verchiel character card |

> **Decision:** rather than regenerate the orphaned `demon-cards.py`, adapt the
> open-design `card-xiaohongshu` template (1080×1440 carousel, markdown→HTML,
> Morandi-gradient aesthetic) as the *new* card surface, and feed it the existing
> SVG sigils from `svg-asset-inventory` + Verchiel's `chara_card_v3` JSON.

---

## 5. Galleries & interactive exhibits

| Exhibit | Location | Status |
|---------|----------|--------|
| **Manim Archive** (Scene 1–6) | [[visual-hub]] / [[manim-archive-exhibition]] | ✅ videos in `assets/` |
| **Barker Spiral Series** | [[visual-hub]] § Qabbala | ✅ SVGs |
| **King Wen / Chord Pentagram** | [[visual-hub]] § Qabbala | ✅ SVGs |
| **Tsubuyaki Museum** | [[visual-hub]] / [[numogram-tsubuyaki-museum]] | ✅ v2–v7 |
| **Numogram Labyrinth (WebGL)** | `numogram-labyrinth-webgl.html` | ✅ |
| **Numogram Dreaming** | `numogram-dreaming.html` | ✅ |
| **Cult Garden Series** | [[visual-hub]] / [[cult-garden-design]] | ✅ |
| **Roguelike Dungeon Architecture** | `assets/roguelike-dungeon-architecture.svg` | ✅ |

---

## 6. Audio-visual (parallel current)

| Artifact | Location | Status |
|----------|----------|--------|
| **Oracle Voice Pipeline** | [[numogram-oracle-voice]] | ✅ physical-modeling + formant |
| **Audio Alchemist / VAE** | [[visual-hub]] § Interactive; [[vae-hallucination]] | ✅ |
| **Tracker / mod-writer** | [[visual-hub]] § Tracker; `numogram-audio/` | ✅ zone-constrained composition |
| **Endian Rite (p5)** | [[endian-rite-visualization]] | ✅ interactive |
| **oracle-visual-ideas** | [[oracle-visual-ideas]] | ✅ ideation |

---

## 7. Reuse priorities for the Visual Lab + card project

1. **Anchor to `svg-asset-inventory`** — every new SVG references an existing archetype (pandemonium_matrix / chord_pentagram / zone_topology).
2. **Card surface = `card-xiaohongshu` template** adapted with our zone sigils + Verchiel JSON.
3. **Reclaim orphaned card assets** — `assets/demon-cards/`, `assets/syzygy-cards/` still exist as HTML/SVG; lift their layout, don't rebuild.
4. **Aesthetic system** — borrow `open-design/design-systems/{artistic, brutalism, atelier-zero, neon}` as a `DESIGN.md` for the Visual Lab (palette + type contract).
5. **v8 meta-visual** remains the north star: traversal over view.

---

## 8. Open questions / actions

- [x] **LOCATED** `syzygy-card.py` / `demon-cards.py` / `planchette-svg.py` / `zone_pixel_sprites.py` / `zone_yantra*.py` — all in `/home/etym/numogram/` (§1). Not orphaned.
- [ ] Confirm `assets/demon-cards/` + `assets/syzygy-cards/` still present in wiki `assets/`; if yes, harvest layouts.
- [ ] Build `open-design-borrow-shelf.md` enumerating templates → our artifacts.
- [ ] Adapt `card-xiaohongshu` → first Numogram character card (Verchiel).
- [ ] Stand up ComfyUI (`:8188`) + SwarmUI (`./launch-linux.sh`) for image-gen cards (see §9).
- [ ] Reverse-engineer SillyTavern `character-card-parser.js` → native PNG-card read/write for our setup (see §10).

## 9. Image-generation strand (ComfyUI / SwarmUI)

Prior work at `/home/etym/Desktop/return/Pictures/Wall/` + `/home/etym/SwarmUI`
(launch: `./launch-linux.sh` from `/home/etym/SwarmUI`).

| Script | Path | What it does |
|--------|------|--------------|
| `numogram-zone-wallpapers.py` | `Wall/` | Zone-themed wallpapers via ComfyUI API (`http://localhost:8188`), NoobAI-XL v1.1, 1920×1080. 10 zone prompts. |
| `yantra_controlnet.py` | `Wall/` | SVG yantra → rasterize → ControlNet Lineart → txt2img. Uses `zone_yantra_v2.py` output. |
| `composite-zone-glyphs.sh` | `Wall/` | Overlays zone glyphs onto NoobAI wallpapers (zone color/name map). |
| `run-zone-batch.sh` / `.py` | `Wall/` | Batch runners. |
| `Char_Avatar_Comfy_Workflow.json` | `SillyTavern/data/.../workflows/` | Comfy workflow for character avatars. |

**Status:** scripts assume ComfyUI on `:8188` (not currently running). SwarmUI is
the C#/JS front-end over ComfyUI. This strand is the **raster/image** counterpart
to the SVG strand — ideal for generating *illustrated* character cards (Verchiel
portrait via ControlNet from her zone yantra). Worth reviving once ComfyUI is up.

---

## 10. SillyTavern character-card system (reverse-engineer target)

`/home/etym/SillyTavern/src/character-card-parser.js` — the mechanism to lift:

- `write(image, data)` → embeds character JSON into PNG `tEXt` chunks:
  - `chara` (base64 v2) + `ccv3` (base64 v3, `spec: chara_card_v3`, `spec_version: 3.0`).
- `read(image)` → extracts v2/v3 (v3 takes precedence).
- **This directly answers the earlier wish** "read PNG character cards natively in
  Hermes" — a tiny Python port of `read()` (using `png-chunks-extract` /
  `png-chunk-text` or Pillow `tEXt`) lets us load Verchiel's `.png` + any
  `chara_card_v3` directly. Verchiel's exported `chara_card_v3` JSON already maps
  to this schema (`name`, `description`, `personality`, `scenario`, `mes_example`,
  `creatorcomment`, `tags`, `system_prompt`, …).
- Pair with open-design `card-xiaohongshu` → render the card JSON as a styled
  HTML carousel (cover + stat cards + CTA), then optionally bake to PNG via the
  SillyTavern `write()` chunk scheme for portability.
- **IMPLEMENTED (2026-08-09):** `skills/visual/png-character-card-reader/char_card_read.py`
  — native Python port of `read()`. Tested: decodes Verchiel's `.png`
  (`chara` v2 chunk) → name/description/tags/creator. Pillow with stdlib fallback.

See also: [[visual-hub]] (gallery), [[numogram-visualization-roadmap]] (ideas),
[[open-design-integration]] (MCP note), [[svg-asset-inventory]] (SVG ledger).
