# STUDIO BRIEF — Behavior Lab (the Behavior Framework, built)

You are in the behavior laboratory for the city of Kaluga. On paper, the city already knows how to be alive: citizens with temperaments, gangs with appetites, watchers with orders. This lab is where that paper becomes behavior — first as staged scenes you can watch, then as the trigger logic that fires them in a living city.

The contract of record is **behavior-framework-2026-11-27.md** — read it first, with its source docs (sleuth-system-design, civilian-system-design, mob-design). Everything below serves that framework.

## Phase 1 — The vignettes (bench proofs, build these first)
Staged scenes on the lab bench, actors performing short scripted beats so the owner can judge the acting:
- **THE HOLD-UP** — criminal approaches a citizen, weapon out, demand; citizen draws from the response set (comply / flee / freeze / fight back / pepper spray if she's carrying).
- **THE SURROUND** — a gang pack drifts around a mark; botherer shoves; escalation one rung at a time.
- **THE STANDOFF** — both sides armed; the robber weighs the mark and can back down.
- **THE SQUARE-OFF** — two rival gang members meet; crew-on-crew, no player involved.
- **THE TAP** — a sleuth crosses the street, asks one awkward question, hand lands on the player's shoulder (the grab trigger made visible).
- **THE SCAVENGE** (added Nov 27) — the citizen resists (spray / fight back); the criminal rolls NOT to walk away and guns the citizen down; the crew then scavenges the body — looting takes real time, pockets turned out, crew exposed at the scene while witnesses react.
- **THE DRIVE-BY** (added Nov 27) — a car slows to match the target's pace (THE TELL), passenger leans, one ~4-second burst window, car accelerates out. Judge it on one thing: did the slow-down read? Design: behavior-framework doc, DRIVE-BYS section. (The kidnapped scene's contents — INSIDE THE PROGRAM — are also filed in the sleuth doc; Phase 2 reference.)

## WEAPON SELECTION + GRIP + ANIMATION (Lotty, Nov 27, 2026 — applies to ALL vignettes)
The vignettes play ARMED, correctly:
- **SELECTION IS DATA:** every actor spawns with the weapon its class dictates — the class weapon table already in this tree (guards → carbine, mob enforcers → full-auto, heavy/brute → shotgun; sleuths → pistol, drawn from holster). No actor carries a weapon its class wouldn't.
- **GRIPS ARE CORRECT:** support hand on the handguard for two-hand profiles, one-hand for the mob profile, per the archetype animation matrix (ARCHETYPE-ANIMATION-STYLES in this pack). A wrong grip fails the vignette.
- **THE ANIMATIONS PLAY:** holster → draw → carry → aim → fire → low-ready → reload, per archetype flavor — the hold-up begins with a DRAW, the standoff breathes at low-ready, the surround's guns come up together. The gun-handling set is behavior: the draw is the tell, the holster is the all-clear.
- Bench actors are the engine's current cast (placeholder bodies, owner's ruling); production weapon-states on the new bodies remain the agy line — this lab proves selection, grip, and animation as behavior.

## THE AMBUSH SNATCH — FIRST PERSON (Lotty, Nov 27, 2026 — his correction: keep it simple)
It is simply a fast ambush, four beats, no choices, no negotiation:
1. **THE AMBUSH** — the player never sees it coming; there is no time to expect anything.
2. **ONE HAND FIRST — FOR A SECOND, AT THE LAST MINUTE** — pure instinct: ONE of the player's hands flies up as the crew is already on him. Only one — the body doesn't even finish the gesture.
3. **THE OTHER HAND IS PULLED UP** — the second hand does NOT rise on its own: a crew hand seizes it (WRIST/MID-FOREARM, the GRAB POINTS set) and PULLS it up into place. Then the first hand is grabbed too. Both hands end up held UP BY THEIR GRIP, not by him.
4. **CARRIED, THEN YANKED AND THROWN IN** — **TWO carriers, one on each arm** (Lotty, Nov 27, 2026): each crew member takes one of his raised hands/arms and they half-carry him — feet scrambling and dragging between them, his hands held up on BOTH sides, straining against their grips — then the yank: swung off his feet and thrown into the van, just like it is. Blackout: kidnap loading.
**CAMERA LAW for the drag:** there is NO single primary dragger in front — a lone dragger would put his turned BACK in the player's face for the whole beat and hide the action. Two flank carriers keep faces in profile, both seized hands in frame, and the street visible ahead. This two-carrier staging is the law for the drag in first person AND in the ambient NPC van snatches.
**HAND CHOREOGRAPHY IS THE PUNCH-UP (Lotty, Nov 27, 2026):** one hand first (his), the other pulled up (theirs), dragged, yanked. The asymmetry is what sells it — a man whose own body only got halfway through protecting him before other people's hands finished the shape.
The whole thing takes seconds. Do NOT build a comply/run/draw decision menu into this beat — the speed IS the design: the player's hands get one second of instinct before someone else owns them.

## THE ROBBER LOOK + CAST (Lotty, Nov 27, 2026)
Robbers wear **BLACK MASKS** and are **MALE ONLY** — no female robber models in any vignette or system. (Rebel girls are a separate faction, not the robber class.)

