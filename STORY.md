// Auther: Moiz Nawazani
// Date: Aug 19-2026

# UNTIL MORNING

## Canonical Story, Script, Cutscene, and Narrative-State Specification

**Document status:** CANONICAL — VERSION 1.0  
**Project:** *Until Morning*  
**Format:** Short 2D side-scrolling narrative action game  
**Target story length:** 60–90 minutes on a first playthrough  
**Primary setting:** Bellwake and the Stillnight  
**Canonical ending:** One ending. No morality split, alternate final boss, or secret “true” ending.  

---

# 1. Authority of This File

This file is the canonical source of truth for the story of *Until Morning*.

Code, level design, animation, dialogue data, boss behaviour, item descriptions, environmental storytelling, cutscenes, audio cues, achievements, store-page copy, and future design documents must not contradict it.

When a story change is intentionally approved:

1. Update this file first.
2. Change the version number.
3. Add a brief entry to the change log at the end.
4. Update dependent code and content afterward.

Temporary implementation limitations may simplify presentation, but they must not silently change canon.

---

# 2. Non-Negotiable Canon Locks

These points define the story. They are not optional interpretations.

1. **Rian died twelve years before the game begins.**
2. **The playable Rian is not the original Rian’s soul.** He is a conscious reconstruction created by the Morrow Bell from overlapping memories of him.
3. **Mira is alive.** She has sustained the Stillnight for twelve real years and has physically aged during that time.
4. **The Stillnight is not literal time travel.** It is a bounded memory-world overlaid upon the ruined village of Bellwake.
5. **Mira has reconstructed Rian many times.** Each reset creates a new continuation from a stored pattern. The exact number is deliberately never stated.
6. **Orin, Ada, Bram, the Ash Warden, Nia, and the ordinary inhabitants seen inside the Stillnight are Echoes, not trapped human souls.**
7. **Echoes can become conscious beyond the memories that created them.** This is why their destruction at the end matters.
8. **The Ash Warden is not the soul of Rian and Mira’s father.** It is a defensive Echo built from Mira’s memory of him.
9. **Nia is the Echo of a possible future daughter Mira once imagined having.** She was never born in the original timeline before the game.
10. **Mira is not evil, possessed, secretly replaced, or controlled by a larger villain.** The final conflict is caused by grief, guilt, love, and twelve years of escalating refusal.
11. **Rian does not kill Mira.** The final battle ends when he reaches her and convinces her to complete the Morning Rite.
12. **The final toll ends the Stillnight permanently.** The Echoes do not transfer into another realm, survive as ghosts, or reappear in a sequel tease.
13. **The ending is hopeful because Mira chooses to live, not because the loss is reversed.**
14. **There is no hidden villain behind the fire.** The fire was an accident.
15. **There is no branching main ending.** Player performance and optional conversations may alter small lines, but not the outcome or meaning.

---

# 3. Core Premise

Twelve years ago, a fire consumed the bell tower and much of the village of Bellwake.

Sixteen-year-old **Rian Vale** ran back into the burning tower to ring the alarm bell and warn the sleeping lower ward. The warning saved lives. The tower collapsed before he could escape.

At dawn, Rian’s older sister **Mira Vale**, the village’s apprentice bellkeeper, began Bellwake’s traditional Morning Rite. The Morrow Bell briefly reconstructed an Echo of Rian so that the living could witness him, speak with him, and release him.

Mira stopped the rite before its final toll.

Unable to accept the moment in which Rian would disappear, she sustained the second toll indefinitely. She fed the Bell every memory the village held of him. The Bell rebuilt not only Rian, but Bellwake itself: an artificial dusk assembled from grief, contradiction, habit, imagination, and unfinished goodbyes.

The resulting world became known as **the Stillnight**.

Memories decayed. Contradictions became monsters. Echoes gained awareness. Mira repeatedly reconstructed Rian, hoping that one version would remain with her willingly and perfectly embody the brother she remembered.

Every version eventually changed.

Every version eventually asked about morning.

The game begins when another Rian wakes beneath the old chapel.

This time, Orin has arranged for him to recover three conflicting mementos. Together, they make him stable enough to survive the truth, resist Mira’s resets, and make a choice that belongs to no memory but his own.

---

# 4. Story Promise

The player should begin by asking:

> What happened to this village, and why is Mira keeping it in darkness?

The middle of the game should change the question to:

> What is Rian, and does a reconstructed person have the right to choose his own end?

The final act should resolve the story through this question:

> Can loving someone mean allowing the last version of them to leave?

The answer of the game is:

> Memory is not ownership. A life does not need to be original or permanent for its choices to matter. Grief becomes love again when it stops demanding that the lost remain unchanged.

---

# 5. Tone and Writing Rules

## 5.1 Tone

The story is intimate, restrained, mournful, and ultimately hopeful.

It should feel emotionally serious without becoming relentlessly bleak. The characters are allowed dry humour, irritation, warmth, and ordinary sibling affection. The tragedy matters because these people feel human before they become symbols.

## 5.2 Dialogue rules

Dialogue should:

- use short, natural sentences;
- avoid explaining lore that characters already know;
- allow silence and visual acting to carry meaning;
- avoid modern internet slang;
- avoid medieval imitation speech;
- avoid long villain monologues;
- avoid characters stating the theme directly;
- avoid making Mira cruel for the sake of boss-fight motivation;
- avoid making Rian morally flawless;
- let contradictory memories remain contradictory.

## 5.3 Emotional restraint

Important moments should not stack multiple “perfect quotes” without space. During implementation, preserve pauses, camera holds, and player-controlled walking sections.

The Bell’s final toll should carry more emotional weight than any speech.

## 5.4 Violence

Combat is stylized and non-gory. Remnants break into ash, light, or torn fragments of scenery. The Ash Warden’s armour collapses. Mira is exhausted and disarmed, not visibly wounded or killed.

## 5.5 Humour

Humour is sparse and character-based. Orin is dry. Rian and Mira tease each other in the flashback. Bram is blunt. Nia asks unnervingly direct questions.

No joke should interrupt a death, confession, or final goodbye.

---

# 6. Game and Story Structure

## Prologue — The Chapel Below

Rian wakes, meets Orin, learns movement and basic combat, activates a Memory Lantern, and exits into Bellwake.

## Act I — The Village That Waits

Rian meets Ada, Bram, and Nia. He recovers three mementos containing incompatible versions of himself.

## Act II — The Shape at the Door

The mementos allow Rian to reach the old chapel and confront the Ash Warden, a defensive Echo wearing his father’s face.

## Act III — The Tower Remembers

Rian says goodbye to the village Echoes, climbs the Bell Tower, witnesses fragments of earlier reconstructions, and relives the real night of the fire.

## Act IV — Keeper of the Last Night

Rian confronts Mira. She attempts to reset him. They fight across the Bell Chamber and the reconstructed Last Memory.

## Finale — The Third Toll

Rian reaches Mira without killing her. They complete the Morning Rite together. The Stillnight ends. Rian and the other Echoes disappear. Mira walks into a real morning and later builds a life that is not organized around preventing loss.

---

# 7. Canonical Timeline

## Before the fire

- **Thirty-five years before the game:** Mira Vale is born.
- **Twenty-eight years before the game:** Rian Vale is born. Mira is seven.
- **Seventeen years before the game:** Elias Vale, their father and Bellwake’s bellkeeper, dies from illness. Mira begins training under Orin.
- **Twelve years before the game:** Mira is twenty-three. Rian is sixteen.

## The night of the fire

1. A lightning strike ignites stored oil and dry timber near Bellwake’s old bell foundry.
2. Fire spreads uphill toward the bell tower.
3. Mira is trapped in the lower bell chamber while attempting to secure the Morrow Bell.
4. Rian enters the tower, frees her, and helps her reach the village square.
5. The alarm mechanism has failed. The sleeping lower ward has not been warned.
6. Rian returns to the burning tower against Mira’s pleas.
7. He rings the Morrow Bell as an alarm.
8. The lower ward wakes and evacuates.
9. The tower partially collapses. Rian dies inside.

## The first Morning Rite

1. At dawn, Orin begins the traditional three-toll Morning Rite.
2. The first toll calls the deceased person’s remaining memory into form.
3. The second toll allows the Echo to speak and be witnessed.
4. Before the third toll can release the Echo, Mira seizes control of the Bell.
5. She sustains the second toll and refuses to let the reconstruction end.
6. The Stillnight begins.

## The twelve years of Stillnight

- Mira gathers memories from survivors, belongings, stories, and her own recollections.
- The Bell reconstructs an increasingly complete version of Bellwake.
- Survivors eventually leave the ruined village.
- Orin continues trying to persuade Mira to finish the Rite.
- Orin dies six years before the game begins. His knowledge and tuning fork allow his Echo to preserve partial awareness through resets.
- Mira reconstructs Rian repeatedly.
- Some versions never leave the chapel.
- Some reach the village.
- Some confront Mira.
- One agrees to stay but later begins to change. Mira resets him as well.
- Orin concludes that no Rian built from a single clean memory can oppose Mira’s control.
- He arranges three contradictory mementos so the next Rian can become less predictable and more internally complete.

## The game

The playable Rian wakes. The events of the game take place during one apparent evening inside the Stillnight. Real time outside advances only by several hours.

## Seven years after the ending

Mira has helped establish a memorial at the rebuilt edge of Bellwake. She has a young daughter named Nia. This is not the same consciousness as the Echo Nia, but Mira’s choice of the name acknowledges the possible future the Stillnight taught her to stop refusing.

---

# 8. Metaphysical Rules of the Morrow Bell

These rules must remain consistent in story and mechanics.

## 8.1 The three tolls

The Morning Rite consists of three tolls:

1. **Recall** — gathers the memories attached to the deceased.
2. **Witness** — gives those memories temporary form, voice, and awareness.
3. **Release** — ends the reconstruction and allows the living world to continue without it.

The Bell was designed for minutes, not years.

## 8.2 Echoes

An Echo begins as a reconstruction made from memory. When sustained, it can accumulate new experience and develop beyond its source material.

An Echo is not the original person’s soul. It is also not merely an illusion once it becomes conscious.

## 8.3 The Stillnight

The Stillnight is a memory domain overlaid on Bellwake. It reconstructs places from how they were remembered rather than how they objectively existed.

The living bellkeeper sustaining the resonance is physically anchored at its centre. The Bell supplies the minimum bodily energy and water needed to keep that anchor alive, but it does not stop aging, exhaustion, pain, or physical deterioration. This is how Mira survives twelve years without making the Stillnight a literal pause in time. When the resonance ends, the accumulated weakness remains.

This explains:

- impossible room layouts;
- contradictory architecture;
- clocks frozen at different times;
- repeated objects;
- buildings that are pristine in one room and burned in another;
- paths that loop until a memory condition is satisfied;
- NPCs unable to leave the locations in which they were most strongly remembered.

## 8.4 Resets

Mira can reset unstable regions of the Stillnight or reconstruct Rian from a Memory Lantern.

A reset does not reverse time. It destroys the current arrangement and creates a new one from stored data.

Mira treats this as preservation. Rian eventually understands it as repeated death and replacement.

## 8.5 Memory Lanterns

Memory Lanterns store stable patterns of Rian and the nearby world.

Gameplay deaths are diegetic. The exact number of deaths is not canonically fixed because it depends on the player.

Before Rian has all three mementos, he returns without consciously remembering the reset. After obtaining them, he begins retaining fragments.

## 8.6 Mementos

A memento carries a dense, emotionally significant memory-pattern.

The three primary mementos contradict one another:

- the scarf remembers Rian as frightened and gentle;
- the sword grip remembers him as persistent and brave;
- the wooden bird remembers a future he never lived.

Together, they prevent Mira from reducing him to a single version.

## 8.7 Remnants

Remnants are unstable memory fragments that have lost coherent identity.

They are not transformed villagers. Defeating them does not kill a human being or soul.

## 8.8 The final toll

The third toll ends all Bell-supported constructions.

