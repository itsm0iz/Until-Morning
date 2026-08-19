# UNTIL MORNING

## Architecture and Experience Specification

**Document status:** CANONICAL BASELINE — VERSION 1.0  
**Project owner:** Moiz Nawazani  
**Date:** 2026-08-19  
**Game format:** Short 2D side-scrolling narrative action game  
**Primary technology:** Java 21, Swing/AWT windowing, Java2D active rendering  
**Target first-play length:** 60–90 minutes  
**Narrative authority:** `STORY.md`  
**Architecture authority:** `ARCHITECTURE.md`

---

# 1. Authority of This File

This file is the canonical source of truth for how *Until Morning* is structured, built, presented, loaded, updated, rendered, saved, tested, and expanded.

`STORY.md` remains the highest authority for narrative canon. `ARCHITECTURE.md` must implement that story without changing its meaning. When the two documents appear to conflict:

1. `STORY.md` controls narrative truth, character, scene order, emotional meaning, and the ending.
2. `ARCHITECTURE.md` controls technical boundaries, game structure, data ownership, runtime behaviour, production workflow, and experiential presentation.
3. JSON Schemas and content files implement these documents.
4. Java code implements the validated content.
5. A contradiction in code is a defect; code does not silently become canon.

A deliberate architecture change must:

1. update this file first;
2. change its version number;
3. add a change-log entry;
4. update affected schemas, tests, content, and code afterward.

Temporary prototypes may simplify presentation, but they must not silently establish permanent architecture.

## 1.1 Normative language

- **MUST** means a locked requirement.
- **MUST NOT** means a prohibited design.
- **SHOULD** means the expected solution unless a documented reason justifies another.
- **MAY** means optional.
- **PROVISIONAL** means intentionally revisitable after testing.
- **DEFERRED** means the decision must not be made until the relevant vertical slice creates a real need.

---

# 2. The Game in One Paragraph

*Until Morning* is a compact, authored, side-scrolling action-adventure about a conscious reconstruction named Rian crossing a memory-built Bellwake to confront the sister who refuses to let him end. It should feel dense, mournful, strange, deliberate, and visually rich rather than broad. The game uses a small number of deeply developed regions, enemies, characters, abilities, and bosses. Exploration exists to reveal character and contradiction, not to inflate playtime. Combat is readable and purposeful. Region transitions, lighting, repeated environmental motion, bells, lanterns, ash, silence, and unresolved music make the Stillnight feel like a place held together by grief.

---

# 3. Product Identity and Hard Scope Locks

## 3.1 Locked identity

The game MUST be:

- a 2D side-scrolling narrative action game;
- single-player;
- offline;
- finite and authored;
- approximately 60–90 minutes on a first playthrough;
- built around one canonical ending;
- centered on movement, light platforming, deliberate combat, dialogue, environmental storytelling, two bosses, and a final non-combat approach;
- divided into named, self-contained regions connected by intentional transitions;
- dark and bitter, but not nihilistic;
- serious enough to carry its story without becoming humorless.

## 3.2 Locked content scope

The base game MUST remain within this approximate scope:

- one playable character;
- one primary weapon;
- three primary mementos/abilities;
- a small number of normal enemy archetypes;
- exactly two canonical bosses;
- four central non-boss Echo characters: Orin, Ada, Bram, and Nia;
- the regions required by `STORY.md`;
- no branching main ending;
- no procedural generation;
- no building or mining;
- no multiplayer;
- no open world;
- no large loot or crafting economy;
- no level grind;
- no live-service systems.

## 3.3 Complexity principle

The game earns depth through:

- responsive movement;
- strong audiovisual direction;
- distinct region identities;
- enemy and boss state machines;
- meaningful revisits;
- story-state changes;
- contradictory environmental details;
- polished transitions;
- carefully staged cutscenes;
- mechanical ideas that reinforce the story.

It MUST NOT seek depth by adding hundreds of items, enormous maps, repeated quests, randomized drops, or long traversal corridors.

> **Density beats size. Intent beats quantity.**

---

# 4. Core Experience Pillars

Every substantial feature should strengthen at least one of these pillars. Features that strengthen none of them should be removed or redesigned.

## 4.1 A place that remembers incorrectly

Bellwake is not merely ruined. It is reconstructed from conflicting memory.

The world should contain:

- loops that repeat slightly wrong;
- architecture that disagrees with itself;
- delayed reflections;
- rooms preserved differently by different people;
- brief flashes of the real ruins;
- objects that exist at impossible ages or positions;
- environmental movement that restarts rather than naturally continues;
- spaces that become more truthful as Rian becomes more stable.

The player should understand the Stillnight emotionally before receiving its complete explanation.

## 4.2 Short, authored exploration

Exploration should make the world feel layered without turning it into an open world.

A path may provide:

- an optional line of dialogue;
- a prior-Rian fragment;
- environmental text;
- a shortcut;
- a health refill;
- a view of the Bell Tower;
- a moment of visual contradiction;
- a small combat encounter;
- a story-relevant object.

A path MUST NOT exist only to consume time.

## 4.3 Deliberate, readable action

Movement and combat should feel responsive enough to support emotional investment.

The player should rarely wonder:

- whether an attack connected;
- why damage occurred;
- whether a platform is solid;
- whether an enemy is currently vulnerable;
- which input the game accepted.

Difficulty may create pressure, but presentation must remain legible.

## 4.4 Mechanics that belong to the story

Major mechanics MUST have narrative meaning:

- health represents Rian’s stability;
- checkpoints are Memory Lanterns;
- death is reconstruction;
- mementos provide abilities because they stabilize contradictory parts of Rian;
- enemies are unstable Remnants;
- boss states reflect assigned memories and emotional escalation;
- the final interaction completes the Third Toll.

The narrative and mechanical explanations should reinforce each other rather than compete.

## 4.5 Emotional restraint

The game should trust:

- silence;
- walking;
- camera holds;
- environmental animation;
- sound decay;
- short dialogue;
- player-controlled approach.

It MUST NOT treat every emotional beat as a cinematic speech. The final Bell sound must carry more weight than an extended monologue.

---

# 5. Vibe and Presentation Bible

## 5.1 Overall mood

The visual and sonic identity is:

- intimate;
- dark;
- dusty;
- cold around the edges;
- warm only where memory is being held;
- uncanny without becoming horror for its own sake;
- beautiful in a damaged, temporary way.

The tone is not generic medieval fantasy. It is a memory-world built from a small village’s grief.

## 5.2 Visual language

The canonical symbolic colours are:

| Colour family | Meaning |
|---|---|
| Copper-purple dusk | Stillnight, suspension, the world refusing to advance |
| Orange flame | Held memory, temporary stability, Rian’s present form |
| White-gold light | Truth, release, actual morning |
| Blue flame/light | Unstable reconstruction, Remnants, corrupted memory |
| Charcoal/ash black | Loss, erased detail, the physical ruin beneath the memory |
| Red | The scarf, fear acted through, human warmth under pressure |

Colour MUST NOT be the only way critical gameplay information is communicated.

## 5.3 Art direction

The target is a stylized illustrated 2D game with strong silhouettes, layered environments, controlled animation, and painterly light. It may use low-resolution production techniques, but it should not depend on a nostalgic pixel-art identity unless that direction is deliberately approved later.

The art should prioritize:

- readable silhouettes;
- strong foreground/midground/background separation;
- expressive poses rather than excessive frame counts;
- environmental motion;
- lighting contrast;
- recurring motifs;
- clean combat telegraphs;
- close-up framing during emotional scenes.

The game should be visually recognizable from a still image without copying another game’s characters, interface, architecture, enemies, or iconography.

## 5.4 Environmental motion

The Stillnight should appear active but trapped.

Examples:

- dust falls, vanishes, and begins again;
- chimney smoke stops midair;
- a flock repeats a short flight;
- cloth moves without wind;
- sparks return to a forge;
- clouds repeat a partial path;
- clocks twitch and reset;
- room details flicker between remembered and ruined states.

These effects should be sparse enough to notice. Constant noise would weaken them.

## 5.5 Sound direction

Sound should use space and absence.

The game SHOULD include:

- low room tone;
- distant wind;
- restrained music;
- material-specific footsteps;
- clear attack and hit sounds;
- muffled or truncated Bell sounds;
- a recurring four-note motif that does not resolve until the ending;
- moments where music falls away before dialogue or truth reveals.

The final toll is the first full, undistorted Bell sound. Nothing earlier may accidentally diminish it.

## 5.6 UI tone

The UI should feel like part of the same world:

- minimal;
- high contrast;
- quiet;
- never covered in fantasy ornament;
- readable at a distance;
- animated with restrained fades rather than noisy motion.

The game SHOULD avoid:

- minimap clutter;
- damage-number spam;
- loot rarity beams;
- permanent quest arrows;
- giant interaction banners;
- excessive HUD panels.

