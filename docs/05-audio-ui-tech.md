# Module 5 — Audio, UI/UX & Technical Architecture

## Audio design & soundscape

**Audio thesis:** *in MOONWRACK, sound is diegetic first — bells are magic, the tide is the clock, and silence is information.* The mix is built around one global truth: **above water vs. below water are two complete mixes**, crossfaded at the player's ears as the waterline moves.

- **Regional soundscapes:**
  - *Strand of Vigil:* wind through wreck-rigging, distant grave-bells, the tide's white-noise wall approaching from miles out (the player learns to *hear the clock*).
  - *Wrackwood:* dripping canopy at low tide; whale-song filtered through kelp at high; muffled, wax-stopped bell resonance when wind moves the silenced choirs — the forest hums what it isn't allowed to ring.
  - *Salt Reaches:* near-anechoic. The quietest place in the game; footsteps on salt crust are the loudest sound. Horror by subtraction.
  - *Leviathan's Fall:* industrial-organic — render-fires, bone creak under load, and once per cycle the city-wide *exhale* with its accompanying minute of civic silence.
  - *Driftcourt Flotilla:* the only "alive" mix — market din, halyard percussion, opera drifting from the Spire, hulls grinding like a string section tuning.
  - *Maw Trench:* pressure tinnitus, photophore chimes (the Lightless "speak" partly in light, sonified subtly for accessibility), and the Undertow's signature: a sound mixed *below* the subwoofer band that players feel before they identify.
  - *Spindle/Shardsea:* underwater mix while visually airborne (the climb's wrongness made audible), then near-total stillness on the shard — starfield silence with the player's own heartbeat surfaced in the mix.
- **Music direction:**
  - *Style:* chamber-maritime — strings, glass harmonica, bowed metal, deep frame drums, and a bell-orchestra built from the game's own Knell tones, with sparse wordless voice (sea-shanty fragments slowed to hymn tempo). No full orchestra until the Spindle; scale is *earned*.
  - *Dynamic scoring:* exploration is mostly score-silent (ambience carries it) with motif-fragments surfacing at discoveries; combat layers in by threat tier; boss themes are through-composed with phase-synced transitions keyed to the tide state. The Worldtide itself has a two-chord harmonic pedal that everything else tunes to — high tide and low tide are literally different keys, and players' hands learn it before their heads do.
  - *Key themes:* Ysole (glass harmonica, the only major-key material in the game); the Wardens (frame drum + struck shield); the Clergy (bell choir in strict canon); the Undertow (the sub-band signature plus a detuned reprise of *whatever theme played most recently* — it doesn't have music, it has yours).
- **SFX:**
  - *Combat:* weight-honest impacts with material truth (bone, brine-soaked wood, verdigris bronze); wading combat gets full water-drag foley; every Knell is a real sampled bell with its tone doubling as gameplay information (players can identify enemy casts by pitch).
  - *Environmental:* the tide-wall approach is the game's most-iterated sound; grave-bells ring when the dead pass them (a free, diegetic radar the level design exploits and the anglerkin *counterfeit*).
  - *UI:* nacre-click and soft chime vocabulary, all derived from the bell-orchestra so menus sound like the world; critical warnings (drowning, Wrackline lost) use the only synthetic tones in the game — wrongness reserved for emergencies.
- **Voice:** sparse, accented maritime-liturgical delivery; the Lightless speak with a close-mic'd pressure distortion; the Pale Warden's remnant speaks in *every previously-heard NPC voice, one word each* — a casting and editing stunt saved for the verdict scene. Full VO for keys NPCs, text+vocalization for minor roles (budget honesty).

## UI / UX

**UI thesis:** *the interface is a keeper's instrument panel — nacre, brass, and ink on dark glass.* Minimal by default, fully diegetic where possible, never letterboxing the sea.

- **HUD:**
  - *Elements:* HP / Breath / Glim as three concentric **mother-of-pearl arcs** in the top-left (Breath doubles as the air gauge — it visibly "floods" with blue when submerged, one bar honestly serving its two meanings); nacre count bottom-right; flask charges bottom-left; lock-on is a small silver plumb-bob that *hangs true* regardless of camera (subtle orientation aid); status effects as small scrimshaw glyphs.
  - *The Tide-Clock:* the signature HUD element — a thin lunar dial around the compass showing Worldtide phase and direction (flooding vs. ebbing). Veterans navigate, plan dungeons, and time boss attempts off this dial alone.
  - *Minimalism:* full HUD fade-out after 6 s of calm; single-element wake on change; photo-mode-clean by default in cutscene-adjacent moments. Everything pinnable for accessibility.
- **Menus:** chart-table metaphor — inventory, stats, and map presented as instruments and documents laid on a captain's table (the camera literally looks down at it; the world remains live and audible underneath, souls-style no-pause). Map is Vael's chart, filled by survey, annotated in his handwriting, with player pins as needle-and-thread markers. Information hierarchy: one primary number per screen region, detail behind one inspect action, lore text always last and never required.
- **Feedback & notifications:** damage numbers off by default (toggle exists); hit feedback through hitstop, spray, and bell-tone; quest updates as a quiet logbook-line top-left, never a center-screen toast; the only full-screen text events are the genre's sacred three — **STRANDED AGAIN** (death), **PILOT FELLED**, and **LOST LIGHT KINDLED** — set in the game's engraved-scrimshaw display face.
- **Accessibility:** full rebinding (incl. hold/toggle swaps); colorblind-safe palettes audited against the silver/teal scheme; subtitle suite with speaker tags, size, and background opacity; sonified-light option (Maw photophore speech); tide-clock audio pips; optional swim-assist (auto-surface on low Breath); camera-shake and flash-intensity sliders; arachnophobe-adjacent toggle for anglerkin mimic reveals (reduces the snap-transition).

## Technical architecture & development

- **Engine: Unreal Engine 5.** Justification: World Partition + HLOD for the seamless 12 km world; Nanite for wreck/bone geometric density; Lumen because the moving waterline forbids baked GI (the single most engine-deciding constraint); mature water/Niagara ecosystem; proven souls-like and open-world shipping record. A custom engine is unjustifiable for a tide gimmick that UE5's systems can carry with one strong simulation team.
- **The Worldtide system (custom, the project's core tech):** a deterministic global tide function `height(x, y, t)` — authored per-region curves blended over the world, *not* a fluid sim — feeding (1) the ocean renderer, (2) a gameplay query API (`IsSubmerged`, `TimeToFlood(point)`), (3) AI tide-preference behaviors, (4) audio mix state, and (5) streaming hints. Determinism is non-negotiable: designers must be able to author "this gate opens 4 minutes before low water" and trust it forever, and saves must reproduce tide state exactly.
- **Open-world streaming:** World Partition with the tide as an extra streaming dimension — dry-layer interiors unload under deep water, drowned-layer content unloads when drained; the Flotilla is a self-contained streamed level *attached to a moving world anchor* (the hardest streaming problem in the project; prototyped first).
- **Networking:** ship single-player; architect for the genre's asynchronous social layer from day one — wrack-messages (player notes delivered *by the tide* to other players' shores), Wrackline ghosts (death replays), and opt-in co-op boss summons via a small session service (dedicated lobby, P2P play, host-authoritative with rollback-tolerant design for ≤4 players). No PvP at launch; the summon system reserves the hooks.
- **Asset pipeline:** the eight-substance master-material library (Module 3) enforced at import; wreck "manifest" system — a data-driven dressing tool that populates ship interiors from cargo-type templates so a small env team can dress hundreds of wrecks coherently; Houdini procedural assists for kelp, coral, barnacle accretion, and tide-stain decals; all bells (asset + Knell + audio) authored in one coupled database so design, art, and audio cannot desync the game's most load-bearing object.
- **AI systems:** behavior trees over a utility layer ("tide preference" is a utility input every archetype shares); EQS-style spatial queries extended with waterline data (cover *and* depth); boss phase-machines scripted but tide-clock-subscribed; crowd/swarm path solution for Risen Dead mass spawns along moving shorelines (flow-field following the waterline itself).
- **Physics & collision:** Chaos for rigid-body and destruction (bone architecture, planted shields); custom buoyancy solver for bodies, loot, boats, and the equipment-weight swim model; character movement implemented as one controller with three blended modes (dry/wading/submerged) rather than separate controllers — the constant tide transitions make seams unacceptable.
- **Save system:** single rolling save per character (genre-honest, corruption-journaled with backup generations); world state = faction dials + quest flags + lit Lights + tide-clock phase + Wrackline (position, contents) + per-region shard state; the deterministic Worldtide makes save/load exact. Steam Cloud/console cloud sync; explicit NG+ carry-over table (Knells and oaths travel, dials reset).
- **Performance:** 60 fps performance mode / 30 fps fidelity mode on console; PC scalability down to GTX 1080-class via Lumen software path and tide-sim LOD; frame budget guarded by the project's one hard rule — *the tide may never cost more than 2 ms* — enforced by the analytic-function design (the "simulation" is mostly math, not sim).
- **Platforms:** PC, PS5, Xbox Series X|S at launch; no last-gen (Lumen + streaming requirements make it dishonest to promise). Series S is the design-constraining floor and is treated as such from vertical slice onward.

---

*End of GDD package. Title chosen: **MOONWRACK**. All [GAME_TITLE] placeholders resolved.*
