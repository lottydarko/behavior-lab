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

## PLAYER HOLD-UP — HANDS UP (Lotty, Nov 27, 2026)
The robbers take the PLAYER too — and he never sees it coming:
- **NO EXPECTATION:** the player is a mark like anyone else (OPPORTUNITY reads him: alone, dark district, flashing value, outnumbered). No warning sting, no marker — a masked man is simply THERE, gun up. The awareness law applies to the player's own skin: careless players get robbed.
- **THE DEMAND: HANDS UP.** In first person, the kit hands RISE — the comply state, companion to the snatch (hands up = agency surrendered; the snatch = agency taken). The hands stay up while the robbery runs.
- **THE PLAYER'S CHOICES, made with his hands up:** comply (lose valuables, live, remember the faces), break and run (the temperament roll is now the robber's aim), or go for his own gun (the draw race — holster/draw states decide it). Every choice plays from the hands-up pose.
- Bench proof: the hold-up vignette gets a first-person variant — masked robber, the demand, the kit hands rising.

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
- **SOURCE:** `kit-reference/hands.ts` in this repo — the gloved first-person hands Lotty built with Google Studio, knuckle/finger articulation baked in. They are the design of record for FP hands. (Its `./textures` import refers to `kit-reference/textures.ts`, also included — wire it against the kit copy, not the engine's texture module.)
- **JOB:** bring the kit hands into this lab's first-person view and author **THE SNATCH** as a first-person animation on them, in two versions:
  - **THE TAP SNATCH** — hands at rest → the shoulder tap lands (camera micro-jolt; hands startle up, fingers splay, then curl) → seized.
  - **THE VAN SNATCH** — hands fly to the door frame and GRIP (knuckle curl on the frame, the articulation selling the strain) → pulled free → blackout (kidnap loading).
- **THE POINT:** the player's own hands are the last thing he controls, and they lose. The animation sells the loss of agency — no HUD, no prompt, just his hands failing.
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
