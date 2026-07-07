# MOONWRACK — Game Design Document

> *"The Moon broke, and the sea forgot its master. Now the tide comes when it pleases, and it does not always come empty-handed."*

**MOONWRACK** is an open-world action RPG — a total conversion of the souls-like formula. Where Elden Ring is golden dark fantasy, MOONWRACK is **mythic oceanic post-cataclysm**: a drowned world beneath a shattered moon, where the mad tide is the world's clock, its dungeon-master, and its god.

**The pitch in one line:** *Elden Ring's loop, rebuilt around a living tide — the entire open world floods and drains on a global cycle, and everything (routes, dungeons, enemies, bosses, magic) answers to it.*

## Document structure

This GDD is modular. Read in order; later modules assume earlier ones.

| Module | File | Contents |
|---|---|---|
| 1 | [01-vision-world.md](01-vision-world.md) | Master vision, theme, regions, foundational lore, factions, player role |
| 2 | [02-combat-systems.md](02-combat-systems.md) | Combat philosophy, player mechanics, enemy/boss design, progression, exploration systems |
| 3 | [03-art-direction.md](03-art-direction.md) | Art direction, environments, character/creature design, graphical fidelity targets |
| 4 | [04-map-lore-narrative.md](04-map-lore-narrative.md) | World map, deep lore, NPCs, faction dynamics, quests, endings |
| 5 | [05-audio-ui-tech.md](05-audio-ui-tech.md) | Audio direction, UI/UX, technical architecture |

## The four pillars

1. **Originality** — no golden trees, no runes, no Tarnished. The sea is the antagonist, the moon is the MacGuffin, and the tide is the mechanic that makes it ours.
2. **Depth** — fragmented lore told through wrack (what the tide leaves behind), item descriptions, and drowned witnesses who remember the world before it sank.
3. **Challenge** — punishing, readable combat where positioning includes *elevation above the waterline* and every fight can change shape when the tide turns.
4. **Immersion** — one seamless world, no loading screens, where you can watch the sea peel back three kilometers of seabed in real time.

## Relationship to the EldenFable prototype

The browser prototype in the repository root (`index.html`) is a mechanical proof-of-loop: third-person souls combat, graces, runes-on-death, leveling, a boss. MOONWRACK is the full-scope design those mechanics would mature into; the prototype's systems map 1:1 onto MOONWRACK's (Sites of Grace → Last Lights, runes → nacre, flasks → ambergris, etc.).