Mira survives because she is living. All Echoes and the Stillnight cease.

No Echo secretly escapes into the wooden bird, the tuning fork, the Bell, Mira’s mind, or a post-credits object.

---

# 9. Character Bible

## 9.1 Rian Vale

**Age represented:** Sixteen  
**Nature:** Conscious Echo reconstructed from many memories  
**Role:** Player character  

### Surface personality

- observant;
- dryly funny;
- impatient with evasive answers;
- instinctively protective;
- uneasy with being told who he is;
- afraid more often than he admits;
- capable of anger toward Mira without ceasing to love her.

### Internal conflict

Rian begins by wanting to recover his identity. He assumes there is a correct, original version of himself hidden somewhere.

He gradually learns that no complete version exists. He must decide whether being assembled from other people’s memories invalidates his present consciousness.

His arc is not “discover that he was the real Rian all along.”

His arc is:

> Stop asking permission to count as a person.

### Canonical conclusion

Rian accepts that he is not the original brother Mira lost. He also accepts that his love, fear, anger, and final decision are real because he experiences and chooses them.

He does not ring the Bell because he is suicidal, because Orin ordered him to, or because he believes he is worthless. He rings it because continued existence under compulsory resets is not freedom, and because Mira must be allowed to re-enter time.

### Voice direction

Young, controlled, curious. He becomes sharper when people define him without listening. He should not sound mystical or constantly solemn.

---

## 9.2 Mira Vale

**Age at fire:** Twenty-three  
**Age in real world during game:** Thirty-five  
**Projected age in Stillnight:** Usually twenty-three  
**Nature:** Living human and bellkeeper  
**Role:** Sister, creator of the Stillnight, final boss  

### Surface personality

- capable;
- disciplined;
- affectionate in a practical way;
- accustomed to responsibility;
- controlling under stress;
- exhausted beneath composure;
- terrified of uncertainty.

### Internal conflict

Mira believes memory can be made safe if it is preserved precisely enough. Every time an Echo changes, she interprets the change as corruption rather than growth.

She has turned love into a demand:

> Stay exactly as I need you, so I never have to experience losing you again.

She knows at an intellectual level that the playable Rian is reconstructed. Emotionally, she treats each version as both her brother and a failed attempt to restore him.

### Guilt

Mira believes Rian died because she was trapped in the tower and because he returned after saving her. She is unable to separate his choice from her survival.

### Final change

Mira does not become “cured” in one conversation. She makes one decisive, painful act: she helps complete the Rite despite knowing exactly what it will cost.

The epilogue shows that she continues living with grief rather than no longer feeling it.

### Voice direction

Warm when she feels safe, precise when defensive, frighteningly calm when exerting control. Her breakdown should sound exhausted, not theatrical.

---

## 9.3 Orin Vey

**Age represented:** Seventy-two  
**Nature:** Self-aware Echo of the former master bellmaker  
**Role:** Guide, conspirator, witness  

### History

Orin trained Mira after Elias Vale died. He performed the first two tolls of Rian’s Morning Rite and failed to stop Mira from sustaining the Echo.

He remained near Bellwake for six years, trying to end the Stillnight. During his final visit to the tower, he left his personal tuning fork against the Bell mechanism and embedded a fragment of his procedural memory into the resonance. He died soon afterward outside the Stillnight.

His Echo therefore retains more continuity across resets than most.

### Personality

- dry;
- patient;
- guilty;
- willing to manipulate Rian for an outcome he believes necessary;
- honest once concealment is no longer useful.

### Arc

Orin begins by treating the playable Rian as the latest attempt. Over the game, his language shifts from “this version” toward “you.”

He wants the final toll even though it will end him.

### Voice direction

Low, unhurried, never whimsical. His humour is a defence against despair.

---

## 9.4 Ada Rowe

**Age represented:** Fifty-eight  
**Nature:** Echo of Bellwake’s seamstress  
**Role:** Custodian of the red scarf and the memory of Rian’s fear  

### Function

Ada remembers Rian as gentle, cold, easily frightened by storms, and embarrassed by fear.

Her version conflicts with Bram’s heroic memory.

### Truth she carries

Rian was afraid on the night of the fire.

Fear did not prevent him from returning to the tower.

### Voice direction

Soft without being fragile. She notices hands, fabric, posture, and small dishonesty.

---

## 9.5 Bram Holt

**Age represented:** Forty-six  
**Nature:** Echo of Bellwake’s blacksmith  
**Role:** Weapon upgrade, combat memory, custodian of the practice-sword grip  

### Function

Bram remembers Rian as stubborn, reckless, and repeatedly willing to train despite disliking violence.

### Truth he carries

Bravery was not Rian’s natural fearlessness. It was repeated action while afraid.

### Voice direction

Blunt, warm only through action, never sentimental unless he thinks no one noticed.

---

## 9.6 Nia

**Age represented:** Seven  
**Nature:** Echo of a possible future daughter Mira imagined but never had  
**Role:** Custodian of the wooden bird and embodiment of a future Mira has refused to enter  

### Function

Nia proves that the Stillnight does not only reconstruct the past. It also traps unrealized possibilities.

She sometimes calls Rian “Uncle” before either of them understands why.

### Awareness

Nia gradually understands that she was “supposed to come after.” She is frightened of ending but does not blame Mira.

### Canonical relationship to epilogue Nia

The child in the epilogue is a real human born years later. She is not the Echo reincarnated and does not carry its memories.

### Voice direction

Direct, observant, and calm in the unsettling way children can be. Do not make her speak like an adult philosopher in every line.

---

## 9.7 Elias Vale / The Ash Warden

**Elias’s relation:** Father of Mira and Rian; deceased five years before the fire  
**Ash Warden’s nature:** Defensive Echo assembled from Mira’s memory of Elias’s authority  
**Role:** First boss  

### Function

The Warden is designed to stop Rian from reaching Mira. It embodies the belief that copies should obey the purpose for which they were made.

It knows it is not Elias, which allows it to recognize immediately that Rian is not the original Rian.

### Arc

Rian defeats it without proving that he is the original son. He proves that an Echo can choose beyond its assigned function.

The Warden’s final act is to disobey Mira and give Rian the Bellkeeper’s Sigil.

### Voice direction

Measured, authoritative, emotionally contained. Never a roaring monster until brief combat exertion.

---

# 10. Visual and Audio Motifs

## 10.1 Dusk

The Stillnight sky is a fixed copper-purple dusk. Clouds move slightly, then repeat. No stars appear. The sun is always below the same roofline.

## 10.2 Fire and lanterns

- Orange flame represents held memory.
- White-gold light represents truth or release.
- Blue flame represents unstable reconstruction.
- Rian’s health and checkpoint systems use a small lantern flame.

## 10.3 Red scarf

The scarf appears in the flashback, Ada’s shop, the memento inventory, and the final approach to Mira.

## 10.4 Wooden bird

The bird represents a future that does not yet exist. Its wings are unfinished in the Stillnight version. In the epilogue, the real wooden bird has both wings completed.

## 10.5 The four-note motif

The score repeatedly uses a four-note phrase that stops before resolving.

- Music boxes play three notes and fail on the fourth.
- Memory Lanterns hum the first two.
- Mira’s battle theme distorts all four.
- The final toll supplies the resolving note.

## 10.6 Bells

Most Bell sounds inside the Stillnight are muffled, reversed, or cut short.

The final toll is the first full, clean Bell sound in the game.

---

# 11. Narrative-to-Gameplay Mapping

| Gameplay element | Canonical narrative meaning |
|---|---|
| Player health | Stability of Rian’s reconstruction |
| Memory Lantern checkpoint | Stored pattern used by Mira to rebuild him |
| Respawn | Destruction and reconstruction from a saved pattern |
| Enemy ash fragments | Unstable memory residue |
| Experience/progression | Rian integrating fragments without becoming controlled by them |
| Basic weapon | Bellkeeper’s ribbon blade, repurposed for defence |
| Upgrade | Bram fitting Rian’s old practice-sword grip to the blade |
| Dash/evade ability | Red scarf memento stabilizing Rian during abrupt movement |
| Memory sight/pulse | Wooden bird allowing Rian to perceive unrealized or suppressed paths |
| Boss state machines | Echoes shifting between assigned behavioural memories |
| Tower notes | Mira’s record of prior reconstructions |
| Final walk | Rian advancing through identities Mira attempts to impose |
| Final toll | Completion of the Morning Rite and end of compulsory reconstruction |

---

# 12. Script Notation

The following labels are used throughout the script.

- **SCENE ID:** Stable identifier for implementation.
- **LOCATION:** Required map or room.
- **TRIGGER:** Exact condition that starts the scene.
- **CONTROL:** Whether the player can move.
- **CAMERA:** Required framing or movement.
- **VISUAL:** Animation, lighting, or staging.
- **AUDIO:** Music and sound direction.
- **DIALOGUE:** Canonical spoken or displayed lines.
- **GAMEPLAY:** Required interactive sequence.
- **FLAGS IN:** State required before entry.
- **FLAGS OUT:** State written when complete.
- **OPTIONAL:** Canonical optional content. It may be skipped by the player but must not contradict the main path.

Dialogue punctuation may be adjusted for localization or voice-performance rhythm, but wording should remain semantically intact unless this file is revised.

---

# 13. Canonical Narrative State Flags

These names are recommendations for implementation. Equivalent code names are acceptable if behaviour remains identical.

```text
NEW_GAME
RIAN_AWAKE
MET_ORIN
LANTERN_01_LIT
RIBBON_BLADE_ACQUIRED
FIRST_REMNANT_DEFEATED
CHAPEL_EXITED
TITLE_REVEALED
VILLAGE_BRIEF_COMPLETE
ADA_MET
SCARF_RECOVERED
SCARF_MEMENTO_ACQUIRED
BRAM_MET
TRAINING_YARD_CLEARED
SWORD_GRIP_ACQUIRED
WEAPON_UPGRADED
NIA_MET
MUSIC_BOX_RESTORED
WOODEN_BIRD_ACQUIRED
THREE_MEMENTOS_COMPLETE
OLD_CHAPEL_OPEN
ASH_WARDEN_INTRO_SEEN
ASH_WARDEN_DEFEATED
BELLKEEPER_SIGIL_ACQUIRED
RESET_TRUTH_PARTIAL
ADA_FAREWELL_COMPLETE
BRAM_FAREWELL_COMPLETE
NIA_FAREWELL_COMPLETE
ORIN_TRUTH_COMPLETE
TOWER_ENTERED
TOWER_FRAGMENT_01
TOWER_FRAGMENT_02
TOWER_FRAGMENT_03
FIRE_MEMORY_COMPLETE
FULL_TRUTH_REVEALED
MIRA_CONFRONTED
MIRA_PHASE_01_COMPLETE
LAST_MEMORY_ENTERED
MIRA_PHASE_02_COMPLETE
FINAL_APPROACH_COMPLETE
THIRD_TOLL_RUNG
STILLNIGHT_ENDED
EPILOGUE_COMPLETE
CREDITS_COMPLETE
```

---

# 14. Full Canonical Script

---

## SCN-00 — Main Menu: The Unfinished Toll

**LOCATION:** Main menu background  
**TRIGGER:** Game launch  
**CONTROL:** Menu only  
**FLAGS IN:** None  
**FLAGS OUT:** None  

### Visual

A distant silhouette of the Bell Tower stands against a fixed dusk sky. A small chapel lantern burns in the lower foreground.

The title is not initially displayed. Only the menu options appear:

```text
NEW GAME
CONTINUE
SETTINGS
QUIT
```

When there is no save file, `CONTINUE` is disabled.

The Bell’s four-note motif plays but stops before its final resolving note.

### Idle detail

After thirty seconds without input, a faint figure appears behind the tower’s highest window. When lightning flickers, the window is empty.

### New game transition

On selecting `NEW GAME`, the screen fades to black.

**AUDIO:** One distant Bell strike begins, but its decay is unnaturally cut off.

**MIRA, distant and fragmented:**  
“Rian.”

