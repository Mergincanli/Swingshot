# Animation cancel
Game: GunZ: The Duel
Reference version: IJJI
Confidence: Medium
Status: draft

Researched 2026-11-13, revised 2026-12-26 and 2026-12-30. This doc says which of the player's actions interrupt which states of the player's own character, and when. The rules and timing values come from public source code and data files; how players used the cancels comes from guides.

No source opened is the `IJJI` build itself. Confidence is Medium: the main cancels are Verified, most of them by a 2007 guide written for `IJJI` (S6), but the timing values and most other lines are Code from two later builds.

- Evidence tags follow `_conventions.md`. Version labels follow [versions.md](../versions.md).
- Code was read in two repositories on 2026-12-26. Every claim from code carries the repository's build, not `IJJI`:
  - **R1, `PS-RG` fork:** fxpgunz/gunz-1.0, a fork of Open GunZ, itself a fork of Refined Gunz (`L10` base).
  - **R2, `L15` mod:** rafadsm/Gunz1.5, the "1.5" source with one maintainer's later additions.
- "[Code; both]" is short for "[Code; `L15` mod and `PS-RG` fork, read in each, same result]". Both descend from MAIET's code, so together they count as one source.
- A line is Verified only when a guide written from play, or a player's measurement from video, says the same as the code. S1, S2 and S5 share wording, so they count as one guide. S3 and S4 are not counted: their details match the code so closely that they may be drawn from it.
- Code is cited as (file, function). No code is quoted. Developer comments are given in my own translation.
- **Units.** Distances and speeds are in the game's own units. The animation clock runs at 4,800 ticks per second at normal speed, and one animation frame is 160 ticks, so 30 frames per second. (RVisualMesh.cpp, AniFrameInfo::Frame; ZCharacter.cpp, UpdateSpeed; ZMyCharacter.cpp, OnUpdate) [Code; both]
- Weapon names: sword is "katana" in the code, kodachi is "double katana", large sword is "great sword". Reading "double katana" as kodachi is my own, from the code names and S1. The code also knows a dual dagger, but neither repository's item file holds one (zitem.xml), so this doc leaves it out except where a value names it.

## Production Brief

1. The engine locks no animation. Starting a different animation replaces the current one at once. What an action may interrupt is decided only by on/off states of the character, tested when the action is asked for. [Code; both]
2. Block interrupts a ground slash, an air slash and a launch at any point. It works with a sword or kodachi only, and is refused during a dash, a wall run and a wall jump. A dash pressed during the slash counts as a dash. [Verified for block cancelling a slash and a launch, and for the weapons: S6 (`IJJI`) + Code. The rest: Code; both. S6 lists block as a way out of a wall run; see rule 24]
3. Swap weapon goes through at once during an air slash, a wall run and a wall jump. During a ground slash and its recovery, a dash, a block, a launch or lunge, a wall hang and a charged slash, the swap is held and retried every frame until it passes. [Verified for the air slash: S6 (`IJJI`), S1 + Code. The rest: Code; both]
4. The after-shot animation of a gun also holds a swap. It plays for a shotgun fired in any state except a dash, and for pistols, revolvers, SMGs and rifles only when they are fired standing still. In the `L15` mod machine guns follow the shotgun. A rocket launcher has none. Reload replaces it, so a swap pressed after reload passes at once, and the reload is thrown away. [Verified that reload removes the wait before a swap, and that revolvers swap sooner when fired on the move: S6 (`IJJI`) + Code. The rest: Code; both, machine guns `L15` mod only]
5. Starting any slash or stab ends the dash state at once. During an air slash that leaves jump, block, swap weapon and another dash open; a ground slash still refuses jump and holds a swap. An air slash also ends a wall run and a wall jump. [Verified that a slash ends a dash, a wall run and a wall jump: S6 (`IJJI`), S1 + Code. The rest: Code; both]
6. A jump press is remembered for 0.3 s and a slash press for 0.4 s. A refused dash is lost. Shoot and the block input are not remembered, but while they stay held they start on the first frame they are allowed. [Code; both]
7. After a swap, the new weapon cannot shoot, slash or use alt attack until its draw animation ends or a block replaces it. That animation plays at 1.2 times its authored speed. Each gun slot keeps its own fire-delay timer, which keeps running while the gun is put away. [Code; both]
8. The first ground slash holds its hit back for 0.1 s, and a block inside that time means the hit is never sent. Air slashes, later combo slashes and dagger stabs send their hit when they start, so a block after them cancels only the animation. [Verified that the slash still hits when a block cancels an air slash: S6 (`IJJI`) + Code. The rest: Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms, its default]
9. A charge is complete after 52 frames of the charge animation, about 1.73 s. The charged slash that follows cannot be interrupted by any action of the player who makes it. A player who is knocked up and does not recover in the air lies on the floor for 1.0 s and then gets up; no action shortens either. [Code; both. Recovering in the air with jump: Verified, S6 (`IJJI`), S5 + Code]
10. Lengths of the waits: melee dash 0.33 s, gun dash 0.83 s, block exit 0.23 s, draw 0.28 s at its raised speed. [Verified: S8 measured 0.34, 0.86, 0.23 and 0.29 s from video, service not stated + Code; `L15` mod] Air slash 0.50 s before rule 27; shotgun after-shot 0.20 s (male) and 0.23 s (female). [Code; `L15` mod only. The `PS-RG` fork holds no animation files]

Not established: whether `IJJI` used these exact values and lengths; whether the animation files in the `L15` mod are the unmodified originals beyond the lengths S8 measured; the "jump cancel" that S1 describes; gravity cancelling at the top of a jump; whether `STEAM` differs.

## What this system covers

Covered: the states the player's own character can be in, which action each state refuses, holds or lets through, what each action switches off, the input buffers, and how long each wait lasts.

Not covered: movement speeds and wall rules ([movement.md](movement.md)), melee hit shapes and damage ([melee.md](melee.md)), what a block stops ([blocking.md](blocking.md)), weapon stats, spread and ammo ([ranged.md](ranged.md)), who decides a hit ([hit-registration.md](hit-registration.md)).

States used in this doc:

| State | Starts with | Body half that shows it |
|---|---|---|
| Dash | dash | lower |
| Ground slash, combo steps 1 to 4 | slash on or near the floor, sword, kodachi or large sword | lower |
| Slash recovery | a ground slash ending with no further slash buffered | lower |
| Air slash | slash in the air, sword, kodachi or large sword | lower |
| Dagger stab | slash with a dagger | upper |
| Block | block, or slash and alt attack together | upper; legs keep running, jumping or standing |
| Launch or lunge | alt attack on the floor | lower |
| Wall run, wall jump, wall hang | see [movement.md](movement.md) | lower |
| Charging | slash still held when the first ground slash or a dagger stab ends | lower |
| Charged slash | slash once the charge is complete | lower |
| After-shot animation | shoot; see rule 19 for which guns | upper |
| Reload animation | reload | upper |
| Draw animation | swap weapon | upper |
| Hit stun | being slashed, or having a slash blocked | lower |
| Knocked up, falling, lying, getting up | being launched or lunged into | lower |
| Air recovery | jump pressed near the end of the rise | lower |

