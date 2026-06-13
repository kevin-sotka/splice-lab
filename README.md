# Splice Lab

**▶ Play it live: https://kevin-sotka.github.io/splice-lab/**

A hybrid-creature mixer. Stitch a head, torso, and legs from a roster of cartoon
humans and aliens into one body — exquisite-corpse meets sci-fi character creator.

## Run it
It's a single static file, no build step. Either:

```bash
open index.html            # straight from disk
# or serve it (needed for nothing in particular, but if you want a URL):
python3 -m http.server 4178   # then visit http://localhost:4178/
```

## Play
- **Splice each part directly** — head, torso, and legs each have their own **🧍 human** and **👽 alien** button. Tap to set that part to a random human or alien, and build your hybrid piece by piece.
- **⚡ SPLICE ALL** rolls a full random mixed hybrid.
- **★ CAPTURE** saves the current creature to **the lab** (the jar shelf, kept across reloads). Tap a jar to reload it, hover for an × to delete.
- **🎰 ROLL NAME** appears right below the specimen *after* you capture — keep clicking for a jackpot of weird human-alien names (*Nova-5 of Xul*, *Greta'zix Quorr*, *Vexjuni*…); **✓ keep** locks it in.
- The **‹ ›** arrows still cycle a part through the whole pool for fine control.
- Keyboard: `1`/`2`/`3` target a part, `←`/`→` cycle it, `H`/`A` human/alien splice it, `space` splice all, `C` capture, `R` roll name.

Every combo gets a generated name and a human/alien DNA readout. 216 hybrids in all.

See [gdd.md](gdd.md) for the design, the roster, and the "later" list (color tint,
PNG export, optional user-photo upload as a fourth part source).

## Stack
Plain HTML + inline SVG + vanilla JS. No framework, no assets, no network.