---

# 6. World Structure

## 6.1 One active authored region at a time

The world is divided into named regions. Only one primary playable region is active at a time.

A region is a complete runtime unit containing:

- dimensions;
- rooms/zones;
- visual layers;
- collision;
- spawn points;
- entities;
- encounter placements;
- triggers;
- exits;
- camera rules;
- environment settings;
- lighting settings;
- audio settings;
- region-specific controller references;
- references to dialogue and cutscene content.

This structure provides:

- clear milestones;
- fast testing;
- contained memory use;
- controlled pacing;
- distinctive atmosphere;
- reliable transitions;
- easier redesign;
- cleaner save behaviour.

## 6.2 Canonical region graph

```mermaid
flowchart LR
    FC[Forgotten Chapel] --> BV[Bellwake Village]
    BV --> AW[Ashwood]
    AW --> BV
    BV --> TY[Bram's Training Yard]
    TY --> BV
    BV --> NH[Narrow and Folded House]
    NH --> BV
    BV --> OC[Old Chapel]
    OC --> BV
    BV --> BT[Bell Tower]
    BT --> LM[The Last Memory]
    LM --> EP[Real Bellwake / Epilogue]
```

Some locations may be implemented as subregions or contained rooms inside a larger region. The player-facing identity is more important than the exact file count.

## 6.3 Region bundle principle

Each land gets its own self-contained region bundle.

Target structure:

```text
assets/
└── regions/
    ├── forgotten_chapel/
    │   ├── region.json
    │   └── layout.json
    ├── bellwake_village/
    │   ├── region.json
    │   └── layout.json
    ├── ashwood/
    │   ├── region.json
    │   └── layout.json
    ├── old_chapel/
    │   ├── region.json
    │   └── layout.json
    ├── bell_tower/
    │   ├── region.json
    │   └── layout.json
    └── last_memory/
        ├── region.json
        └── layout.json
```

`region.json` is the authoritative manifest for the land. `layout.json` contains the heavier tile and object layout. A small prototype MAY temporarily keep layout data inline, but the loader contract must permit separation.

Dialogue, reusable entity definitions, animations, textures, and audio do not belong inside a region file.

## 6.4 Rooms and zones inside a region

A region may contain several rooms or zones without loading between each one.

A room is an authored spatial section with:

- a stable ID;
- world bounds;
- optional camera bounds;
- encounter activation rules;
- optional music/ambience modifiers;
- optional respawn behaviour;
- story or environmental purpose.

Rooms are not required to be literal enclosed chambers. A section of forest, village street, tower landing, or boss arena may be a room.

The game SHOULD transition without a loading screen between rooms in the same region. Full fade/title transitions are reserved for entering a different named region or a deliberately exceptional story state.

## 6.5 Region size

Regions MUST be only as large as their content requires.

The game must not begin from one oversized platform or an enormous empty world canvas. Terrain is authored from tiles and collision objects according to the needs of each room.

A region should be sized by beats:

1. what the player learns;
2. what the player sees;
3. what the player does;
4. what changes before departure.

A short region with six meaningful spaces is better than a long region with empty travel.

---

# 7. Canonical Region Identities

## 7.1 Forgotten Chapel

**Purpose:** Prologue, movement introduction, first Lantern, weapon introduction, first Drifter, title reveal.

**Feeling:** Buried, quiet, cold, watched.

**Visual language:**

- near-black stone;
- orange lanterns;
- damaged funeral cloth;
- dust;
- wet masonry;
- brief real-ruin flashes;
- distant copper light at the exit.

**Gameplay language:**

- simple ground movement;
- small jumps;
- one interaction;
- one checkpoint;
- one basic attack lesson;
- one enemy with a single readable attack.

**Production rule:** This region is the first vertical slice and establishes the quality bar for movement, camera, collision, dialogue staging, lighting, audio, saving, and region transition.

## 7.2 Bellwake Village

**Purpose:** Emotional hub, three memento paths, story-state revisits, NPC farewells, recurring view of the Bell Tower.

**Feeling:** Familiar to everyone except Rian; intimate but wrong.

**Visual language:**

- compressed village lanes;
- repeated household details;
- stopped clocks;
- dry fountain;
- warm windows with no living occupants;
- Bell Tower visible from multiple locations;
- stronger ruin flickers after the Ash Warden.

**Gameplay language:**

- short traversal;
- conversation;
- locked paths opening through story;
- small optional details;
- minimal combat in the central hub;
- fast return routes.

**Production rule:** The village is not large. Its value comes from change across revisits.

## 7.3 Ashwood

**Purpose:** First substantial external region, scarf recovery, Husher encounter, visual proof that memory layers conflict.

**Feeling:** Exposed, haunted, rain remembered through fire.

**Visual language:**

- black trees;
- fog;
- red scarf;
- alternate living and burned states;
- rain sounds without consistent rain;
- memory fragments among roots.

**Gameplay language:**

- broader traversal;
- first dash-relevant route;
- ranged enemy pressure;
- one short optional route;
- controlled verticality.

**Production rule:** Ashwood may be the largest normal traversal region, but it must remain dense and guided.

## 7.4 Old Chapel

**Purpose:** First boss approach, Bellkeeper oath, Ash Warden confrontation, partial truth reveal.

**Feeling:** Formal, hostile, sacred, judgmental.

**Visual language:**

- black metal;
- carved Bellkeeper symbols;
- ash-covered ceremonial spaces;
- vertical architecture;
- large negative space in the boss chamber.

**Gameplay language:**

- compact combat escalation;
- deliberate approach;
- boss arena;
- no unnecessary side content immediately before the fight.

**Production rule:** The boss arena must support clear telegraphs and stable camera framing before visual spectacle is added.

## 7.5 Bell Tower

**Purpose:** Archive of prior Rians, farewell aftermath, playable truth reveal, climb toward Mira.

**Feeling:** Clinical grief becoming physically unstable.

**Visual language:**

- Lantern walls;
- notes and repeated arrangements;
- overlapping timelines;
- real ruins visible for longer;
- upward movement toward the first true dawn line.

**Gameplay language:**

- traversal;
- inspection;
- short vignettes;
- memory-state changes;
- no ordinary combat padding unless it carries narrative purpose.

**Production rule:** The tower is not a second large dungeon. It is an interactive revelation.

## 7.6 The Last Memory

**Purpose:** Final boss phase two, changing memory arenas, final approach, Third Toll.

**Feeling:** Personal, unstable, desperate, increasingly stripped of illusion.

**Visual language:**

- Vale home;
- storm;
- sewing room;
- training yard;
- burning tower;
- white unremembered space;
- final real Bell Chamber.

**Gameplay language:**

- scripted room shifts;
- prior-Rian encounters;
- controlled boss states;
- removal of combat UI;
- forward movement using the three mementos;
- final hold input.

**Production rule:** This region may use a specialized region controller. Its exceptions must remain contained and must not distort the generic world engine.

---

# 8. Region Transitions and Discovery Titles

## 8.1 Intent

A region transition is both a technical loading boundary and a dramatic breath.

On first entry, the player should feel that a new place has been reached and named.

Example:

```text
ASHWOOD
```

A subtitle MAY appear only when it adds meaning and does not become a repeated gimmick.

## 8.2 Transition state machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> FadeOut: exit accepted
    FadeOut --> PrepareDestination: screen fully black
    PrepareDestination --> CommitRegion: data and assets valid
    PrepareDestination --> LoadFailure: validation/load error
    CommitRegion --> TitleReveal: first discovery
    CommitRegion --> FadeIn: repeat visit
    TitleReveal --> FadeIn
    FadeIn --> Idle
    LoadFailure --> Idle: restore prior region
```

## 8.3 Required transition sequence

1. Player enters a validated exit trigger.
2. Gameplay input is locked.
3. Fade-out begins.
4. Destination region is loaded and validated while the screen is black.
5. The destination spawn point is verified.
6. The region swap commits atomically.
7. The player is placed at the named spawn point.
8. The new region becomes the active save location.
9. On first discovery, the region title appears.
10. Fade-in completes.
11. Gameplay input returns.

The old region MUST remain recoverable until the destination is successfully prepared. A failed load must not leave the game in a half-swapped state.

## 8.4 Timing baseline

**PROVISIONAL baseline:**

- fade-out: 0.30–0.40 seconds;
- first-discovery title fade-in: approximately 0.20 seconds;
- title hold: 0.70–1.00 seconds;
- title fade-out: approximately 0.20 seconds;
- world fade-in: 0.30–0.40 seconds.

The full first-discovery transition should normally feel like 1–2 seconds, excluding genuine loading delay.

The game MUST NOT insert an arbitrary long pause merely to imitate loading.

## 8.5 First visits and revisits

`discoveredRegions` is persistent save data.

- First visit: full title reveal.
- Normal revisit: short fade without the full unlock presentation.
- Story-critical revisit: a title or altered presentation MAY be explicitly requested by story data.
- Debug travel: title reveal is disabled unless requested.

## 8.6 Spawn contracts

Every exit references:

- `targetRegionId`;
- `targetSpawnId`.

Every target spawn MUST exist and be unique within the destination region.

No transition may place the player through hard-coded Java coordinates.

---

# 9. Player Experience and Core Gameplay Loop

## 9.1 Minute-to-minute loop

```text
ENTER A SPACE
    ↓
