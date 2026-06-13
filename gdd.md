# SPLICE LAB — Game Design Document

**One-liner:** A hybrid-creature mixer where you stitch a head, torso, and legs from a roster of cartoon humans and aliens into one body — exquisite-corpse meets sci-fi character creator.

## Origin prompt
> "Create a game where the user can mix and match photos of girls with photos of aliens — stitch together body parts from girls and aliens."

**Design reframe (recorded):** The core mechanic — combining body parts across two source sets — is the classic *exquisite corpse* / flip-book / Mr. Potato Head toy. Rather than dismembering and recombining real photos of real people (which slides into non-consensual-composite territory), v1 uses **original illustrated characters**: a set of cartoon humans and a set of cartoon aliens, all drawn into a shared frame so any parts line up. Same toy, clean and shippable, zero asset dependencies.

## Core loop
1. See a creature in the chamber (the specimen).
2. **Splice each part directly** — every part (head / torso / legs) has its own **🧍 human** and **👽 alien** button. Tap to set that specific part to a random human or alien. Build deliberately: human head + alien body, etc.
3. Or hit **⚡ SPLICE ALL** to roll a full random mixed hybrid (the original one-button splice).
4. **★ CAPTURE** finalizes the current creature — camera-flash + toast confirm it, and it's saved into **the lab** (the jar shelf; persisted in `localStorage`, survives reload). Tap a jar to reload it; hover a jar for an × to delete.
5. **Naming is a capture-only step, shown below the specimen.** Capturing opens a **🎰 ROLL NAME** jackpot directly under the creature (decoupled from the splice controls). Each click rolls a fresh weird **human × alien** name (e.g. *Nova-5 of Xul*, *Greta'zix Quorr*, *Vexjuni*) onto that specimen live; **✓ keep** closes it. Names never repeat on consecutive rolls.

Per-band ‹ › arrows still cycle a part through the whole pool for fine control.

### Name generator
Combines a human-girl root (Mara, Lyra, Esme, Wren…) with alien prefixes/suffixes/words (Zix-, Vex-, -'thrax, Vorr, Oggo…) across 8 patterns — apostrophes, hyphen-numbers, "of"-titles — for a slot-machine of hybrid names.

## The "fun"
- Instant, tactile recombination — every swap re-rolls a silly generated **name** (blended from the three source creatures) and a **DNA readout** (% human · % alien).
- Discovery: 6 characters × 3 bands = **216 possible hybrids**, each with its own name.
- Juice: scan-line chamber, splice flash, glow, button depress, haptic buzz on mobile.

## Roster (v1)
| # | Name | Species | Signature |
|---|------|---------|-----------|
| 0 | Mara | human | pink bob, striped tee, jeans |
| 1 | Jin | human | green beanie, orange hoodie, red sneakers |
| 2 | Vee | human | afro + hoops, purple top, gold-buckle boots |
| 3 | Zork | alien | green, antennae, big black eyes, tentacle legs |
| 4 | Blorp | alien | purple cyclops blob, gelatin body, suction feet |
| 5 | Xan | alien | blue crystalline head, armored torso, insectoid legs |

All parts share a neck seam (y≈120) and waist seam (y≈240) in a 200×360 frame so any combination connects.

## Scope
- **v1 (built):** single-file HTML/CSS/SVG/JS, no build step, no assets, mobile-first, keyboard support.
- **Later:** more characters; per-part color tint; "scramble each part separately" lock toggles; export/share a PNG of your specimen; optional **user photo upload** as an extra band source (slice your own uploaded photo into head/torso/legs) — consensual, user-provided, the clean way to honor the original "photos" idea.

## Stack
Plain HTML + inline SVG. Lightest stack that delivers it — no framework, no engine, no network.

## Controls
- Mouse/touch: each part has its own 🧍 human / 👽 alien splice button; SPLICE ALL randomizes everything; CAPTURE saves and opens the name jackpot below the specimen; ‹ › per band for fine cycling; tap a jar to reload, × to delete.
- Keyboard: `1`/`2`/`3` target a part, `←`/`→` cycle it, `H`/`A` human/alien-splice the targeted part, `space` = splice all, `C` = capture, `R` = roll name.