A breath.

**MIRA:**  
“Open your eyes.”

---

## SCN-01 — Waking Beneath the Chapel

**LOCATION:** Lower Chapel — Wake Room  
**TRIGGER:** New game transition completes  
**CONTROL:** Disabled until indicated  
**FLAGS IN:** `NEW_GAME`  
**FLAGS OUT:** `RIAN_AWAKE`, `MET_ORIN`  

### Visual

Darkness. A small orange flame appears inside a cracked lantern beside Rian. Its light reveals him lying on the stone floor.

Rian inhales sharply and sits up.

Orin is seated on a low step several metres away. He has been waiting. His tuning fork rests across both hands.

### Camera

Begin close on the lantern flame. Pull back slowly until both Rian and Orin are visible.

### Dialogue

**ORIN:**  
“Easy. Breathe before you stand.”

Rian looks at his hands.

**RIAN:**  
“Where am I?”

**ORIN:**  
“Under the old chapel.”

**RIAN:**  
“Why?”

**ORIN:**  
“Because the Bell put you where it could still find you.”

**RIAN:**  
“I don’t understand.”

**ORIN:**  
“Good.”

A pause.

**ORIN:**  
“Understanding too quickly has not helped us.”

**RIAN:**  
“Us?”

Orin rises with effort.

**ORIN:**  
“Stand first. Questions after.”

### Gameplay

Display movement controls. The player gains horizontal control and can walk around the room.

When the player reaches Orin:

**RIAN:**  
“Who are you?”

**ORIN:**  
“Orin Vey. Bellmaker, once.”

**RIAN:**  
“Have we met?”

Orin looks directly at him.

**ORIN:**  
“Not in a way you would remember.”

Orin turns toward the next room.

**ORIN:**  
“Come. Your sister has been waiting.”

**RIAN:**  
“My sister?”

Orin continues walking.

**ORIN:**  
“Mira.”

Rian follows.

---

## SCN-02 — The First Memory Lantern

**LOCATION:** Lower Chapel — Lantern Room  
**TRIGGER:** Rian enters the room with Orin  
**CONTROL:** Enabled, then briefly disabled during activation  
**FLAGS IN:** `MET_ORIN`  
**FLAGS OUT:** `LANTERN_01_LIT`  

### Visual

A tall iron lantern stands at the room’s centre. Its glass is black. Several identical lanterns are built into wall recesses, all extinguished.

### Dialogue

**ORIN:**  
“Put your hand on the glass.”

**RIAN:**  
“It’s cold.”

**ORIN:**  
“It won’t remain that way.”

### Gameplay

Display interaction prompt. When the player interacts, Rian places his palm on the lantern.

The lantern flares orange. For one frame, the room appears burned and collapsed. It immediately returns to its reconstructed state.

**MIRA, close whisper:**  
“There you are.”

Rian pulls his hand away.

**RIAN:**  
“Who said that?”

**ORIN:**  
“Your sister.”

**RIAN:**  
“Mira is alive?”

**ORIN:**  
“Yes.”

**RIAN:**  
“Where is she?”

Orin looks upward. Dust falls from the ceiling despite there being no movement above.

**ORIN:**  
“At the Bell.”

**RIAN:**  
“Then take me to her.”

**ORIN:**  
“I intend to.”

A quieter line:

**ORIN:**  
“That has never been the difficult part.”

### Checkpoint function

The lantern becomes the active respawn point.

On inspection after activation:

> **MEMORY LANTERN**  
> The flame leans toward Rian even when the air is still.

---

## SCN-03 — The Ribbon Blade

**LOCATION:** Lower Chapel — Vestry  
**TRIGGER:** Player enters after lighting the Lantern  
**CONTROL:** Enabled  
**FLAGS IN:** `LANTERN_01_LIT`  
**FLAGS OUT:** `RIBBON_BLADE_ACQUIRED`  

### Visual

A narrow ceremonial blade lies inside an open wooden case. Faded funeral ribbons surround it.

### Dialogue

**ORIN:**  
“Take it.”

**RIAN:**  
“A weapon?”

**ORIN:**  
“A ribbon knife. It was made to cut cloth from burial wreaths.”

**RIAN:**  
“That sounds less reassuring.”

**ORIN:**  
“It was not designed for reassurance.”

The player takes the blade.

**ORIN:**  
“The chapel has stopped remembering what belongs here.”

**RIAN:**  
“You say that as if it happens often.”

**ORIN:**  
“I say most things that way.”

### Item acquired

> **RIBBON BLADE**  
> A narrow bellkeeper’s knife. Its edge was meant for cloth, not bone. The metal hums when held near the walls.

### Gameplay

Display attack controls. Allow the player to strike a hanging ribbon target before the door opens.

---

## SCN-04 — First Remnant

**LOCATION:** Lower Chapel — Broken Nave  
**TRIGGER:** Player crosses the centre of the room  
**CONTROL:** Enabled  
**FLAGS IN:** `RIBBON_BLADE_ACQUIRED`  
**FLAGS OUT:** `FIRST_REMNANT_DEFEATED`  

### Visual

A kneeling human-shaped silhouette is visible ahead. It repeats the motion of searching the floor.

As Rian approaches, its head turns too far. Its body tears into overlapping versions of itself and becomes a **Drifter**.

### Gameplay

First basic combat encounter. The Drifter has a small health pool and one clear attack.

### After defeat

The Drifter collapses into strips of ash and dim blue light.

**RIAN:**  
“Was that alive?”

**ORIN:**  
“Not enough.”

**RIAN:**  
“That isn’t an answer.”

**ORIN:**  
“It is the kind this place gives.”

Rian kneels near the ash. A fragment briefly shows a woman calling a name that cannot be heard.

**RIAN:**  
“What was it?”

**ORIN:**  
“A memory that forgot who it belonged to.”

---

## SCN-05 — Chapel Exit and Title Reveal

**LOCATION:** Chapel Exterior Overlook  
**TRIGGER:** Player opens the upper chapel door  
**CONTROL:** Disabled during reveal, then enabled  
**FLAGS IN:** `FIRST_REMNANT_DEFEATED`  
**FLAGS OUT:** `CHAPEL_EXITED`, `TITLE_REVEALED`  

### Visual

The door opens onto Bellwake.

The village lies below beneath a copper-purple dusk. Chimney smoke hangs motionless. The Bell Tower rises at the far end. Its clock reads 5:17.

A flock of birds hangs in the sky for a moment, then repeats the same short flight from the beginning.

### Dialogue

**RIAN:**  
“What time is it?”

**ORIN:**  
“Late.”

**RIAN:**  
“The clock says five.”

**ORIN:**  
“It has said five for twelve years.”

Rian turns toward him.

**RIAN:**  
“Twelve years?”

**ORIN:**  
“Do not trust the sky. It has been pretending to be evening longer than either of us should forgive.”

### Title

As player control returns and Rian takes his first step down the hill:

```text
UNTIL MORNING
```

The four-note motif plays again, still unresolved.

---

## SCN-06 — Village Square Briefing

**LOCATION:** Bellwake Village Square  
**TRIGGER:** Rian and Orin enter the square  
**CONTROL:** Disabled for opening exchange  
**FLAGS IN:** `TITLE_REVEALED`  
**FLAGS OUT:** `VILLAGE_BRIEF_COMPLETE`  

### Visual

The square contains a dry fountain, a stopped clock, and three roads:

- Ada’s lane;
- Bram’s forge and training yard;
- the narrow houses leading to Nia.

The road to the Bell Tower ends at a sealed stone arch marked with three empty recesses.

### Dialogue

Rian approaches the arch. It emits a low tone and rejects him with a pulse of light.

**RIAN:**  
“It knows me.”

**ORIN:**  
“It knows a name.”

**RIAN:**  
“What is the difference?”

**ORIN:**  
“At present, nearly everything.”

Orin touches one empty recess.

**ORIN:**  
“The tower door opens for Rian Vale.”

**RIAN:**  
“That’s me.”

**ORIN:**  
“That is what Mira calls you.”

Rian tightens his grip on the blade.

**RIAN:**  
“What am I?”

**ORIN:**  
“Unfinished.”

Orin indicates the three village roads.

**ORIN:**  
“Before the Bell began remembering you for everyone, three things held you clearly.”

**RIAN:**  
“Things?”

**ORIN:**  
“A scarf. A sword grip. A wooden bird.”

**RIAN:**  
“That does not sound like a person.”

**ORIN:**  
“No. People are more contradictory.”

**RIAN:**  
“And these will open the tower?”

**ORIN:**  
“They may help the tower recognize someone Mira did not design.”

**RIAN:**  
“You are avoiding the truth.”

**ORIN:**  
“Yes.”

A beat.

**ORIN:**  
“For now.”

### Objective

```text
RECOVER THE THREE MEMENTOS
1. Speak with Ada
2. Speak with Bram
3. Find the child in the narrow house
```

The canonical pacing order is Ada, Bram, then Nia. Level gates should encourage this order even if the village appears partly explorable.

---

## SCN-07 — Ada: A Memory of Fear

**LOCATION:** Ada’s Sewing Room  
**TRIGGER:** Player enters and approaches Ada  
**CONTROL:** Disabled during first exchange  
**FLAGS IN:** `VILLAGE_BRIEF_COMPLETE`  
**FLAGS OUT:** `ADA_MET`  

### Visual

Ada sits at a sewing table. Her needle repeatedly reaches the same point above the fabric and returns without piercing it.

Several unfinished red garments hang nearby.

### Dialogue

Ada looks up before Rian speaks.

**ADA:**  
“You still look cold.”

**RIAN:**  
“Do I know you?”

**ADA:**  
“You knew my door.”

She gestures for him to come closer.

**ADA:**  
“Your hand.”

**RIAN:**  
“Why?”

**ADA:**  
“His left thumb had a burn scar.”

Rian looks at his unmarked thumb.

**RIAN:**  
“Mine doesn’t.”

**ADA:**  
“No.”

**RIAN:**  
“You don’t seem surprised.”

Ada lowers her eyes to the fabric.

**ADA:**  
“I have had time to practise disappointment.”

Rian notices an empty hook by the door.

**RIAN:**  
“Orin said you had a scarf.”

**ADA:**  
“I had many.”

**RIAN:**  
“One of them remembered me.”

Ada’s needle stops looping.

**ADA:**  
“Red wool. Smoke along one end. Mira tied it around your neck before the fire reached the square.”

**RIAN:**  
“Where is it?”

**ADA:**  
“Caught in the Ashwood, where the road forgets whether it burned.”

**RIAN:**  
“Why haven’t you taken it?”

Ada stands and walks toward the threshold. Her body flickers. She cannot cross.

**ADA:**  
“This room is the only place anyone remembers me clearly.”

She steps back.

**ADA:**  
“Bring it home.”

### Objective

```text
FIND THE RED SCARF IN THE ASHWOOD
```

---

## SCN-08 — The Red Scarf

**LOCATION:** Ashwood Road  
**TRIGGER:** Player reaches the burned tree at the road’s end  
**CONTROL:** Enabled  
**FLAGS IN:** `ADA_MET`  
**FLAGS OUT:** `SCARF_RECOVERED`  

### Visual

The Ashwood alternates between living trees and charred trunks as the player moves. The red scarf is caught high on a black branch.

A **Husher** circles below, projecting fragments of whispered dialogue.

### Whisper fragments during encounter

**MIRA, fragment:**  
“Stay here.”

**RIAN, fragment:**  
“I’ll come back.”

**MIRA, fragment:**  
“Promise.”

The final word repeats and distorts.

### Gameplay

Defeat the Husher and traverse a short platforming path to reach the scarf.

When Rian touches it, the world briefly becomes rain-dark instead of fire-lit. A younger Rian hides beneath Ada’s table during a thunderstorm.

**YOUNG RIAN, memory:**  
“Don’t tell Mira.”

**ADA, memory:**  
“Tell her what?”

The memory ends.

### Item acquired