READ ITS SHAPE AND ATMOSPHERE
    ↓
MOVE / PLATFORM / FIGHT / INTERACT
    ↓
DISCOVER A MEMORY OR CONTRADICTION
    ↓
CHANGE STORY OR PLAYER CAPABILITY
    ↓
REVISIT THE WORLD WITH NEW CONTEXT
    ↓
MOVE TOWARD THE BELL
```

## 9.2 Player actions

The final base action set is expected to include:

- move left/right;
- jump;
- basic attack;
- stronger or context-sensitive follow-up attack;
- dash/evade after the scarf;
- interact;
- Memory Sight after the wooden bird;
- pause/menu navigation.

Additional actions require a demonstrated need. The game SHOULD avoid a bloated command set.

## 9.3 Movement quality requirements

The player controller SHOULD support:

- acceleration and deceleration;
- air control;
- variable jump height;
- coyote time;
- jump input buffering;
- predictable landing;
- clear grounded detection;
- horizontal facing;
- dash buffering once unlocked;
- controllable knockback recovery;
- cutscene and interaction locks.

These features exist to make movement forgiving and intentional, not to create high-difficulty platforming.

## 9.4 Platforming limits

The base game SHOULD use:

- solid ground;
- walls;
- one-way platforms;
- small gaps;
- controlled vertical routes;
- environmental hazards only where narratively appropriate.

The base game SHOULD NOT require:

- slopes;
- rope physics;
- wall climbing;
- precision spike corridors;
- moving-platform puzzles;
- grappling hooks;
- procedural platform arrangements.

A feature may be added only when a specific level beat requires it and its cost is justified.

---

# 10. Combat Architecture and Feel

## 10.1 Combat purpose

Combat represents Rian defending his unstable existence and moving through corrupted memory. It is not a loot treadmill.

Combat should be:

- readable;
- concise;
- animation-driven;
- forgiving enough for a narrative player;
- deep enough to make two bosses satisfying;
- free of unnecessary numerical complexity.

## 10.2 Player combat model

The player has:

- a Ribbon Blade;
- a health/stability value;
- attack states;
- hurt and invulnerability windows;
- knockback;
- one movement ability;
- one scripted weapon upgrade;
- no large equipment grid;
- no conventional character level.

A small attack chain MAY be used. Each attack must have:

- startup;
- active frames;
- recovery;
- a hitbox;
- damage;
- knockback;
- hit-stop or impact feedback;
- one-hit-per-target control for that swing.

## 10.3 Hitboxes and hurtboxes

Visual sprites MUST NOT define collision implicitly.

Each combat actor has explicit:

- body collider;
- hurtbox;
- one or more temporary attack hitboxes;
- optional interaction bounds.

A `DamageEvent` should carry at least:

- source entity ID;
- target entity ID;
- damage amount;
- knockback vector;
- hit direction;
- attack ID;
- optional tags.

Damage is resolved centrally so enemies and bosses do not each invent incompatible rules.

## 10.4 Enemy design

Normal enemies are authored archetypes with explicit state machines.

Expected foundational archetypes include:

- **Drifter:** simple approach and melee attack;
- **Husher:** ranged pressure and sound-wave attacks;
- **Anchor:** slow defensive pressure and heavy telegraphs.

Additional variants MAY reuse these mechanical families with altered timing, placement, or presentation. New archetypes require a distinct gameplay purpose.

## 10.5 Boss design

Boss logic is state-machine driven and deterministic enough to test.

The Ash Warden and Mira use the states locked by `STORY.md`. Their exact timings may be tuned, but their narrative behaviour may not change.

Bosses MUST provide:

- clear state transitions;
- telegraphed attacks;
- deterministic recovery windows;
- stable camera boundaries;
- checkpoint restart support;
- health threshold dialogue events;
- non-gory hit presentation;
- explicit defeat sequences separate from ordinary enemy death.

## 10.6 Progression

The base game uses authored progression:

1. Ribbon Blade acquired.
2. Red Scarf unlocks dash/evade.
3. Practice-Sword Grip upgrades combat.
4. Wooden Bird unlocks Memory Sight.
5. Bellkeeper’s Sigil opens the Tower.

There is no XP grind, random gear tier, skill tree, or farming requirement.

Remnant residue MAY support small recovery or feedback mechanics, but it must not become a secondary economy unless the architecture is deliberately revised.

---

# 11. Technical Foundation

## 11.1 Baseline stack

The canonical baseline is:

- Java 21;
- Maven;
- Swing/AWT for desktop windowing and event delivery;
- Java2D for active rendering;
- JSON for authored data;
- JSON Schema for structural validation;
- Jackson or an equivalent explicit JSON binding layer;
- JUnit 5 for automated tests;
- `jpackage`-based self-contained desktop distribution later.

Exact dependency versions belong in `pom.xml`, not in this document.

## 11.2 Swing boundary

Swing is used to create and manage the desktop window. The game world and UI are not assembled from ordinary Swing widgets.

The runtime SHOULD use:

- one `JFrame`;
- one game `Canvas`;
- `BufferStrategy` for active rendering;
- custom-drawn game UI;
- Swing’s Event Dispatch Thread only for window lifecycle and AWT input callbacks.

The game MUST NOT build its core loop around repeatedly repainting many Swing components.

## 11.3 Logical resolution

**PROVISIONAL baseline:**

- logical render resolution: 960 × 540;
- aspect ratio: 16:9;
- default tile size: 32 logical pixels;
- update rate: 60 fixed updates per second.

The renderer draws to an internal logical frame and scales it to the actual window with letterboxing when necessary.

Gameplay coordinates are independent of monitor resolution.

The final filtering mode depends on the approved art direction:

- nearest-neighbour for intentionally pixel-sharp assets;
- high-quality interpolation for illustrated assets.

The renderer must make this a configuration choice rather than scattering rendering hints across the codebase.

## 11.4 World coordinates

World origin is the top-left.

- positive X moves right;
- positive Y moves down;
- entity position and velocity use logical world pixels;
- tile layouts use grid cells;
- tile-to-world conversion uses the region’s `tileSize`;
- camera position is world-space;
- screen position is derived at render time.

The engine MUST keep world and screen coordinates conceptually separate.

---

# 12. Runtime and Thread Ownership

## 12.1 Threads

The intended runtime contains:

1. **Event Dispatch Thread (EDT)**  
   Owns Swing window events and receives AWT keyboard/mouse callbacks.

2. **Game thread**  
   Sole owner and writer of mutable gameplay state. Runs fixed updates and active rendering.

3. **Background I/O worker**  
   Added when needed for save serialization, content preparation, or region loading. It may produce immutable results but may not mutate live gameplay state.

4. **Audio backend threads**  
   May be owned by the selected audio implementation. Gameplay interacts with them only through `AudioService`.

## 12.2 Sole-writer rule

The game thread is the sole writer of:

- player state;
- entities;
- region runtime;
- story state;
- combat state;
- camera state;
- active UI flow;
- transition state.

The EDT may update raw input state only.

A background worker may:

- read immutable definitions;
- parse files;
- build immutable load results;
- write a save snapshot supplied by the game thread.

It MUST NOT directly alter live entities or story flags.

## 12.3 Why this matters

This rule avoids:

- race conditions;
- partial region swaps;
- input changing mid-update;
- saves capturing inconsistent state;
- difficult rendering bugs;
- arbitrary use of `synchronized`.

Multithreading is introduced through clear ownership, not by allowing every object to create threads.

## 12.4 Input handoff

AWT input callbacks update a small thread-safe raw input structure.

At the beginning of each game update, the game thread takes an `InputSnapshot` containing:

- held actions;
- newly pressed actions;
- newly released actions;
- analog values when controller support exists.

The remainder of the update reads that immutable snapshot.

---

# 13. Main Runtime Model

```mermaid
flowchart TD
    A[AWT Input Events] --> B[Input Manager]
    B --> C[Immutable Input Snapshot]
    C --> D[Fixed Game Update]
    D --> E[Player and AI Controllers]
    E --> F[Physics and Collision]
    F --> G[Combat Resolution]
    G --> H[Triggers and Interactions]
    H --> I[Story Director and Event Queue]
    I --> J[Region / Save / Audio Requests]
    J --> K[Camera and UI Update]
    K --> L[Render Current State]
    L --> M[BufferStrategy Presents Frame]