## GRAB POINTS — ROBBERS' HANDS ON ARMS (Lotty, Nov 27, 2026)
When a robber (or sleuth, or van crew) takes hold of the player or a citizen, the grab is PHYSICAL — hands close on the ARM, at the right points:
- **THE GRAB-POINT SET (named anchors on the arm):** WRIST (controls the hand — and any weapon in it), MID-FOREARM (the yank point for a snatch/pull), ELBOW (steering), UPPER ARM (the escort/control hold).
- **THE CONTROL PATTERN:** a real taking is TWO-POINT — one hand at the wrist, one at the upper arm. That pairing is what "held" looks like; a single loose hand on a sleeve is a failed grab and fails the vignette. The van snatch = forearm/wrist yank, both crew hands committed.
- **PUNCH UP THE ROBBERS' HANDS:** fingers wrap the arm's actual radius (curl matched to the limb, palm in contact, thumb placed), no clipping through the arm, no hovering. The grip must read at vignette distance AND in first person — in the FP snatch, the player watches the robber's hands close on his own arms; that contact is the shot.
- Applies to: the tap/grab, the van snatch, hold-up escalations where the mark is seized, and citizen grabs in the scavenge/standoff outcomes.

## FIRST-PERSON SNATCH — THE KIT HANDS (Lotty, Nov 27, 2026 — built in THIS lab, his ruling)
The kidnaps are experienced in first person, through the player's own hands:
- **SOURCE:** the hands from THE WEAPONS FPS ENGINE — the gloved first-person kit hands the weapons engine drives (Lotty, Nov 27: "it should be an animation using hands from the weapons fps engine"). Copy of record in this repo: `kit-reference/hands.ts` (knuckle/finger articulation baked in; its `./textures` import refers to `kit-reference/textures.ts`, also included — wire it against the kit copy, not the engine's texture module). The snatch animations (tap, van, ambush) are authored ON these hands — no substitute hand model.
- **JOB:** bring the kit hands into this lab's first-person view and author **THE SNATCH** as a first-person animation on them, in two versions:
  - **THE TAP SNATCH** — hands at rest → the shoulder tap lands (camera micro-jolt; hands startle up, fingers splay, then curl) → seized.
  - **THE VAN SNATCH** — hands fly to the door frame and GRIP (knuckle curl on the frame, the articulation selling the strain) → pulled free → blackout (kidnap loading).
- **THE POINT:** the player's own hands are the last thing he controls, and they lose. The animation sells the loss of agency — no HUD, no prompt, just his hands failing.
- **PUNCH UP THEIR HANDS TOO (Lotty, Nov 27):** the grabbers' hands get the same quality pass as the player's — fingers wrapping his wrists/forearms at the grab points, real contact, real strain (per GRAB POINTS). The shot is two hand performances meeting: his rising, theirs closing.
- **PROOF:** both snatches playable in the lab's FP view; fingers articulate through the whole timeline; hands never clip the camera.

## THE SLEUTH LOOK (Lotty, Nov 27, 2026 — his in-session order, filed here)
Sleuth actors wear **black fedora hats and black trenchcoats** — the watcher silhouette in every vignette (the tap, the tail, the van crew). Design note: the look is common Kaluga street dress, so the silhouette alone is never the tell; faces and behavior are.

## VIGNETTE 9 — THE TAIL (Lotty, Nov 27, 2026)
THE FOLLOW METHODOLOGY, staged so it can be judged: a watcher trails the player figure across the bench street — cover discipline (kiosk, shelter, pillar, crowd), a cover activity at every stop (window, phone, poster), and the queue join: the player figure lines up at the bus stop and the watcher takes a place **a couple of spots back**. Then the two turns: the slow turn finds nobody; the quick turn catches the mid-blend glimpse. Design: sleuth doc, THE FOLLOW METHODOLOGY.

## VIGNETTE 8 — THE VAN (Lotty, Nov 27, 2026, added in-session)
DRIVE-BY KIDNAPPING: a van matches the target's pace (the same tell as the drive-by), sliding door opens, hands pull him in, gone in ~4 seconds. Stage it twice: once on an NPC (the world teaching the mechanism) and once as the player's read — judged on whether the pace-matching van reads as danger before the door moves. Design: sleuth doc, DRIVE-BY KIDNAPPING.
Each vignette is a named bench view, replayable, day/night.

## Phase 2 — Instigation core (crimeDirector)
- Implement the instigation functions as data + evaluators in crimeDirector.ts: SYSTEM (sleuths: heat + tail), OPPORTUNITY (criminals: temperament + vulnerability read), LAW (police: detection + witnessed crime), FACTION (grudges/territory between crews), REBEL (hold-ups as faction income).
- Hidden heat on worldEventBus (never HUD), witness reporting, intensity spread law enforced (rare, never stacked).
- Sleuth ladder wired to the tap: tail → questions → grab → kidnap-loading hook (the cutscene itself is content for later; wire the trigger and the blackout call).

## Builder's Notes
- Files you own: src/sim/crimeDirector.ts (the rewrite), src/sim/worldEventBus.ts (heat channels only).
- REFERENCE ONLY this phase: pedestrianSystem.ts, humanCharacter.ts, sharedWeapon.ts. **Sequencing law:** pedestrianSystem is being rebuilt in parallel for the new GLB bodies — do NOT fork behavior into it here; pedestrian-side behaviors are Phase 3, after the bodies land, and will be briefed separately. Vignettes use the bench's own staging actors, not the production pedestrian system.
- Frozen: SHARED_WEAPON_SPEC numbers, the rig interface (createRiggedHuman/applyHumanPose), bus event names already in use.
- Proof owed: the five vignettes playable from the bench + a frame-cost line with the instigation evaluators live at the 314-agent cap + three-line report.