> **RED SCARF**  
> Red wool, smoke-stiffened at one end. It smells faintly of rain despite the ash.

---

## SCN-09 — Ada: Fear and Courage

**LOCATION:** Ada’s Sewing Room  
**TRIGGER:** Return with the scarf  
**CONTROL:** Disabled during exchange  
**FLAGS IN:** `SCARF_RECOVERED`  
**FLAGS OUT:** `SCARF_MEMENTO_ACQUIRED`  

### Dialogue

Rian places the scarf on Ada’s table.

Ada touches the burned end.

**ADA:**  
“He hated storms.”

**RIAN:**  
“Bram says I climbed the Bell Tower in them.”

**ADA:**  
“Both can be true.”

**RIAN:**  
“He says I was brave.”

Ada folds the scarf and holds it out.

**ADA:**  
“Fear is not the opposite of brave.”

Rian takes it.

**RIAN:**  
“Did I mean to come back for this?”

**ADA:**  
“Mira remembers that you did.”

**RIAN:**  
“And you?”

**ADA:**  
“I remember a frightened boy who went back anyway.”

The scarf wraps once around Rian’s arm and dissolves into a red thread of light around the lantern flame.

### Memento effect

Unlock the movement ability associated with the scarf, preferably a short grounded or aerial dash.

### Repeat inspection

> The red thread tightens when Rian is afraid and moves anyway.

---

## SCN-10 — Bram: The Wrong Grip

**LOCATION:** Bram’s Forge  
**TRIGGER:** Player approaches Bram after obtaining the scarf  
**CONTROL:** Disabled during first exchange  
**FLAGS IN:** `SCARF_MEMENTO_ACQUIRED`  
**FLAGS OUT:** `BRAM_MET`  

### Visual

Bram strikes the same unfinished piece of metal. Each impact produces sparks that reverse into the forge before falling.

### Dialogue

Bram holds out his hand.

**BRAM:**  
“Blade.”

**RIAN:**  
“Hello to you too.”

**BRAM:**  
“Blade.”

Rian passes him the Ribbon Blade. Bram tests its balance and returns it.

**BRAM:**  
“Hold it.”

Rian does.

**BRAM:**  
“Wrong.”

**RIAN:**  
“What is?”

**BRAM:**  
“Your grip.”

**RIAN:**  
“Then I’m not who you expected.”

**BRAM:**  
“Or I taught you poorly.”

Bram looks toward the abandoned training yard.

**BRAM:**  
“Your old practice grip is still out there. The rest of the sword burned.”

**RIAN:**  
“A wooden grip survived a fire?”

**BRAM:**  
“No.”

**RIAN:**  
“Then how—”

**BRAM:**  
“The Bell remembers badly.”

He points toward the yard.

**BRAM:**  
“Bring it back. We’ll see what your hand does when it has fewer excuses.”

### Objective

```text
CLEAR THE TRAINING YARD AND RECOVER THE PRACTICE-SWORD GRIP
```

---

## SCN-11 — The Training Yard

**LOCATION:** Burned Training Yard  
**TRIGGER:** Player enters the central ring  
**CONTROL:** Enabled  
**FLAGS IN:** `BRAM_MET`  
**FLAGS OUT:** `TRAINING_YARD_CLEARED`, `SWORD_GRIP_ACQUIRED`  

### Visual

Wooden training figures repeat old motions. One wears the rough outline of Elias Vale. A smaller figure mirrors him.

As the player approaches, the figures collapse into an **Anchor**, a slow armoured Remnant.

### Memory fragments during fight

**ELIAS, memory:**  
“Again.”

**YOUNG RIAN, memory:**  
“I hate this.”

**ELIAS:**  
“You can hate it after your feet are set.”

Later:

**YOUNG RIAN:**  
“I’m not good at this.”

**ELIAS:**  
“Good. Then you have something honest to practise.”

### Gameplay

Defeat the Anchor. Teach blocking, spacing, or charged attacks according to the final combat design.

Afterward, the practice-sword grip falls from the creature’s armour.

### Item acquired

> **PRACTICE-SWORD GRIP**  
> Worn wood shaped by a smaller hand. Several old dents have been sanded smooth and struck again.

---

## SCN-12 — Bram: What Bravery Was

**LOCATION:** Bram’s Forge  
**TRIGGER:** Return with the grip  
**CONTROL:** Disabled during exchange  
**FLAGS IN:** `SWORD_GRIP_ACQUIRED`  
**FLAGS OUT:** `WEAPON_UPGRADED`  

### Visual

Bram fits the wooden grip around the Ribbon Blade’s handle. The impossible join seals with a brief pulse from the Bell.

### Dialogue

**BRAM:**  
“You were afraid of pain.”

**RIAN:**  
“Ada said the same.”

**BRAM:**  
“You kept showing up anyway.”

**RIAN:**  
“She said I hated fighting.”

**BRAM:**  
“You did.”

**RIAN:**  
“Then why teach me?”

Bram tests the repaired grip.

**BRAM:**  
“Hating violence and being helpless are not the same thing.”

He returns the blade.

**BRAM:**  
“Your father taught you how to stand. I taught you how to get back up after you ignored him.”

**RIAN:**  
“Which one of you remembered me correctly?”

**BRAM:**  
“Neither.”

A beat.

**BRAM:**  
“Both.”

### Weapon upgrade

> **RIBBON BLADE — REMEMBERED GRIP**  
> A ceremonial blade held by the grip of a weapon Rian disliked and refused to stop practising with.

The grip becomes the second memento.

---

## SCN-13 — Nia: The Child After

**LOCATION:** Narrow House — Upper Room  
**TRIGGER:** Player enters after obtaining the first two mementos  
**CONTROL:** Disabled during first exchange  
**FLAGS IN:** `WEAPON_UPGRADED`  
**FLAGS OUT:** `NIA_MET`  

### Visual

Nia sits on the floor drawing a sunrise she has never seen. The room contains toys from different decades. A music box sits open with its key missing.

### Dialogue

Without looking up:

**NIA:**  
“You’re late.”

**RIAN:**  
“For what?”

**NIA:**  
“Meeting me.”

Rian crouches nearby.

**RIAN:**  
“Do I know you?”

Nia finally looks at him.

**NIA:**  
“Not yet.”

**RIAN:**  
“That is not how knowing someone works.”

**NIA:**  
“It is here.”

Rian notices the drawing.

**RIAN:**  
“What is that?”

**NIA:**  
“Morning.”

**RIAN:**  
“Who showed you?”

**NIA:**  
“You did.”

A pause.

**NIA:**  
“Or you were going to.”

She turns the music box crank. It clicks without playing.

**NIA:**  
“The key fell into the house next door. The door forgot where it belongs.”

**RIAN:**  
“And you want me to find it.”

**NIA:**  
“I want to hear the end of the song.”

### Objective

```text
FIND THE MUSIC-BOX KEY IN THE FOLDED HOUSE
```

---

## SCN-14 — The Wooden Bird

**LOCATION:** Narrow House and Folded House  
**TRIGGER:** Restore the music box and speak to Nia  
**CONTROL:** Enabled during puzzle, disabled for dialogue  
**FLAGS IN:** `NIA_MET`  
**FLAGS OUT:** `MUSIC_BOX_RESTORED`, `WOODEN_BIRD_ACQUIRED`, `THREE_MEMENTOS_COMPLETE`  

### Gameplay

The neighbouring house contains rooms reconstructed in the wrong order. The player uses the scarf dash and combat to reach a brass key.

On returning, Rian inserts the key into the music box.

The four-note motif plays. For the first time, the fourth note almost resolves, then slips out of tune.

### Dialogue

**NIA:**  
“She used to hum that.”

**RIAN:**  
“Mira?”

Nia nods.

**NIA:**  
“When she wondered what I would look like.”

**RIAN:**  
“Why would my sister imagine you?”

Nia considers this as if the answer should be obvious.

**NIA:**  
“Because I was supposed to come after.”

She takes a small unfinished wooden bird from inside the music box.

One wing is complete. The other is only roughly cut.

**NIA:**  
“She imagined you making this for me.”

**RIAN:**  
“Did I?”

**NIA:**  
“No.”

Nia holds it out.

**NIA:**  
“But when I asked, you wanted to.”

Rian accepts the bird.

**RIAN:**  
“Are you her daughter?”

**NIA:**  
“Only when she lets herself think past tonight.”

The wooden bird emits a pale line of light and joins the other mementos around Rian’s lantern.

### Item acquired

> **UNFINISHED WOODEN BIRD**  
> A gift remembered before it was ever made. One wing waits for a future that has not happened.

### Memento effect

Unlock Memory Sight or a similar pulse that reveals suppressed platforms, doors, or memory fragments.

---

## SCN-15 — The Three Contradictions

**LOCATION:** Village Square — Sealed Arch  
**TRIGGER:** Return to Orin with all three mementos  
**CONTROL:** Disabled during ritual  
**FLAGS IN:** `THREE_MEMENTOS_COMPLETE`  
**FLAGS OUT:** `OLD_CHAPEL_OPEN`  

### Visual

Orin asks Rian to place one hand against the sealed arch. The three mementos remain on or with him: the scarf as red thread around his arm, the practice grip fitted to the Ribbon Blade, and the wooden bird as pale light beside his lantern. Each sends a strand of memory into one of the three recesses.

The mementos do not disappear. Each projects a different outline of Rian:

- a frightened child beneath a table;
- a stubborn student raising a practice sword;
- an older uncle carving a toy in a future that never occurred.

The outlines overlap without aligning.

### Dialogue

**RIAN:**  
“They don’t agree.”

**ORIN:**  
“Good.”

**RIAN:**  
“Good?”

**ORIN:**  
“People rarely agree with themselves for long. That is how you know this is memory and not a story someone cleaned up.”

**RIAN:**  
“Which one is true?”

**ORIN:**  
“All of them.”

A beat.

**ORIN:**  
“Not completely.”

The wooden bird flickers.

**RIAN:**  
“That one never happened.”

**ORIN:**  
“No.”

**RIAN:**  
“Then why does it remember me?”

**ORIN:**  
“Memory is not a court. It does not care only for what happened. It also keeps what shaped us, what frightened us, and what we believed might come next.”

The sealed arch begins to open, revealing the road to the old chapel and Bell Tower.

**RIAN:**  
“What did these change?”

**ORIN:**  
“Mira built you from an answer.”

Orin looks at the conflicting projections.

**ORIN:**  
“We have made you a question.”

---

## SCN-16 — Road to the Old Chapel

**LOCATION:** Upper Bellwake Road  
**TRIGGER:** Player passes through the opened arch  
**CONTROL:** Enabled  
**FLAGS IN:** `OLD_CHAPEL_OPEN`  
**FLAGS OUT:** None  

### Environmental storytelling

The road shifts between three remembered versions:

1. a clean path from Rian’s childhood;
2. a burned path from the morning after the fire;
3. an overgrown real-world ruin visible in brief flashes.

Memory Sight reveals prior versions of Rian walking toward the chapel. They fade when approached.

### Optional Echo lines

First silhouette:

**PAST RIAN:**  
“Mira?”

Second silhouette:

**PAST RIAN:**  
“I know what you are doing.”

Third silhouette, almost inaudible:

**PAST RIAN:**  
“Please don’t make me wake up again.”

Rian stops after the third.

**RIAN:**  
“Orin.”

Orin does not answer over distance.

---

## SCN-17 — Ash Warden Introduction

**LOCATION:** Old Chapel — Bellkeeper Crypt  
**TRIGGER:** Rian enters the central arena  
**CONTROL:** Disabled until battle begins  
**FLAGS IN:** `OLD_CHAPEL_OPEN`  
**FLAGS OUT:** `ASH_WARDEN_INTRO_SEEN`  

### Visual

A tall armoured figure kneels before a cracked carving of the Morrow Bell. Its armour resembles a bellkeeper’s formal coat forged from black metal and ash.

The figure rises.

### Dialogue

**ASH WARDEN:**  
“You came farther than the others.”