```

## 13.1 Primary runtime state

`GameRuntime` coordinates long-lived systems but does not contain every gameplay rule.

It owns or references:

- `GameLoop`;
- `InputManager`;
- `Renderer`;
- `AudioService`;
- `RegionManager`;
- `StoryDirector`;
- `SaveService`;
- `GameSession`;
- `TransitionManager`;
- `DebugTools`.

## 13.2 Session state

`GameSession` contains the persistent state of the current playthrough:

- player progression;
- story flags;
- active checkpoint;
- current region and spawn;
- discovered regions;
- persistent entity states;
- settings needed by gameplay;
- playtime and save metadata.

## 13.3 Region runtime

`RegionRuntime` is the loaded, mutable instance of a validated `RegionDefinition`.

It contains:

- tile/collision data;
- rooms;
- current entities;
- triggers;
- exits;
- environment state;
- camera zones;
- region-local event state.

Definitions are immutable data. Runtime state is mutable. The two MUST NOT be the same object.

---

# 14. Game Flow and State Machines

## 14.1 Global flow states

The game uses explicit flow states rather than unrelated booleans.

Expected top-level states:

```text
BOOT
MAIN_MENU
LOADING
PLAYING
PAUSED
CUTSCENE
GAME_OVER
CREDITS
SHUTDOWN
```

A transition overlay and dialogue presentation may be modeled as controlled substates or overlays, but their behaviour must remain explicit.

## 14.2 Control policy

A cutscene does not automatically mean all simulation stops.

Each cutscene step specifies control policy:

- full player control;
- movement only;
- forward movement only;
- no player control;
- world simulation running;
- selected actors frozen;
- entire gameplay simulation paused.

This supports playable transitions and the final approach without fragile special-case booleans.

## 14.3 Player state machine

Expected movement/action states include:

```text
IDLE
RUN
RISE
FALL
LAND
DASH
ATTACK
HURT
DEAD
INTERACT
SCRIPTED
```

Animation state may be derived from gameplay state but must not control gameplay rules by itself.

## 14.4 Region transition state machine

The transition sequence in Section 8 is explicit and independently testable.

## 14.5 Boss state machines

Boss state transitions are owned by dedicated boss controllers. They must not be expressed as hundreds of unrelated conditionals inside a generic update method.

---

# 15. Fixed Update and Render Order

## 15.1 Fixed timestep

The game updates at a fixed simulation step, provisionally 1/60 second.

The loop uses an accumulator:

1. measure real elapsed time;
2. clamp extreme frame gaps;
3. add elapsed time to the accumulator;
4. run zero or more fixed updates;
5. render the current state;
6. sleep/yield enough to avoid consuming a full CPU core unnecessarily.

Game logic MUST NOT depend directly on frame rate.

## 15.2 Canonical update order

Each fixed update proceeds approximately in this order:

1. snapshot raw input;
2. process application/window requests;
3. update global flow and transition state;
4. process cutscene control policy;
5. update player intent;
6. update NPC and enemy intent;
7. integrate movement;
8. resolve world collision;
9. update attack hitboxes and projectiles;
10. resolve combat events;
11. process interactions, triggers, and exits;
12. process story events and flags;
13. apply deferred entity additions/removals;
14. update particles and environmental simulation;
15. update camera;
16. update UI model;
17. create save requests when required.

A system may be skipped based on global flow, but the order must remain predictable.

## 15.3 Canonical render order

1. clear logical frame;
2. far background;
3. far parallax;
4. mid-background;
5. background tile layers;
6. terrain visuals behind entities;
7. behind-entity effects;
8. entities and projectiles;
9. front terrain/props;
10. foreground parallax;
11. particles and world effects;
12. lighting/composite pass;
13. world-space story overlays;
14. HUD;
15. dialogue/cutscene UI;
16. region-title and fade overlay;
17. debug overlay;
18. scale and present.

Rendering MUST NOT change gameplay state.

---

# 16. Java Code Architecture

## 16.1 Target source layout

```text
src/
├── main/
│   └── java/
│       └── io/
│           └── github/
│               └── itsm0iz/
│                   └── untilmorning/
│                       ├── Main.java
│                       ├── bootstrap/
│                       ├── core/
│                       ├── platform/
│                       ├── input/
│                       ├── data/
│                       ├── world/
│                       ├── entity/
│                       ├── physics/
│                       ├── combat/
│                       ├── story/
│                       ├── render/
│                       ├── audio/
│                       ├── ui/
│                       ├── save/
│                       └── debug/
└── test/
    └── java/
        └── io/github/itsm0iz/untilmorning/
