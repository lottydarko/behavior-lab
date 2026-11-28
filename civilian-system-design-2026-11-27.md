# Civilian Life & Death — gang/civilian interaction design (Lotty dictation, Nov 27, 2026)

Core: citizens are mortal and gang members prey on them — but temperament is rolled PER PERSON on both sides. Nobody is uniformly aggressive; nobody is uniformly helpless.

## Gang side — intent is a per-member trait
- **Botherer** (most common): harasses — follows, shouts, shoves. Wants dominance, not property or blood.
- **Robber**: wants property. Picks a mark, makes a demand, takes, leaves. Violence is a tool, not the goal.
- **Killer** (rare — ambient crime tier law): will kill. Includes the "gasbag" mass-shooter tier at the far end.
- Aggression varies member to member inside the same crew: the crew's hothead and its calm one behave differently in the same event.

## Citizen side — response is a per-person trait
- **Comply**: hands over property, hands up, survives.
- **Flee**: runs — speed by body/age; elders and the burdened are slower.
- **Freeze**: stands, shakes, does nothing.
- **Fight back**: some citizens resist — fists, a carried weapon, or grabbing the robber. Class/body flavored: a dock worker fights differently than a clerk. A citizen can win — and a beaten gang member's crew remembers it.

## Armament matrix (Lotty, Nov 27)
Who has a gun is rolled per encounter, and it decides what the encounter even is:
- **Standard:** robber armed, civilian unarmed — the normal robbery.
- **Both armed** (every once in a while a civilian carries): the demand can become a standoff or a shootout — the robber must weigh the mark before pressing.
- **Reversal** (rare): robber unarmed, civilian armed — the robbery collapses or flips; the "victim" draws and the robber flees, freezes, or complies.
Civilian carry is uncommon but real; an unarmed robber works on bluff and numbers.

## WOMEN'S ARMAMENT LAW (Lotty, Nov 27, 2026)
His words: "don't make any women strong — they just get pepper spray every once in a while and if they have a weapon on the rare occasion besides pepper spray it has to be a pistol and a woman in leather only." Follow-up: "those are rebel girls."

- **No strong-citizen women.** The strong/physical citizen class (shove back, grapple, block) is male-cast only; women are never in the physical interaction cast.
- **Pepper spray is the women's weapon.** Some women carry it ("every once in a while") — a defensive item: short range, non-lethal, blinds/staggers briefly. In the matrix, a sprayed robber = the robbery collapses (a civilian-win route: she doesn't fight him, she ends him standing there rubbing his eyes).
- **The one armed exception: a woman in leather, with a pistol — rare. And those are REBEL GIRLS** (Lotty's naming): the leather class is a rebel presence in Kaluga — the underground inside the censorship state. Pistol only, rare occasion, no other armed women in the civilian population.

## Escalation chain
Harassment → can become robbery. Robbery resisted → can become violence. Violence → can become killing. Each step is a roll weighted by BOTH temperaments (hothead vs fighter escalates; calm robber vs complier ends at the demand). De-escalation is real: a robber who gets the goods leaves; a botherer whose mark fights back may back off.

## THE PLAYER AS MARK — HANDS UP (Lotty, Nov 27, 2026)
The player is not exempt from the robbery system: OPPORTUNITY reads him like any citizen (alone, dark, flashing value, outnumbered), and the hold-up arrives with NO warning — "our player doesn't know to expect this." The demand is HANDS UP (first-person kit hands rise — the comply state). From hands-up the player chooses: comply (lose valuables, live), run (the robber's aim rolls), or draw (the draw race). The awareness law cuts both ways: careless players get robbed.

## THE ROBBER LOOK + CAST (Lotty, Nov 27, 2026)
**Robbers wear BLACK MASKS** — the masked silhouette is the robber read (a masked man is a robbery beginning; the street learns it). **Robbers are MALE ONLY** — no female robbers; the criminal robber class casts male models exclusively. (The rebel girls remain their own separate armed faction — they are not "robbers" in this class sense.)

## THE MIRROR — GUN DOWN (Lotty, Nov 27, 2026, directed manually into the behavior-lab session)
His words in the session: "I don't see the gun down option in reaction to fight back." The fight-back branch carries a lethal win: **GUN DOWN — the citizen guns the criminal down.** Symmetric with the adverse reaction below: resistance can end with either body on the ground, rolled on temperament + the armament matrix (an armed citizen is who guns a robber down; the both-armed standoff is where it lives). Provenance: Lotty added this by hand in the Studio session — it was not in Muse's brief.

## THE ADVERSE REACTION — GUNNED DOWN + SCAVENGED (Lotty, Nov 27, 2026)
His words: "add one where the citizen gets gunned down as the criminals adverse reaction in case the criminal decides not to walk away and then they scavenge the citizen."

- When a citizen resists (fights back, sprays, draws) the criminal rolls the walk-away decision. **The adverse branch: he does NOT walk away — he guns the citizen down.** This is the escalation chain's darkest standard outcome: resistance answered with lethal force, per the temperament roll (killer-leaning and proud criminals roll it most; it is never the default — theft prefers bloodless, per the mob research).
- **Then they SCAVENGE the citizen.** The criminals loot the body — valuables, credentials, whatever the minted identity carried. Scavenging takes TIME: they linger at the scene, exposed — the greed window in which witnesses multiply, police can arrive, and a watching sleuth's heat report gets much worse for everyone.
- The body then persists per the death system; the scavenged state is visible (turned-out pockets, bag gone) — the street can read what happened here.

## Death and consequences
- Citizens die for real. A minted identity (face/fabric/voice, kept for life) ends — the body persists for a while, it is not a despawn puff.
- Witnesses react: flee, freeze, or report. Witnessed crime feeds the hidden heat via worldEventBus (existing law). Sleuths witnessing raises it more.
- The dead are noticed: crowds avoid the spot; radio can carry it (talk content hook).

## Frequency law (existing canon, governs all of it)
Intensity spread: harassment common, robbery uncommon, killing rare — severity and frequency trade off, and intense events never stack.

## RIVAL FACTIONS (Lotty, Nov 27, 2026)
His words: rebel girls "hold people up — and gangs also fight with each other — rival factions."

- **REBEL GIRLS HOLD PEOPLE UP.** The rebels are not decorative: the underground funds itself at gunpoint. Their hold-ups are rebel work — the instigation is ideology wearing opportunity's clothes. **TARGETS RESOLVED (Nov 27): they rob THE MONEY THAT MOVES — chip runners, OKO payroll couriers, and (the bravest) mob tribute in transit, the obshchak on wheels. NEVER citizens: the underground has a code, which is why half the street quietly loves them and the database file on them is thinner than it should be.**
- **GANGS FIGHT EACH OTHER.** Crew-on-crew violence runs in the open world WITHOUT the player: rival gangs meet, and the bother → violence chain fires between NPCs. The player can witness it, walk into it, pick a side, or rob the aftermath — the world does not wait for him.
- **THE FRAME IS A FACTION ECOLOGY.** Kaluga's armed powers — the mob, the street gangs, the rebel girls, and the state's own hands (police / OKO's people) — are rival factions with territory, instigation functions, and grudges. Their conflicts are simulated as world behavior (worldEventBus heat, witnesses, radio talk), not scripted set pieces — under the intensity spread law: faction fights are uncommon, never stacked.

## Where it plugs in
Behavior lives in crimeDirector.ts (intent/escalation) + pedestrianSystem.ts (citizen responses, death). Citizens' fight-back uses the shared weapon system when armed. This is a design note for a future lab session (or character-lab companion) — not yet briefed.
