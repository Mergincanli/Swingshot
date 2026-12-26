# Melee
Game: GunZ: The Duel
Reference version: IJJI
Confidence: Medium
Status: draft

Researched 2026-12-26. This doc says what the melee attacks do: which attacks each weapon has, what space they hit, when the hit happens, what it does to the target, and how launch, lunge and charged slash work.

No source opened is the `IJJI` build itself. Most numbers come from public source code of two later copies. The ijji guide of 2007 (S5) and other guides confirm what the attacks do, and two of them print damage and delay values that match the code, but for two delays in one of them. No period source gives a reach or an angle in numbers, and the few times they name are rough. Confidence is Medium by the rule in `_conventions.md` for Code from another build.

- Evidence tags follow `_conventions.md`. Version labels follow [versions.md](../versions.md).
- Code was read in two repositories. Every claim from code carries the repository's build, not `IJJI`:
  - **R1, `PS-RG` fork:** fxpgunz/gunz-1.0, a fork of Open GunZ, which is a fork of Refined Gunz (`L10` base).
  - **R2, `L15` mod:** rafadsm/Gunz1.5, the 1.5 source with one maintainer's later additions.
- R1 and R2 both descend from MAIET's code, so they count as one source. A rule is Verified only when a page written from play says the same as the code.
- R1 has a room setting called "vanilla mode", on by default. Everything below describes R1 with that setting on. What changes with it off is under Version differences.
- S5 calls itself an `IJJI` guide, but its equipment section, with the weapon tables and the number of slashes, was finished in 2006, when the guide was still about `INT`. Its author says the same rules apply to both. Claims from that section are marked S5 (`INT`, kept for `IJJI`).
- Code is cited as (file, function) and was read on 2026-12-26. Korean developer notes are given in my own translation.
- Animation lengths and the distance an attack carries the attacker come from the client's animation files, which only R2's repository holds. They are therefore tagged Code; `L15` mod, and nothing in R1 confirms them. Lengths are at the game's normal speed of 4,800 ticks per second. Distances are my own calculation from the movement of the feet in the files, which is what the game uses, rounded to 5 units.
- Units are the game's own. Developer notes in the lunge code treat 100 units as 1 metre. A character is 180 units tall in the hit tests.
- "Arithmetic" marks a number I worked out from code values. It is not stated in the code.
- Player names: "massive" is the charged slash, "flip" or "uppercut" is the launch, "recoil", "block stun" or "stagger" is the stun an attacker gets from being blocked.

## Production Brief