```

This is the target organization, not a demand to create empty packages immediately.

A package should be added when it has a real responsibility and at least one real class.

## 16.2 Package responsibilities

| Package | Responsibility |
|---|---|
| `bootstrap` | Start-up, dependency construction, launch configuration |
| `core` | Game loop, runtime lifecycle, flow state, timing |
| `platform` | Window, filesystem locations, operating-system integration |
| `input` | Action mappings, keyboard/controller sources, snapshots |
| `data` | JSON DTOs, loaders, schema/cross-reference validation, asset catalog |
| `world` | Regions, rooms, tile maps, exits, triggers, region controllers |
| `entity` | Entity model, player, NPCs, enemies, projectiles, pickups |
| `physics` | Colliders, movement resolution, spatial queries |
| `combat` | Attacks, hitboxes, damage events, invulnerability, boss health |
| `story` | Story flags, objectives, dialogue, cutscenes, scripted actions |
| `render` | Camera, animation, sprites, layers, lighting, effects |
| `audio` | Music, ambience, sound effects, buses, fades |
| `ui` | HUD, menus, dialogue presentation, title cards, settings |
| `save` | Save DTOs, snapshots, migration, atomic persistence |
| `debug` | Developer menu, overlays, teleport, content inspection |

## 16.3 Dependency direction

High-level gameplay code should depend on small interfaces rather than concrete platform details.

Examples:

- story code requests a sound ID through `AudioService`;
- gameplay requests a region change through `RegionManager`;
- save code receives a `SaveSnapshot`;
- entities do not open files;
- region data does not directly construct Swing objects;
- UI reads a view model rather than changing player fields.

Avoid circular dependencies.

## 16.4 No global mutable state

The code MUST NOT use public mutable static fields for:

- player;
- current region;
- entities;
- story flags;
- input;
- audio;
- save data.

Constants and immutable registries may be static when appropriate.

Runtime dependencies are supplied explicitly through constructors or narrowly scoped context objects.

## 16.5 No god object

`GameRuntime`, `GameContext`, or `GamePanel` must not become a class that:

- owns every field;
- updates every mechanic;
- renders every object;
- parses every file;
- handles every key;
- contains every story condition.

When a class accumulates unrelated reasons to change, responsibilities must be extracted.

---

# 17. Entity Architecture

## 17.1 Shallow hierarchy, composition for behaviour

The intended hierarchy is shallow:

```text
Entity
├── Actor
│   ├── Player
│   ├── Npc
│   ├── Enemy
│   └── Boss
├── Projectile
├── Pickup
└── EnvironmentalEntity
```

Inheritance provides shared identity and basic lifecycle. Composition provides most behaviour.

Useful composed objects include:

- `Transform`;
- `Collider`;
- `Health`;
- `AnimationController`;
- `StateMachine`;
- `MovementController`;
- `AttackController`;
- `InteractionComponent`.

This teaches inheritance without creating a fragile tree where every enemy subclass inherits irrelevant behaviour.

## 17.2 Interfaces

Small interfaces may express capabilities:

```text
Damageable
Interactable
Triggerable
Renderable
Updatable
```

Interfaces should describe a real contract. They must not be created merely to increase abstraction.

## 17.3 Entity identity

Every authored entity placement has a stable ID unique within its region.

Examples:

```text
orin_chapel
drifter_broken_nave
memory_lantern_01
ash_warden
```

A runtime instance may use a composed identity such as:

```text
forgotten_chapel:drifter_broken_nave
```

Save data refers to stable IDs, never object memory addresses or list positions.

## 17.4 Definition versus placement

Reusable entity definitions are separate from region placement.

Definition:

```text
drifter
- health
- movement speed
- animation IDs
- collider dimensions
- attack definition
- AI controller ID
```

Placement:

```text
drifter_broken_nave
- definitionId: drifter
- position
- facing
- initial activation state
```

A map must not repeat complete enemy statistics for every placement.

## 17.5 Factory

An `EntityFactory` creates runtime entities from validated definitions and placements.

It uses an explicit registry of constructors. It SHOULD NOT use unrestricted reflection or class names from JSON.

## 17.6 Safe mutation

Entities added or removed during an update are queued and applied at the designated lifecycle step. This avoids modifying a collection while iterating over it.

---

# 18. Physics and Collision

## 18.1 Scope

The game uses a custom lightweight 2D collision system. It does not require a full rigid-body physics engine.

The system supports:

- axis-aligned bounding boxes;
- static terrain collision;
- one-way platforms;
- dynamic actor overlap;
- attack hitboxes;
- trigger volumes;
- hazards;
- knockback;
- simple projectiles.

## 18.2 Terrain collision is data, not artwork

Visual terrain and collision are separate concerns.

A decorative stone image does not automatically become solid. A collision layer or explicit collider defines physics.

This allows:

- invisible smoothing of awkward art edges;
- changing art without changing movement;
- foreground objects without collision;
- simple reliable collision geometry.

## 18.3 Axis-separated resolution

Movement is resolved by axis:

1. move and resolve X;
2. move and resolve Y;
3. update grounded/ceiling/wall contacts.

This is adequate for the intended platforming and easier to reason about than general polygon physics.

## 18.4 No slopes in the base architecture

Slopes are excluded unless a completed level design proves they are necessary.

Curved visual ground may use stepped or simplified collision beneath it.

## 18.5 Spatial queries

The engine SHOULD query only nearby tiles and entities rather than testing the player against every object in a region.

A simple spatial grid is sufficient if entity count later requires it. It must be added after profiling, not pre-emptively.

---

# 19. Rendering Architecture

## 19.1 Active rendering

The renderer owns:

- logical frame buffer;
- `BufferStrategy`;
- scaling and letterboxing;
- camera transform;
- layer ordering;
- sprite and animation drawing;
- lighting composition;
- full-screen transitions;
- debug overlays.

Game entities do not access the `JFrame`.

## 19.2 Camera

The camera supports:

- player follow;
- smoothing;
- horizontal look-ahead;
- configurable dead zone;
- region clamps;
- room-specific camera zones;
- boss arena locks;
- scripted pans/focus;
- screen shake with accessibility scaling;
- immediate snap when required by teleport/load.

Camera values are world-space.

## 19.3 Camera design rule

The camera should show where the player is going without making Rian feel small or detached.

It should not constantly lag behind, overshoot, or move during still emotional shots unless directed.

## 19.4 Animation

Animations are data-driven and time-based.

An animation definition contains:

- stable ID;
- frame references;
- duration per frame or total clip timing;
- loop policy;
- optional events such as attack activation, footstep, or sound cue;
- default pivot/anchor.

Gameplay timing may listen to explicit animation events, but collision and damage rules must remain testable without rendering.

## 19.5 Lighting

Lighting is a controlled composite pass, not an unrestricted per-pixel simulation.

Expected tools:

- darkness/tint overlay;
- pre-rendered or cached light masks;
- small number of dynamic lights;
- lantern glow;
- boss/cutscene colour shifts;
- white-gold truth flashes;
- blue instability effects.

The implementation MUST avoid expensive per-pixel Java loops every frame.

## 19.6 Particles and effects

Particles are visual feedback. They do not decide gameplay collision.

Expected effects include:

- dust;
- ash;
- blue memory fragments;
- cloth threads;
- sparks;
- light motes;
- impact streaks;
- Bell resonance waves.

Object pooling is DEFERRED until profiling shows allocation pressure.

---

# 20. Data and Asset Architecture

## 20.1 Data versus behaviour

The boundary is:

### JSON defines

- what content exists;
- where it is placed;
- which reusable definition it references;
- timing and presentation values;
- region exits;
- trigger bounds;
- audio and visual IDs;
- cutscene action sequences;
- story preconditions;
- tunable statistics.

### Java defines

- how movement works;
- how collision resolves;
- what an attack does;
- how an AI state behaves;
- how a transition commits;
- how saves are written;
- how cutscene action types execute;
- how data is validated;
- how rendering and audio are performed.

JSON MUST NOT become an unrestricted programming language.

## 20.2 Authored asset structure

```text
assets/
├── regions/
├── definitions/
│   ├── enemies/
│   ├── bosses/
│   ├── npcs/
│   ├── attacks/
│   ├── items/
│   ├── tilesets/
│   ├── particles/
│   └── environment/
├── dialogue/
│   └── en/
├── cutscenes/
├── animations/
├── textures/
├── audio/
│   ├── music/
│   ├── ambience/
│   └── sfx/
└── fonts/
```

Schemas live separately:

```text
schemas/
├── region.schema.json
├── layout.schema.json
├── entity-definition.schema.json
├── dialogue.schema.json
├── cutscene.schema.json
├── animation.schema.json
└── save.schema.json
```

## 20.3 Logical asset IDs

Gameplay code and JSON refer to logical IDs, not operating-system paths.

Example:

```text
music.chapel_ambient
sfx.bell_cut_short
animation.rian_idle
enemy.drifter
tileset.forgotten_chapel
dialogue.scn_01
```

An `AssetCatalog` resolves IDs to packaged files.

This permits files to move without rewriting gameplay code.

## 20.4 File conventions

- UTF-8 encoding;
- lowercase snake_case filenames;
- lowercase snake_case content IDs;
- lower camel case JSON property names;
- forward slashes in authored asset references;
- no comments in JSON;
- no trailing commas;
- no duplicate IDs;
- no platform-specific absolute paths.

---

# 21. JSON Contract and Validation

## 21.1 Schema rules

Every authored JSON type MUST have a schema before production content depends on it.

Schemas SHOULD use JSON Schema Draft 2020-12 and MUST:

- require `schemaVersion`;
- require stable IDs;
- enforce correct types;
- define minimum/maximum values where useful;
- use `additionalProperties: false` for closed objects;
- reject misspelled fields;
- validate ID format;
- distinguish required and optional fields;
- document units and defaults.

`schemaVersion` is an integer, not a string.

## 21.2 ID format

Stable IDs use:

```regex
^[a-z][a-z0-9_]*$
```

Names displayed to players are separate localized strings and may change without breaking references.

## 21.3 No duplicated derived values

Data should not store values that can be derived reliably.

For example:

```text
pixelWidth = widthTiles × tileSize
pixelHeight = heightTiles × tileSize
```

A region should not also store independent `right` and `bottom` values unless custom playable bounds are intentionally different.

This prevents disagreement between dimensions and bounds.

## 21.4 Structural and semantic validation

JSON Schema validates structure. A second Java content validator checks cross-file meaning.

It MUST verify at least:

- every referenced region exists;
- every target spawn exists;
- IDs are unique;
- every asset ID resolves;
- every entity definition exists;
- every story flag is recognized;
- every cutscene action type is registered;
- every room and trigger fits valid world bounds unless explicitly allowed;
- every required canonical scene has a content mapping;
- exits do not reference missing content;
- schema versions are supported.

## 21.5 Failure policy

In development:

- validation fails fast;
- errors include file path, JSON property path, offending value, and expected rule;
- the game must not silently substitute a blank map for invalid critical content.

In release:

- all shipped content is prevalidated during the build;
- a runtime critical failure displays a readable fatal-error screen and writes a log;
- corrupted user save data is backed up before recovery is attempted.

---

# 22. Canonical Region Manifest Shape

The precise schema will be created separately, but this is the architectural contract.

```json
{
  "$schema": "../../../schemas/region.schema.json",
  "schemaVersion": 1,
  "id": "forgotten_chapel",
  "displayNameKey": "region.forgotten_chapel.name",
  "layout": "layout.json",
  "defaultSpawnId": "initial_spawn",

  "world": {
    "tileSize": 32,
    "widthTiles": 80,
    "heightTiles": 24,
    "gravityScale": 1.0,
    "killPlaneY": 832
  },

  "discoveryPresentation": {
    "showTitleOnFirstEntry": true,
    "titleHoldSeconds": 0.85
  },

  "camera": {
    "mode": "follow_player",
    "clampToWorld": true,
    "deadZone": {
      "width": 240,
      "height": 120
    }
  },

  "rooms": [
    {
      "id": "wake_room",
      "bounds": {
        "x": 0,
        "y": 0,
        "width": 640,
        "height": 768
      },
      "cameraZoneId": "wake_room_camera"
    }
  ],

  "spawnPoints": [
    {
      "id": "initial_spawn",
      "position": {
        "x": 160.0,
        "y": 576.0
      },
      "facing": "right"
    },
    {
      "id": "village_return",
      "position": {
        "x": 2304.0,
        "y": 576.0
      },
      "facing": "left"
    }
  ],

  "entityPlacements": [
    {
      "id": "orin_chapel",
      "definitionId": "npc.orin",
      "position": {
        "x": 384.0,
        "y": 576.0
      },
      "facing": "left"
    }
  ],

  "triggers": [
    {
      "id": "scn_01_trigger",
      "type": "story",
      "bounds": {
        "x": 320,
        "y": 448,
        "width": 160,
        "height": 256
      },
      "once": true,
      "eventId": "story.scn_01"
    }
  ],

  "exits": [
    {
      "id": "exit_to_village",
      "bounds": {
        "x": 2464,
        "y": 480,
        "width": 96,
        "height": 288
      },
      "targetRegionId": "bellwake_village",
      "targetSpawnId": "chapel_entrance"
    }
  ],

  "environmentProfileId": "environment.forgotten_chapel",
  "audioProfileId": "audio.forgotten_chapel",
  "controllerId": "default"
}
```

This example establishes conventions; it is not a substitute for the schema.

## 22.1 Layout data

`layout.json` contains ordered visual layers and dedicated collision data.

Visual layers MUST NOT become solid merely because they are named `terrain`.

Expected kinds include:

```text
parallax
tile
object
collision
foreground
```

The exact tile encoding is DEFERRED until the first real blockout proves whether hand-authored arrays, compact runs, or an editor export is most maintainable.

The runtime interface must not depend on one editor’s raw file format. If an external map editor is adopted, its output should be converted or adapted into the project’s validated definition model.

---

# 23. Story, Dialogue, and Cutscene Architecture

## 23.1 Story state

Story progression is represented by explicit stable flags corresponding to `STORY.md`.

A `StoryState` contains a set of achieved flags. It provides controlled operations:

- test a flag;
- set a flag;
- set a group atomically when a scene completes;
- reject unknown flags;
- notify the Story Director through typed events.

Other systems MUST NOT mutate the underlying flag collection directly.

## 23.2 Story Director

`StoryDirector` coordinates:

- canonical scene triggers;
- prerequisites;
- scene completion;
- objective updates;
- cutscene start;
- dialogue references;
- story flags;
- skip finalization;
- region/world changes requested by story.

It does not implement rendering, physics, or audio directly. It issues typed commands to those systems.

## 23.3 Dialogue data

Dialogue is stored outside Java to support revision and localization.

A dialogue line may reference:

- speaker ID;
- localized text key;
- optional animation/pose;
- optional expression;
- optional sound cue;
- timing or advance policy;
- optional camera direction;
- optional condition on known story state.

Dialogue logic should remain shallow. The canonical game does not need a general branching conversation engine.

## 23.4 Cutscene data

Cutscenes use a constrained declarative sequence of registered actions.

Expected atomic actions include:

```text
lockControl
setControlMode
cameraFocus
cameraPan
cameraHold
moveActor
faceActor
playAnimation
showDialogue
wait
playSound
setMusicState
setLightingState
setStoryFlag
emitStoryEvent
activateEntity
deactivateEntity
changeRegion
fade
```

Each action type is implemented and tested in Java.

JSON must not contain arbitrary Java class names, expressions, loops, or executable scripts.

## 23.5 Skipping

A cutscene that has been viewed may be skipped through an explicit hold input.

Skipping MUST:

- place actors in the correct final positions;
- set all required flags;
- apply required inventory/progression changes;
- restore correct control state;
- stop temporary audio;
- leave the camera valid;
- never skip only half of a region transition.

Each cutscene definition therefore requires a deterministic completion/finalization path.

## 23.6 Scene IDs

Canonical script IDs such as `SCN-01` remain stable narrative identifiers.

Content IDs should use a machine-safe form such as:

```text
story.scn_01
dialogue.scn_01
cutscene.scn_01
```

---

# 24. Region-Specific Behaviour

## 24.1 Default first

Most regions use the generic region runtime.

Special behaviour should first be expressed through:

- environment profiles;
- triggers;
- cutscene actions;
- camera zones;
- encounter definitions;
- lighting states;
- room state changes.

## 24.2 Specialized controllers

A specialized Java `RegionController` is allowed when a core mechanic cannot be expressed cleanly through generic systems.

Likely justified examples:

- Ashwood’s controlled rain/fire memory alternation;
- Bell Tower archive chamber sequencing;
- Last Memory’s arena transformations;
- immediate epilogue world rules.

Controllers are selected by a validated `controllerId` registry.

Java MUST NOT accumulate code such as:

```text
if currentRegion is chapel ...
else if currentRegion is ashwood ...
else if currentRegion is bell_tower ...
```

inside shared systems.

Special behaviour remains inside the region-specific controller and communicates through normal engine interfaces.

---

# 25. Audio Architecture

## 25.1 Audio service

Gameplay refers to logical audio IDs through `AudioService`.

The service owns:

- sound asset loading;
- music playback;
- ambience loops;
- sound effect playback;
- volume buses;
- fades and crossfades;
- pause policy;
- spatial pan where appropriate;
- resource cleanup.

## 25.2 Buses

At minimum:

```text
MASTER
MUSIC
AMBIENCE
SFX
DIALOGUE
```

User settings store bus volumes.

## 25.3 Music states

Music is controlled by state, not restarted by every room.

A region audio profile may define:

- base track;
- optional tension layer;
- boss transition;
- silence points;
- crossfade duration;
- ambience loops.

## 25.4 Backend boundary

The first implementation MAY use Java Sound with development-friendly audio formats.

The rest of the game must depend on `AudioService`, allowing the backend or compressed format support to change later without rewriting gameplay.

---

# 26. UI, Input, and Accessibility

## 26.1 Input actions, not hard-coded keys

Gameplay reads actions:

```text
MOVE_LEFT
MOVE_RIGHT
JUMP
ATTACK
DASH
INTERACT
MEMORY_SIGHT
PAUSE
MENU_UP
MENU_DOWN
MENU_LEFT
MENU_RIGHT
MENU_CONFIRM
MENU_BACK
```

Keyboard bindings are the first backend. Controller support is a release requirement and will be added behind the same action interface.

## 26.2 Rebinding

Bindings SHOULD be user-configurable.

The game must distinguish:

- held;
- pressed this update;
- released this update.

Input buffering belongs to gameplay controllers, not to raw key listeners.

## 26.3 In-game UI

Game UI is rendered in the logical game frame.

Expected screens:

- main menu;
- pause menu;
- settings;
- save selection/continue state;
- HUD;
- dialogue box;
- objective display;
- memento/progression view;
- boss health bar;
- region title card;
- credits.

## 26.4 Accessibility baseline

The architecture MUST permit:

- remappable controls;
- keyboard and controller;
- adjustable master/music/ambience/SFX/dialogue volume;
- subtitles;
- adjustable text speed;
- UI scaling or readable font sizing;
- reduced screen shake;
- reduced flashing;
- hold/toggle options for sustained inputs where appropriate;
- pause during dialogue and cutscenes;
- difficulty assists that do not alter story canon.

Accessibility cues must not rely on colour alone.

---

# 27. Save, Checkpoint, and Respawn Architecture

## 27.1 Explicit JSON save data

The game MUST NOT use Java native object serialization as the canonical save format.

Save files are explicit, versioned JSON DTOs.

This provides:

- readable migrations;
- stable compatibility;
- controlled data;
- easier testing;
- no dependency on runtime class layout.

## 27.2 Save ownership

Persistent save data includes:

- save schema version;
- game version;
- current region ID;
- active spawn/checkpoint ID;
- story flags;
- discovered regions;
- acquired mementos/abilities;
- weapon upgrade state;
- boss defeat state;
- persistent one-time entity/trigger state;
- playtime;
- save timestamp;
- optional difficulty/accessibility gameplay settings.

Display/audio/control settings SHOULD be stored separately from a playthrough save.

## 27.3 Runtime state categories

### Persistent global state

Survives region changes, death, and restart:

- story flags;
- mementos;
- abilities;
- boss defeat;
- discovered regions;
- canonical progression.

### Persistent region state

Survives leaving and returning when explicitly marked:

- permanent doors;
- collected unique objects;
- completed one-time triggers;
- defeated bosses;
- scripted environmental changes.

### Transient state

Rebuilt on region load or death:

- ordinary enemy positions;
- projectiles;
- attack frames;
- particles;
- temporary hazards;
- animation state;
- non-persistent encounter progress.

## 27.4 Memory Lantern checkpoint

Activating a Memory Lantern:

1. updates the active checkpoint;
2. captures stable player progression;
3. records required story/region state;
4. restores intended health/stability;
5. requests an atomic save;
6. provides audiovisual confirmation.

The saved data represents a stable reconstruction pattern, not a serialized copy of every live Java object.

## 27.5 Death flow

On death:

1. disable player control;
2. finish death presentation;
3. play story-appropriate reset line when selected;
4. clear transient combat state;
5. rebuild the region from validated definitions and persistent state;
6. place Rian at the active Lantern;
7. restore canonical checkpoint state;
8. resume play.

Boss retries may use a boss checkpoint while preserving the story’s implication that the mementos resist a full reset.

## 27.6 Atomic writes

Save writes use:

1. immutable `SaveSnapshot`;
2. write to a temporary file;
3. flush and close;
4. validate/round-trip if practical;
5. atomically replace the prior save where supported;
6. retain or back up the previous valid save on failure.

A background worker may perform disk writing, but the snapshot is captured on the game thread.

## 27.7 Migration

Every save has `schemaVersion`.

Unsupported old versions are migrated through explicit version-to-version steps. They are not loaded by guessing.

---

# 28. Error Handling and Logging

## 28.1 Development behaviour

Development builds should fail early for invalid content.

A useful error states:

- what failed;
- which file;
- which JSON path or entity ID;
- why it is invalid;
- what was expected.

## 28.2 Release behaviour

Release builds should:

- write logs to an OS-appropriate user-data directory;
- show a concise fatal error instead of a frozen black window;
- avoid exposing stack traces as the only user message;
- preserve corrupt saves before attempting recovery;
- never silently discard a save.

## 28.3 Exceptions

Exceptions are handled at the layer capable of adding useful context.

Low-level code should not catch every exception and continue with missing data. Critical asset and content failures must propagate to controlled startup/load failure handling.

---

# 29. Testing Architecture

## 29.1 Unit tests

Priority unit-test targets:

- fixed-step timing helpers;
- input edge detection;
- AABB collision;
- one-way platform rules;
- player movement transitions;
- damage and invulnerability;
- boss state transitions;
- story flag preconditions;
- cutscene skip finalization;
- save round-trip;
- save migration;
- region transition commit/rollback;
- JSON definition parsing.

## 29.2 Content validation tests

The build MUST validate all shipped data.

Tests should verify:

- every JSON file matches its schema;
- cross-references resolve;
- region/spawn exits are valid;
- all IDs are unique in scope;
- all canonical story scenes have an implementation mapping;
- required flags can be produced;
- no unknown flag appears;
- all logical assets resolve;
- boss definitions contain required states;
- every first-discovery title has text;
- every save-relevant entity has a stable ID.

## 29.3 Integration tests

Headless or minimally rendered integration tests should cover:

- load Forgotten Chapel;
- spawn Rian at `initial_spawn`;
- activate first Lantern;
- save and reload;
- transition Chapel to Village;
- death and respawn;
- skip a viewed cutscene;
- defeat a test enemy;
- unlock an ability;
- enter and exit a boss checkpoint.

## 29.4 Manual testing

Every vertical slice has a short manual checklist covering:

- controls;
- collision;
- camera;
- combat readability;
- dialogue timing;
- audio balance;
- save/reload;
- region transition;
- frame pacing;
- story flag correctness.

Automated tests do not replace playing the game.

## 29.5 Determinism

Random gameplay decisions use a managed random source with a seed when testing matters.

Core tests must not rely directly on global `Math.random()`.

---

# 30. Developer Tooling

A small developer overlay is a production feature, not an afterthought.

It SHOULD provide:

- current region and room;
- world/player coordinates;
- velocity and grounded state;
- player state;
- active story flags;
- active checkpoint;
- collider and hitbox drawing;
- camera bounds;
- trigger and exit bounds;
- entity IDs and AI states;
- updates per second and frames per second;
- recent event log.

A developer travel menu SHOULD allow:

```text
region forgotten_chapel initial_spawn
region bellwake_village chapel_entrance
region old_chapel ash_warden_door
```

Debug travel must be clearly isolated from normal save progression.

Content validation should also be runnable without launching the full game, for example through a Maven test or command-line validator.

---

# 31. Performance Rules

## 31.1 Target

The game should maintain a stable 60 updates/frames per second on modest desktop hardware at its logical resolution, with correct scaling to common 16:9 displays.

## 31.2 Principles

- measure before optimizing;
- load only the active region and shared assets;
- cache decoded images and audio;
- avoid file access during normal frame updates;
- avoid avoidable per-frame object allocation;
- query nearby collision cells;
- precompute static layer images where beneficial;
- keep dynamic light count controlled;
- cap or sleep the loop rather than busy-spinning indefinitely;
- dispose graphics contexts correctly;
- unload region-specific assets when safe.

## 31.3 Java2D risk boundary

Java2D is sufficient for the intended small 2D scope if effects remain controlled.

Rendering code must stay behind a focused renderer boundary. If profiling later proves that the intended art, lighting, or platform support cannot meet the performance target, the rendering backend may be replaced without changing world, story, save, combat, or content architecture.

A backend change requires evidence from profiling, not anxiety-driven rewriting.

---

# 32. Packaging and Steam-Ready Boundaries

## 32.1 Self-contained builds

Players should not need to install Java separately.

Release packaging should use a bundled runtime image and native launcher.

Initial target order:

1. Windows;
2. Linux;
3. macOS only after access to appropriate hardware and testing.

## 32.2 Platform service boundary

Steam-specific features sit behind `PlatformServices`.

Possible later functions:

- achievements;
- cloud-save integration;
- rich presence;
- overlay awareness.

The base game must run correctly without Steam services.

## 32.3 Save locations

Saves, settings, and logs belong in the operating system’s user-data directory, never in the installed game directory.

## 32.4 Release assets and licensing

Every third-party asset, font, sound, library, and tool must have:

- source;
- author;
- license;
- allowed commercial use;
- attribution requirement;
- modification status.

A license manifest should be maintained before public distribution.

## 32.5 Versioning

The game uses explicit application versions. Save schema and content schema versions remain separate from the game version.

---

# 33. Repository Architecture

Target repository structure:

```text
Until-Morning/
├── STORY.md
├── ARCHITECTURE.md
├── README.md
├── CHANGELOG.md
├── pom.xml
├── schemas/
│   ├── region.schema.json
│   ├── layout.schema.json
│   ├── entity-definition.schema.json
│   ├── dialogue.schema.json
│   ├── cutscene.schema.json
│   ├── animation.schema.json
│   └── save.schema.json
├── assets/
│   ├── regions/
│   ├── definitions/
│   ├── dialogue/
│   ├── cutscenes/
│   ├── animations/
│   ├── textures/
│   ├── audio/
│   └── fonts/
├── src/
│   ├── main/java/
│   └── test/java/
├── tools/
│   └── content-validation/
└── docs/
    ├── decisions/
    ├── testing/
    └── release/