**RIAN:**  
“Others?”

The Warden removes its helmet.

It wears Elias Vale’s face.

**RIAN:**  
“Father?”

**ASH WARDEN:**  
“No.”

A pause.

**ASH WARDEN:**  
“Wearing a face is not the same as being its owner.”

It looks at Rian’s mementos.

**ASH WARDEN:**  
“You should know that.”

**RIAN:**  
“Let me through.”

**ASH WARDEN:**  
“She made me from the part of our father she could still obey.”

The Warden draws a heavy bell-clapper blade.

**ASH WARDEN:**  
“I have one instruction.”

**RIAN:**  
“Keep me away from her.”

**ASH WARDEN:**  
“Do not let her lose you again.”

**RIAN:**  
“She already did.”

The Warden replaces its helmet.

**ASH WARDEN:**  
“Then stop making her remember it.”

### Boss title

```text
THE ASH WARDEN
MEMORY OF A FATHER
```

Battle begins.

---

## SCN-18 — Ash Warden Battle Dialogue

**LOCATION:** Same arena  
**TRIGGER:** Health thresholds and state changes  
**CONTROL:** Enabled  
**FLAGS IN:** `ASH_WARDEN_INTRO_SEEN`  
**FLAGS OUT:** None until defeat  

### At approximately 75% health

**ASH WARDEN:**  
“Every version believes it is the first.”

**RIAN:**  
“Every version was.”

### At approximately 50% health

The Warden breaks part of the floor and shifts into a more aggressive state.

**ASH WARDEN:**  
“You call this choice. I call it a pattern.”

**RIAN:**  
“Then why are you afraid of what I’ll choose?”

### At approximately 25% health

The Warden’s helmet cracks, exposing half of Elias’s face.

**ASH WARDEN:**  
“Turn back. She can make you gentle again.”

**RIAN:**  
“I am gentle.”

Rian raises the blade.

**RIAN:**  
“I am still not turning back.”

### On player death during this boss

Before the reset completes, the Warden’s voice carries through blackness:

**ASH WARDEN:**  
“She will make another.”

After all three mementos are acquired, Rian retains a flash of this line on respawn.

---

## SCN-19 — Ash Warden Defeat

**LOCATION:** Old Chapel — Bellkeeper Crypt  
**TRIGGER:** Boss health reaches zero  
**CONTROL:** Disabled  
**FLAGS IN:** `ASH_WARDEN_INTRO_SEEN`  
**FLAGS OUT:** `ASH_WARDEN_DEFEATED`, `BELLKEEPER_SIGIL_ACQUIRED`, `RESET_TRUTH_PARTIAL`  

### Visual

The Warden falls to one knee. Its armour splits and sheds ash. Elias’s face remains, but less precisely.

Rian does not deliver a killing blow. He lowers the blade.

### Dialogue

**RIAN:**  
“How many?”

The Warden understands the question.

**ASH WARDEN:**  
“Enough that she stopped naming them.”

**RIAN:**  
“Did any reach her?”

**ASH WARDEN:**  
“One stayed.”

Rian’s expression changes.

**RIAN:**  
“Then why am I here?”

**ASH WARDEN:**  
“It began to change.”

A pause.

**ASH WARDEN:**  
“She reset it too.”

**RIAN:**  
“Because it was not him.”

**ASH WARDEN:**  
“Because it was no longer the brother she remembered.”

The Warden removes the Bellkeeper’s Sigil from its chest.

**ASH WARDEN:**  
“She did not make you to choose.”

It offers the Sigil.

**ASH WARDEN:**  
“That may be the one thing you inherited from no one.”

Rian takes it.

**RIAN:**  
“You could still stop me.”

The Warden looks at its own hand.

**ASH WARDEN:**  
“Yes.”

It lets the hand fall.

**ASH WARDEN:**  
“I find I no longer wish to.”

The Warden collapses into ash. For one moment, Elias’s unarmoured silhouette stands behind Rian, unable to speak. It places a hand near Rian’s shoulder without touching him, then disappears.

### Item acquired

> **BELLKEEPER’S SIGIL**  
> An authority made from obedience. Its final command was disobeyed.

The path back to Bellwake opens. The Bell Tower gate is now unlocked.

---

## SCN-20 — Bellwake Before the Tower

**LOCATION:** Bellwake Village  
**TRIGGER:** Return after defeating the Ash Warden  
**CONTROL:** Enabled  
**FLAGS IN:** `ASH_WARDEN_DEFEATED`  
**FLAGS OUT:** Farewell flags as completed  

### Global visual change

The Stillnight is failing.

- Buildings flicker into ruins for longer intervals.
- NPC loops stop.
- The clock hands twitch forward by one minute, then back.
- The sky lightens imperceptibly near the horizon.

The player is strongly encouraged to speak with Ada, Bram, and Nia. The tower remains accessible even if the player refuses, but the canonical path includes all three farewells.

---

### SCN-20A — Ada Farewell

**TRIGGER:** Speak to Ada after boss defeat  
**FLAGS OUT:** `ADA_FAREWELL_COMPLETE`  

Ada is standing outside her doorway for the first time. She can now take one step beyond it before flickering.

**ADA:**  
“I knew you were not him.”

**RIAN:**  
“When?”

**ADA:**  
“When you asked permission to be afraid.”

**RIAN:**  
“Was he kind?”

Ada studies him.

**ADA:**  
“You are asking the wrong question.”

**RIAN:**  
“What should I ask?”

**ADA:**  
“Was he kind to me?”

A small smile.

**ADA:**  
“Yes.”

She adjusts the red thread around Rian’s arm.

**ADA:**  
“So are you.”

**RIAN:**  
“If the Bell rings—”

**ADA:**  
“I know.”

**RIAN:**  
“Are you afraid?”

**ADA:**  
“Of course.”

She returns to the doorway.

**ADA:**  
“Go anyway.”

---

### SCN-20B — Bram Farewell

**TRIGGER:** Speak to Bram after boss defeat  
**FLAGS OUT:** `BRAM_FAREWELL_COMPLETE`  

Bram has stopped hammering. The forge behind him is cold.

**BRAM:**  
“Warden?”

**RIAN:**  
“Gone.”

**BRAM:**  
“Good.”

A beat.

**BRAM:**  
“Shame about the armour.”

Rian almost smiles.

**RIAN:**  
“Was I brave?”

**BRAM:**  
“No.”

Rian waits.

**BRAM:**  
“You were scared. You went back.”

**RIAN:**  
“Ada said the same.”

**BRAM:**  
“Then Ada was right once.”

He checks the practice grip on Rian’s blade.

**BRAM:**  
“Do not swing this at your sister.”

**RIAN:**  
“She may not give me a choice.”

**BRAM:**  
“There is always a choice.”

He tightens the grip.

**BRAM:**  
“Usually several bad ones.”

---

### SCN-20C — Nia Farewell

**TRIGGER:** Speak to Nia after boss defeat  
**FLAGS OUT:** `NIA_FAREWELL_COMPLETE`  

Nia has completed the sunrise drawing. The sun is blank white because she does not know its colour.

**NIA:**  
“If you ring it, do I go away?”

Rian sits beside her.

**RIAN:**  
“Yes.”

**NIA:**  
“Do I get to be real first?”

Rian looks at the wooden bird’s unfinished wing.

**RIAN:**  
“You are real now.”

**NIA:**  
“That is not what I meant.”

A pause.

**RIAN:**  
“No. Not here.”

Nia absorbs this.

**NIA:**  
“Is she angry with me?”

**RIAN:**  
“Mira?”

Nia nods.

**NIA:**  
“She never comes to this room.”

**RIAN:**  
“I don’t think she is angry.”

**NIA:**  
“Then what?”

**RIAN:**  
“I think looking at you means looking past me.”

Nia leans against his arm.

**NIA:**  
“Tell her I wasn’t angry she never met me.”

**RIAN:**  
“I will.”

**NIA:**  
“And tell her to finish the other wing.”

---

## SCN-21 — Orin at the Tower Threshold

**LOCATION:** Bell Tower Gate  
**TRIGGER:** Player approaches with Bellkeeper’s Sigil  
**CONTROL:** Disabled during conversation  
**FLAGS IN:** `BELLKEEPER_SIGIL_ACQUIRED`  
**FLAGS OUT:** `ORIN_TRUTH_COMPLETE`, `TOWER_ENTERED`  

### Visual

The Sigil opens the gate. Beyond it, the Bell Tower interior is almost black.

Orin stops before crossing the threshold. His body flickers sharply.

### Dialogue

**RIAN:**  
“You knew about the others.”

**ORIN:**  
“Yes.”

**RIAN:**  
“You sent them here.”

**ORIN:**  
“Yes.”

**RIAN:**  
“And when they failed?”

**ORIN:**  
“I waited for the next one.”

Rian turns on him.

**RIAN:**  
“Was I ever a person to you?”

Orin does not defend himself immediately.

**ORIN:**  
“Not at first.”

A long pause.

**ORIN:**  
“That became harder to maintain.”

Orin raises the tuning fork.

**ORIN:**  
“The man who owned this died six years ago.”

**RIAN:**  
“Then you are—”

**ORIN:**  
“An Echo with good tools.”

He strikes the fork lightly. Several prior versions of Orin briefly overlap him.

**ORIN:**  
“I fixed one memory outside Mira’s resets. Just enough to remember the chapel. The mementos. The plan.”

**RIAN:**  
“You used me.”

**ORIN:**  
“Yes.”

**RIAN:**  
“Did you care what happened to me?”

Orin looks toward the Bell.

**ORIN:**  
“More each time.”

He lowers the fork.

**ORIN:**  
“That was the problem.”

**RIAN:**  
“Why can’t you come?”

**ORIN:**  
“The tower remembers only bellkeepers and blood.”

**RIAN:**  
“You were her teacher.”

**ORIN:**  
“I was also the man who rang the first two tolls.”

A beat.

**ORIN:**  
“It remembers my failure more clearly.”

Rian steps toward the threshold, then stops.

**RIAN:**  
“Are you afraid of ending?”

**ORIN:**  
“Very.”

**RIAN:**  
“And you still want me to ring it.”

**ORIN:**  
“Fear does not make a thing wrong.”

Rian glances at the red thread around his arm.

**ORIN:**  
“Do not forgive me quickly.”

**RIAN:**  
“I wasn’t planning to.”

A faint smile from Orin.

**ORIN:**  
“Good.”

Rian enters.

**ORIN:**  
“Make it matter.”

The gate closes between them.

---

## SCN-22 — The Tower Remembers

**LOCATION:** Bell Tower Interior  
**TRIGGER:** Player climbs through three memory chambers  
**CONTROL:** Mostly enabled; disabled for brief vignettes  
**FLAGS IN:** `TOWER_ENTERED`  
**FLAGS OUT:** `TOWER_FRAGMENT_01`, `TOWER_FRAGMENT_02`, `TOWER_FRAGMENT_03`  

The tower is both level and archive. Each chamber contains evidence that Mira has repeatedly studied and reconstructed Rian.

---

### Fragment 01 — The Lantern Wall

Dozens of extinguished Memory Lanterns line a circular room. Each bears a handwritten tag.

The player may inspect at least six.

> “He knew my name before I spoke.”

> “He did not remember the rain.”

> “He would not take the blade.”

> “He reached the square and asked for Father.”

> “He promised to stay.”

> “He changed his mind.”

When the sixth is inspected, a vignette plays.

A prior Rian stands opposite Mira.

**PAST RIAN:**  
“If I stay, will you stop changing me?”

**MIRA, younger projection:**  
“When you are yourself.”

**PAST RIAN:**  
“I am.”

The lantern is extinguished. The vignette vanishes.

Rian’s lantern flame shakes.

---

### Fragment 02 — The Reset Room

A room repeatedly reconstructs the same table setting. One chair remains empty.

Mira’s written notes appear on the walls as the player crosses:

> “Gentleness without obedience becomes distance.”

> “Courage leads him to the tower.”