(ZMyCharacter.cpp, UpdateAnimation, OnShotMelee and OnUpdate; animation tables in AnimationStuff.cpp (R1) and ZCharacter.cpp (R2)) [Code; both]

## Rules

### Engine

1. Starting a different animation on a body half replaces the current one immediately. Each animation has a flag the developers' table header calls "cancellable", but the engine uses it only to decide whether asking for the animation that is already playing restarts it. (RVisualMesh.cpp, SetAnimation; ZCharacter.cpp, SetAnimationLower and SetAnimationUpper) [Code; both]
2. What an action may interrupt is decided by the character's states, tested in the code that handles each action. Rule 5 gives the result. (ZMyCharacter.cpp: ProcessInput, ProcessShot, OnShotMelee, ProcessGuard, ProcessGadget, OnTumble. ZGameInterface.cpp: ChangeWeapon, Reload) [Code; both]
3. When several states are on together, the lower-body animation is picked in a fixed order, first match wins: hit stun, knocked-up states, launch or lunge, air slash, block, slash recovery, ground slash, wall jump, wall hang, dash, wall run, charged slash, rising, falling, charging, running, idle. So a dash started during an air slash moves the character while the slash animation keeps playing. (ZMyCharacter.cpp, UpdateAnimation) [Code; both]
4. Within one frame the actions are tested in this order: jump, block, slash or shoot, alt attack. A held swap is retried at the end of the frame. When block and slash are both possible in the same frame, block wins. (ZMyCharacter.cpp, ProcessInput; ZGameInterface.cpp, OnGameUpdate) [Code; both]

### What each state lets through

5. Y: the action is let through. N: refused. A refused dash is lost; a refused shoot or block input starts on the first allowed frame if it is still held. H: held and retried every frame. B: refused now, but the press is remembered (rule 17). "-": does not apply with the weapon that state needs.

| While in | jump | dash | slash | block | swap weapon | reload | shoot | alt attack |
|---|---|---|---|---|---|---|---|---|
| Dash | B | N | Y, ends the dash state | N | H | Y | Y | Y on the floor, ends the dash state |
| Ground slash | B | see rule 16 | next combo step once this one ends, B | Y, ends the slash | H | - | - | N |
| Slash recovery | B | Y, see rule 16 | B | Y, see rule 8 | H | - | - | Y on the floor |
| Air slash | Y | Y, see rule 16 | N | Y, ends the slash | Y | - | - | N in the air, Y once landed |
| Dagger stab | Y | Y | B on the floor | - | H | - | - | Y |
| Block | Y from the floor; no wall run or wall jump | N | N | - | H | - | - | N |
| Launch or lunge | B | N | B | Y, ends a launch | H | - | - | N |
| Wall run | wall jump after 0.4 s | N | Y as an air slash if rule 10 allows one, ends the wall run | N | Y | Y | Y on a side wall, N straight up a wall | N |
| Wall jump | Y | N | Y as an air slash, ends the state | N | Y | Y | Y | wall hang after 0.4 s, ends the state |
| Wall hang | Y once the hang has caught | N | B | Y, ends the hang | H | - | - | letting go ends the hang |
| Charging | Y from the floor, the charge stops | N | - | Y by the block input, the charge stops | Y, ends the charge | - | - | Y on the floor |
| Charged slash | B | N | B | N | H | - | - | N |
| After-shot animation | Y | Y | - | - | H | Y, replaces it | Y when the slot's fire delay is over | - |
| Reload animation | Y | Y | - | - | Y, throws the reload away | N | N | - |
| Draw animation | Y | Y | B | Y | Y by slot, N by next or previous weapon | Y | N | N |
| Hit stun | N; counts when the stun ends if still held | N | B | accepted, but not shown until the stun ends; what it protects before that is in rule 21 of [blocking.md](blocking.md) | Y, see rule 30 | Y | N | N |
| Knocked up, falling, lying, getting up | N, except rule 30 | N | B | N | H | N | N | N |
| Air recovery | B | N | Y | N | H | N | Y | N |

[Code; both. The cells for block during a slash or a launch, swap during an air slash, reload during the after-shot animation, slash during a dash, wall run or wall jump, and dash during a block are Verified by S1 or S6. Those for slash and block in air recovery are Verified by S10 (`JP`).]

In the air a let-through jump can only be a kick off a wall, the start of a wall run along a side wall, or a jump off a wall hang; see [movement.md](movement.md). One narrow case is left out of the table: a player who is still in the falling state but already on the floor can start a launch or lunge. The scope of the sniper rifle, which also uses alt attack, was left out as well. (ZMyCharacter.cpp, ProcessInput and ProcessGadget) [Code; both]

### Block