```

Not every path should be created immediately. Empty architecture theatre is prohibited. Add structure as the relevant slice becomes real.

---

# 34. Development Method

## 34.1 Vertical slices, not horizontal engine construction

The project is developed by making complete pieces of the actual game.

A slice includes as much of the full pipeline as it needs:

- data;
- loading;
- movement;
- interaction;
- presentation;
- story;
- sound;
- saving;
- testing;
- polish.

We do not build every engine system in isolation for months before creating the game.

## 34.2 Implementation loop

For each feature:

1. define the player-facing purpose;
2. identify the owning system;
3. define or revise the data contract;
4. write the smallest testable logic;
5. integrate it into the current slice;
6. play it;
7. inspect failure and duplication;
8. refactor only what the real feature proves necessary;
9. validate content;
10. commit the working milestone.

## 34.3 Learning contract

The project is also a Java-learning vehicle.

The owner should be able to explain, at a useful level:

- what each major class owns;
- why a class or interface exists;
- how data reaches runtime objects;
- which thread owns mutable state;
- how an update becomes a rendered frame;
- how a region transition works;
- how story flags persist;
- why a refactor was necessary.

Exact code may be provided or generated, but code should not enter the main branch as unexplained magic.

## 34.4 Architecture grows from pressure

Do not introduce:

- a generic event bus;
- a component framework;
- a scripting language;
- object pooling everywhere;
- region streaming;
- an ECS;
- dependency injection frameworks;
- plugin systems;

until a real, measured problem requires them.

The architecture in this file establishes boundaries. It does not require maximum abstraction on Day 1.

---

# 35. Canonical Vertical Slices

Development order follows `STORY.md`.

## Slice 0 — Data contract and boot

Deliver:

- Maven project;
- window and active renderer;
- fixed game loop;
- content validator;
- region schema;
- layout schema;
- smallest valid Forgotten Chapel region;
- debug error presentation.

## Slice 1 — Wake to title

Deliver:

- SCN-00 through SCN-05;
- Forgotten Chapel blockout;
- movement;
- camera;
- collision;
- first Lantern;
- Ribbon Blade;
- one Drifter;
- dialogue/cutscene foundation;
- save/respawn;
- transition to Bellwake;
- title reveal.

This is the first true quality gate.

## Slice 2 — Ada and the scarf

Deliver:

- Village hub foundation;
- Ada;
- Ashwood;
- Husher;
- dash/evade;
- first memento;
- region revisit state.

## Slice 3 — Bram and combat depth

Deliver:

- forge;
- training yard;
- Anchor;
- weapon upgrade;
- deeper combat feedback;
- second memento.

## Slice 4 — Nia and memory geometry

Deliver:

- narrow house;
- folded-house puzzle;
- music box;
- Memory Sight;
- third memento;
- impossible but readable room-state logic.

## Slice 5 — Ash Warden

Deliver:

- Old Chapel;
- Bellkeeper oath;
- first boss;
- boss checkpoint;
- partial truth;
- post-boss Village changes.

## Slice 6 — Tower and fire memory

Deliver:

- farewells;
- Orin threshold scene;
- Bell Tower archive;
- prior-Rian fragments;
- playable fire memory;
- full truth reveal.

## Slice 7 — Mira and ending

Deliver:

- confrontation;
- final boss phase one;
- Last Memory;
- final boss phase two;
- final approach;
- Third Toll;
- immediate epilogue;
- seven-years-later epilogue;
- credits.

## Slice 8 — Release completion

Deliver:

- full-game balancing;
- accessibility pass;
- controller support;
- settings;
- save migration tests;
- performance profiling;
- packaging;
- crash/error handling;
- licensing audit;
- platform testing;
- Steam integration where approved.

---

# 36. Definition of Done for a Slice

A slice is complete only when:

- it is playable from its intended entry to exit;
- its required story scenes and flags work;
- save/reload does not corrupt progression;
- death/respawn works where relevant;
- region transitions are valid;
- content passes schema and cross-reference validation;
- automated tests for new logic pass;
- no critical placeholder exception or hard-coded local path remains;
- debug travel can enter the slice safely;
- known limitations are documented;
- the owner has manually played it;
- the code has been refactored enough to remove obvious duplication introduced by the slice;
- story and architecture documents still match implementation.

Placeholder art and audio may remain before the art-production phase, but gameplay timing and spatial intent must be testable.

---

# 37. Anti-Patterns and Prohibited Shortcuts

The project MUST avoid the following:

## 37.1 One giant platform

Do not create an oversized floor and treat empty width as a world. Use authored tile/collision layouts sized to actual content.

## 37.2 One class per region with hard-coded coordinates

Do not implement every platform, NPC, exit, and trigger directly in `ForgottenChapel.java`.

Region Java controllers exist only for exceptional behaviour. Placement belongs in validated data.

## 37.3 Giant conditional networks

Avoid structures such as:

```text
if enemyType is drifter ...
else if enemyType is husher ...
else if enemyType is anchor ...
```

spread throughout the game.

Use definitions, state controllers, and polymorphic behaviour where appropriate.

## 37.4 Stringly typed chaos

Do not allow arbitrary misspelled strings to silently control:

- story flags;
- entity types;
- action types;
- audio buses;
- player states;
- transition modes.

Validate authored IDs and map them through controlled registries/enums.

## 37.5 Java serialization

Do not use `ObjectOutputStream` as the permanent save architecture.

## 37.6 Rendering as logic

Drawing code must not:

- apply damage;
- set story flags;
- move actors;
- activate triggers;
- decide collision.

## 37.7 Entity-owned file access

An enemy, NPC, or player must not open JSON, image, audio, or save files.

## 37.8 Silent fallbacks

Do not turn missing critical assets into invisible objects or empty regions without an error.

## 37.9 Premature engine rewrite

Do not abandon Swing/Java2D merely because another engine is more fashionable. Change only when a tested requirement fails.

## 37.10 Scope disguised as polish

Do not add systems such as crafting, random loot, dozens of weapons, or open-world traversal and call them necessary for depth.

---

# 38. Locked, Provisional, and Deferred Decisions

## 38.1 Locked

- narrative authority remains `STORY.md`;
- short 2D side-scrolling format;
- one canonical ending;
- separate named regions;
- one active region at a time;
- region bundles are data-driven;
- first-discovery title transitions;
- Java 21 baseline;
- Swing/AWT window plus Java2D active rendering;
- fixed simulation update;
- game-thread ownership of gameplay state;
- explicit JSON saves;
- JSON Schema and semantic content validation;
- shallow inheritance plus composition;
- custom lightweight tile/AABB collision;
- no building, mining, procedural world, multiplayer, or open-world scope;
- vertical-slice development.

## 38.2 Provisional

These are current defaults and may change after evidence:

- 960 × 540 logical resolution;
- 32-pixel tile size;
- 60 render frames per second target;
- exact transition timings;
- exact camera dead-zone dimensions;
- exact player movement values;
- exact attack chain;
- exact audio backend;
- exact visual interpolation mode;
- whether some subareas are regions or rooms.

## 38.3 Deferred

Do not lock until the relevant slice:

- final sprite resolution and production pipeline;
- external map editor adoption;
- texture atlas format;
- compressed release audio format;
- controller library;
- Steam achievement list;
- voice acting;
- localization languages beyond the English-ready architecture;
- advanced lighting backend;
- macOS packaging;
- optional challenge modes.

---

# 39. Current Repository Migration Note

The existing `assets/maps/forgotten_chapel.json` is an exploratory draft, not yet a canonical production contract.

Before any Java loader is built against it, the project should:

1. create `schemas/region.schema.json`;
2. create `schemas/layout.schema.json`;
3. move or transform the draft into the region-bundle structure;
4. correct key casing to lower camel case;
5. make `schemaVersion` the integer `1`;
6. remove duplicated derived world bounds;
7. keep `facing` separate from numeric `position`;
8. separate visual layers from collision data;
9. validate all IDs and target references;
10. create the smallest playable Chapel layout rather than filling the entire final area immediately.

The draft is useful because it captured the intended concepts. It should not be preserved merely for compatibility before any loader exists.

---

# 40. First Concrete Architecture Milestone

The first milestone is not “build the whole Chapel.”

It is:

> Load one validated Forgotten Chapel region from JSON, spawn Rian at a named spawn point, render one room, collide with one floor, and report precise errors when the data is invalid.

Required files:

```text
pom.xml
schemas/region.schema.json
schemas/layout.schema.json
assets/regions/forgotten_chapel/region.json
assets/regions/forgotten_chapel/layout.json
src/main/java/io/github/itsm0iz/untilmorning/Main.java
```

The implementation may add the minimum real classes required for:

- window creation;
- game loop;
- region definition loading;
- schema/semantic validation;
- rendering;
- player spawn;
- collision;
- debug output.

The floor is not a permanent “base platform.” It is the first validated collision shape in the first authored room.

Once this works, the architecture has proven the complete foundational path:

```text
JSON
  ↓
