# Module 3 — Art Direction, 3D Characters & Graphics

## Overall art direction & aesthetic

**One sentence:** *Scrimshaw and moonlight — a drowned world rendered in silver, teal, and bone, where everything beautiful is something the sea did to something tragic.*

Where Elden Ring's palette is gilded decay under a golden tree, MOONWRACK's is **pale and tidal**: nacre iridescence, verdigris, salt-white, kelp-dark, abyssal black — and the cold light of the Wrack scattered across everything like the world's permanent moon-path on water. Warmth (firelight, lamplight, render-fires) is rare and therefore always *means* something: people.

Principles:
1. **Cohesion** — every material in the world has been wet, is wet, or will be wet; surfacing, props, and architecture all carry tide-stain logic (a literal horizontal "history of water" line on every structure).
2. **Detail & fidelity** — AAA target; no asset reads as primitive geometry. Hero assets (bosses, Pilots' relics, the Wrack itself) get film-quality treatment.
3. **Atmosphere first** — lighting and volumetrics carry more mood than geometry; the team's mantra is *"light the water, and the water lights the world."*
4. **Originality** — reference is maritime history, deep-sea biology, and romantic-era marine painting (Friedrich, Aivazovsky, Turner), explicitly *not* other dark-fantasy games.

## Environmental design & world assets

- **Architectural styles by region:**
  - *Strand of Vigil:* naval-gothic fortification — lighthouse masonry, breakwater walls, grave-bell yards; everything battered, everything anchored.
  - *Wrackwood:* grown architecture — Clergy hollows are *trained* coral and kelp, ribbed like instruments; wax and rope detailing everywhere (the silenced bells).
  - *Salt Reaches:* preserved, not ruined — a fleet and harbor town flash-frozen in salt; crystalline encrustation as ornament; horizon-flat composition.
  - *Leviathan's Fall:* bone-and-scrimshaw vernacular — rib vaults, baleen screens, carved narrative covering every surface (the city literally writes its history on its god).
  - *Driftcourt Flotilla:* accreted naval baroque — gilded sterncastles fused with tarred working hulls; flag-code color as heraldry; the only place in the world with fresh paint.
  - *Maw Trench:* pressure-organic — tube-coral towers, membrane windows, architecture that visibly *breathes*; light is structure (load-bearing photophore columns).
  - *Spindle/Shardsea:* impossible marine sublime — suspended wrecks, stairways of current, then lunar austerity: pale regolith, still silver water, naked starfield.
- **Flora & fauna:** tide-pool gardens that bloom at slack water; barnacle meadows; drifting moon-jellies that congregate under the Wrack's bright fragments (natural lampposts); saltstrider flocks; whalefall ecosystems on every large corpse. Non-hostile life is the world's health bar — regions recovering after shard-clearing visibly re-flower.
- **Props & detail layer:** grave-bells, tide-stakes, wax seals, drying racks, harpoon stands, chart-tables, nacre scales-and-weights, keeper's logbooks, ex-votos nailed to lighthouse doors. Wreck interiors get full readable set-dressing — every ship in the world had a cargo and a story, assigned by a "manifest" system in the asset pipeline.
- **Lighting & palette:** master cycle is the **Wracklight** (the shattered moon's silver, direction and intensity shifting as the ring turns) against bioluminescent teals and greens; underwater scenes use real depth-attenuated spectra (reds die first — depth is *felt* chromatically). Color temperature encodes safety: silver/teal = the world, warm amber = humanity, absolute spectral blue-black = the Undertow.
- **Weather & atmospherics:** rolling sea-fog banks (gameplay-relevant: muffles your bells), squalls with physical current push, salt-haze shimmer in the Reaches, "wrackfall" (meteor-dust from the ring, a silver snow that briefly doubles Glim regen — beauty as buff), and the daily spectacle of the **tide arriving** — a horizon-wide wall of white water rendered as a sublime, survivable weather event.

## Character & creature design

- **Player character:**
  - *Customization:* full face/body suite; **origin tide** adds an inherent mark (Mourning Tide: pale streak and weeping-line tattoos; King Tide: barnacle-crowned shoulders…); the **Wrackline** scar — a tide-stain line across the body — is mandatory, placement player-chosen. Raising Dread progressively adds photophore freckling the player can preview (stat choices with mirror consequences).
  - *Equipment visuals:* armor obeys buoyancy fiction — heavy sets are visibly ballasted, light sets visibly bladdered/corked; all gear has a wet/dry material state (darkened, dripping, clinging) driven by the swim system. Weapons carry their Knell as a physical bell, chime, or fork — your build is legible at a glance, and audible.
- **NPC design:**
  - *Key NPCs:* silhouette-first design briefs — Ysole (a lantern under a veil: soft light source inside layered grey, the only "kind" light in early game); Warden-Captain Ess (vertical: tower shield as architecture, kelp like a banner); the Anglerwife (a beautiful lantern on a stalk and the *suggestion* of the rest of her, never fully lit); Carillon (a man built like his own bell, robes hanging in a carillon's profile); Maren Skell (storm-coat aristocrat, flag-sash worn as a duelist's challenge).
  - *Common NPCs:* survivors read by trade and waterline — renderers glisten, salt-farmers are bleached, Flotilla citizens alone wear color. Eyes matter: long-Stranded humans develop a nacre sheen in the iris; full design language for "how drowned is this person."
- **Enemy & boss design:**
  - *General enemies:* silhouette + material + light, in that order. Risen Dead are *gentle-looking* (the horror is their calm); anglerkin are perfect mimics until the joint articulation breaks wrong; salt-wights are statuary that weeps; becalmed sailors are sun-ruined, still in uniform, still saluting.
  - *Bosses:* monumental scale with one readable "tide truth" each — Amphal's Heart (a cathedral interior that is also a beating organ); the Unrung Abbess (a bell never cast, a void in bell-shape, fought by the sound she *doesn't* make); the King Tide Pilot (a knight the size of a wave, whose armor *is* a breaking wave, frozen mid-curl, that finishes breaking in phase two); the Undertow's herald (deliberately the only entity in the game with no marine logic at all — wrongness as design language).
- **Animation principles:** **weight and water-drag** — deliberate, momentum-honest movement à la souls, with a full secondary layer of drip, cling, and surface interaction; submerged animation re-times rather than re-poses (same readable silhouettes, slowed and floated); the drowned animate on a "pulled by strings of current" rig that switches to frantic dry-land scramble — one rig, two behaviors, instant readability.

## Graphical fidelity & technical art targets

- **Rendering:** Lumen-class dynamic GI and reflections (the moving waterline makes baked lighting impossible — dynamic GI is a *requirement*, not a flourish); hardware ray-traced reflections on water as the premium feature; volumetric fog and god-ray budget concentrated underwater (light shafts are the underwater navigation language); subsurface scattering for skin, membrane-architecture, jellies, and wax.
- **Water (the headline tech):** unified ocean system with FFT open-sea, shallow-water simulation at shorelines, and flow-mapped currents — all driven by the Worldtide state; wetness as a global material layer (every surface blends a wet state by waterline history); decal-driven tide-stain authoring tools for environment artists.
- **Materials & texture:** full PBR at 4K-source/2K-ship for hero assets; layered-material library built around the eight master substances (nacre, verdigris, salt, bone, tar, kelp, wax, brine) so the whole world stays chemically coherent.
- **Particles/VFX:** Niagara-class GPU systems for spray, wrackfall, photophores, Knell shockwave-rings (sound made visible), and the two signature money-shots: the arriving tide wall and the Spindle's suspended-sea interior.
- **Post-processing:** filmic grade per region (silver-teal master LUT; Reaches overexposed white; Maw crushed blacks with bioluminescent bloom); depth-of-field reserved for dialogue and item inspection; underwater chromatic absorption instead of cheap blue tint; motion blur off by default, per genre courtesy.
- **Optimization:** Nanite-class virtualized geometry for wreck/bone density; aggressive LOD on the tide system (full sim near player, analytic curve at distance); the Worldtide doubles as a *streaming budget tool* — flooded zones unload their dry-layer interiors and vice versa.