> “Fear makes him ask why the sky does not move.”

> “Remove Orin before the square.”

> “Do not let him meet the child.”

At the final wall:

> “Again.”

The word repeats across every surface until Rian uses Memory Sight. The repetitions collapse into one line:

> “I do not know how to stop.”

---

### Fragment 03 — Previous Confrontation

A prior Rian and Mira stand in the Bell Chamber.

**PAST RIAN:**  
“You don’t miss me.”

**MIRA:**  
“Don’t.”

**PAST RIAN:**  
“You miss not losing me.”

Mira reaches toward the Bell rope.

**PAST RIAN:**  
“Mira, wait.”

White light consumes him before he can finish.

Current Rian remains standing in the same spot after the vignette ends.

**RIAN, quietly:**  
“No.”

He continues upward.

---

## SCN-23 — The Last Real Night

**LOCATION:** Bell Tower Memory Chamber / Playable flashback  
**TRIGGER:** Rian touches the central Bell-rope memory  
**CONTROL:** Enabled during most of the flashback  
**FLAGS IN:** All tower fragments  
**FLAGS OUT:** `FIRE_MEMORY_COMPLETE`  

### Transition

Rian’s lantern extinguishes. The UI disappears.

The world becomes a warm, real evening twelve years earlier. Colours are less saturated by magic. Background movement is natural. Clocks advance.

The player controls the original sixteen-year-old Rian.

---

### SCN-23A — Supper in the Bell Tower

Mira works beside the Bell mechanism. Rian enters carrying wrapped bread and soup.

**MIRA:**  
“You were told to stay home.”

**RIAN:**  
“You were told to eat.”

He places the food beside her.

**MIRA:**  
“Father never ate in the tower.”

**RIAN:**  
“Father died from being stubborn.”

Mira gives him a look.

**RIAN:**  
“Among other things.”

She almost laughs.

**MIRA:**  
“You should not joke about that.”

**RIAN:**  
“You do.”

**MIRA:**  
“I’m older.”

**RIAN:**  
“That is not the same as wiser.”

Thunder sounds. Rian flinches and pretends he did not.

Mira notices.

**MIRA:**  
“You can stay until it passes.”

**RIAN:**  
“I was already staying.”

**MIRA:**  
“You have school.”

**RIAN:**  
“Tomorrow.”

**MIRA:**  
“You say that as if tomorrow excuses everything.”

**RIAN:**  
“It has so far.”

A distant crash interrupts them.

---

### SCN-23B — Fire

A bell rope snaps somewhere below. Smoke rises through the floor.

**MIRA:**  
“The foundry.”

She runs to secure a counterweight. A burning beam falls and pins her leg.

### Gameplay

The player moves through smoke, uses a lever, and lifts the beam long enough to free Mira.

Rian supports her down the stairwell.

At the village square, Bram and several villagers struggle with buckets.

**BRAM, real memory:**  
“The lower ward is asleep!”

**VILLAGER:**  
“The alarm line’s gone!”

Everyone looks toward the burning tower.

Mira realizes what Rian intends.

**MIRA:**  
“No.”

**RIAN:**  
“They won’t wake.”

**MIRA:**  
“The stairs are burning.”

**RIAN:**  
“I know the other way.”

Mira grips his sleeve.

**MIRA:**  
“Someone else can go.”

Rian looks around. No one is close enough, uninjured enough, or familiar enough with the tower.

**RIAN:**  
“There isn’t time.”

**MIRA:**  
“You promised you would stay.”

Rian places the red scarf around her shoulders.

**RIAN:**  
“Until morning.”

**MIRA:**  
“Rian.”

He steps backward.

**RIAN:**  
“It isn’t morning yet.”

He runs toward the tower.

### Gameplay

A short, urgent climb through the burning tower. No enemies. Falling beams and collapsing floors create the challenge.

At the Bell rope, the player must hold the interaction input.

Rian pulls.

The Morrow Bell rings once, loud and real.

Across Bellwake, windows illuminate. The lower ward begins to evacuate.

The tower collapses around Rian.

White.

---

### SCN-23C — The First Two Tolls

Dawn. The damaged Bell stands beneath a pale sky.

Mira, bandaged and exhausted, kneels beside Orin.

Orin holds the tuning fork and explains only what is required.

**ORIN, living memory:**  
“First toll: call what remains.”

He pulls the rope.

The Bell rings. A vague human shape forms.

**ORIN:**  
“Second: let it speak and be witnessed.”

He pulls again.

The shape becomes Rian.

**RIAN’S FIRST ECHO:**  
“Mira?”

Mira rushes toward him but cannot fully touch him.

**MIRA:**  
“I’m here.”

Rian looks toward the village.

**RIAN’S FIRST ECHO:**  
“Did they get out?”

**MIRA:**  
“Most of them.”

Rian exhales.

**RIAN’S FIRST ECHO:**  
“Good.”

Mira studies his transparent hands.

**MIRA:**  
“You’re dead.”

Rian looks down.

**RIAN’S FIRST ECHO:**  
“I thought so.”

Orin reaches for the rope.

**ORIN:**  
“Third toll: release what was called.”

Rian understands.

**RIAN’S FIRST ECHO:**  
“Mira, you have to ring it.”

**MIRA:**  
“Wait.”

**RIAN’S FIRST ECHO:**  
“For what?”

**MIRA:**  
“Until I remember everything.”

**RIAN’S FIRST ECHO:**  
“You won’t.”

**MIRA:**  
“Then stay until I do.”

Orin reaches for the rope again. Mira seizes the Bellkeeper’s mechanism and locks the clapper before it completes its arc.

The second toll stretches into an impossible sustained note.

**ORIN:**  
“Mira, stop.”

The village begins rebuilding itself in light around them.

**ORIN:**  
“The Echo will decay.”

Mira holds Rian’s outline with both hands.

**MIRA:**  
“Then I will rebuild him.”

Black.

Current Rian’s lantern reignites.

---

## SCN-24 — Mira at the Bell

**LOCATION:** Bell Chamber  
**TRIGGER:** Rian enters after the flashback  
**CONTROL:** Disabled for confrontation  
**FLAGS IN:** `FIRE_MEMORY_COMPLETE`  
**FLAGS OUT:** `FULL_TRUTH_REVEALED`, `MIRA_CONFRONTED`  

### Visual

Mira stands with her back to Rian, one hand on the Bell rope.

She appears twenty-three. When the chamber flickers, her real thirty-five-year-old face and grey-streaked hair show beneath the projection.

Dozens of thin threads of light run from the Bell into the village below.

### Dialogue

**MIRA:**  
“You came back.”

**RIAN:**  
“You made sure I would.”

Mira turns.

**MIRA:**  
“You remember the fire.”

**RIAN:**  
“I remember him.”

**MIRA:**  
“You are him.”

**RIAN:**  
“No.”

Mira’s expression hardens.

**RIAN:**  
“I’m what happened after you refused to say goodbye.”

**MIRA:**  
“Orin.”

**RIAN:**  
“He showed me what you hid.”

**MIRA:**  
“He has been dead for six years.”

**RIAN:**  
“So have I.”

**MIRA:**  
“Don’t say that.”

**RIAN:**  
“How many times have I died since?”

**MIRA:**  
“You did not die. I restored you.”

**RIAN:**  
“You ended someone and made another who could not remember it.”

**MIRA:**  
“I kept every piece.”

**RIAN:**  
“No. You kept every piece that stayed where you put it.”

Mira approaches him.

**MIRA:**  
“The first Echo lasted minutes. It was already fading when Orin tried to ring the third toll. I found more memories. Ada’s. Bram’s. Father’s journals. Mine.”

**RIAN:**  
“And every time I became more accurate?”

**MIRA:**  
“Yes.”

**RIAN:**  
“Closer to what?”

Mira cannot answer immediately.

**RIAN:**  
“The moment before you lost me?”

**MIRA:**  
“The moment before you left.”

**RIAN:**  
“I went back to save people.”

**MIRA:**  
“You went back because I was in that tower. Because I needed you. If I had not—”

**RIAN:**  
“He chose.”

**MIRA:**  
“He was sixteen.”

**RIAN:**  
“So am I.”

Mira’s projected face flickers older.

**MIRA:**  
“Outside this tower, Bellwake is ash. The survivors left. Orin died. There is nothing waiting for us.”

**RIAN:**  
“There is a child in the narrow house.”

Mira looks away.

**RIAN:**  
“You imagined a daughter you might have had, then trapped her in a place where she could never grow.”

**MIRA:**  
“She is not real.”

**RIAN:**  
“Neither am I.”

A beat.

**RIAN:**  
“She still asked whether she gets to happen.”

Mira grips the rope.

**MIRA:**  
“If I ring the third toll, everyone here ends. Ada. Bram. Orin. The child. You.”

**RIAN:**  
“Everyone here is already ending.”

He looks at the lanterns below.

**RIAN:**  
“You only make us start over before you have to watch.”

**MIRA:**  
“I can fix this version.”

**RIAN:**  
“You keep killing the parts you cannot fix.”

Mira’s control slips. The threads of light tighten around Rian’s arms.

**MIRA:**  
“If I let morning come, you do not go somewhere better. There is no hidden door. You end.”

**RIAN:**  
“Then let me end once.”

**MIRA:**  
“I will not lose you again.”

Rian pulls free of one light thread.

**RIAN:**  
“You never stopped.”

Mira raises both hands. The Bell Chamber seals.

### Boss title

```text
MIRA VALE
KEEPER OF THE LAST NIGHT
```

---

## SCN-25 — Final Boss Phase One: The Bellkeeper

**LOCATION:** Bell Chamber  
**TRIGGER:** Confrontation ends  
**CONTROL:** Enabled  
**FLAGS IN:** `MIRA_CONFRONTED`  
**FLAGS OUT:** `MIRA_PHASE_01_COMPLETE`  

### Combat intent

Mira is trying to weaken and reset Rian, not kill him permanently.

Her attacks use:

- Bell-chain sweeps;
- light barriers;
- memory projectiles;
- short-range teleportation through lanterns;
- summoned Remnants;
- reset fields that briefly restore parts of the arena to earlier states.

Rian’s attacks break her control constructs and exhaust her. Hit reactions should not show blood.

### Dialogue at approximately 75% health

**MIRA:**  
“I can put you back before the chapel.”

She creates a Memory Lantern behind Rian.

**MIRA:**  
“You won’t be afraid.”

**RIAN:**  
“You mean I won’t know.”

### Dialogue at approximately 50% health

Mira tears the red scarf’s projection away briefly. Rian recovers it through gameplay.

**MIRA:**  
“I kept every piece of you.”

**RIAN:**  
“You kept every piece that stayed.”

### Dialogue at approximately 25% health

Mira’s real age appears more frequently.

**MIRA:**  
“Why is leaving the only thing every version learns?”

**RIAN:**  
“Because you built us from someone who came back for you.”

### Phase end

Rian destroys the central reset lantern. Mira falls to one knee.

Rian approaches, but the Bell rings without being struck.

Mira looks up, terrified rather than enraged.

**MIRA:**  
“You remember it wrong.”

**RIAN:**  
“I remember what happened.”

**MIRA:**  
“No.”

The chamber dissolves into their childhood home.

**MIRA:**  
“Then remember correctly.”

---

## SCN-26 — Final Boss Phase Two: The Last Memory

**LOCATION:** Reconstructed Vale Home / Burning Tower composite  
**TRIGGER:** Phase-one transition  
**CONTROL:** Enabled  
**FLAGS IN:** `MIRA_PHASE_01_COMPLETE`  
**FLAGS OUT:** `LAST_MEMORY_ENTERED`, `MIRA_PHASE_02_COMPLETE`  

### Visual

The arena cycles through:

- the siblings’ childhood room during a storm;
- Ada’s sewing room;
- the training yard;
- the tower on fire;
- the empty Bell Chamber after a reset.

Mira appears younger and uninjured. Multiple previous Rians appear as hostile Echoes.

### Opening dialogue

**MIRA:**  
“Choose one.”