1. A slash hits every enemy inside one fixed shape at one instant; the blade is not traced. The shape is measured from a point 100 units in front of the attacker at half body height, and reaches the weapon's range from there: 220 units for a sword or kodachi, 160 for a dagger. The target must also be within 60 degrees of straight ahead, with no map wall between. Looking up or down does not change it. [Code; `PS-RG` fork + `L15` mod]
2. Sword and kodachi have a ground string of up to four slashes. The next slash comes out only if the previous one has finished and slash was pressed again. [Four for a sword: Verified; S6 (version unclear) + code. Four for a kodachi, and the rest: Code; `PS-RG` fork + `L15` mod. S5 (`INT`, kept for `IJJI`) disagrees: three for a sword, five for a kodachi]
3. Every slash of a string does the same damage, the weapon's damage value, at any distance inside the shape. [Code; `PS-RG` fork + `L15` mod. S1 disagrees for the last kodachi slash]
4. A sword hits hardest, a kodachi is weaker and faster, a dagger is weakest. Shop swords do 15 to 24 damage with a delay value of 329 to 359, kodachi 14 to 18 with 260 to 290, daggers 8 to 14 with 346 to 366. [Verified; S5 (`INT`, kept for `IJJI`), S7 (2005) + code, `PS-RG` fork + `L15` mod]
5. A ground slash stops the character, except for the step built into its animation, 55 to 115 units with a sword or kodachi. A dagger stab leaves the legs free to run, jump and dash. [Verified; S2, S8 (`PS`) + code, `PS-RG` fork + `L15` mod. Length of the step: Code; `L15` mod only]
6. A slash that hits stops the target, stuns it for 0.33 s and pushes it away from the attacker. A slash that is blocked from the front does no damage, gives the blocker a charged slash that must be used within 1.0 s, and stuns the attacker for 1.0 s if the attacker is within about 200 units; from further away the attacker is not stunned. [Block result: Verified; S5 (`IJJI`), S6, S8 (`PS`) + code. No stun from further away: Verified; S17 (2007) + code. Push and the blocker's 1.0 s: Code; `PS-RG` fork + `L15` mod. Stun lengths: Code; `L15` mod only]
7. Holding slash through the first slash or stab charges the weapon; every melee weapon can do it. The charge takes about 1.73 s and keeps for 15 s. The next slash is then a charged slash. [Verified that all melee weapons charge: S5 (`IJJI`), S6 + code. Numbers: Code; `PS-RG` fork + `L15` mod]
8. A charged slash hits everyone within 300 units in all directions, 0.3 s after it starts on the ground or 0.2 s in the air. Damage falls with distance from 3 times the weapon's damage to 0.9 times, and the target is stunned for 1.2 s. A block stops it only if the blocker's aim and the attacker's aim point against each other, up and down included, so an attacker who has turned away goes through a block. [Extra damage, stun and turning through a block: Verified; S5 (`IJJI`) for the first two, S10, S11, S17 (2007) + code. Numbers: Code; `PS-RG` fork + `L15` mod. Stun length: Code; `L15` mod only]
9. Alt attack on the floor with a sword or kodachi is a launch. It does no damage, cannot be blocked, reaches about 200 units and throws the target up. A jump press in the last 0.5 s of the 0.67 s rise lets the target recover in the air; without it the target falls, lies down for 1.0 s and needs another 1.0 s to stand up. A slash that hits during the rise ends the rise and makes recovering harder: only a jump press from just before the hit still counts. [Verified; S5 (`IJJI`), S8 (`PS`) + code. The slash: Verified; S3, S17 (2007) + code. Numbers: Code; `PS-RG` fork + `L15` mod. Length of rise and of standing up: Code; `L15` mod only]
10. Alt attack on the floor with a dagger is a lunge. It cannot be blocked, does 1.5 times the weapon's damage, reaches 600 units in a cone that narrows with distance, and knocks the target down. The same jump press recovers. [Verified; S5 (`IJJI`), S8 (`PS`) + code. Numbers: Code; `PS-RG` fork + `L15` mod]

Not established: whether `IJJI` used the numbers for reach, angle and time; how many slashes its strings had; whether its animation files were the same as those in the `L15` mod; whether the last kodachi slash did double damage on `IJJI`; what the large sword and dual dagger did there.

## What this system covers

Covered: the attacks of sword, kodachi, large sword, dagger and dual dagger; the space, moment and effect of each hit; the damage rules; charging; launch and lunge, including what happens to the target.

Not covered:
- which action interrupts which attack, the input buffers, the length of every slash and recovery, and the shortest gap between two slashes that other players' games accept: [animation-cancel.md](animation-cancel.md)
- what a block is, how long it lasts and what it stops besides melee: [blocking.md](blocking.md)
- run and dash speeds, wall moves and the wall hang: [movement.md](movement.md)
- whose computer decides that a slash hit: [hit-registration.md](hit-registration.md)
- guns: [ranged.md](ranged.md)

| Weapon | Slash | Alt attack on the floor | Can block |
|---|---|---|---|
| Sword | ground string of four, one air slash | launch | yes |
| Kodachi | ground string of four, one air slash | launch | yes |
| Large sword | ground string, one air slash | none in the code (rule 39) | no in the code (see [blocking.md](blocking.md)) |
| Dagger, dual dagger | single stab, on the floor or in the air | lunge | no |

[Verified for sword, kodachi and dagger: S2, S5 (`IJJI`), S19 (`INT`) + code; the number of slashes as in rule 1. Large sword and dual dagger: Code; `PS-RG` fork + `L15` mod. ZMyCharacter.cpp: OnShotMelee, ProcessGadget, ProcessGuard]

In the code sword, large sword and kodachi are called "katana", "great sword" and "double katana".

## Rules

### Slashes

1. Sword, kodachi and large sword share one ground string with a maximum of four slashes. The next slash starts only after the previous animation has finished, and only if slash was pressed again shortly before that. Without a new press the string ends in a recovery animation. The large sword has no recovery after its third slash: its string simply stops there without a new press, and goes on to a fourth slash with one. (ZMyCharacter.cpp, OnShotMelee and OnUpdate) [Four slashes: Verified; S6, which says it of sword and large sword + code. The rest: Code; `PS-RG` fork + `L15` mod] S5 gives a sword three slashes, twice, and a kodachi five. [Single-source; S5, `INT`, kept for `IJJI`] Not reconciled.
2. A fifth slash exists in the animation list of both repositories and cannot be reached. A developer note in R2 says the fifth slash is sealed off. (ZMyCharacter.cpp, OnShotMelee) [Code; `PS-RG` fork + `L15` mod. The note: `L15` mod]
3. High up or rising, the same input gives one air slash instead of a string. The height limits are in [animation-cancel.md](animation-cancel.md). A press made during an air slash is dropped, so it cannot be prepared in advance. (ZMyCharacter.cpp, OnShotMelee and ProcessShot) [Code; `PS-RG` fork + `L15` mod]
4. A dagger or dual dagger does a single stab with the upper body and has no string. The legs keep running, jumping or dashing. (ZMyCharacter.cpp, OnShotMelee) [Verified that daggers attack while moving: S2, S6, S8 (`PS`) + code, `PS-RG` fork + `L15` mod]
5. During a ground slash the character's speed is set to zero and gravity is off. Ground slashes, their recoveries, launch, lunge, charging and the ground charged slash carry their own movement inside the animation; the air slash and the air charged slash do not. The distances are under Values. S9 says a ground slash moves the attacker one step forward. (ZMyCharacter.cpp, OnUpdate; animation tables in AnimationStuff.cpp (R1) and ZCharacter.cpp (R2)) [Standing still: Verified; S8 (`PS`) + code. Built-in movement: Code; `PS-RG` fork + `L15` mod. Distances: Code; `L15` mod. One step: Single-source; S9, `PS-FGZ`]
6. The hit of the first ground slash goes out 0.1 s after the slash starts. Slashes two to four, air slashes and stabs hit at the moment they start. (ZMyCharacter.cpp, OnShotMelee and OnUpdate) [Code; `PS-RG` fork + `L15` mod]
7. Melee is not held back by the fire-delay timer that guns use. The weapon's delay value changes the speed of the animation instead: a slash, a recovery, an air slash or a stab lasts its authored length plus the delay value minus a base length per weapon type. Launch, lunge, charging and charged slash are not scaled, and neither are the hit animations of the target. (ZCharacter.cpp, UpdateSpeed; GetSelectWeaponDelay in AnimationStuff.cpp (R1) and ZCharacter.cpp (R2)) [Code; `PS-RG` fork + `L15` mod] Arithmetic with the authored lengths in the `L15` mod: the first slash lasts 0.33 to 0.36 s with a shop sword and 0.19 to 0.22 s with a shop kodachi, and a dagger stab 0.35 to 0.37 s.

### What a slash hits

8. The test runs once, at the moment of the hit, against every living enemy. It does not use the blade or the animation. (ZGame.cpp, OnPeerShot_Melee) [Code; `PS-RG` fork + `L15` mod]
9. Distance: take the point 100 units in front of the attacker, along the facing without its up or down part, at half the attacker's height. The distance from that point to the nearest part of the target's vertical centre line, from the feet to 180 units above them, must be less than the weapon's range. (ZGame.cpp, OnPeerShot_Melee) [Code; `PS-RG` fork + `L15` mod] Arithmetic: on level ground a sword or kodachi reaches a target centre up to 320 units straight ahead, a dagger 260. S5 says a kodachi has "shorter range than normal swords". [Single-source; S5, `INT`, kept for `IJJI`] In the data both have 220. Not reconciled.
10. Direction: seen from a point 50 units behind the attacker, the target's feet must lie within 60 degrees of straight ahead, height difference included. (ZGame.cpp, OnPeerShot_Melee) [Code; `PS-RG` fork + `L15` mod] R2 can store a width per item; no player weapon in its item file sets one, so all use this default. Arithmetic: a target exactly beside the attacker is hit up to about 87 units away, and a target directly behind up to 50.
11. Where the attacker looks up or down plays no part in rules 9 and 10. (ZGame.cpp, OnPeerShot_Melee) [Code; `PS-RG` fork + `L15` mod] S9 instead describes the sword's shape as about 40 degrees to each side both horizontally and vertically. [Single-source; S9, `PS-FGZ`] Not reconciled.
12. Walls: a straight line from 100 units above the attacker's feet towards the point 100 units above the target's feet must not meet the map before it meets a character. Other characters do not shield the target. The line is not cut off at the target. If the target's visible body is not on it, because its animation has moved the body away, the line runs on, meets the map behind, and the target counts as behind a wall. The same test is used for launch, lunge, charged slash and the attacker's stun. (ZGame.cpp: CheckWall (R1), IsWallBlocked (R2), Pick) [Code; `PS-RG` fork + `L15` mod]
13. R1's own non-vanilla slash and charged slash always use a wall test that ends at the target. A room setting named "invulnerability states", on by default, adds the older test of rule 12 on top. So this fork's developers use that name for what the older test causes. (MMatchStageSetting.h; ZGame.cpp, OnPeerSlash and OnPeerMassive) [Code; `PS-RG` fork] S9 lists moments in which a character cannot be hit, among them a forward dash, the throwing of a charged slash and the whole dagger lunge. [Single-source; S9, `PS-FGZ`] S5 calls a player "nearly invincible" for as long as they are launching. [Single-source; S5, `INT`, kept for `IJJI`] Neither says where this comes from. See open question 11.
14. A slash that hits nobody but has a wall within range straight ahead shows sparks on the wall and nothing else. (ZGame.cpp, OnPeerShot_Melee) [Code; `PS-RG` fork + `L15` mod]

### What a slash does

15. Damage is the weapon's damage value. It does not change with the step of the string, the distance, the body part or the side the target is hit from. (ZGame.cpp, OnPeerShot_Melee and CalcActualDamage) [Code; `PS-RG` fork + `L15` mod] S1 says the final attack of a kodachi ground string does double damage. [Single-source; S1, version unclear] Not reconciled.
16. Of that damage 60% goes to HP and the rest to AP for a sword, kodachi or large sword, and 70% to HP for a dagger or dual dagger. When AP runs out, what is left goes to HP. (ZItem.cpp, GetPiercingRatio; ZObject.cpp and ZModule_HPAP.cpp (R2)) [Code; `PS-RG` fork + `L15` mod]
17. The target stops, is stunned, and is pushed straight away from the attacker at 630 units per second times its move-speed ratio, plus 200 units per second along the attacker's aim. The stun ends when the hit animation ends. Two hit animations alternate along the string; each lasts 0.33 s. (ZCharacter.cpp, OnDamagedAnimation; ZGame.cpp, OnPeerShot_Melee; ZItem.cpp, GetKnockbackForce) [Code; `PS-RG` fork + `L15` mod. The 0.33 s: Code; `L15` mod] The only length found in a guide is "maybe half a second" for a dagger stab. [Single-source; S10, version unclear]
18. The hit ends the target's ground slash, launch, lunge, wall hang and charging. It does not take away a finished charge, and it does not stop a charged slash that has already been started. (ZMyCharacter.cpp, OnDamagedAnimation) [Code; `PS-RG` fork + `L15` mod]
19. A target that is lying down takes the damage without being stunned or pushed by the hit animation. (ZCharacter.cpp, OnDamagedAnimation) [Code; `PS-RG` fork + `L15` mod]

### A blocked slash

What a block is and when it counts is in [blocking.md](blocking.md). This is what it does to the slash.

20. A slash is blocked when the target's block counts and the target looks more than 90 degrees away from the attacker's facing, so roughly towards the attacker. It then does no damage and no push, the block ends at once, and the blocker holds a charge for 1.0 s. (ZGame.cpp, OnPeerShot_Melee; ZMyCharacter.cpp, OnMeleeGuardSuccess) [Front only, no damage, instant charge: Verified; S5 (`IJJI`), S6, S8 (`PS`) + code. Numbers: Code; `PS-RG` fork + `L15` mod]
21. The attacker's stun is a separate test on the attacker's side, 0.2 s after the slash's hit went out. It looks for any enemy who is shown blocking within 200 units in front, and does not ask whether this slash was the one that was blocked. (ZMyCharacter.cpp, OnShotMelee, OnDelayedWork and ShotBlocked) [That a blocked attacker is stunned: Verified; S5 (`IJJI`), S6, S8 (`PS`) + code. The test: Code; `PS-RG` fork + `L15` mod] A sword or kodachi reaches further than this test. So a slash from about 210 to 320 units away (arithmetic, level ground) can be blocked without stunning the attacker. S17 describes this from play: graze the opponent with the tip of the sword, and you do not recoil even if they block. [Verified; S17 (2007) + code]
22. The stun lasts 1.0 s and also cancels a slash or a charged slash the attacker has started since. (ZMyCharacter.cpp, ShotBlocked and OnUpdate) [Code; `PS-RG` fork + `L15` mod. The 1.0 s: Code; `L15` mod]

### Charging and the charged slash

23. Slash held through the first ground slash, or through a dagger stab, goes over into charging. Letting go or swapping weapon stops it. While charging the character cannot walk or dash. The charge is complete once the charging animation has passed its 52nd frame. (ZMyCharacter.cpp: ProcessShot, OnUpdate, EnterCharge, Charged) [Holding slash charges any melee weapon: Verified; S5 (`IJJI`), S6 + code. The rest: Code; `PS-RG` fork + `L15` mod] Arithmetic: 1.73 s at the animation's normal speed of 30 frames per second. S12 says that holding slash locks the player for about 1.5 s on the ground. [Single-source; S12, `STEAM`, Aug 2026] S14 says a kodachi cannot be charged, and adds that an opponent may say otherwise. [Single-source; S14, 2006, version unclear] Nothing in the code excludes it.
24. A finished charge keeps for 15 s and is lost when the player swaps to any weapon outside the melee slot. (ZGameAction.h, CHARGED_TIME; ZCharacter.cpp, OnChangeWeapon) [Code; `PS-RG` fork + `L15` mod]
25. The next slash input spends the charge. On the ground the attacker stands still and the hit goes out 0.3 s after the start. In the air it goes out after 0.2 s and the attacker stays locked in the move until landing, or for 2.0 s at most, and then through a landing animation. If the attacker is stunned by a block, launched or knocked down before the hit, it is never sent. (ZMyCharacter.cpp: ChargedShot, JumpChargedShot, OnDelayedWork, OnUpdate) [Ground slower to hit, air nearly instant but locked until landing: Verified; S9 + code. Numbers: Code; `PS-RG` fork + `L15` mod] S9 puts the ground version at "a good half second" from start to hit. [Single-source; S9, `PS-FGZ`] Not reconciled.
26. Because the blocked-attacker test of rule 21 runs 0.25 s after the start on the ground and 0.15 s in the air, it comes 0.05 s before the hit. A blocker close in front and looking against the attacker therefore stuns the attacker and stops the charged slash itself. (ZMyCharacter.cpp, ChargedShot, JumpChargedShot and OnDelayedWork) [That a blocked charged slash stuns the attacker: Verified; S17 (2007) + code. The rest: Code; `PS-RG` fork + `L15` mod]
27. The hit reaches every enemy within 300 units of the attacker's feet, measured to a point 80 units above the target's feet, in all directions, with the wall test of rule 12. (ZGameAction.cpp, OnPeerSkill_LastShot) [Code; `PS-RG` fork + `L15` mod] S8 calls it a small area attack. [Single-source; `PS`] S7 says it has a longer range than a regular strike. [Single-source; S7, 2005, version unclear] Arithmetic: on level ground it reaches about 289 units, which is further than a dagger stab, further than a sword slash to the sides and back, and shorter than a sword slash straight ahead.
28. Damage is the weapon's damage times a factor that is 1.0 up to 50 units and falls evenly to 0.3 at 300 units, cut to a whole number and then multiplied by 3. 40% goes to HP. With an item in a custom slot that gives the weapon an element, the multiplication by 3 is left out. (ZGameAction.cpp, OnPeerSkill_LastShot; ZCharacterObject.cpp, GetEnchantType) [More damage than a slash: Verified; S5 (`IJJI`), S7 + code. Numbers: Code; `PS-RG` fork + `L15` mod] Arithmetic: on level ground the measuring point is never closer than 80 units, so the most is about 2.75 times the weapon's damage; it is 2 times at about 150 units and 0.9 times at the edge. S12 calls it double damage. [Single-source; `STEAM`, 2026]
29. The target is stunned for 1.2 s with an animation of its own and pushed away at 1,000 units per second times its move-speed ratio. (ZCharacter.cpp, OnDamagedAnimation) [Stun: Verified; S5 (`IJJI`), S6, S7 + code. Push: Code; `PS-RG` fork + `L15` mod. The 1.2 s: Code; `L15` mod] Guides give other lengths: "momentarily" (S5, `IJJI`), "a second" (S7), "about 2 seconds" (S10). [Single-source each]
30. A block stops a charged slash only if the blocker's full aim and the attacker's full aim, up and down included, are more than 90 degrees apart. The blocker then takes no damage, is pushed 500 units per second away and 200 up, and gets no charge from it. (ZGameAction.cpp, OnPeerSkill_LastShot) [Code; `PS-RG` fork + `L15` mod] What follows from it: an attacker with their back to the blocker goes through the block, and so does one who looks steeply up at a blocker who also looks up. Guides teach both, as the "180" or reverse massive and as sky or ground massive, with a block aimed the matching way as the answer. S17 lists the same three cases: a charged slash made while facing straight down, straight up or straight away is not blocked. [Verified; S10, S11, S17 + code]
31. After a charged slash that misses, the attacker cannot attack for about 1.5 s. [Community consensus; S5 (`IJJI`), S18 (2009, version unclear). Neither says whether on the ground or in the air] The animation files do not agree for the ground version: it lasts 0.83 s with a sword, kodachi or dagger and nothing in the code holds the attacker after that. In the air the attacker is held until landing, for 2.0 s at most, and then through a landing animation of 0.53 s. [2.0 s: Code; `PS-RG` fork + `L15` mod. Lengths: Code; `L15` mod] The guides' figure would fit the version in the air. For the one on the ground it is not reconciled. S9 counts one to three free hits for the opponent after a missed ground version. [Single-source; S9, `PS-FGZ`]

### Launch

32. Starts only on the floor, with a sword or kodachi. The effect goes out 0.18 s after the start, if the move is still going on. The attacker cannot turn meanwhile. The move lasts 0.57 s with a sword and 1.0 s with a kodachi and does not carry the attacker forward. (ZMyCharacter.cpp, ProcessGadget, OnUpdate and OnDelayedWork) [Code; `PS-RG` fork + `L15` mod. Lengths and distance: Code; `L15` mod]
33. It hits every enemy within 200 units of a point 10 units in front of the attacker, in the front half as seen from 50 units behind the attacker, with the wall test. It does not look at blocking and does no damage. (ZGameAction.cpp, OnPeerSkill_Uppercut) [No damage: Verified; S5 (`IJJI`), S8 (`PS`) + code. Front half: Verified; S5 (`IJJI`), which says the launch "has a wide berth" and is only safe to approach from behind + code. Cannot be blocked: Verified; S8 (`PS`) + code. Numbers: Code; `PS-RG` fork + `L15` mod]
34. The target's block, slash, charged slash and stun end. The target flies up at 1,700 units per second and along the attacker's facing at 300. (ZMyCharacter.cpp, OnBlast) [Code; `PS-RG` fork + `L15` mod] Arithmetic with the game's gravity of 2,500: undisturbed, the rise ends after 0.68 s at about 578 units.
35. When the rising animation ends, after 0.67 s, the last jump press decides. If it was made within the last 0.5 s, the target recovers in the air. Otherwise it falls, at 0.7 times normal gravity, lies on the floor for 1.0 s and then stands up in another 1.0 s. A target that recovers cannot steer until it lands. (ZMyCharacter.cpp, OnUpdate, ProcessInput and GetGravityConst) [Jump recovers: Verified; S4, S5 (`IJJI`), S7, S8 (`PS`) + code. No steering: Verified; S5 (`IJJI`) + code. Numbers: Code; `PS-RG` fork + `L15` mod. The 0.67 s and the time to stand up: Code; `L15` mod]
36. A launched target cannot be launched again while rising, lying or standing up. While falling it can. (ZMyCharacter.cpp, OnBlast) [Again while falling: Verified; S3 + code. The rest: Code; `PS-RG` fork + `L15` mod]
37. A slash that hits a rising or falling target replaces its speed with 600 units per second along the attacker's aim, of which only a fifth counts sideways. So the rise stops, and the target goes up or down with the attacker's aim. (ZMyCharacter.cpp, OnKnockback) [Code; `PS-RG` fork + `L15` mod] Players describe launching and slashing at once, which makes the target fall almost instantly, as "instant fall". [Verified; S6 + code]
38. Such a slash also takes away most of the chance to recover. The hit animation replaces the rising one, so the choice of rule 35 is made when that animation ends, 0.33 s after the hit, and jump presses are not registered while the target is stunned. (ZMyCharacter.cpp: UpdateAnimation, ProcessInput, OnUpdate) [Code; `PS-RG` fork + `L15` mod. The 0.33 s: Code; `L15` mod] Arithmetic: only a jump press from the last 0.17 s before the hit still counts. S3 and S17 teach launch and then slash under a low ceiling as a way to stop a recovery. S3 adds that after an instant fall recovering is harder, though experienced players still manage it very often. [Verified; S3, S17 + code] No rule about ceilings was found in the code read.
39. The code has no alt attack for the large sword in either repository. (ZMyCharacter.cpp, ProcessGadget) [Code; `PS-RG` fork + `L15` mod] S13 describes a slow spin that launches. [Single-source; S13, version unclear] The animation files of the `L15` mod do hold a 2.5 s launch animation and block animations for the large sword, which this code never starts. [Code; `L15` mod] So a build in which they worked is possible; none was found.

### Lunge

40. Starts only on the floor, with a dagger or dual dagger. The effect goes out 0.18 s after the start, if the attacker is still in the move. The move lasts 1.5 s with a dagger and carries the attacker about 495 units forward. The attacker cannot turn meanwhile. (ZMyCharacter.cpp, ProcessGadget and OnUpdate; ZGameAction.cpp, OnPeerSkill_Dash) [Code; `PS-RG` fork + `L15` mod. Length and distance: Code; `L15` mod]
41. It reaches 600 units from a point 10 units in front of the attacker. Under 100 units the target only has to be in the front half, from 100 to 300 within 60 degrees, and beyond 300 within about 16 degrees. The wall test applies. It does not look at blocking. (ZGameAction.cpp, OnPeerSkill_Dash) [Cannot be blocked: Verified; S8 (`PS`), S10 + code. Numbers: Code; `PS-RG` fork + `L15` mod]
42. Damage is 1.5 times the weapon's damage, 70% to HP, at once and at any distance. (ZGameAction.cpp, OnPeerSkill_Dash) [Does damage: Verified; S5 (`IJJI`), S8 (`PS`) + code. Numbers: Code; `PS-RG` fork + `L15` mod]
43. The knockdown comes later, by up to 0.3 s at full distance. The target is pushed straight away from the attacker, at the highest sideways speed the game allows a character: 1,000 units per second times the move-speed ratio. It is not thrown upwards. It falls with an animation of its own, and rule 35 decides in the same way whether it recovers. A target that is rising, lying or standing up is not knocked down but still takes the damage. (ZGameAction.cpp, OnPeerSkill_Dash; ZMyCharacter.cpp, ReserveDashAttacked and OnDashAttacked; ZCharacter.cpp, UpdateVelocity) [Jump prevents the fall: Verified; S5 (`IJJI`), S8 (`PS`) + code. The rest: Code; `PS-RG` fork + `L15` mod]
44. A lunge that misses leaves the attacker open for long. [Verified; S5 (`INT`, kept for `IJJI`), S7 (2005) + the 1.5 s of rule 40, `L15` mod]

### Melee-only mode

45. In Gladiator only melee weapons can be used; the rest of the melee rules is unchanged in the code. (ZMyCharacter.cpp, ProcessShot) [Verified; S4 + code, `PS-RG` fork + `L15` mod]

### Importance to audience

| Rules | Rating | Reasoning |
|---|---|---|
| 20 to 22, a block turns the fight around | Essential to the feel | A `STEAM` reviewer calls blocking useless when the attacker is not stunned (S15), and S16 and S20 complain about the same |
| 8 to 11, slash reach | Essential to the feel | A longer slash is among the first things a `STEAM` reviewer complains about (S15) |
| 23 to 31, charged slash and how it beats a block | Essential to the feel | S9 spends whole sections on it, and S10, S11 and S14 each teach a way through a block |
| 32 to 38, launch, recovery and juggling | Essential to the feel | S3 calls the launch the basis of a family of techniques. In serious Gladiator matches it is frowned upon (S9) |
| 4, 7 and 15, weapon types | Essential to the feel | S1, S2, S5, S6 and S8 all set out the difference between sword, kodachi and dagger |
| 40 to 44, lunge | Nice to have | Discussed by dagger players and as something to watch for |
| 12 and 13, moments in which a slash passes through | Nice to have | S9 teaches them to Gladiator players; other guides do not mention them |
| Large sword and dual dagger | Forgettable | S1 and S13 say the large sword was not in the North American version, S1 that dual daggers had yet to be added |
| 14, 16, 19 | Not rated | No player discussion found |

## Values

All from code and the same in R1 and R2 unless a build is named. [Code; `PS-RG` fork + `L15` mod] None in this first table is confirmed for `IJJI`.

| Value | What it is | Where |
|---|---|---|
| 220 units; 160 units | Range of sword and kodachi; of dagger. 160 is also the fallback for an item without a range | zitem.xml; MMatchItem.cpp, DEFAULT_MELEE_WEAPON_RANGE |
| 100 units ahead, 90 units up | Point a slash is measured from | ZGame.cpp, OnPeerShot_Melee |
| 60 degrees each side, from 50 units behind | Slash direction test | ZGame.cpp, OnPeerShot_Melee |
| 0.1 s | First ground slash, start to hit | ZMyCharacter.cpp, GUARD_TIME |
| 0.18 s | Launch and lunge, start to effect | ZMyCharacter.cpp, ProcessGadget |
| 0.3 s; 0.2 s | Charged slash, start to hit, on the ground; in the air | ZMyCharacter.cpp, ChargedShot; JumpChargedShot |
| 0.2 s; 0.25 s; 0.15 s | Test that stuns a blocked attacker: after a slash's hit; after the start of a charged slash on the ground; in the air | ZMyCharacter.cpp, same functions and OnShotMelee |
| 200 units | Reach of that test, height difference counted half | ZMyCharacter.cpp, OnDelayedWork |
| 52 frames | Charging complete. Arithmetic: 1.73 s | ZMyCharacter.cpp, OnUpdate |
| 15 s; 1.0 s | A charge keeps; a charge won by blocking keeps | ZGameAction.h, CHARGED_TIME; COUNTER_CHARGED_TIME |
| 300 units | Radius of the charged slash | ZGameAction.cpp, OnPeerSkill_LastShot |
| 3 times; 1.0 to 0.3 between 50 and 300 units | Charged slash multiplier; distance factor | ZGameAction.cpp, OnPeerSkill_LastShot |
| 1.5 times | Lunge damage | ZGameAction.cpp, OnPeerSkill_Dash |
| 60%; 70%; 40% | Share of damage to HP: sword types; daggers and lunge; charged slash | ZItem.cpp, GetPiercingRatio; ZGameAction.cpp |
| 630 and 1,000 units/s, each times the move-speed ratio | Push of a slash; of a charged slash | ZCharacter.cpp, OnDamagedAnimation |
| 200 units/s | Extra push of a slash along the attacker's aim | ZItem.cpp, GetKnockbackForce |
| 200 units; 600 units | Reach of launch; of lunge | ZGameAction.cpp |
| 1,700 up and 300 forward, units/s | Speed of a launched target | ZMyCharacter.cpp, BLAST_VELOCITY; OnBlast |
| 0.5 s | Jump press that counts for recovery, before the end of the rising animation | ZMyCharacter.cpp, OnUpdate |
| 1.0 s | Lying down after a launch or lunge | ZMyCharacter.cpp, OnUpdate |
| 0.3 s times distance over 600 | Delay of the lunge's knockdown | ZGameAction.cpp, OnPeerSkill_Dash |
| 266, 299, 299, 299, 399 ms | Base lengths in rule 7: dagger, dual dagger, sword, kodachi, large sword | GetSelectWeaponDelay |

The lengths of slashes, recoveries, stabs, launch, lunge, charged slashes, stuns, the rise after a launch and standing up are in the table of animation lengths in [animation-cancel.md](animation-cancel.md). The lengths named in the rules above were read separately for this doc and agree with it. Not in that table:

| Length | What it is |
|---|---|
| 2.0 s | Whole charging animation; the charge is ready after 1.73 s |
| 1.3 s | Air charged slash, before its landing |
| 1.5 s | Recovery in the air, cut short by landing |

[Code; `L15` mod only. Animation files named in man01.xml and woman01.xml inside GunZ/Model/man.mrs and woman.mrs, normal speed, the same for male and female characters]

How far an attack carries the attacker, in units, male and then female. Arithmetic from the same files, see the top of this doc. [Code; `L15` mod only]

| Attack | Sword | Kodachi | Large sword | Dagger |
|---|---|---|---|---|
| Slash 1 | 80, 85 | 55, 55 | 90, 80 | none, the legs run on |
| Slash 2 | 75, 95 | 70, 75 | 115, 115 | - |
| Slash 3 | 85, 95 | 70, 70 | 130, 120 | - |
| Slash 4 | 115, 55 | 60, 60 | 95, 100 | - |
| Ground charged slash | 95, 85 | 85, 95 | 95, 90 | 100, 100 |
| Launch or lunge | 0, 0 | 0, 0 | - | 495, 495 |

A recovery animation moves the attacker too, by up to about 80 units further on or back, differently for each slash, weapon and sex. [Code; `L15` mod]

Weapon data, regular shop items only; event, quest and cash items are left out.

| Weapon | Damage | Delay, ms | Range, units | Weight, unit not stated |
|---|---|---|---|---|
| Sword | 15 to 24 | 329 to 359 | 220 | 9 to 13 |
| Kodachi | 14 to 18 | 260 to 290 | 220 | 14 to 20 |
| Dagger | 8 to 14 | 346 to 366 | 160 | 4 to 6 |
| Large sword, one item | 18 | 260 | none given, so 160 | 18 |
| Dual dagger | no item in either file | - | - | - |

- **Damage and delay:** S5 (`INT`, kept for `IJJI`) lists all 18 of these swords, kodachi and daggers with exactly the damage and delay of the file. S7 (2005) lists the same 18, with the same damage and with another delay for two daggers: 360 instead of 366, and 356 instead of 346. S2 gives the same damage for six swords, and S1 the same 18 damage and 260 delay for the weakest large sword. [Verified; S1, S2, S5, S7 + code, zitem.xml in both]
- **Weight:** S7 agrees with the file for all 18; S5 differs for one dagger and two kodachi. [Verified; S7 + code]
- **Range:** [Code; `PS-RG` fork + `L15` mod] No player source gives it in numbers. In the `PS-RG` fork the strongest kodachi has no range value and so falls back to 160; in the `L15` mod it has 220.
- **More items:** the `L15` mod's server file adds others, among them a sword with 25 damage and kodachi up to 23. [Code; `L15` mod]

A developer note in R1's item file gives the usual ratio for turning a single weapon into a double one: 1.5 times the weight, 0.8 times the damage, 0.7 times 0.9 times the delay. [Code; `PS-RG` fork]

Speed: by delay value a kodachi is fastest and a dagger slowest, and S1 says the same of the dagger. S2 gives swords the highest delay. S5 ranks the dagger fastest, then kodachi, then sword, although its own table gives the dagger the highest delay values. [Single-source each] In the code the delay value only stretches or shortens an animation, so it does not say which attack is over first. By the arithmetic of rule 7 the kodachi's first slash is over first, with a sword's first slash and a stab about equal.

## Version differences

- **`IJJI` against the code:** what the attacks do matches S5 on launch without damage, lunge with damage and knockdown, jump to recover, a charged slash that hurts more and stuns, a charged slash after a block, and a stunned attacker. Its damage and delay tables match too, but they were written for `INT` in 2006, and no line says they were checked again on `IJJI`. S5 disagrees on two points: the number of slashes in a string (rule 1) and the kodachi's reach (rule 9). No `IJJI` source was found for reach in numbers, angles, the push, or any time except the 1.5 s of rule 31.
- **`INT`:** the developer's own guide of that service (S19) says a dagger is light, quick and less deadly than a sword, that its second attack knocks an opponent down, and that a sword's second attack throws an opponent into the air. It names no kodachi, no large sword and no melee numbers. [Single-source, developer; `INT`]
- **`L10` line against `L15`:** the melee rules agree, except these. When one target blocks a slash, R2 stops looking for further targets, while R1 goes on. R1 refuses a launch on a character with spawn protection in every mode, R2 only in one. R2 does not clear the charge at the start of a ground charged slash; R1 does, and calls it a temporary fix for the double massive bug. (ZGame.cpp, OnPeerShot_Melee; ZMyCharacter.cpp, OnBlast and ChargedShot) [Code; `PS-RG` fork, `L15` mod]
- **`PS-RG` fork only, with "vanilla mode" off:** the fork uses its own slash and charged slash. The hit of a slash goes out later: 0.20 s after the first ground slash starts, 0.15, 0.20 and 0.25 s after steps two to four start, and 0.10 s after an air slash or a stab starts. It reaches the weapon's range plus 100 units from the attacker, 60 degrees to each side with height ignored. The charged slash reaches 280 units, does 1.5 times the weapon's damage falling to 0.9 times, and hits after 0.45 s on the ground and 0.35 s in the air. The attacker's stun is triggered by the block itself, 0.1 s after it. A separate room setting switches the launch off. (ZMyCharacter.cpp, OnShotMelee, OnUpdate, ChargedShot, JumpChargedShot, AddRecoilTarget; ZGame.cpp, OnPeerSlash and OnPeerMassive; ZGameAction.cpp) [Code; `PS-RG` fork]
- **`L15` mod only:** a room modifier that removes the charged slash, a weapon called "spy case" with a lunge, and game modes that change melee damage or delay. (ZMyCharacter.cpp; ZGame.cpp, CalcActualDamage) [Code; `L15` mod]
- **`STEAM`:** reviewers report a longer slash range and a blocked attacker who is rarely stunned (S15, S16). [Slash range: Single-source; `STEAM`, Aug 2026, row C7 of [versions.md](../versions.md). Stun: Community consensus; `STEAM`, Aug 2026] Players tie the missing stun to a low ping: one reviewer says below 30 (S15), and a forum thread says that under 40 nobody can be stunned that way or stun others (S20). [Community consensus; `STEAM`, no year shown on S20] The code's own rule is a test 0.2 s after the hit that looks for a block still shown (rule 21); what it means for ping belongs in [blocking.md](blocking.md) and [hit-registration.md](hit-registration.md).
- **`IJJI` and the large sword:** S1 says large swords were not in the North American version, S13 that they had not been added to the `IJJI` version, and S5's weapon lists hold neither a large sword nor a dual dagger. [Verified; S1, S5 (`INT`, kept for `IJJI`), S13]

## Techniques that depend on it

Planned docs, not written yet:

- `techniques/butterfly.md`: rules 1, 6, 20, 21.
- `techniques/slash-shot.md`: rules 3, 6, 17.

Named by players and built on these rules, with no doc planned yet: instant fall and re-launch (rules 36 to 38), the "insta-kill" that starts from a charged slash won by blocking (rules 20 and 29; S3), reverse, sky and ground massive (rule 30), double massive (Version differences), void step.

## Open questions

1. Did `IJJI` use these numbers? Check: on ijji-era footage with a known frame rate, count frames from the start of a ground charged slash to the hit (18 at 60 frames per second would be 0.3 s) and from the end of a fall to the start of standing up (60 would be 1.0 s).
2. Were the stun lengths and attack lengths of `IJJI` those of the `L15` mod's animation files? Check: on ijji-era footage, time how long a target is held by a charged slash (1.2 s) and an attacker by a block (1.0 s). For `STEAM`, film the same.
3. Is the attacker free 0.83 s after starting a ground charged slash, as the animation files say, or after about 1.5 s, as guides say (rule 31)? Check: film a missed ground charged slash and count frames until the first step.
4. Does the last slash of a kodachi string do double damage (rule 15)? Check: on any build, hit a player who stands still with a full kodachi string and note HP and AP after every slash.
5. Can a kodachi be charged (rule 23)? Check: hold slash with a kodachi and say whether it starts to glow.
6. Does looking up or down change what a slash hits (rule 11)? Check: stand in front of a target, look straight up, slash, and say whether it hits.
7. How many slashes did a string have on `IJJI`: four, as the code and S6 say, or three with a sword and five with a kodachi, as S5 says (rule 1)? Check: on ijji-era footage, count the slashes of one full ground string with each. The same on `STEAM`.
8. Is a kodachi's reach shorter than a sword's (rule 9)? Check: on `STEAM`, stand where a sword just hits a player who stands still, swap to a kodachi and slash from the same spot.
9. Large sword: did it exist on `IJJI`, does it have a launch, can it block (rule 39), and did its string have three slashes or four? An R2 developer note of 4 April 2005 says the fourth slash was added. Check: name someone who used one, or a clip that shows it.
10. Dual dagger: no item in either data file. The `L15` mod's animation files hold two ground attacks, an air attack, a 1.33 s lunge and block animations for it, but no stab of the kind the code asks for. S1 says it makes a player's hitbox 25% shorter; nothing like that was found in the code read. Check: a clip from a build that had it.
11. Do the moments in which a character cannot be hit (rule 13) come from the wall test? Check: film a slash against a player who dashes forward, once in the open and once with a wall close behind, and compare.
12. Did male and female characters differ in melee? S9 says the ground slashes of female characters are slightly faster. The melee rules read here ask for the character's sex only to pick effects, sounds and which hit animation is shown. In the `L15` mod's animation files the lengths are the same for both, and only the distance of a step differs. Check: film the same sword string with both.
13. What else changed on `STEAM`? The patch of 24 Aug 2026 fixed a dagger animation that broke off after a charged attack; the official note is in [versions.md](../versions.md), row C15. Besides a held right-click (row C14), the patch notes up to 21 December 2026 name no other change to melee. They do not say whether the hit-detection change of 2 November (row N15) covers slashes. Check: film slash range and slash timing on `STEAM` and compare with period ijji footage.
14. No unmodified copy of `L10` or `L15` was read, as in [animation-cancel.md](animation-cancel.md). Check: attach from Asunaya/RefinedGunz: Gunz/ZGame.cpp, Gunz/ZGameAction.cpp, Gunz/ZMyCharacter.cpp, Gunz/ZCharacter.cpp.

## Sources

### Code

R1: https://github.com/fxpgunz/gunz-1.0 at commit 4428be6 (14 May 2022). Build: `PS-RG` fork. Paths are under src/.

R2: https://github.com/rafadsm/Gunz1.5 at commit 6a30fdd (16 Jul 2021). Build: `L15` mod. Paths are under Stable/ unless another folder is named.

Both were read on 2026-12-26. Both histories start with one large import, and no later change note names a melee rule, so they cannot show what was changed from the developer's original. "By search" means that only the places a search pointed to were read.

| File | R1: how much was seen | R2: how much was seen |
|---|---|---|
| Gunz/ZMyCharacter.cpp | Not all, of 2,896 lines: constants, the movement and jump part of ProcessInput, OnShotMelee, ProcessGadget, wall hang, ProcessGuard, ProcessShot, UpdateAnimation, OnUpdate from its middle to its end, hit and launch handling, and everything from the delayed actions to the end of the file | Not all, of 3,797 lines: the same functions |
| Gunz/ZMyCharacter.h | Direction lock and fields, by search | By search |
| Gunz/ZGame.cpp | CheckWall, CalcActualDamage, SelectSlashEffectMotion, OnPeerShot_Melee, OnPeerSlash, OnPeerMassive, most of PickHistory | IsWallBlocked, InRanged, CalcActualDamage, SelectSlashEffectMotion, OnPeerShot_Melee, most of PickHistory |
| Gunz/ZGame.h | GetMeleeDistance only | Not opened |
| Gunz/ZGameAction.cpp | All | All except the last function, on element damage |
| Gunz/ZGameAction.h | The two charge times, by search | The two charge times, by search |
| Gunz/ZCharacter.cpp | UpdateSpeed, UpdateVelocity in part, OnDamagedAnimation, blocking state tests, HitTest, damage handling, OnChangeWeapon in part | The same, and the animation tables, GetSelectWeaponDelay, UpdateMotion, GetMoveSpeedRatio, CheckValidShotTime |
| Gunz/ZCharacterObject.cpp | OnKnockback, GetEnchantType and the function before it | OnKnockback only |
| Gunz/ZItem.cpp | GetPiercingRatio in part, GetKnockbackForce | The same |
| Gunz/ZObject.cpp, Gunz/ZModule_HPAP.cpp, Gunz/ZGameConst.h | ZGameConst.h by search; the others not opened | All |
| Gunz/ZModule_Movable.cpp | Gravity and position update only | The same |
| CSCommon/Source/AnimationStuff.cpp, CSCommon/Include/AnimationStuff.h | Animation tables, GetSelectWeaponDelay and state lists | The files do not exist in R2 |
| CSCommon/Include/MMatchStageSetting.h | Room settings, lines 60 to 160 | Not opened |
| CSCommon/Source/MMatchItem.cpp | By search | By search |
| Gunz/XML/zitem.xml, and Server/zitem.xml in R2 | Melee items, values read out by a script | Melee items in both files, same way |
| GunZ/Model/man.mrs and woman.mrs, outside Stable/ | The files do not exist in R1 | man01.xml and woman01.xml for the melee weapons, and the files they name for the attacks and hit reactions in this doc: length and foot movement, read out by a script. The archive format was taken from Stable/cml/source/MZip.cpp, the file format from Stable/RealSpace2/Source/RAnimationFile.cpp |

### Pages opened

| ID | Source | Type | Version | Used for |
|---|---|---|---|---|
| S1 | StrategyWiki, GunZ The Duel, Equipment. https://strategywiki.org/wiki/GunZ_The_Duel/Equipment | wiki | unclear; says large swords are not in the North American version | Large sword values, last kodachi slash, dual dagger hitbox, delay order |
| S2 | StrategyWiki, GunZ The Duel, Weapons. https://strategywiki.org/wiki/GunZ_The_Duel/Weapons | wiki | unclear | Six sword damage values, weapon differences |
| S3 | StrategyWiki, GunZ The Duel, Korean-Style and Advanced Techniques. https://strategywiki.org/wiki/GunZ_The_Duel/Korean-Style_and_Advanced_Techniques | wiki | unclear | Re-launch, launch techniques, charged slash after a block |
| S4 | StrategyWiki, GunZ The Duel, Controls and Modes. https://strategywiki.org/wiki/GunZ_The_Duel/Controls and https://strategywiki.org/wiki/GunZ_The_Duel/Modes | wiki | unclear | Jump to recover; Gladiator |
| S5 | Kistrael, Gunz the Duel: ijji Edition Guide v0.9, 18 Mar 2007, mirror. http://dogecandy.com/walkthroughs/gunz-the-duel-2/ | guide | `IJJI`; equipment section written for `INT` in 2006 | What every melee attack does; damage and delay of 18 weapons; slashes per string. Full text supplied by Mustafa on 2026-12-26. Read: the revision history, the questions at the start, and every part a search for the melee words pointed to |
| S6 | Avenger clan blog, GunZ The Duel, 8 Nov 2006. https://avengerclan.blogspot.com/ | guide | unclear | Four slashes, charging, blocked attacker, instant fall. Shares wording with StrategyWiki, so the two count as one source where they agree |
| S7 | Thomas Zhou, GunZ guide v0.81, June 2005, mirror. https://www.dlh.net/en/cheats/32450/gunz---the-duel.html | guide | unclear; 2005, when `INT` was running | Charged slash, launch, missed lunge; weight, damage and delay of 18 weapons |
| S8 | Monk, The General Gunz Guide For Beginners, 26 Oct 2019. https://gunzduel.forumotion.com/t1927-gunz-the-general-gunz-guide-for-beginners | guide | `PS` | Unblockable launch and lunge, stun after a block |
| S9 | "Scuba Guide", Gunz: The Duel Gladiator Overall, 7 Oct 2023, updated 12 Feb 2025. https://steamcommunity.com/sharedfiles/filedetails/?id=3047171149 | guide | `PS-FGZ`, as in [blocking.md](blocking.md): its listing says "ijji version", its text names Freestyle GunZ as the server for these duels | Charged slash timing, stun after a block, slash angles, moments without hits |
| S10 | SoV Gunz Guides, D-Style and Gladiator. http://darkstorm.villanousity.com/quest.shtml | guide | unclear | Stun lengths, unblockable lunge, turning through a block |
| S11 | Freestyle Gunz blog, 27 Jun 2009. http://freestylegunz.blogspot.com/ | guide | unclear | Sky block, 180 massive |
| S12 | GunZ Brasil, Butterfly guide, 22 Aug 2026. https://gunz.com.br/en/guides/butterfly | guide | `STEAM` | Charged slash damage and lock |
| S13 | GunZ Wiki on Fandom, Large Sword. https://gunz.fandom.com/wiki/Category:Large_Sword | wiki | unclear | Large sword alt attack |
| S14 | elitepvpers, K-Style guide for those who dont understand. https://www.elitepvpers.com/forum/gunz/59657-k-style-guide-those-who-dont-understand.html | forum | unclear | Kodachi without a charged slash |
| S15 | Steam reviews, top rated, Aug 2026. https://steamcommunity.com/app/3139440/reviews/?browsefilter=toprated | forum | `STEAM` | Slash range, blocks that do not stun |
| S16 | Steam review by Fizzion, 15 Aug, edited 17 Aug, no year shown. https://steamcommunity.com/profiles/76561198071879501/recommended/3139440 | forum | `STEAM` | Blocks that do not stun |
| S17 | GunZ The Duel wiki on atwiki, techniques page, in Japanese, last edited 5 Sep 2007. https://w.atwiki.jp/gunzwiki/pages/21.html | wiki | `JP`; the wiki's top page names the Netmarble service | Slash with the tip of the sword, launch then slash, charged slash through a block, stun of the attacker |
| S18 | Gunz Tips and Tricks, GunZ K-Style Moves, 19 Feb 2009. http://gunztipsandtricks.blogspot.com/2009/02/gunz-k-style-moves.html | guide | unclear | Time lost after a charged slash |
| S19 | MAIET, International Edition game guide, weapons, archived copy. https://gunz.gg/gunz/weapon.php | developer | `INT` | Sword and dagger, first and second attack |
| S20 | Steam discussion, "Cant recoil < 40 ping", 21 Oct and 1 Nov, no year shown. https://steamcommunity.com/app/3139440/discussions/0/564797239535478133/ | forum | `STEAM` | Attacker's stun and ping |

Pages other than S5 were read through a tool that returns excerpts, not the full page. Each was read at least twice.

Refused to open: two Korean guides on the official board (gz.masanggames.co.kr, posts 1915185 and 1960527) and a Korean beginner guide (dk.game.daum.net). Only their titles were seen. They could settle question 7 for `KR`.