6. Block needs a sword or kodachi. Dagger, dual dagger and large sword cannot block. It starts in two ways: the block input at any time, or slash and alt attack held together when one of them is newly pressed and either alt attack came within 0.1 s after the first ground slash began, or slash came within 0.1 s after a launch began, or both were pressed in the same frame. Starting a block ends a ground slash and resets its combo count, ends an air slash, ends a launch, and ends a wall hang. (ZMyCharacter.cpp, ProcessGuard) [Verified that block cancels a slash at any point: S6 (`IJJI`), S1, S10 (`JP`) + Code. Verified that an alt attack pressed right after a slash starts a block: S10 (`JP`) + Code. Verified that sword and kodachi can block and daggers cannot, with a block input of its own or with both attack inputs: S6 (`IJJI`), S5 + Code. Verified that block cancels a launch: S6 (`IJJI`), "canceling the uppercut with a block", S10 (`JP`) + Code. The rest: Code; both]
7. A block ends when its input is released, after 2.0 s, or as soon as it stops a slash. Ending it plays an exit animation on the upper body, and the block state lasts until that animation has finished. No slash, dash or swap passes before then. (ZMyCharacter.cpp, OnUpdate and OnMeleeGuardSuccess) [Verified for the three ways it ends: S10 (`JP`), which says about 2 s + Code. The rest: Code; both. S6 (`IJJI`) says no other special action, "such as dashing", is possible while guarding: Verified for the dash. S8 measured a block as 0.23 s, longer when the button is held: that is the exit animation's length] S6 also says a block sometimes "tends to stick" for a few seconds after the key is let go. [Single-source; `IJJI`] No cause for that was found; the only time limit on a block in the code is the 2.0 s above. When a block starts and stops protecting is in [blocking.md](blocking.md).
8. A block started during slash recovery does not switch the recovery off. The recovery then ends only when the running, standing or jumping animation that the legs show during the block completes a loop. If the block is over before that, jump and slash stay refused and a swap stays held, and the legs stay in that animation. The idle loop is much longer than the running loop, so the wait is longest after a block made standing still. (ZMyCharacter.cpp: ProcessGuard, UpdateAnimation, OnUpdate) [Code; both] S6 (`IJJI`) describes the same thing from play as the "Slide Dance": slash, block at the end of the slashing animation, then press jump. "Your character should not jump, but should just stand there", and with a direction pressed the character slides instead of running, very quickly after a dash. A launch ends it, unless a block cancels the launch. [Verified that jump stays refused, that the legs stay in one animation while the character moves, and that a launch ends it: S6 (`IJJI`) + Code; both] S11 (`KR`) knows it as turning into a statue: tap block in the motion back from a ground slash, with a sword or kodachi, and the character moves about stiffly for a moment. [Single-source for the name]
9. The hit of the first ground slash is sent 0.1 s after the slash begins, and only if that slash is still going on. Air slashes, combo steps 2 to 4 and dagger stabs send their hit at the moment they start. When the hit is then tested is in [hit-registration.md](hit-registration.md). (ZMyCharacter.cpp, OnShotMelee and OnUpdate) [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms] S6 says the block in a butterfly "cancels the slash animation, but still allows the slash to go through". [Verified for the air slash: S6 (`IJJI`) + Code] For its floor version, dash, slash, block, S6 asks for a slower block, "since the blocking animation will override the slash very quickly". [Single-source; `IJJI`] That fits the 0.1 s.

### Slash

10. Height decides the kind of slash. Rising faster than 100 units per second, or more than 80 units above the floor: air slash. Otherwise a ground slash, except that the first and second combo steps are refused, and the press dropped, while the character is in the air more than 20 units above the floor. (ZMyCharacter.cpp, OnShotMelee) [Code; both]
11. Starting any slash or stab switches the dash state off. Starting an air slash or a dagger stab also switches the wall-run and wall-jump states off. Jump, block, swap weapon and dash are then tested as if the dash or wall move had ended. (ZMyCharacter.cpp, OnShotMelee) [Verified: S6 (`IJJI`), S1 + Code; for a dash in the air also S10 (`JP`), for a dagger stab during a dash S11 (`KR`). S6: a slash drops the player off a wall run; a wall jump can be cancelled "by slashing with a melee weapon"; and jump, dash, slash, dash "allows you to dash twice in succession"]
12. An air slash ends when its animation ends, also after a landing. A swap does not end it: another slash is refused until the animation is over, even after swapping back. A slash pressed during it is dropped, and holding slash does not repeat it, so the next one needs a new press after it has ended. (ZMyCharacter.cpp, OnShotMelee, ProcessShot and OnUpdate) [Code; both]
13. During a ground slash the character's velocity is set to zero every frame and gravity is off. With rule 10, a ground slash can start in the air within 20 units of the floor and hold the character there. An air slash changes neither speed nor gravity. (ZMyCharacter.cpp, OnUpdate and GetGravityConst) [Code; both]
    Players describe this more broadly. S1 calls slashing near landing or at the top of a jump "gravity cancelling" and says it gives time for a late dash. [Single-source; version unclear] The near-landing case fits the code; the top-of-jump case was not found in it.
14. The combo has four steps. With a sword or kodachi, a step ends in its recovery unless the next slash is buffered. With a large sword the third step ends the combo without recovery, unless a fourth slash is buffered. (ZMyCharacter.cpp, OnUpdate) [Verified for the four steps of sword and kodachi: S10 (`JP`) + Code. S6 gives other numbers; see rule 1 of [melee.md](melee.md). The rest: Code; both] S10 describes a way round the four steps: after the first slash an alt attack cancels its motion without starting a launch, and the first slash can be made again, without end. One of its pages keeps this to the kodachi, the other includes the sword. [Single-source; `JP`] In the code an alt attack in the first 0.1 s starts a block (rule 6), and a later one is refused and ends nothing. Not reconciled. The fourth step has a recovery state, but the `L15` mod's animation set holds no animation for it, so there the state lasts a single frame. (RAnimationMgr.cpp, GetAnimation; man01.xml, woman01.xml) [Code; `L15` mod]

### Dash and jump

15. A dash is a double tap of one direction: press, release, press, with the first press no more than 0.2 s old. It is allowed in the air. (ZGameInput.cpp, constructor and GameCheckSequenceKeyCommand; ZMyCharacter.cpp, OnTumble) [Code; both. The double tap: Verified, S6 (`IJJI`) + Code]
16. The dash state ends when whatever lower-body animation is playing finishes, or earlier by rule 11, by a launch or lunge, or by a charged slash. No timer limits one dash after another: a constant of 0.5 s that the developers commented as the delay between consecutive tumbles is defined and never read. A dash asked for during a ground slash, a slash recovery or an air slash is accepted and switches the dash state on while the slash animation keeps playing. In a ground slash rule 13 stops the movement; in the other two the character moves. S11 (`KR`) describes both from play: a dash pressed in the motion back from a ground slash moves the character without a dash motion, and after a jump, a slash and a swap to a gun no roll comes for a while. From then on block and jump are refused and a swap is held, until that animation ends or another slash starts. So during an air slash the order matters: swap and then dash goes through at once, dash and then swap waits. (ZMyCharacter.cpp: OnUpdate, OnTumble, ProcessGuard; ZGameInterface.cpp, ChangeWeapon) [Verified that the character moves without a dash motion: S11 (`KR`) + Code. The rest: Code; both. S6 (`IJJI`) and S2 give the half step in that order: slash, swap, dash]
17. Buffers. (ZMyCharacter.cpp: ProcessInput, ProcessShot, ProcessGuard, ProcessGadget, UpdateButtonState, OnChangeWeapon; ZGameInterface.cpp: ChangeWeapon, OnGameUpdate) [Code; both, except the last point]
    - A jump press is remembered for 0.3 s and used as soon as a jump is allowed.
    - A slash press is remembered for 0.4 s. While an air slash or an airborne dagger stab is showing, a press is dropped. A swap also drops a remembered press. S3 gives "roughly 0.4s" for `STEAM`. [Single-source; `STEAM`]
    - A gun fires on the first frame it is allowed while shoot is held, and a block starts on the first frame it is allowed while the block input is held. A tap that was refused is lost, and so is a block asked for with both attack inputs. [Verified for the gun: S6 (`IJJI`), hold the slash, swap, "and the gun will fire" + Code]
    - A held swap keeps only the latest request and never expires. Pressing the slot already in hand does not cancel it.
    - An alt attack press made while refused is lost in the `L15` mod. In the `PS-RG` fork a press made during a ground slash, a block, a launch, a wall run, hit stun or a draw fires when that state ends, if the input is still held. [Code; per build as stated]
18. Conflict on jump. S1 says a jump before a dash cancels "the delay from the previous dash", also in the air. [Single-source; version unclear] In the code a jump is refused while the dash state is on, and no dash-to-dash delay exists (rule 16). [Code; both] Not reconciled.

### Swap weapon and reload

19. The after-shot animation holds a swap until it has finished, but it does not always play.
    - Shotgun: plays in every state, except that a shot fired while the legs show a dash starts none. [Code; both] S6 says shotguns need no timing in a swap shot, because their switching time "leaves enough delay". [Single-source; `IJJI`]
    - Pistols, revolvers, SMGs and rifles, single or paired: the engine drops the animation unless the legs show the idle animation. So these guns hold a swap only when fired standing still. [Code; both] S6 says of two revolvers that "constantly moving while you swapshot produces faster firing rates than when you stand still". [Verified for the revolver: S6 (`IJJI`) + Code]
    - Machine guns: the `L15` mod's weapon list gives them the shotgun's set of animations, so they behave like a shotgun. Which set the `PS-RG` fork gives them is not in its repository. (weapon.xml in GunZ/model.mrs) [Code; `L15` mod]
    - Rocket launcher: a shot starts no after-shot animation at all. [Code; both] S6 says a second launcher can fire right after the first if the swap is pressed as soon as the first rocket is out, and that a swap pressed too early cancels the shot. [Single-source; `IJJI`] Both fit a swap that nothing holds.
    - Grenades: play in every state. Kits: only when used standing still. [Code; both] A developers' note in R2 says players threw kits while running because that skipped the throw, complained of delay when the animation was put back, and so got the old behaviour again. S6 teaches that move for `IJJI`, as "Quickmedding": run straight into a wall and use different kits in turn. [Verified that players used it: S6 (`IJJI`) + the note in R2, `L15` mod]

    (RVisualMesh.cpp, SetAnimation by name; ZMyCharacter.cpp, OnShotRange, OnShotRocket, OnShotItem and OnShotCustom)
20. A swap is held, not refused, during: wall hang, ground slash, slash recovery, dash, launch or lunge, block, knocked-up states, air recovery, charged slash, and an unfinished after-shot animation or dagger stab. It is not held by an air slash, a wall run, a wall jump, charging, hit stun, the reload animation or the draw animation. Next-weapon and previous-weapon swaps are dropped while a draw animation is unfinished. (ZGameInterface.cpp, ChangeWeapon) [Verified that a swap cancels an air slash: S6 (`IJJI`), S1, S7, S11 (`KR`) + Code. The rest: Code; both] S1 limits this cancel to slashes in the air. S3 says it outright for `STEAM`: a ground slash locks the swap through strike and recovery, an air slash does not. [Single-source; `STEAM`] S6 describes one held swap: after a charged slash made on a wall run, a swap to a gun goes through only when the character leaves the wall, and the gun then fires. It stands in the guide's list of glitches. [Single-source; `IJJI`]
21. A swap switches the lower-body animation to the new weapon's version of the same animation, keeping how far it had played, and starts the draw animation on the upper body. While the draw animation plays, both body halves run at 1.2 times normal speed, and shoot, slash and alt attack are refused. Block, dash and jump are not tested against it. A block takes the place of the draw animation, so a slash is free once that block has ended. (ZCharacter.cpp: ChangeWeapon, OnChangeWeapon, UpdateLoadAnimation, UpdateSpeed; RVisualMesh.cpp, SetAnimation; ZMyCharacter.cpp: ProcessShot, ProcessGadget) [Code; both] Guns have no air-slash animation of their own. In the `L15` mod's tables the lookup then falls back to the sword's, so the legs finish the air slash while the gun is drawn. (RAnimationMgr.cpp, GetAnimation; man01.xml, woman01.xml) [Code; `L15` mod] S8 measured that after a swap out of a slash the gun's muzzle points straight ahead only about 0.43 s after the slash began. It gives the same 0.43 s for how long after an air slash a dash stays silent; see [movement.md](movement.md). [Single-source; version unclear]
22. Each gun slot has its own timer: after a shot, that slot cannot fire again for the weapon's delay value in milliseconds. A swap does not reset any slot's timer, and reload does not shorten it. For the melee weapon the timer is kept but never tested; its pace comes from rules 12, 14 and 27. (ZMyCharacter.cpp, ProcessShot) [Code; both] S4 says the same of `STEAM`: that timer "keeps running exactly the same". [Single-source; `STEAM`] S10 teaches what follows from it: switch between two guns, and one fires during the delay of the other. [Verified: S10 (`JP`) + Code] Conflict: S9 says of its reload half step that reload "also cancels the shooting delay, so the same gun may be shot off at a quicker rate". [Single-source; version unclear] Neither repository does that. Not reconciled.
23. Reload is accepted when a gun is selected, it has spare ammo, its magazine is not full, the character is not knocked up and is not already reloading. It replaces whatever the upper body is doing with the reload animation. The ammo is refilled only when that animation has played to its end. A swap is not held by the reload animation, and the swap's draw animation replaces it, so the reload is thrown away. Reload pressed after a shot therefore removes the wait in rule 19. (ZGameInterface.cpp, Reload; ZGame.cpp, OnPeerReload; ZItem.cpp, isReloadable; ZMyCharacter.cpp, Animation_Reload and OnUpdate) [Verified: S6 (`IJJI`), S1, S8, S11 (`KR`) + Code. The discarded reload: Code; both] S8 measured one video frame, 0.01 s, between the shot of a reload shot and the next weapon coming out. S6 words it as "the reload cancels the delay on switching", and puts a shotgun reload shot at "roughly the speed of a revolver". S4 gives the same order for `STEAM`: shoot and reload almost together, then swap once the reload has registered. [Single-source; `STEAM`]

### Walls and alt attack

24. During a wall run and a wall jump, dash and block are refused and swap weapon passes. A wall run ends by a jump off, by an air slash or a dagger stab, or by itself. The wall-jump state lasts until landing; an air slash, a dagger stab, a new wall run or a wall hang ends it sooner. (ZMyCharacter.cpp: OnTumble, ProcessGuard, OnShotMelee, ProcessInput, OnUpdate) [Code; both. Jump or slash ending a wall run: Verified, S6 (`IJJI`) + Code] Conflict: S6 lists "Jump or slash or block" as ways out of a wall run. Its section on wall running names only jump and slash. [Single-source; `IJJI`] Mustafa remembers from `IJJI` that a block straight out of a wall run worked. [Single-source: player memory] In both repositories block is refused there. Not reconciled.
25. A kick off a wall in mid-air, unlike a jump out of a wall run or a wall hang, also switches off an after-shot animation or dagger stab on the upper body, so a swap no longer waits for it. (ZMyCharacter.cpp, ProcessInput) [Code; both]
26. A launch or lunge sends its effect 0.18 s after it starts, and only if it is still going on, so a block inside that time cancels it. (ZMyCharacter.cpp, ProcessGadget and OnDelayedWork) [Code; both] A wall hang is refused during a wall run, a block, a dash, a launch, an air-slash animation, and the first 0.4 s after a wall jump. Asking for it after that switches the wall-jump state off, even when no hang follows. S1 says the wall hang cancels "the locked state" after a wall run or wall jump. S10 climbs with it: wall jump, tap the wall hang, dash, wall jump. (ZMyCharacter.cpp, OnGadget_Hanging) [Verified for the wall jump: S1, S10 (`JP`) + Code. For the wall run: S1 only, Single-source; version unclear]

### Slash speed, charge, hit stun and knockdown

27. While a melee weapon shows a ground slash, slash recovery, air slash or dagger stab, the animation speed is scaled so that it lasts its authored length plus the weapon's delay value minus a base length per weapon type. A sword with a delay value of 349 and a base of 299 therefore takes 0.05 s longer than authored for each of them. (ZCharacter.cpp, UpdateSpeed; GetSelectWeaponDelay in AnimationStuff.cpp (R1) and ZCharacter.cpp (R2)) [Code; both] Weapon detail belongs in [melee.md](melee.md).
28. Charging starts when slash is still held as the first ground slash or a dagger stab ends, and needs slash held throughout. It completes when the charge animation passes frame 52, about 1.73 s. Anything that makes the legs show another animation before that ends the charging; a finished charge is not affected. The finished charge lasts 15 s; one gained by blocking a slash lasts 1 s. A swap to anything but the melee weapon loses it. (ZMyCharacter.cpp: OnUpdate, EnterCharge, Charged, OnMeleeGuardSuccess; ZCharacter.cpp, ChangeWeapon and the per-frame update; ZGameAction.h) [Code; both]
29. A charged slash refuses movement input, jump, dash, slash, block and alt attack and holds a swap, until its animation ends or the character is slashed, blocked or knocked up. In the air it switches to a landing animation, on the floor once 11 frames (0.37 s) have played, or after 2.0 s without landing when its animation has ended. (ZMyCharacter.cpp: ProcessInput, OnShotMelee, ProcessGuard, OnTumble, ChargedShot, JumpChargedShot, OnUpdate) [Code; both] Conflict on its length: S2 says the player who makes one is "very vulnerable for about 1.5 seconds", and S6 (`IJJI`) says a player whose charged slash missed is "unable to attack for approximately 1.5 seconds". [Community consensus; `IJJI` and unclear] The animation on the ground lasts 0.83 s with a sword, kodachi or dagger, and nothing in the code holds the player after it. [Code; `L15` mod] Not reconciled; see [melee.md](melee.md).
30. Hit stun ends when its animation ends. Being slashed switches off a ground slash, a launch, a wall hang and charging; having a slash blocked switches off that slash or charged slash. A dash, a slash recovery or an after-shot animation that was going on is not switched off, so it still holds a swap. Being knocked up switches off a ground slash, a launch, a wall hang and a charged slash. When it comes from a launch it also switches off a block and whatever the upper body shows, a reload included; a lunge does not do that. A player who is knocked up and pressed jump less than 0.5 s before the rise ends goes into air recovery, which lasts until landing. Otherwise the player falls, lies on the floor for 1.0 s, and gets up. (ZMyCharacter.cpp: OnDamagedAnimation, ShotBlocked, OnBlast, OnDashAttacked, OnUpdate) [Code; both. The recovery with jump, after a launch or a lunge, and no control until landing: Verified, S6 (`IJJI`) + Code] S5 says jump must be pressed "at or before the peak of the flip". [Single-source; version unclear] S10 says to press it at the moment the attack lands. [Single-source; `JP`] Before landing, it says, a player who recovers can neither move nor block but can attack, for instance someone who waits for the landing. In both repositories a slash and a shot go through in that state and a block does not (rule 5). [Verified: S10 (`JP`) + Code]

### Other clients

31. Each client checks every incoming shot or slash, its own included. If it comes from the same weapon as the previous one and sooner than that weapon's delay value, it is ignored, with two exceptions for melee: it counts if at least 0.23 s have passed, and for kodachi and dual dagger if at least 0.11 s (`PS-RG` fork) or 0.099 s (`L15` mod) have passed. (ZCharacter.cpp, CheckValidShotTime; ZGame.cpp, OnPeerShot) [Code; both, last value per build. For slashes in the `PS-RG` fork: "vanilla" rooms only]

### Checks that exist in the code but are switched off

32. R2 keeps commented-out code, most of it under Korean developer notes. These checks are present and disabled. R1 has had such code removed. [Code; `L15` mod]
    - Dash refused in the air. The note says it was blocked once and opened again because players protested. (ZMyCharacter.cpp, OnTumble)
    - Swap refused while the current animation is flagged not cancellable and unfinished. The note above it reads "prevent unwanted weapon change". (ZCharacter.cpp, ChangeWeapon)
    - Swap held until the selected weapon's fire delay is over. (ZGameInterface.cpp, ChangeWeapon)
    - Swap refused while any upper-body animation other than reload is unfinished. (ZGameInterface.cpp, ChangeWeapon)
    - Reload refused while any upper-body animation is playing. The note above it starts with "temporary". (ZGame.cpp, OnPeerReload)
    - A stamina cost for dash and for jump. (ZMyCharacter.cpp, ProcessInput and OnTumble)

### Importance to audience

| Rules | Rating | Reasoning |
|---|---|---|
| 6, 7 and 9, block cancels a slash | Essential to the feel | S6 lists it among its three basic cancels, S2 builds its first move on it. [versions.md](../versions.md) records a player's reaction to the `KR-MS` plan to remove it |
| 8, slash recovery outliving a block | Forgettable | S6 lists it under useless moves, with "no applicable use besides being amusing" |
| 20, swap cancels an air slash | Essential to the feel | S2, S6 and S7 all teach the move built on it; S2 calls it the basis of almost all quick-movement combat |
| 19 and 23, reload removes the wait before a swap | Essential to the feel | S1, S2, S4, S6 and S7 all teach it as a named move |
| 11, slash ends the dash and wall states | Essential to the feel | S1 names it as what allows dashing again and climbing walls |
| 15, dash in the air | Essential to the feel | R2's developer note says players protested when it was blocked |
| 30, recovering in the air | Essential to the feel | S6 calls it "crucial to know" against players who launch or lunge; S5 explains it too |
| 26, wall hang | Nice to have | S1 presents it as a built-in climbing aid |
| 13, gravity | Nice to have | S1 ties it to its most advanced combos only |
| 17, buffers | Not rated | No player discussion found beyond the advice in S3 and S6 to hold the attack input |
| 1 to 4, 27, 31, 32 | Not rated | Code facts; no player discussion found |

## Values

None of these is confirmed for `IJJI`.

### Constants in the code

[Code; both, unless a build is named]

| Value | What it is | Where |
|---|---|---|
| 0.3 s | Jump press remembered | ZMyCharacter.cpp, JUMP_QUEUE_TIME |
| 0.4 s | Slash press remembered | ZMyCharacter.cpp, SHOT_QUEUE_TIME |
| 0.1 s | Window for starting a block with slash and alt attack; also the hold-back of the first ground slash's hit | ZMyCharacter.cpp, GUARD_TIME |
| 2.0 s | Longest block. S10 (`JP`) also says about 2 s | ZMyCharacter.cpp, GUARD_DURATION |
| 0.2 s | Double-tap window for a dash, first press to second press | ZGameInput.cpp, DASH_SEQUENCE_TIME |
| 0.5 s | Delay between dashes: defined, never used | ZMyCharacter.cpp, TUMBLE_DELAY_TIME |
| 0.18 s | Launch or lunge effect sent after start | ZMyCharacter.cpp, ProcessGadget |
| 0.2 s | After a slash's hit is sent, the attacker is tested against a blocking target and stunned if one is found. A charged slash runs this test 0.25 s after its start, 0.15 s in the air. `PS-RG` fork: "vanilla" rooms | ZMyCharacter.cpp, OnShotMelee, OnDelayedWork, ChargedShot and JumpChargedShot |
| 0.3 s and 0.2 s | Charged slash hit sent after start, on the ground and in the air. `PS-RG` fork: "vanilla" rooms; otherwise 0.45 s and 0.35 s | ZMyCharacter.cpp, ChargedShot and JumpChargedShot |
| 52 frames, 1.73 s | Charge complete | ZMyCharacter.cpp, OnUpdate |
| 15 s and 1 s | A finished charge lasts; a charge from blocking a slash lasts. S10 (`JP`) also says about 1 s for the second | ZGameAction.h, CHARGED_TIME and COUNTER_CHARGED_TIME |
| 1.0 s | Lying on the floor after a knockdown | ZMyCharacter.cpp, OnUpdate |
| 0.5 s | A jump press this recent when the rise ends gives air recovery | ZMyCharacter.cpp, OnUpdate |
| 15 frames, 0.5 s | Falling turns into lying when the player is on the floor and the falling animation has passed this frame | ZMyCharacter.cpp, OnUpdate |
| 100 units/s, 80 units, 20 units | Air slash above this rising speed or this height; first and second ground slash refused in the air above the last height | ZMyCharacter.cpp, OnShotMelee |
| 0.4 s | Wall hang refused after a wall jump; also the time a wall hang needs to catch, and a wall run before it can be jumped from | ZMyCharacter.cpp, OnGadget_Hanging and ProcessInput |
| 1.2 times | Speed of both body halves during the draw animation | ZCharacter.cpp, UpdateSpeed |
| 266, 299, 299, 299, 399 ms | Base length subtracted from the delay value of dagger, dual dagger, sword, kodachi, large sword | GetSelectWeaponDelay |
| 0.23 s | Shortest gap between two slashes of one weapon that clients accept when the weapon's delay is longer | ZCharacter.cpp, CheckValidShotTime |
| 0.099 s, `L15` mod. 0.11 s, `PS-RG` fork | The same for kodachi and dual dagger | ZCharacter.cpp, CheckValidShotTime |

### Animation lengths

[Code; `L15` mod only] Read from the client's animation files in R2 (GunZ/Model/man.mrs and woman.mrs). The `PS-RG` fork holds none. Frames at 30 per second, at normal speed, the same for both sexes unless noted.

| Animation | Frames | Seconds |
|---|---|---|
| Dash, melee weapon in hand | 10 | 0.33 |
| Dash, gun or item in hand | 25 | 0.83 |
| Air slash: sword and kodachi; large sword | 15; 20 | 0.50; 0.67, before rule 27 |
| Ground slash, sword, steps 1 to 4 | 9, 9, 12, 24 | 0.30, 0.30, 0.40, 0.80, before rule 27 |
| Ground slash, kodachi, steps 1 to 4 | 7, 9, 12, 21 | 0.23, 0.30, 0.40, 0.70, before rule 27 |
| Ground slash, large sword, steps 1 to 4 | 18, 20, 22, 40 | 0.60, 0.67, 0.73, 1.33, before rule 27 |
| Slash recovery, after steps 1 to 3 | 10; sword after step 1: 5 | 0.33; 0.17, before rule 27 |
| Dagger stab | 8 | 0.27, before rule 27 |
| Block entry; block exit | 3; 7 | 0.10; 0.23 |
| Draw, every gun and melee weapon | 10 | 0.33 authored, 0.28 at 1.2 times |
| Draw, grenade | 20 | 0.67 authored, 0.56 at 1.2 times |
| After-shot, shotgun and machine gun | 6 male, 7 female | 0.20, 0.23 |
| After-shot, single pistol or SMG; paired | 5; 6 | 0.17; 0.20 |
| After-shot, rifle | 5 male, 7 female | 0.17, 0.23 |
| Grenade throw | 15 | 0.50 |
| Reload, single pistol or SMG | 40 | 1.33 |
| Reload, paired guns, shotgun, machine gun, rifle, rocket launcher | 60 | 2.00 |
| Launch: sword; kodachi | 17; 30 | 0.57; 1.00 |
| Lunge, dagger | 45 | 1.50 |
| Charged slash on the ground: large sword; others | 42; 25 | 1.40; 0.83 |
| Charged slash in the air, landing part: large sword; others | 25; 16 | 0.83; 0.53 |
| Hit stun: slashed; hit by a charged slash; own slash blocked | 10; 36; 30 | 0.33; 1.20; 1.00 |
| Knocked up, rise: by a launch; by a lunge | 20; 15 | 0.67; 0.50 |
| Getting up | 30 | 1.00 |
| One loop of running; of idle with a sword | 20; 100 male, 90 female | 0.67; 3.33, 3.00 |

S8 measured some of the same things on video at 100 frames per second, without naming the service or the weapon:

| Measured by S8 | Its figure | From the files |
|---|---|---|
| Dash | about 0.34 s | 0.33 s |
| Gun dash | about 0.86 s | 0.83 s |
| Block, short press | about 0.23 s | exit 0.23 s |
| Swap to a sword or kodachi, until the motion ends | about 0.29 s | 0.28 s |
| Swap to a gun, until it can fire | about 0.30 s | 0.28 s |
| Reload | 203 to 204 frames, so 2.03 to 2.04 s; the page prints it as "0.203" s | 1.33 s single, 2.00 s the rest |

[These lengths: Verified; S8 + Code, `L15` mod. The reload: for the 2.00 s group only]

S10 (`JP`, 2007) gives two of the other lengths in words. An attacker whose slash is blocked at close range cannot act for about 1 s, as in the files. [Verified; S10 + Code, `L15` mod] A charged slash stuns for about 2 s, where the files say 1.20 s. [Single-source here; see rule 29 of [melee.md](melee.md)]

How the reading was checked: every file parsed to its last byte, the last key of each file equals the frame count in its header, and the lengths of the dagger stab and the sword's first slash agree with the 266 and 299 ms that the code's own notes give for them. The notes give 299 and 399 ms for the kodachi and the large sword, which these files do not match (233 and 600 ms). The archive entries are dated 30 May 2021, so they were repacked, and changes to the lengths S8 did not measure cannot be ruled out.

"Code" for these lengths means a data file, not program code. No `IJJI` source gives any of them.

Two leads on `KR-MS` plans, both Single-source there: a shooting delay of roughly 400 ms after a slash shot and a swap animation delay of 500 ms. See [versions.md](../versions.md), rows C3 and C4.

## Version differences

- **`IJJI` against the code.** No `IJJI` build was read. S6, written for `IJJI` in March 2007, supports these rules: block cancels a slash and a launch, with a sword or kodachi only (6), no dash while blocking (7), a recovery that outlives a block (8), an air slash that still hits after a block (9), a slash that ends a dash, a wall run and a wall jump (11), a gun that fires after a swap while the attack input is held (17), revolvers that swap sooner when fired on the move (19), a swap that cancels an air slash (20), reload that removes the wait before a swap (23), and recovery in the air with jump (30). It contradicts three: the number of slashes in a string (14), block out of a wall run (24), which Mustafa remembers as well, and the time lost after a charged slash (29). For every number, for the swap held by a ground slash, for the after-shot rule on guns other than the revolver, for the jump and slash buffers and for the charge and knockdown times, no period source confirms the same behaviour for `IJJI`.
- **Age of S6.** The guide began in 2005 for `INT` and says the same rules apply to both versions. Its revision history says version 0.9 of March 2007, the one read, was a full overhaul that added the reload shot and swap shot sections. It does not date the other K-style sections. The list of glitches was first added in November 2005.
- **ijji switches in the `L15` mod.** R2's client code names NHN USA, the ijji operator, in its per-service switches, next to Korea, Japan and Brazil. ZMyCharacter.cpp, ZGameInput.cpp, ZCharacter.cpp, ZItem.cpp and the parts of ZGameInterface.cpp cited here contain none, so in that code the rules above are the same for every service. One switch touches rule 31: a client built for NHN USA also ignores an attack sent from too far away; see [hit-registration.md](hit-registration.md). [Code; `L15` mod]
- **`L10` line against `L15`.** The two repositories agree on every rule above, except the alt-attack press (17), the kodachi and dual-dagger gap (31) and the build-only items below. R2 carries a developer note that 0.11 s often lost the second hit of one named weapon, that 0.1 s still did when pressed very fast, and that 0.099 s was chosen. This answers row C9 of [versions.md](../versions.md) for that value. [Code; `L15` mod, `PS-RG` fork]
- **`PS-RG` fork only.** Outside "vanilla" rooms a slash's hit goes out through the fork's own command, 0.20 s after the first ground slash starts, 0.15, 0.20 and 0.25 s after steps 2 to 4 start, and 0.10 s after an air slash or stab starts, instead of rule 9. Only a block within the first 0.1 s of the first slash stops it; once it is scheduled, no state is tested any more. An option lets next-weapon and previous-weapon swaps pass during the draw animation. In those same rooms a line commented "Stop dash locks" switches the dash state off when the player is hit by a charged slash. On the ground, a finished charge is used up when the charged slash starts instead of 0.3 s later; the fork's note calls this a temporary fix for a double charged slash. (ZMyCharacter.cpp, OnShotMelee, OnUpdate and ChargedShot; ZGameInterface.cpp, ChangeWeapon; ZGame.cpp, OnPeerMassive) [Code; `PS-RG` fork]
- **`L15` mod only.** A room modifier named "no massive" stops charging, one that refills ammo at once still plays the reload animation "to allow reload shots", and an item called "spy case" can block. Short English notes stand beside the first two; who added the three is not established. (ZMyCharacter.cpp: EnterCharge, ProcessGuard; ZGame.cpp, OnPeerReload) [Code; `L15` mod]
- **`KR-MS` and `STEAM`.** See [versions.md](../versions.md), rows C3 to C8. Added here: S4 mentions an "auto-reload after firing" option in the 2026 controls and advises retesting the reload cancel with it on. [Single-source; `STEAM`]

## Techniques that depend on it

Planned docs, not written yet:

- `techniques/butterfly.md`: rules 6 to 11.
- `techniques/slash-shot.md`: rules 10, 12, 17, 20, 21, 22.
- `techniques/reload-shot.md`: rules 19, 20, 22, 23.

Named in S1, S2, S6 or S7 and built on the same rules, with no doc planned yet: half step, half-half step, light step and flashstep (rules 11, 16, 20), wall climbing by slash and propel (rule 11), void step (rule 9), slide dance (rule 8), swap shot (rules 17, 19, 21, 22), quickmedding (rule 19), late dash and blind dash (rule 13). S11 (`KR`) names more: rebound step (rules 16, 21), jab (rule 9), a slash string kept going through charging (rule 28), and for the dagger dash cancel (rule 11), yoyo and blink step (rule 41 of [movement.md](movement.md)).

## Open questions

Checks that need a running game are parked since 2026-12-30: Mustafa does not run `STEAM` for now, so they wait for clips, screenshots or posts by other players.

1. Did `IJJI` use these values? Check: watch ijji-era footage with a known frame rate and count frames from slash to block and from a shot to the swap.
2. Are the lengths S8 did not measure (slashes, recoveries, after-shot, launch, stuns) the originals, and does `STEAM` use the same lengths as the `L15` mod? Check: on `STEAM` at 60 frames per second, film a melee dash, a gun dash, a draw and a block release, count frames, and compare with the table (20, 50, 17 and 14 frames at 60 per second).
3. S1's jump cancelling (rule 18). Check: film dash, jump, dash on the floor and in the air, with and without the jump, and compare the gap between the two dashes.
4. Gravity cancelling at the top of a jump (rule 13). Check: film a slash at the peak of a jump and say whether the character stops falling and which slash animation plays.
5. Block out of a wall run (rule 24): S6 and Mustafa's memory of `IJJI` say yes, the code says no. Check: a clip of a player who runs along a wall with a sword and blocks. Does the block show before the run has ended?
6. The after-shot rule for guns other than the revolver (rule 19), and the machine gun above all, which only the `L15` mod's files place with the shotgun. Check: on `STEAM`, fire a machine gun and swap at once, first standing still and then running, then do the same with a rifle. Say whether the swap comes later when standing still.
7. Refined Gunz and Open GunZ themselves could not be opened; access is refused. R1 is a fork of them. To read the originals, attach from Asunaya/RefinedGunz: ZMyCharacter.cpp, ZGameInterface.cpp, ZCharacter.cpp, ZGameInput.cpp, ZGame.cpp and AnimationStuff.cpp.
8. No unmodified copy of `L10` or `L15` was read, and which service and date R2's code comes from is not known. R2's history begins with an import that already holds the additions. Check: an untouched "1.5" source, if you have one, attached for the same files.
9. S3 and S4 state details that match code constants, such as the 0.4 s. Are they tested on `STEAM` or taken from the leaked code? Check: ask the site, or run check 2.

## Sources

### Code

Read on 2026-12-26 at the same commits as on 2026-11-13.

R1: https://github.com/fxpgunz/gunz-1.0 at commit 4428be6 (14 May 2022). Build: `PS-RG` fork. Its README calls it the Open GunZ source, forked from Refined Gunz, with updates from iGunZ. Paths are under src/.

R2: https://github.com/rafadsm/Gunz1.5 at commit 6a30fdd (16 Jul 2021). Build: `L15` mod. Its README holds only the title, and nothing in it states where the source came from. The files below entered in its first code commit and were not changed after. Paths are under Stable/ unless noted.

| File | R1: how much was seen | R2: how much was seen |
|---|---|---|
| Gunz/ZMyCharacter.cpp | All, 2,896 lines | Not all, of 3,797 lines. Every function cited above in full. Not seen: spread, death, and the functions for R2's own additions |
| Gunz/ZMyCharacter.h | All | Not opened |
| Gunz/ZCharacter.cpp | The functions cited above only | The functions cited above and the animation tables only |
| Gunz/ZGameInput.cpp | All | Dash sequence setup, GameCheckSequenceKeyCommand, and the block and reload keys only |
| Gunz/ZGameInterface.cpp | ChangeWeapon, OnGameUpdate, Reload only | ChangeWeapon, OnGameUpdate, Reload only |
| Gunz/ZGame.cpp | OnPeerShot, OnReloadComplete, OnPeerReload, and part of OnPeerMassive only | OnPeerShot, CanISeeAttacker, OnReloadComplete, OnPeerReload, and part of OnPeerShot_Melee only |
| Gunz/ZItem.cpp | isReloadable only | isReloadable and Reload only |
| Gunz/ZGameAction.h | The two charge constants only | The two charge constants only |
| CSCommon/Include/Config.h and MMatchStageSetting.h | Lines found by search: build switches, the "vanilla" default | Lines found by search: the two room modifiers |
| CSCommon/Include/AnimationStuff.h and Source/AnimationStuff.cpp | State lists, animation tables, GetSelectWeaponDelay | Files do not exist in R2 |
| RealSpace2/Source/RVisualMesh.cpp | AniFrameInfo::Frame and both SetAnimation functions only | The same |
| RealSpace2/Source/RAnimationMgr.cpp, RAnimationFile.cpp and Include/RMeshUtil.h | Not opened | GetAnimation, the file reader and the lookup list only |
| GunZ/Model/man.mrs and woman.mrs, outside Stable/ | Do not exist in R1 | Opened in memory. The two animation tables, man01.xml and woman01.xml, and the frame counts of the animations listed above. Nothing was copied out |
| Gunz/XML/zitem.xml (R1); Server/zitem.xml, outside Stable/ (R2) | The weapon types it holds only | The weapon types it holds only |
| GunZ/model.mrs, outside Stable/ | Does not exist in R1 | weapon.xml inside it: the animation set per weapon. Nothing else |

### Pages opened

| ID | Source | Type | Version | Used for |
|---|---|---|---|---|
| S1 | StrategyWiki, GunZ The Duel, Korean-Style and Advanced Techniques. https://strategywiki.org/wiki/GunZ_The_Duel/Korean-Style_and_Advanced_Techniques | wiki | unclear; the page states no version | The named cancels; gravity cancelling |
| S2 | Gunz Tips and Tricks, "GunZ K-Style Moves", 19 Feb 2009. http://gunztipsandtricks.blogspot.com/2009/02/gunz-k-style-moves.html | guide | unclear; posted while `IJJI` was live, sidebar links to ijji | Block cancels a slash; swap cancels an air slash; reload with the swap |
| S3 | GunZ Brasil, Slash Shot guide, 22 Aug 2026. https://gunz.com.br/en/guides/slash-shot/ | guide | `STEAM` | Ground slash locks the swap; 0.4 s; hold shoot |
| S4 | GunZ Brasil, Reload Shot guide, 22 Aug 2026. https://gunz.com.br/en/guides/reload-shot/ | guide | `STEAM` | Order of shoot, reload and swap; separate timer per weapon; auto-reload option |
| S5 | Avenger Clan blog, post of 8 Nov 2006. https://avengerclan.blogspot.com/ | guide | unclear | Same wording as S1 for the cancels, earlier in date; block per weapon; recovering in the air |
| S6 | Kistrael, "Gunz the Duel: ijji Edition Guide" v0.9, 18 Mar 2007, mirror. http://dogecandy.com/walkthroughs/gunz-the-duel-2/ | guide | `IJJI`; first written for `INT` | What cancels what; steps and notes of the named moves; block, launch, recovery, wall moves; charged slash. Text supplied by Mustafa on 2026-12-26. Read: revision history, basic movement, weapon combinations, the tactics on charged slash and lunge, the K-style chapter, melee weapons, and the wall-run glitch |
| S7 | RaGEZONE, omerrok, gunz tutorials, 12 Nov 2007. https://forum.ragezone.com/threads/tutorials-everything-youll-ever-need-on-gunz.325535/ | forum | unclear; mentions IJJI once, also covers running a private server | Steps of slash shot, reload shot and butterfly |
| S8 | Collectors, a Japanese GunZ fan wiki, page of motion measurements, last edited 14 Feb 2013. https://w.atwiki.jp/collectors/sp/pages/98.html | wiki | unclear; no service named | Measured lengths of dash, gun dash, block, reload and swaps |
| S9 | GunZ Wiki on Fandom, "K-Style". https://gunz.fandom.com/wiki/K-Style | wiki | unclear | Claim that reload removes the same gun's shooting delay |
| S10 | GunZ The Duel wiki on atwiki, pages on techniques, Gladiator and the sword, in Japanese, last edited 5 Sep 2007. https://w.atwiki.jp/gunzwiki/pages/21.html , https://w.atwiki.jp/gunzwiki/pages/24.html and https://w.atwiki.jp/gunzwiki/pages/34.html | wiki | `JP`; the wiki's top page names the Netmarble service | Four slashes and the first one repeated, block out of a slash and a launch, length of a block and of the stun after it, recovery, slash that cancels an air dash, swap shot, wall hang after a wall jump |
| S11 | NamuWiki, "건즈 더 듀얼" (GunZ: The Duel), in Korean, page last edited 8 Dec 2026. https://namu.wiki/w/%EA%B1%B4%EC%A6%88%20%EB%8D%94%20%EB%93%80%EC%96%BC . Full text supplied by Mustafa on 2026-12-30 | wiki | `KR`. Names no sources for its claims on play | Dash in the motion back from a slash, no roll after an air slash, reload before a swap, dagger cancels, names of steps |

Apart from S6 and S11, the pages were read through a tool that returns extracts, not the full text: S10 on 2026-12-30, the others on 2026-12-26. Quoted phrases are as that tool returned them, and a passage that bears on a rule may have been missed.

### Player memory

- Mustafa, asked on 2026-12-30 about `IJJI`: block straight out of a wall run. Used in rule 24, under Version differences and in open question 5 only, not in the Production Brief.
