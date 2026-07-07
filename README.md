# MOONWRACK

> *The Moon broke, and the sea forgot its master.*

A drowned-world souls-like that runs entirely in your browser — one HTML file, no build step, no downloaded assets. This is the playable implementation of the full game design in [docs/](docs/), built around one idea: **the Worldtide**, a real-time global tide cycle (~6 minutes) that floods and drains the entire open world. The tide is the clock, the key, and the threat.

Every surface is textured with procedurally generated maps (wood grain, cracked rock, bone, sailcloth, brushed metal, animated water normals) created at load time on canvas — real graphics with zero asset downloads. The story is delivered through **letterboxed cutscenes**: an opening cinematic, an intro scene for each of the four bosses, and ending epilogues.

## How to play

The only dependency is Three.js from a CDN, so you need an internet connection the first time.

**Option 1 — just open it:** double-click `index.html` (Chrome/Edge).

**Option 2 — local server (most reliable):**

```
python -m http.server 8000
```

then open http://localhost:8000

## Controls

| Input | Action |
|---|---|
| WASD / Mouse | Move / camera |
| Shift | Sprint |
| Space | Dodge roll (i-frames) — swim surge in deep water |
| LMB / RMB | Light / heavy attack |
| Tab | Swap weapon (find the Pilot's Trident — it keeps full speed in the shallows) |
| F | Pressure Spike (Glim) |
| V | Mourning Knell — AoE bell that damages and slows (Glim) |
| R / G | Ambergris flask (HP) / Glimwick flask (Glim) |
| Q | Lock on |
| E | Interact / talk / advance dialogue |

## The armory & the great foes

- **Generated weapons** — 8 classes (Tide-Sword, Trident, Greatblade, Reefdagger, Wrackscythe, Bellhammer, Tidespear, Moonstaff) × 8 materials × 12 epithets × 5 rarity tiers = **thousands of possible unique arms**, each with its own model, damage, scaling stat, speed, reach, wading behavior, and effect ("of the Ebb": +25% at low water; "of the Drowned": strikes fester; "of Thirsting": sips Glim from wounds...). Enemies drop them; chests guarantee them; press **I** for your inventory, **Tab** to swap.
- **Great foes** — named, generated field bosses roam every region ("Moon-Mad Colossus of the Sunken Choir") with six more sleeping in **tide-vault** dungeon pits beside their treasure chests. Each kill is a banner moment with a guaranteed high-tier drop, and they regenerate with new names every NG+ cycle.
- **The Vessel of the Ninth Tide** — a fifth major boss at the end of the Spindle causeway (crossable only near the ebb), who summons a storm at half health and drops a tier-5 greatblade.
- **Weather** — sea-mists, rain, and wrack-storms with lightning roll across the Shelf and change visibility.

## The world (the Sundered Shelf — ten regions)

- **The Strand of Vigil** — tidal flats, wreck fields, grave-bells. Start here. The drowned dead kneel dormant at low water and walk at the flood.
- **The Glasswick Steps** — terraced black tide-glass highlands in the north-east, studded with glossy shard spires.
- **The Sunken City of Lethe** — a drowned grid of block ruins in the south-east, walkable only near the ebb.
- **The Spindle Approach** — a pylon-lined tidal causeway running far east to the Vessel's arena; it drowns at the flood.
- **The Wrackwood** — a kelp cathedral that drowns at high tide. Some of the lantern-lights in the dark are not lights.
- **The Salt Reaches** — a sea the Clergy stilled. It never came back. Salt-wights stand among the statues; tell them apart at your own pace.
- **Leviathan's Fall** — a city in the ribs of a god-whale, reached through a canyon that floods at high water.
- **The Maw** — a crater in the deep Wrackwood, drained only near dead low water. The Lightless keep it. So does something else.
- **The Driftcourt** — a merchant ship off the long dock east. It rides the tide. Cartographer Vael sells flask upgrades and a chart that marks every unkindled light.

## Systems (per the GDD in docs/)

- **The Worldtide** — watch the tide-clock (top-left). Wading slows your roll and most weapons; deep water means swimming, and **Breath is both your stamina and your air**. Drowning is running out of stamina in the wrong place.
- **Last Lights** — five lighthouses to kindle. Rest, level six stats (Vigor / Breath / Sinew / Poise / Glimmer / Dread), fast-travel the Light-Line, and — once you hold a shard — **command the tide itself**.
- **Nacre** — souls-currency, dropped as a wrackline where you die. While the water holds it, it drifts shoreward.
- **Three Pilot bosses**, each owning a shard: **Varge of the King Tide** (he brings the flood at half health), the **Heart-Warden of Amphal** (fight inside a heartbeat — dodge the pulse rings), and the **Herald of the Undertow** (reachable only at dead low water; the dark closes in when wounded).
- **The Verdict** — gather all three shards and return to the Vigil Light to choose an ending: the Mended Moon, the Still Sea, the Ninth Tide… and a fourth, if your Dread runs deep enough and you've paid the Anglerwife's price. Each ending visibly rewrites the sky and the sea.
- **NPCs** — Ysole the Last Tidepriestess (your guide), Cartographer Vael (merchant), and the Anglerwife (a merchant of worse things, by the Maw).
- **Wrack-letters** — found environmental stories, plus procedural audio throughout: bells, tide-keyed drone, and a muffled underwater mix when you go below.
- **Auto-save** to localStorage — stats, nacre, lights, shards, purchases, and your chosen ending all persist.

## Repository

- `index.html` — MOONWRACK, the game (~3,000 lines, self-contained)
- `prototype-eldenfable.html` — the earlier golden-world prototype this grew from
- `docs/` — the five-module game design document MOONWRACK implements

Mind the tide-clock. The flats are not yours; you are only borrowing them.