VALIDATION
  ↓
IMMUTABLE REGION DEFINITION
  ↓
MUTABLE REGION RUNTIME
  ↓
PLAYER SPAWN
  ↓
FIXED UPDATE
  ↓
COLLISION
  ↓
CAMERA
  ↓
RENDER
```

Everything else grows from the same path.

---

# 41. Architecture Review Questions

Before approving a new system, answer:

1. What player or production problem does it solve?
2. Which system owns it?
3. Is it content, runtime state, or presentation?
4. Does it belong in JSON or Java?
5. Which thread owns its mutable state?
6. How is it saved, if at all?
7. How is it tested?
8. What happens when its data is invalid?
9. Does it preserve `STORY.md`?
10. Does it increase depth or merely increase quantity?
11. Can the current vertical slice prove it is needed?
12. Is a simpler design sufficient?

---

# 42. Glossary

**Actor** — A living or actor-like entity with movement, state, and usually health.  
**Definition** — Immutable validated content loaded from authored data.  
**Echo** — Story term for a conscious memory reconstruction.  
**Entity** — Runtime object with stable identity, transform, and lifecycle.  
**Exit** — Region trigger that requests a validated transition to another region/spawn.  
**Game session** — Persistent state of one playthrough.  
**Logical resolution** — Internal resolution at which gameplay and UI are rendered before display scaling.  
**Memory Lantern** — Diegetic checkpoint and reconstruction anchor.  
**Placement** — Region-specific instance data referencing a reusable definition.  
**Region** — One named, self-contained playable land loaded as a runtime unit.  
**Region bundle** — The files that describe one region, beginning with `region.json` and `layout.json`.  
**Region runtime** — Mutable live instance built from an immutable region definition.  
**Remnant** — Story term for unstable memory fragments used as enemies.  
**Room/zone** — Authored spatial section inside a region.  
**Story flag** — Stable persistent marker proving a canonical story event has completed.  
**Stillnight** — Story term for the memory domain containing reconstructed Bellwake.  
**Vertical slice** — A complete playable segment that exercises the real pipeline from data to presentation.

---

# 43. Change Log

## Version 1.0 — 2026-08-19

- Established the complete architecture and experience baseline.
- Locked the game as a short, authored, region-based side-scrolling narrative action game.
- Defined the visual, audio, pacing, UI, and emotional presentation rules.
- Defined one-active-region loading and first-discovery title transitions.
- Defined the Java 21, Swing/AWT, Java2D, Maven, JSON, JSON Schema, and JUnit baseline.
- Defined thread ownership and fixed-update runtime flow.
- Defined world, entity, physics, combat, story, cutscene, audio, UI, save, validation, testing, tooling, performance, and packaging boundaries.
- Defined the target repository and region-bundle structures.
- Defined locked, provisional, and deferred decisions.
- Marked the existing Chapel JSON as an exploratory draft requiring schema-led migration.
- Established the first concrete implementation milestone.