Three prior Rians appear:

- one frightened and unarmed;
- one aggressive with a sword;
- one calm and willing to stay.

**MIRA:**  
“Gentle. Brave. Afraid. Angry.”

More versions appear behind them.

**MIRA:**  
“I can make any of them stay.”

**RIAN:**  
“That is why none of them were me.”

### Prior-Rian combat lines

These lines may repeat sparingly and should come from different positions in the arena.

**PAST RIAN 1:**  
“She needs us.”

**PAST RIAN 2:**  
“Outside is ash.”

**PAST RIAN 3:**  
“We can be what she remembers.”

**PAST RIAN 4:**  
“Morning is where we die.”

**PAST RIAN 5:**  
“Stay.”

### Mid-phase dialogue

At approximately 60% phase progress:

**MIRA:**  
“I remember every word you ever said.”

**RIAN:**  
“You remember them differently every time.”

At approximately 35%:

The room becomes the burning Bell Tower.

**MIRA:**  
“You promised.”

**RIAN:**  
“He did.”

**MIRA:**  
“You wear his face.”

**RIAN:**  
“I carry what he left.”

### Phase end

Rian defeats the final prior Echo. Mira unleashes a reset wave.

Rian blocks with the Ribbon Blade. The blade shatters. The practice grip remains in his hand.

All combat UI disappears.

Mira stands at the far end of a long, collapsing memory corridor beside the Bell rope.

---

## SCN-27 — The Final Approach

**LOCATION:** Collapsing memory corridor  
**TRIGGER:** Final boss combat ends  
**CONTROL:** Player can only walk forward, brace, and activate mementos  
**FLAGS IN:** `MIRA_PHASE_02_COMPLETE`  
**FLAGS OUT:** `FINAL_APPROACH_COMPLETE`  

### Design intent

This is not a third combat phase. The player advances while Mira attempts to force Rian back into simplified identities.

The three mementos activate in canonical order.

---

### Wave One — Fear

The corridor becomes Ada’s room during a storm. Rian’s child silhouette crouches beneath the table. Wind and Bell-light push current Rian backward.

**MIRA:**  
“You were afraid.”

The red scarf glows.

**ADA, memory:**  
“Fear is not the opposite of brave.”

Rian wraps the scarf around his hand and advances.

**RIAN:**  
“I know.”

The room breaks.

---

### Wave Two — Courage

The corridor becomes the training yard. The Ash Warden’s silhouette blocks the path. Previous Rians raise weapons behind it.

**MIRA:**  
“You always go back.”

The practice-sword grip glows in Rian’s empty hand.

**BRAM, memory:**  
“You were scared. You went back.”

Rian plants his feet and continues without a blade.

**RIAN:**  
“I know.”

The Warden lowers its weapon and disappears.

---

### Wave Three — The Future

The corridor becomes the narrow house. Everything beyond Rian is blank white, unremembered space.

Nia stands at the edge holding the unfinished bird.

**MIRA:**  
“There is nothing after this.”

The wooden bird glows. Its unfinished wing opens as light rather than wood.

**NIA, memory:**  
“You were going to meet me.”

Rian steps into the blank space.

**RIAN:**  
“I hope you still do.”

A path forms beneath his feet.

Mira’s light fails. Rian reaches her.

---

## SCN-28 — At the Rope

**LOCATION:** True Bell Chamber at dawn’s edge  
**TRIGGER:** Rian reaches Mira  
**CONTROL:** Disabled  
**FLAGS IN:** `FINAL_APPROACH_COMPLETE`  
**FLAGS OUT:** None until the toll  

### Visual

The false rooms fall away. Only the damaged Bell Chamber remains.

The first real line of dawn is visible through a crack in the wall.

Mira can no longer maintain her younger projection. She appears thirty-five, exhausted, with grey at her temples.

Rian’s lantern flame is very small.

### Dialogue

**MIRA:**  
“Tell me you are him.”

**RIAN:**  
“I can’t.”

**MIRA:**  
“Lie.”

**RIAN:**  
“You would hear it.”

Mira grips his shirt with both hands.

**MIRA:**  
“Then tell me you love me.”

Rian does not hesitate.

**RIAN:**  
“I do.”

**MIRA:**  
“How?”

**RIAN:**  
“As myself.”

Mira begins to cry quietly.

**MIRA:**  
“I don’t know how to do this.”

**RIAN:**  
“Neither did I.”

He places her hand on the rope.

**MIRA:**  
“When it rings, you disappear.”

**RIAN:**  
“I know.”

**MIRA:**  
“You promised you would stay until morning.”

Rian looks toward the light entering the chamber.

**RIAN:**  
“Mira.”

She follows his gaze.

**RIAN:**  
“It is morning.”

### Player interaction

A single prompt appears:

```text
HOLD TO RING THE THIRD TOLL
```

The player must hold the input. There is no alternate choice.

If the player waits, the following optional lines occur with long pauses:

**MIRA:**  
“I am afraid.”

**RIAN:**  
“So am I.”

After another pause:

**RIAN:**  
“We can still do it afraid.”

The prompt remains.

---

## SCN-29 — The Third Toll

**LOCATION:** Bell Chamber and dissolving Stillnight  
**TRIGGER:** Hold input completes  
**CONTROL:** Disabled  
**FLAGS IN:** Final prompt  
**FLAGS OUT:** `THIRD_TOLL_RUNG`, `STILLNIGHT_ENDED`  

### Visual and audio

Rian and Mira pull the rope together.

The Morrow Bell rings.

This is the first complete, undistorted Bell sound in the game.

The four-note musical motif resolves beneath it.

Light passes through Bellwake.

- Ada steps beyond her doorway and looks upward.
- Bram sets down his hammer.
- Orin closes his eyes and lets the tuning fork fall silent.
- The Ash Warden’s empty armour settles into dust.
- Nia adds a white sun to her drawing and waves toward the tower.
- Remnants stop moving and regain human outlines for one instant before dissolving.
- Every Memory Lantern opens and releases its flame.

The Stillnight peels away from the real ruins like ash in wind.

### Final sibling moment

Rian and Mira sit against the broken Bell frame as dawn enters.

Rian is becoming transparent. His lantern has gone dark.

**MIRA:**  
“I’m sorry.”

**RIAN:**  
“I know.”

She holds his hand. Her fingers pass through it slightly.

**MIRA:**  
“Will you remember me?”

Rian looks at her.

**RIAN:**  
“You’re the one who gets to remember.”

He gives a small, tired smile.

The rising sunlight passes over him.

Rian disappears without a burst or dramatic effect. His weight simply leaves Mira’s hand.

The red scarf’s thread, sword grip’s light, and wooden bird projection vanish with him.

Mira remains alone.

She cries, but does not reach for the mechanism to reverse the toll.

### Cut to black

The Bell’s natural decay continues through the blackout.

---

## SCN-30 — Immediate Epilogue: A Real Morning

**LOCATION:** Real Bellwake ruins  
**TRIGGER:** Bell decay ends  
**CONTROL:** Brief slow walking control may be granted, but no combat or interaction is required  
**FLAGS IN:** `STILLNIGHT_ENDED`  
**FLAGS OUT:** `EPILOGUE_COMPLETE`  

### Visual

Mira wakes on the real Bell Chamber floor.

The tower is ruined. Plants have grown through cracked stone. Dust lies undisturbed. Her body is thirty-five and weak from years of sustaining the Bell.

There are no Echoes, magic threads, or reconstructed buildings.

Beside her lies Orin’s real brass tuning fork, tarnished and still.

Mira picks it up.

She descends the tower slowly.

Outside, Bellwake is an overgrown ruin beneath a clear morning sky. A footpath leads toward distant inhabited land.

Mira stops where the village square once stood.

For a moment she looks back at the tower.

She turns away and walks toward the path.

No dialogue.

Fade to white.

---

## SCN-31 — Seven Years Later

**LOCATION:** Bellwake Memorial Garden  
**TRIGGER:** Fade from immediate epilogue  
**CONTROL:** None  
**FLAGS IN:** `EPILOGUE_COMPLETE`  
**FLAGS OUT:** `CREDITS_COMPLETE`  

### Visual

Morning sunlight.

The ruins have not been rebuilt into the old village. Instead, a small memorial garden occupies the former square. A modest new Bell hangs from a wooden frame.

Mira, now forty-two, adjusts the Bell rope.

A seven-year-old girl enters carrying a completed wooden bird. Both wings are carefully carved.

This is the real **Nia Vale**.

### Dialogue

**NIA:**  
“Is this one for everyone?”

**MIRA:**  
“This one is for my brother.”

Nia looks at the wooden bird.

**NIA:**  
“Did he make this?”

Mira takes the bird and runs a thumb over the finished wing.

**MIRA:**  
“No.”

**NIA:**  
“Then who did?”

Mira considers the answer.

**MIRA:**  
“A memory.”

Nia frowns.

**NIA:**  
“Memories can’t carve things.”

Mira hands the bird back.

**MIRA:**  
“No.”

She looks toward the sunrise.

**MIRA:**  
“But sometimes they change what comes after.”

Mira and Nia pull the smaller Bell rope together.

A clean morning Bell rings.

Birds rise naturally from the garden and continue beyond the frame without repeating.

### Final image

The completed wooden bird hangs beneath the Bell as the screen fades.

```text
UNTIL MORNING
```

Credits begin over the fully resolved four-note motif.

---

# 15. Canonical Respawn Script

Gameplay death is part of the story. Repetition must remain brief enough not to frustrate the player.

## Before the first memento

Screen darkens. Mira whispers one of the following:

- “Not yet.”
- “Come back.”
- “Again.”

Rian wakes at the last Memory Lantern with no spoken awareness.

## After one memento

Rian may briefly see the position where he died before the room reconstructs.

Possible line:

**RIAN:**  
“What was that?”

No answer.

## After two mementos

Possible line on respawn:

**RIAN:**  
“I was just—”

The thought is cut off as the Lantern completes reconstruction.

## After all three mementos

Rian retains the death memory.

First occurrence:

**RIAN:**  
“You brought me back.”

**MIRA, whisper:**  
“I always will.”

Second occurrence:

**RIAN:**  
“That does not make it the same life.”

Mira does not answer.

## During Ash Warden battle

The Warden may say during the death fade:

**ASH WARDEN:**  
“She will make another.”

## During Mira battle

Mira’s reset should not return the player to the chapel. Normal boss checkpoint behaviour is allowed, but the presentation should imply Rian is resisting a full reset with the mementos.

Possible restart line:

**MIRA:**  
“Why do you keep coming back?”

**RIAN:**  
“You taught me.”

Do not play a dialogue line on every death.

---

# 16. Canonical Optional and Repeat Dialogue

## 16.1 Orin in the village

### Before any mementos

**RIAN:**  
“You could explain now.”

**ORIN:**  
“I could.”

**RIAN:**  
“You won’t.”

**ORIN:**  
“You are learning quickly.”

### After the scarf

**ORIN:**  
“One memory.”

**RIAN:**  
“She said I was afraid.”

**ORIN:**  
“You were.”

**RIAN:**  
“You remember?”

**ORIN:**  
“I remember being told.”

### After the sword grip

**RIAN:**  
“Bram and Ada remember different people.”

**ORIN:**  
“They remember different rooms.”

### After the wooden bird

**RIAN:**  
“Nia never existed.”

**ORIN:**  
“She exists now.”

**RIAN:**  
“That is not an answer.”

**ORIN:**  
“You will find the Bell has made that sentence less useful.”

---

## 16.2 Ada repeat lines

### Before scarf return

**ADA:**  
“Do not pull the scarf from the branch. Lift it. The wool tears when frightened.”

### After scarf return, before boss

**ADA:**  
“Mira tied knots too tightly. She thought anything secure enough could be kept.”

### If inspected through Memory Sight

Ada’s room briefly reveals an empty, ruined shell.

**ADA:**  
“Do not look too long. I prefer the curtains.”

---

## 16.3 Bram repeat lines

### Before training-yard completion

**BRAM:**  
“Feet first. Blade second. Panic wherever it fits.”

### After weapon upgrade, before boss

**BRAM:**  
“A good grip does not make a good sword.”

**RIAN:**  
“What does?”

**BRAM:**  
“The hand letting go when it should.”

---

## 16.4 Nia repeat lines

### Before music-box restoration

**NIA:**  
“The house next door has two kitchens and no stairs. Do not believe the first ceiling.”

### After receiving the bird, before boss

**NIA:**  
“Do you think morning is loud?”

**RIAN:**  
“I don’t remember.”

**NIA:**  
“Then we can both be surprised.”

### If the player repeatedly inspects her sunrise drawing

**NIA:**  
“I keep changing the colour.”

**RIAN:**  
“Why?”

**NIA:**  
“No one here agrees.”

---

# 17. Canonical Environmental Text

The following inspectable details should be used where feasible. They may be shortened for UI constraints but should retain meaning.

## Lower Chapel

### Funeral ribbon case

> Most names have faded. One ribbon has been cut and tied again many times.

### Empty pew

> Dust covers every seat except one.

### Chapel clock

> The hands move while Rian watches, then return when he looks away.

## Bellwake Square

### Fountain

> The water reflects dawn. The sky above it does not.

### Public notice board

> FIRE DRILL — LOWER WARD  
> The drill was scheduled for the morning after the fire.

### Tower clock

> 5:17. The minute hand trembles but cannot leave.

## Ada’s room

### Unfinished coat

> Child-sized sleeves. Adult-sized shoulders. The garment cannot decide how old its wearer became.

### Mirror

> Rian’s reflection is delayed by half a second.

## Bram’s forge

### Hammer rack

> One space is labelled RIAN. The hook is too high for a child.

### Practice tally

> Thirty-seven marks. The final six were carved by the same impatient hand.

## Nia’s house

### Height marks

> The marks continue above the wall and across the ceiling.

### Family portrait

> Mira stands beside an empty space shaped like a child.

### Music-box inscription

> FOR WHEN THE NIGHT FEELS TOO LONG.

## Old Chapel

### Bellkeeper oath

> I WILL CALL THE LOST.  
> I WILL WITNESS THEM.  
> I WILL NOT KEEP THEM.

The final line has been scratched repeatedly.

## Bell Tower

### Mira’s ledger fragment

> Accuracy is not enough. He must want to stay.

### Another fragment

> If he changes, the memory was incomplete.

### Hidden fragment revealed by Memory Sight

> If he does not change, he is not alive.

This line is in Orin’s handwriting.

---

# 18. Item and Ability Text

## Ribbon Blade

> A narrow bellkeeper’s knife made to sever funeral ribbons after the final toll. It was never meant to prevent one.

## Red Scarf

> Mira tied it around Rian before the fire. Ada remembers his fear. The scarf remembers that he moved anyway.

## Practice-Sword Grip

> Rian disliked the lessons and returned to them. The grip cannot remember whether that made him stubborn or brave.

## Unfinished Wooden Bird

> A gift from an uncle to a child who did not yet exist. One wing waits for a future the Stillnight cannot create.

## Bellkeeper’s Sigil

> The Ash Warden’s authority. It opens a tower built to keep endings in their proper order.

## Orin’s Tuning Fork

> A bellmaker’s final attempt to leave one honest thought outside the reset.

## Memory Lantern

> Stores a stable pattern. It cannot store the experience of being replaced.

---

# 19. Boss Canon and Presentation Requirements

## 19.1 The Ash Warden

### Required states

```text
DORMANT
APPROACH
GUARD
BELL_BLADE_COMBO
CHARGE
GROUND_TOLL
STAGGERED
ENRAGED
DEFEATED
```

### Narrative rules

- It recognizes immediately that both it and Rian are Echoes.
- It never claims to be Elias.
- It fights because Mira assigned it a purpose.
- Its defeat is completed when it chooses not to continue.
- It gives the Sigil voluntarily.

## 19.2 Mira

### Required phase-one states

```text
CONTROLLED_IDLE
CHAIN_SWEEP
MEMORY_BOLT
LANTERN_TELEPORT
BARRIER
SUMMON_REMNANT
RESET_FIELD
EXHAUSTED
```

### Required phase-two states

```text
LAST_MEMORY_IDLE
SPAWN_PRIOR_RIAN
ROOM_SHIFT
FIRE_REWRITE
IDENTITY_WAVE
DESPERATE_RESET
DEFEATED
```

### Narrative rules

- Mira does not enjoy the fight.
- She repeatedly offers reset as safety.
- She becomes less controlled and more frightened as the fight continues.
- Rian’s attacks break constructs; they do not visibly cut her body.
- The combat ends before lethal force.
- The emotional climax occurs after the health bar disappears.

---

# 20. Cutscene Direction and Player Agency

## 20.1 Keep cutscenes short

Most dialogue scenes should remain under ninety seconds. The fire flashback and final sequence may be longer because they include player movement.

## 20.2 Use playable transitions

The player should retain control during:

- the walk from chapel to village;
- most memento recovery;
- tower climbing;
- the fire escape and Bell climb;
- the final approach to Mira;
- optional immediate-epilogue descent.

## 20.3 Skipping

On a first playthrough, major scenes may be paused and advanced but should not be accidentally skipped by the same button used for interaction.

After a scene has been viewed once, allow full skip from pause or a dedicated hold input.

Skipping must still set the correct story flags.

## 20.4 No false final choice

Do not display two options such as:

```text
RING THE BELL
STAY WITH MIRA
```

The story is about reaching the ability to make the final choice, not asking the player to overwrite Rian’s completed arc.

The final hold prompt gives the player physical participation without changing canon.

---

# 21. Narrative Pacing Targets

| Segment | Target first-play length |
|---|---:|
| Chapel tutorial | 8–12 minutes |
| Village and red scarf | 10–15 minutes |
| Bram and training yard | 8–12 minutes |
| Nia and folded house | 8–12 minutes |
| Old chapel and Ash Warden | 10–15 minutes |
| Farewells and tower climb | 8–12 minutes |
| Fire memory | 6–9 minutes |
| Mira confrontation and boss | 12–18 minutes |
| Final approach and ending | 7–10 minutes |

A skilled replay may be considerably shorter.

---

# 22. Story-Relevant Level Requirements

## 22.1 Lower Chapel

Must include:

- wake room;
- first Memory Lantern;
- Ribbon Blade case;
- first Drifter encounter;
- exterior overlook for title reveal.

## 22.2 Bellwake Village

Must make the Bell Tower visible from several locations.

The village should feel small enough that its people plausibly knew Rian, but layered enough to support revisits.

## 22.3 Ashwood

Must visibly alternate between rain memory and fire memory.

## 22.4 Ada’s lane

Ada’s inability to cross her doorway must be visually clear before she explains it.

## 22.5 Bram’s yard

The player should see training silhouettes before the Anchor forms.

## 22.6 Narrow House

The geometry may be impossible, but the player should understand the route after one observation. Confusion should serve atmosphere, not waste time.

## 22.7 Old Chapel

The Bellkeeper oath must be visible before the Ash Warden fight.

## 22.8 Bell Tower

The climb must visibly expose the number of prior reconstruction attempts without giving a precise total.

## 22.9 Final Bell Chamber

The first true dawn light must become visible only after Rian reaches the final approach.

---

# 23. Story-Relevant UI Requirements

## Main objective text

Objective language should remain direct and grounded.

Examples:

```text
FIND MIRA
RECOVER THE RED SCARF
RETURN TO ADA
CLEAR THE TRAINING YARD
RESTORE NIA’S MUSIC BOX
BRING THE MEMENTOS TO ORIN
REACH THE BELL TOWER
RING THE THIRD TOLL
```

## Boss names

```text
THE ASH WARDEN
MEMORY OF A FATHER
```

```text
MIRA VALE
KEEPER OF THE LAST NIGHT
```

## Save slot text

Before truth reveal:

```text
BELLWAKE — STILL EVENING
```

After truth reveal:

```text
BELLWAKE — TWELVE YEARS AFTER THE FIRE
```

After completion:

```text
MORNING
```

---

# 24. Canonical Ending Interpretation

The ending must leave the player with several simultaneous truths:

- The original Rian is dead and does not return.
- The playable Rian is not less worthy because he is reconstructed.
- Ending the Stillnight is a death for the conscious Echoes.
- Continuing the Stillnight would require repeated coercion, resets, and denial of change.
- Mira’s love is genuine even when it becomes harmful.
- Rian’s final act is both self-determination and care for Mira.
- Mira’s later happiness does not erase Rian or prove that grief was simple.
- The real Nia does not replace the Echo Nia. She represents a future that became possible only after Mira stopped keeping life at dusk.

The player should not leave believing:

- Rian was secretly alive;
- Mira imagined everything due to ordinary mental illness;
- the Bell transferred Rian into Nia;
- Orin engineered the fire;
- the Echoes were demons;
- Mira was redeemed because she became a mother;
- grief is solved by forgetting.

Mira remembers. She simply stops making memory the only place she is willing to live.

---

# 25. Credits Presentation

Credits roll over calm morning scenes from the memorial garden.

Possible background shots:

- the new Bell moving naturally in wind;
- the completed wooden bird;
- red flowers growing where Ada’s doorway stood;
- a child practising with a wooden sword, then putting it down to help another child;
- a seamstress’s red ribbon tied around the memorial frame;
- Orin’s tuning fork displayed beneath the Bellkeeper oath;
- the original Morrow Bell resting cracked rather than repaired.

Do not show Rian’s silhouette during or after the credits.

The final audio is birdsong and the natural decay of the memorial Bell.

---

# 26. Scope Protection

The following additions are outside the canonical base game and should not be introduced during initial development:

- a third boss;
- a secret villain;
- multiple endings;
- romance;
- open-world traversal;
- building or mining;
- procedural levels;
- a large loot system;
- a morality meter;
- a companion party;
- a surviving Rian clone;
- a post-credits supernatural threat;
- lore implying the Bell is one of many world-ending artifacts;
- sequel hooks that reverse the ending.

Additional optional rooms, enemy variants, accessibility dialogue, or environmental details are acceptable if they preserve pacing and canon.

---

# 27. Development Order Derived From the Script

The story should be implemented in vertical slices rather than writing all systems first.

## Slice 1 — Wake to title

Implement:

- SCN-00 through SCN-05;
- movement;
- first Lantern;
- Ribbon Blade;
- one Drifter;
- Chapel exit;
- title reveal.

## Slice 2 — Ada and the scarf

Implement:

- village square;
- Ada dialogue;
- Ashwood;
- Husher;
- first memento and movement ability.

## Slice 3 — Bram and combat depth

Implement:

- forge;
- training yard;
- Anchor;
- weapon upgrade;
- combat teaching.

## Slice 4 — Nia and memory geometry

Implement:

- narrow house;
- folded-house puzzle;
- music box;
- Memory Sight;
- third memento.

## Slice 5 — Ash Warden

Implement:

- old chapel;
- Bellkeeper oath;
- first boss;
- partial truth reveal.

## Slice 6 — Tower and flashback

Implement:

- NPC farewells;
- Orin threshold scene;
- prior-Rian fragments;
- playable fire memory.

## Slice 7 — Mira and ending

Implement:

- confrontation;
- both boss phases;
- final approach;
- third toll;
- both epilogue scenes;
- credits.

---

# 28. Change Log

## Version 1.0

- Established complete canonical story.
- Locked Rian as a conscious reconstruction rather than the original soul.
- Locked Mira as living final antagonist without external possession or hidden villain.
- Defined the Morrow Bell, three-toll Morning Rite, Stillnight, Echoes, resets, mementos, and Remnants.
- Defined all principal characters.
- Defined complete scene order, cutscenes, dialogue, boss transitions, ending, and epilogue.
- Locked one non-branching ending.
- Added implementation flags, environmental text, item text, respawn dialogue, level requirements, and scope constraints.

