# Movement
Game: GunZ: The Duel
Reference version: IJJI
Confidence: Medium
Status: draft

Researched 2026-12-26, updated 2026-12-30. This doc says how the player's character moves: running, jumping, dashing, moving on walls, falling, and being launched. The rules and values come from public source code. What players saw, and in some cases measured, comes from guides and fan sites.

No source opened is the `IJJI` build itself. Confidence is Medium because most values are Code from other builds. Where players of the time measured or stated the same thing, they mostly agree with the code, and those rules are Verified. The one period source for `IJJI` with numbers, S1, gives the same 10% speed penalty and the same wall-run ban for the same two weapon types.

- Evidence tags follow `_conventions.md`. Version labels follow [versions.md](../versions.md).
- Code was read in two repositories, and every claim from code carries that repository's build, never `IJJI`:
  - **R1, `PS-RG` fork:** fxpgunz/gunz-1.0, a fork of Refined Gunz by way of Open GunZ (`L10` base).
  - **R2, `L15` mod:** rafadsm/Gunz1.5, the 1.5 source with one maintainer's later additions. It also holds game client files, including the character animations.
- "Both" means the rule was read in R1 and R2 and is the same in each. The two share MAIET's code, so together they count as one source. A rule is Verified only when a source written from play says the same.
- **Animation lengths come from R2's client files only.** R1 holds no animation files. They were computed from each animation's last frame and the engine's clock of 4,800 ticks per second.
- **Calculated** marks arithmetic on the values in this doc. It is not a measurement.
- Units are the game's own; the code names no real-world size. For scale, a character is 180 units tall and 70 wide. Speeds are per second.
- Code is cited as (file, function). No code is quoted. Korean developer notes are in my own translation.

Words used here:

| Word | Meaning |
|---|---|
| Dash | The dash action with a melee weapon in hand |
| Gun dash | The same action with a gun, grenade or item in hand. Guides call it a tumble or a roll |
| Wall run | A jump press while running at a wall. **Up-run**: straight up. **Side run**: along the wall |
| Flip | The jump off the wall that ends a wall run |
| Wall jump | A jump press in the air against a wall |
| Wall hang | Alt attack held in the air with a melee weapon |
| Facing | Where the view points |

## Production Brief

1. **Run.** Top speed is 630 when moving within 10 degrees of the facing, and 450 in every other direction. Speed builds at 7,000 per second (0.09 s to full speed) and drops at 3,000 per second when no direction is held (0.21 s to a stop). With a rocket launcher or machine gun in hand both top speeds are 90%. [Code; `PS-RG` fork + `L15` mod. The 90%: Verified; S1 (`IJJI`) + code. S7 (`JP`) says slower, without a number]
2. **Jump and air.** A jump sets upward speed to 900 against gravity of 2,500, which gives about 0.73 s in the air and a height of about 166, just under one body height. The jump keeps 95% of horizontal speed if the direction of travel is held, 50% with no direction held and 5% with the opposite one. In the air, steering is 5% of ground strength and nothing slows the character, so speed gained before or during a jump is kept until landing. [Code; `PS-RG` fork + `L15` mod. Air time: Verified; S5 measured 0.72 to 0.73 s]
3. **Dash and gun dash.** Double-tapping a direction replaces the current speed with 1,000 in that direction for 0.33 s with a melee weapon, or 900 for 0.83 s with anything else. It works on the ground and in the air, as often as height allows, with no cooldown. It resets vertical speed to zero, after which gravity acts as normal. [Trigger, weapon split, lengths and repeated air dashes: Verified; S1, S2, S5. Speeds: Code; `PS-RG` fork + `L15` mod. Lengths in code: `L15` mod only. S5 says a gun dash does not cut a fall; see rule 13]
4. **View lock.** During a dash, gun dash, wall run, flip, wall jump, wall hang and launch, the character's facing is frozen and the view turns at most 45 degrees each way, sideways and up or down. [Verified for the gun dash; S5 + code. The rest: Code; `PS-RG` fork + `L15` mod. `STEAM` removed the lock for wall running]
5. **Starting a wall run.** Press jump while moving at a wall at more than 504 (80% of run speed) and not falling. Within 10 degrees of head-on, and from the ground only, it starts an up-run. Turned 25 to 55 degrees into a wall at your side, it starts a side run, which can also start in the air while rising. Rocket launchers, machine guns and the sniper rifle cannot start one. [That it needs speed, a jump press and an angle: Verified; S1 (`IJJI`), S2. Rocket launchers and machine guns: Verified; S1 (`IJJI`), S7 (`JP`), S11 + code. Numbers: Code; `PS-RG` fork + `L15` mod]
6. **During a wall run.** An up-run lasts 0.6 s and is carried by its animation, without gravity. A side run lasts up to 2.0 s and keeps the speed it started with; gravity is 10% while rising and zero afterwards. It ends early when the wall ends or something blocks the way. [Lengths: Code; `L15` mod only. Both builds cut the runs off at 0.95 s and 2.1 s. Rest: Code; `PS-RG` fork + `L15` mod]
7. **Flip.** A wall run ends by itself in a flip, and a jump press after the first 0.4 s brings the flip early. From an up-run: 1,400 up and 300 away from the wall, or only 50 away while forward is held. From a side run: 1,300 up and 700 away added to the running speed. [That a run ends in a flip, sooner on a jump press, and that held directions steer it: Verified; S1 (`IJJI`) + code. Numbers: Code; `PS-RG` fork + `L15` mod]
8. **Wall jump.** A jump press in the air while moving into a wall gives 1,400 up and 300 away, and keeps the speed along the wall at 110%. There is no limit on how many. It works with the wall ahead, behind or at either side, but not while looking steeply up or down. After a wall jump or a flip, dash and block are refused until landing, or until a slash, a stab or a wall hang ends that state. [Facing, and dash refused until landing or slash: Verified; S1 (`IJJI`), S6 (`JP`) + code. Numbers: Code; `PS-RG` fork + `L15` mod]
9. **Wall hang.** Holding alt attack in the air with a melee weapon for 0.4 s, within 100 of a wall, fixes the character in place for as long as it is held. Jump from there gives the same 1,400 up. [Hang with a melee weapon, and jumping from it: Verified; S1, S2 + code. Numbers and no time limit: Code; `PS-RG` fork + `L15` mod]
10. **Falling and launches.** Landing never does damage. Once the falling animation has played out, a dash moves the character without animation or lock and can be repeated at once, the "super dash". A launched character flies up at 1,700; jump pressed in the 0.5 s before the launch animation ends means landing on the feet, otherwise the character falls, lies for 1.0 s and gets up for 1.0 s. [Super dash and recovery by jump: Verified; S1, S3, S7 + code. No fall damage and numbers: Code; `PS-RG` fork + `L15` mod. Get-up length: `L15` mod only]

Not established: whether `IJJI` used these exact values; how high an up-run climbs; whether a gun dash cuts a fall; what frame rate changed in play; what `STEAM` changed beyond the two patch lines quoted under Version differences.

## What this system covers

Covered: how the player's own character gains, keeps and loses speed, everything it can do with floors and walls, what the view may do meanwhile, falling, and what happens to its movement when it is hit or launched.

Not covered: which action interrupts which, input buffers and what a slash or swap does to these states ([animation-cancel.md](animation-cancel.md)); what triggers a launch and how far a slash reaches ([melee.md](melee.md)); moving while blocking ([blocking.md](blocking.md)); weapon stats and how moving affects spread ([ranged.md](ranged.md)); how other players see your position ([hit-registration.md](hit-registration.md)).

## Rules

Unless a rule says otherwise, its evidence is **[Code; `PS-RG` fork + `L15` mod]**: read in both and the same in both.

### Running

1. Holding directions pushes the character at 7,000 per second in the summed direction, relative to the facing. Two directions held together push no harder than one. (ZMyCharacter.cpp, ProcessInput)
2. The top speed depends on the direction of travel against the facing, not on the keys. Within 10 degrees of the facing it is 630. In any other direction, so sideways, backwards and on both forward diagonals, it is 450. Speed above the limit falls to it at 7,100 per second. With no direction held, speed falls at 3,000 per second. (ZCharacter.cpp, UpdateVelocity)
3. Horizontal speed is never more than 1,000, on the ground or in the air. (ZCharacter.cpp, UpdateVelocity)
4. The upper body and the aim turn with the view at once. The legs follow at 400 degrees per second and never lag more than 65 degrees behind. (ZCharacter.cpp, UpdateMotion)
5. The selected weapon can scale the limits of rules 2 and 3. In both repositories' item data every rocket launcher and every machine gun is set to 90%, and no other weapon type changes speed. (ZCharacter.cpp, GetMoveSpeedRatio; zitem.xml, limitspeed) S1 gives both types "-10% speed". Its weapon list was first written in 2005 and 2006 for `INT`; the 2007 edition keeps it and says the same rules apply to `IJJI`. S4, S7, S11 and S21 also say that such weapons slow you. [Verified; S1 (`IJJI`, first written for `INT`) + code] See [ranged.md](ranged.md) for weapon weight.
6. While a cold enchant is active on the character it runs slower, and cannot dash, gun dash or start a wall run. The slow-down depends on the enchant: to 50 to 95% of normal speed in R1, 65 to 90% in R2. (ZMyCharacter.cpp, UpdateLimit; zitem.xml) [Code; values per build]

### Jumping and moving in the air

7. A jump needs the floor. It sets upward speed to 900. The new horizontal speed is 50% of the old one, plus 45% of the old speed in the direction held. Holding the direction of travel therefore keeps 95%, no direction keeps 50%, and the opposite direction keeps 5%. (ZMyCharacter.cpp, ProcessInput) S1 describes this from play: the jump after a dash uses the dash's momentum, and "You will immediately lose all momentum if you change directions." [Code; both. The effect: Verified; S1 (`IJJI`) + code]
8. In the air, held directions push at 5% of ground strength (350 per second), and only while horizontal speed is below run speed. A developer note in R2 says the aim was to make changing direction in the air hard. Nothing slows the character in the air, so a dash's 1,000 lasts until landing. (ZMyCharacter.cpp, ProcessInput; ZCharacter.cpp, UpdateVelocity)
9. Gravity is 2,500 per second. Falling speed is capped at 3,000. (ZModule_Movable.cpp, UpdateGravity; ZGameConst.h)
10. S5 measured a jump from video at 100 frames per second, with the game at 260: top at about 0.33 s, landing at about 0.73 s. The rules above give 0.36 s and 0.74 s (calculated). [Air time: Verified; S5 + code. Moment of the top: the two differ by 0.03 s]

### Dash and gun dash

11. The input is a double tap: press, release and press the same direction, with the first press at most 0.2 s old. S5 measured the limit at about 0.176 s, with a stated error of about 0.01 s. (ZGameInput.cpp, constructor and GameCheckSequenceKeyCommand) [Double tap: Verified; S1, S2, S10, S21 + code. Window: Code; both, and Single-source; S5]
12. The weapon in hand decides the kind. A melee weapon gives a dash, anything else a gun dash. [Verified; S1, S2, S10, S21, S22 + code] Both go forward, back, left or right of the view. There are no diagonal ones. (ZMyCharacter.cpp, OnTumble)
13. A dash sets horizontal speed to 1,000 and a gun dash to 900, and both set vertical speed to zero. The old speed is replaced, not added to. Gravity then acts as usual, so an air dash falls about 139 units during its 0.33 s (calculated). (ZMyCharacter.cpp, OnTumble) Players disagree with this in two places:
    - S5 says a dash cuts all momentum, which slows a fall, but that a gun dash does not. In the code of both builds both kinds do. [S5: Single-source; version not stated]
    - S12 says you do not fall while dashing with a sword. In the code only the speed at the start is reset. [S12: Single-source; version not stated]
14. A dash lasts 0.333 s and a gun dash 0.833 s, for both sexes, all four directions and every weapon of the kind. S5 measured about 0.34 s and 0.86 s. S1 says dashing is faster and its movements shorter. S22 says that a gun dash moves for longer than a dash, at a fixed speed, which makes it easier to predict. (animation files in man.mrs and woman.mrs; ZMyCharacter.cpp, OnUpdate) [Verified; S5 + Code, `L15` mod]
15. At those speeds and lengths, one dash covers about 333 units and one gun dash about 750 (calculated, without the slow-down after it). While either state is on, the ground limits of rule 2 are off.
16. Nothing in the code counts dashes in the air or sets a pause between dashes. S1: from high enough "you can dash multiple times, if not many times." [Verified; S1 (`IJJI`) + code] The code calls both kinds tumbling. A developer note in R2 says tumbling in the air was once blocked, and that the check was switched off after an outcry from players. (R2: ZMyCharacter.cpp, OnTumble) [Code; `L15` mod]
17. A dash is refused during: a wall run, a flip, a wall jump, a wall hang, a block, another dash or gun dash, a launch or lunge, charging, a charged slash, hit stun, and from being launched until standing again. (ZMyCharacter.cpp, OnTumble)
18. A dash has its own sound, heard up to 1,000 units away in R2's sound settings. A gun dash has none: its animation names no sound and the client's sound archive holds none for it. S3 and S7 both call it silent, and S7 adds that landing after a jump and a gun dash is heard. (animation lists in man.mrs and woman.mrs; effect.xml in effect.mrs) [Verified; S3, S7 + Code, `L15` mod]
19. A dash started while an air slash is still showing keeps the slash animation, so it plays no dash animation and no dash sound. S5 measured the time for this "silent dash" as about 0.43 s after the slash starts. S3 calls the move built on it "Light Step". S22 describes the same with a gun: after a slash in the air and a swap, no roll comes for a while. See [animation-cancel.md](animation-cancel.md) for what shows when several states are on. (ZMyCharacter.cpp, UpdateAnimation) [Verified; S3, S5, S22 + code. The 0.43 s: Single-source; S5]

### View lock

20. During a dash, gun dash, wall run, flip, wall jump, wall hang, launch or lunge, while flying up from a launch, while lying down and while getting up, the facing does not follow the view. The view itself can turn 45 degrees to each side and 45 degrees up and down from where it was. When the state ends, the facing jumps to the view. (ZGameInput.cpp, Update; ZMyCharacter.cpp, OnUpdate) S5 gives the same limit for the gun dash: left, right, up and down to 45 degrees. [Verified for the gun dash; S5 + code. The rest: Code; both]
21. A super dash (rule 41) has no lock, because its dash state ends in the frame it starts.

### Wall run

22. All of these must hold when jump is pressed, or within 0.3 s after it: moving forward relative to the facing, not falling faster than 10, a weapon that allows it, and no block. The forward key itself is not tested; S2 says the same. (ZMyCharacter.cpp, ProcessInput) [Forward speed needed, key not needed: Verified; S2 + code]
23. **Up-run.** Also needed: standing on the floor, more than 504 straight ahead, and a wall within 120 units at both 100 and 180 above the feet, faced within 10 degrees of head-on. The character stops dead and the animation carries it up. (ZMyCharacter.cpp, ProcessInput)
24. **Side run.** The game looks straight left and straight right, 150 above the feet. Also needed: a wall within 100 units there, the facing turned 25 to 55 degrees into it, more than 504 along the wall, the wall still there 300 units further on at the same distance (within 10), and nothing in the way for those 300 units. The character turns to face along the wall and keeps its full speed. From the floor it also gets 350 upward. (ZMyCharacter.cpp, ProcessInput)
25. At plain run speed, only 25 to 37 degrees leaves more than 504 along the wall. The wider angles need the extra speed of a dash or gun dash (calculated). Players give other numbers. S1 says about 45 degrees, "or else you'll just bounce off the wall", and for runs started from a dash "~23-45 degrees". S2 says about 15 to 45 and S21 says 40. S9 says only to walk along the wall at a slant and press space. [S1, S2, S9, S21: Single-source each; `IJJI`, version not stated, `KR`, version not stated] S1 also finds the run easier with a gun in hand; nothing in the code read explains that.
26. A side run does not need the floor, only that the character is still rising. That is why players press jump twice: the first press is a wall jump, which makes the character rise, and the second starts the run. S1 teaches it so ("tap twice quickly when on the wall"), and S3 describes starting the run in the first moments of a wall jump. Both call it a multiple wall run. [Verified; S1 (`IJJI`), S3 + code]
27. **Gravity.** None in an up-run. In a side run 10% while rising and none once the rise is over, so it never sinks. Started from the floor, it rises about 245 units over 1.4 s and then runs level (calculated). (ZMyCharacter.cpp, GetGravityConst)
28. **Length.** The run ends when its animation has played: 0.6 s for an up-run and 2.0 s for a side run. Behind that sit timers that force the flip at 0.95 s and 2.1 s. At 630 a full side run covers about 1,260 units (calculated). (animation files; ZMyCharacter.cpp, OnUpdate) [Animation lengths: Code; `L15` mod. Timers: Code; both]
29. **Early end.** After the first 0.3 s, the run flips off as soon as the wall is more than 100 units away or something blocks the path: ahead in a side run, above in an up-run. A jump press after 0.4 s also flips off; S3 calls that "Wall Spring". A slash or stab ends the run without a flip; S1 calls doing so at once "Propel". See [animation-cancel.md](animation-cancel.md). (ZMyCharacter.cpp, OnUpdate and ProcessInput) [Ending by jump or slash: Verified; S1 (`IJJI`) + code. Times and distances: Code; both]
30. **The flip.** From an up-run: 1,400 up, and 300 away from the wall, or 50 away if forward is held. From a side run: 1,300 up and 700 away from the wall, added to the speed along it, with the total held to 1,000. S1 says that holding a direction while flipping off moves you slightly that way. (ZMyCharacter.cpp, WallJump2) [Verified that it flips by itself and can be steered; S1 + code. Numbers: Code; both]
31. Rocket launchers, machine guns and the one item of the sniper rifle type cannot start a wall run. The weapon is tested only at the start. S1 says the same from play: start with a melee weapon, then pull out the heavy one. (ZMyCharacter.cpp, UpdateLimit; zitem.xml, limitwall) [Verified for rocket launchers and machine guns; S1 (`IJJI`), S7 (`JP`), S11 + code. Sniper rifle: Code; both]

### Wall jump

32. All of these must hold: more than 30 above the floor; a wall touched in the last 0.2 s and within 100 units in the direction of travel; moving into it faster than 100; not an overhang or ceiling; at least 0.5 s since the last jump, wall jump or flip; no wall run and no block. The wall must also lie within about 37 degrees of straight ahead, behind, left or right of the facing, so it fails when the wall is met at about 45 degrees. For a wall ahead or behind, the up or down tilt of the view counts too. (ZMyCharacter.cpp, ProcessInput) S1 says that you can wall jump in any direction, also facing along the wall or away from it, but that with the camera "facing DOWN or UP" you will not catch the wall. [Any side, and failing when looking up or down: Verified; S1 (`IJJI`) + code. Numbers: Code; both]
33. The speed into the wall is removed and what is left is raised by 10%. Then 300 away from the wall is added and upward speed is set to 1,400, for a rise of about 398 units (calculated). (ZMyCharacter.cpp, ProcessInput)
34. Nothing limits how many wall jumps follow each other. S9 describes an endless wall jump between the two walls of a narrow alley. S1 lists the same as a glitch: in small alleys you can go from wall to wall and never touch the ground. [Verified; S1 (`IJJI`), S9 (`KR`) + code]
35. The state after a wall jump or a flip lasts until landing, unless a slash, a stab, a new wall run or a wall hang ends it sooner. In it, dash and block are refused and the view lock is on. Light air steering works. S6: after a wall kick, dashing is restricted until the feet touch the ground, and a melee attack in the air lifts this. S1 says the same of the slash. Climbing a wall by slashing rests on this rule. (ZMyCharacter.cpp, ProcessInput, OnTumble, OnShotMelee) [Verified; S1 (`IJJI`), S3, S6 (`JP`), S8 + code]
36. A wall jump made while an air slash is showing gives the same speeds but does not switch that state on. (ZMyCharacter.cpp, ProcessInput)
37. No weapon test was found for the wall jump. S11 says rocket launchers and machine guns allow neither wall jump nor wall run. [Code; both, against S11: Single-source; version not stated] S7 says of both that you cannot climb walls with them, and not whether that includes the wall jump. [Single-source; `JP`] Mustafa remembers wall jumps with both of them on `IJJI`. [Single-source: player memory]

### Wall hang

38. It needs a melee weapon, alt attack held in the air, and more than 100 above the floor. After 0.4 s the game looks for a wall within 100 units ahead, 210 above the feet, and keeps looking until it finds one. The character then stops dead, without gravity, for as long as alt attack is held. The code has no time limit. The pose shows from the start, wall or no wall; S1 calls jumping about in it "Hangjump". S1 advises against hanging for long only because it makes you an easy target. (ZMyCharacter.cpp, OnGadget_Hanging, ProcessGadget, GetGravityConst) [Hang with a melee weapon: Verified; S1, S2, S14, S21 + code. Rest: Code; both]
39. Releasing alt attack drops the character. Jump gives 1,400 up and 300 away from the wall, or 50 away while forward is held. S1, S2 and S21 teach climbing a wall by hang, jump and hang again. (ZMyCharacter.cpp, ProcessInput) [Climbing by hang and jump: Verified; S1 (`IJJI`), S2, S21 + code]

### Falling

40. Landing does no damage at any speed. A formula exists: damage above a landing speed of 1,700, up to 50 at 3,000. R1 works it out and throws it away, and in R2 the step that applies it is commented out. A landing effect and sound play only after a drop of more than 100 units. (ZCharacter.cpp, UpdateHeight) Below 2,500 under the map's zero height a character dies. (ZGame.cpp, CheckMyCharDead in R1, CheckMyCharDeadByCriticalLine in R2) No guide opened mentions damage from a landing; S1 speaks only of deaths in pits. S7 lists an item property named Safe Fall, meant to soften the blow of a fall from a height, and marks it as not implemented. [Single-source; `JP`]
41. **Super dash.** The falling animation starts when the character falls and is more than 35 above the floor. It plays once and stays on its last frame. From then on a dash or gun dash gives its speed and resets the fall as usual, but its state ends in the same frame: no animation, no view lock, and the next one can follow at once. S7: in a long fall a dash then comes without its motion, and pressing it over and over lets you come down as if by parachute. S3 says it works with any weapon, S1 that it can be done with a gun in hand. S22: when the falling motion has played out and the character seems frozen, dashes come without their motion and can be repeated fast. (ZCharacter.cpp, UpdateHeight; ZMyCharacter.cpp, OnUpdate) [Verified; S1, S3, S7, S8, S22 + code]
    - S22 names a second moment: the very short gap between the rising and the falling motion of a jump. A dash pressed there plays as the falling motion. Players use it at the top of a jump for a gun dash that is over sooner than a normal one. [Single-source; S22, `KR`. Not looked for in the code]
42. When the super dash becomes possible is told differently:
    - R2's falling animation lasts 1.0 s for most weapons and 1.17 s for the large sword and dual dagger. For female characters it is 1.5 s for a pistol or submachine gun and 0.5 s for a rocket launcher. [Code; `L15` mod]
    - S3: after falling roughly 1.5 seconds, and sooner for a female character with a rocket launcher. [Single-source; version not stated. The female rocket launcher: Verified; S3 + Code, `L15` mod]
    - S1: "Fall for 3 seconds", and females a fraction of a second earlier than males. [Single-source; `IJJI`]

### Launched, hit and pushed

What triggers these belongs in [melee.md](melee.md) and [ranged.md](ranged.md).

43. **Launch.** Speed becomes 1,700 up and 300 in the direction the attacker faces. That is a rise of about 585 units, more than three body heights, and about 1.4 s in the air (calculated). The launch animation takes 0.67 s, and no action works during it. (ZMyCharacter.cpp, OnBlast; animation files) [Length: Code; `L15` mod]
44. **Recovery.** If jump was pressed in the last 0.5 s before the launch animation ends, the character rights itself, lands on its feet and is free on landing. S7 says the same: no fall, and free to act as soon as you land. If not, it falls at 70% gravity, lies on the floor for 1.0 s and then gets up for 1.0 s, with no action until it stands. This holds for a launch and for a dagger lunge. S1, S2 and S21 teach pressing jump as you are hit, and S7 says that without it the fall cannot be broken. S1 adds that you cannot control the fall until you touch the ground. (ZMyCharacter.cpp, OnUpdate, GetGravityConst; animation files) [Verified; S1 (`IJJI`), S2, S7, S21 + code. The 0.5 s, 70% and 1.0 s lying: Code; both. Get-up length: Code; `L15` mod]
45. A character that is flying up from a launch, lying or getting up cannot be launched again. (ZMyCharacter.cpp, OnBlast)
46. **Dagger lunge.** The target is pushed away by more than the speed limit allows, so it moves off at 1,000. (ZMyCharacter.cpp, OnDashAttacked; ZCharacter.cpp, UpdateVelocity)
47. **Slash hit.** The target's speed is replaced by 630 away from the attacker, or 1,000 for a charged slash, and it cannot act until the flinch ends. (ZCharacter.cpp, OnDamagedAnimation)
48. **Bullet hit.** Each bullet adds its weapon's push to the target's speed, in the direction of the shot, up to a total of 1,700. No slow-down from bullets was found. The size of the push per weapon is in [ranged.md](ranged.md). (ZCharacterObject.cpp, OnKnockback)

### Other players and the floor

49. Players block each other at 70 units between centres. Dead and lying characters do not block. A player above another one stands on their head, 180 above their feet. (R1: ZModule_Movable.cpp, Move; ZGame.cpp, GetFloor. R2: ZGame.cpp, AdjustMoveDiff and GetFloor)
50. If the floor is higher than the feet, for example on stairs or a slope, the character is lifted at up to 400 units per second. (ZMyCharacter.cpp, OnUpdate)

### Time steps

51. Position and gravity are worked out at most 150 times per second. Above that frame rate the game saves up time until more than 1/150 s has passed. A developer note in R2 gives the reason: with too many frames each step is too small to move. Each step moves first and applies gravity afterwards. (ZMyCharacter.cpp, OnUpdate)
52. With these steps the height of a jump comes out at 165 to 170 units at any steady rate from 60 to 1,000 frames per second, and 177 at 30 (calculated). By these rules alone frame rate hardly changes a jump. What players noticed is open question 4.

### Importance to audience

| Rules | Rating | Reasoning |
|---|---|---|
| 11 to 17, dash and gun dash | Essential to the feel | S1, S2 and S10 list it among the basic moves, and a developer note says players protested when it was blocked in the air |
| 7, 8, momentum in jumps | Essential to the feel | S1 builds its fast-travel move on keeping the dash's momentum |
| 22 to 31, wall run and flip | Essential to the feel | S13 and S15 name it as what sets the game apart, and S6 says it is used often in real fights |
| 32 to 36, wall jump, and slash lifting its lock | Essential to the feel | S1, S3, S6 and S8 all teach wall climbing built on it |
| 20, view lock | Essential to the feel | S3 describes several cancels by whether they free the camera. `STEAM` changed it for wall runs |
| 43 to 45, launch and recovery | Essential to the feel | S1 and S2 teach recovery as a basic, and S3 has moves meant to prevent it |
| 38, 39, wall hang | Nice to have | S1 calls it risky; S3 uses it in a few combos |
| 41, 42, super dash | Nice to have | S1 lists it as "Useless Move #1"; S3 and S7 give uses for long falls |
| 18, 19, silent gun dash and silent dash | Nice to have | S3 and S7 value it for sneaking up |
| 5, 31, slow heavy weapons without wall run | Nice to have | S1 lists it as their main drawback and advises swapping them away to keep moving |
| 1 to 4, 9, 46 to 52 | Not rated | No player discussion of these found |

## Values

Same in R1 and R2 unless a row names a build. None is confirmed for `IJJI`. Speeds are units per second. The lengths of the dash, gun dash and launch animations are in rules 14 and 43; the full table of animation lengths belongs to [animation-cancel.md](animation-cancel.md).

| Value | What it is | Where |
|---|---|---|
| 630 / 450 | Top speed forward / in other directions | ZCharacter.h, RUN_SPEED, BACK_SPEED |
| 7,000 / 3,000 / 7,100 | Speeding up / stopping with no key / slowing from above the limit, per second | ZCharacter.h, ACCEL_SPEED, STOP_SPEED, STOP_FORMAX_SPEED |
| 1,000 | Highest horizontal speed | ZCharacter.h, MAX_SPEED |
| 90% | Speed with a rocket launcher or machine gun. S1: -10% | zitem.xml, limitspeed |
| 900 | Jump, upward | ZMyCharacter.cpp, JUMP_VELOCITY |
| 95% / 50% / 5% | Horizontal speed kept in a jump: same direction / none / opposite | ZMyCharacter.cpp, ProcessInput |
| 5% | Air steering against ground | ZMyCharacter.cpp, AIR_MOVE |
| 2,500 / 3,000 | Gravity / fastest fall | ZGameConst.h, GRAVITY_CONSTANT, MAX_FALL_SPEED |
| 1,000 / 900 | Dash / gun dash | ZMyCharacter.cpp, SWORD_DASH, GUN_DASH |
| 0.2 s | Double-tap window. S5 measured about 0.176 s | ZGameInput.cpp, DASH_SEQUENCE_TIME |
| 45 degrees | View turn allowed each way under the lock. S5: the same | ZGameInput.cpp, Update |
| 0.3 s | Jump press remembered | ZMyCharacter.cpp, JUMP_QUEUE_TIME |
| 504 | Speed needed for a wall run | ZMyCharacter.cpp, ProcessInput |
| 10 degrees, 120 units | Up-run: most off head-on, farthest wall | the same |
| 25 to 55 degrees, 100 units, 300 units | Side run: angle into the wall, farthest wall, clear wall needed ahead | the same |
| 350 | Side run from the floor, upward | ZMyCharacter.cpp, WALL_JUMP_VELOCITY |
| 0 / 10% then 0 | Gravity in an up-run / side run | ZMyCharacter.cpp, GetGravityConst |
| 0.6 s / 2.0 s | Length of up-run / side run, `L15` mod | animation files |
| 0.95 s / 2.1 s | Forced flip, up-run / side run | ZMyCharacter.cpp, OnUpdate |
| 0.4 s | Earliest jump press that flips off | ZMyCharacter.cpp, ProcessInput |
| 1,400 up, 300 or 50 away | Flip from an up-run; jump from a wall hang | ZMyCharacter.cpp, WallJump2, ProcessInput |
| 1,300 up, 700 away | Flip from a side run | ZMyCharacter.cpp, WallJump2 |
| 1,400 up, 300 away, 110% along | Wall jump | ZMyCharacter.cpp, JUMP2_VELOCITY, JUMP2_WALL_VELOCITY, ProcessInput |
| 0.5 s | Shortest time from a jump, wall jump or flip to a wall jump | ZMyCharacter.cpp, ProcessInput |
| 0.4 s, 100 units, 210 units | Wall hang: hold time, farthest wall, height of the look | ZMyCharacter.cpp, OnGadget_Hanging |
| 1.0 s; 1.17 s; female 1.5 s or 0.5 s | Falling animation before a super dash, by weapon (rule 42), `L15` mod | animation files |
| 1,700 up, 300 in the attacker's facing | Launch | ZMyCharacter.cpp, BLAST_VELOCITY, OnBlast |
| 0.5 s, 70%, 1.0 s, 1.0 s | Recovery window, fall gravity, lying, getting up (last one `L15` mod) | ZMyCharacter.cpp, OnUpdate; animation files |
| 630 / 1,000 | Push from a slash / charged slash | ZCharacter.cpp, OnDamagedAnimation |
| 1,700 | Highest speed from bullet push | ZCharacterObject.cpp, OnKnockback |
| 35 / 180 | Character radius / height | ZCharacter.h, CHARACTER_RADIUS, CHARACTER_HEIGHT |
| -2,500 | Height at which a falling character dies | ZGameConst.h, DIE_CRITICAL_LINE |
| 150 per second | Most movement steps | ZMyCharacter.cpp, OnUpdate |
| Unquantified | Height gained in an up-run. The motion is in the animation: the body's root rises 271 units (male) and 281 (female) with a gun, 321 and 331 with a melee weapon. The engine moves the character by its foot, so the real climb was not worked out | animation files, `L15` mod |

Calculated from the values above, at a step of 1/125 s:

| Move | Rise | Time to the top | Time back to the same height |
|---|---|---|---|
| Jump | 166 | 0.36 s | 0.74 s |
| Wall jump, flip from an up-run, jump from a hang | 398 | 0.56 s | 1.14 s |
| Flip from a side run | 343 | 0.52 s | 1.06 s |
| Launch, recovered | 585 | 0.68 s | 1.37 s |

## Version differences

- **`IJJI` against the code:** no `IJJI` build was read. S1 is a guide for `IJJI` of March 2007, built on editions of 2005 and 2006 for `INT`. Its author says the same rules apply to both. It confirms every kind of move above and gives three numbers:
  - 10% less speed with a rocket launcher or machine gun, and no wall run with either: the same as the code. This comes from the older weapon list. [Verified; S1 + code]
  - A wall-run angle of about 45, or 23 to 45 degrees: overlaps with the code's 25 to 55 (rule 25). [Single-source; `IJJI`]
  - 3 seconds of falling before a super dash: longer than the code and files give (rule 42). [Single-source; `IJJI`]
- **`L10` line against `L15`:** every movement function compared is the same in both repositories, except for the build-only items below. So no change to movement between the two code generations was found. [Code; `PS-RG` fork + `L15` mod]
- **`PS-RG` fork only:** a player setting switches the view lock off. Bullet push is off in its skill-map mode and can be turned off in training. (ZGameInput.cpp; Config.h, NO_DIRECTION_LOCK; ZMyCharacter.cpp, OnKnockback) [Code; `PS-RG` fork]
- **`L15` mod only:** [Code; `L15` mod]
  - A weapon with a speed above 100% is treated as cheating and runs at 10%. (ZCharacter.cpp, GetMoveSpeedRatio)
  - An item can raise running speed for a time. (ZGame.cpp; ZModule_Movable.cpp)
  - An official frame limit: the texts for NHN USA, the ijji operator, offer unlimited, 60, 120 and 240 frames per second. The limits the code sets are 67, 125 and 250. (XML/USA/strings.xml; RealSpace2.cpp, RSetFrameLimitPerSeceond)
  - Code that is present but switched off: a wall run that needs alt attack together with jump, refusing a dash in the air, and a stamina cost for jump and dash. (ZMyCharacter.cpp, ProcessInput, OnTumble)
- **`IJJI`, from memory:** Mustafa remembers wall jumps with a rocket launcher or machine gun in hand (rule 37).
- **`KR`, `JP`:** S9 (Korea, 2005), S22 (a Korean wiki in its state of December 2026) and S6 to S8 (Japan, 2006 and 2007) describe the same moves and contradict no rule above except as noted. No source was found that names a movement difference between regions.
- **`KR-MS`:** the operator's beginner page teaches the slash that ends the flip off a wall, and climbing with it (S19). S22 says the classic channel of 2016 had changed weight and movement speed. [Single-source; no numbers] What each channel changed is disputed; see row C5 of [versions.md](../versions.md).
- **`INT`:** MAIET's own controls page for the International Edition lists moving in four directions and jumping, and does not mention a dash, a gun dash or wall moves (S20). [Single-source; `INT`]
- **`STEAM`:** [Single-source each]
  - Second playtest, announced 1 Dec 2025: "removal of camera lock during wall running" (S17). Whether the launch version keeps this, and whether other moves lost the lock, was not found.
  - Patch of 9 Nov 2026: "Improved movement handling in high frame rate environments", for 200 frames per second or higher (S16). What was wrong before is not stated. The patch notes of 13 Aug 2026 name no movement change (S16).
  - A Korean news report of 19 Nov 2026 lists a "quick dash" among the assist options for new players in the "Remaster" shown at a trade fair (S18). What it does is not stated.
- **Numbers in a version other than the code's:** none found for running, jumping, dashing or wall running. S5's measurements name no service.

## Techniques that depend on it

Planned docs, not written yet:

- `techniques/butterfly.md`: rules 11 to 17.
- `techniques/slash-shot.md`: rules 7, 8, 13, 19.
- `techniques/reload-shot.md`: rules 7, 8.

Named in the sources and built on these rules, with no doc planned yet: wall climbing by slash, also "wall cancel" (rules 32 to 36); super dash (41, 42); Light Step and Flash Step (19); multiple wall run (26); Wall Spring (29); pogo (7, 8, 13); Propel (29); climbing by wall hang (39); insta-fall and low-ceiling launches, which take away the recovery (44).

## Open questions

Checks that need a running game are parked since 2026-12-30: Mustafa does not run `STEAM` for now, so they wait for clips, screenshots or posts by other players.

1. Did `IJJI` use these values? Check: ijji-era footage with a known frame rate. Count frames for a dash (0.33 s), a gun dash (0.83 s), a jump (0.73 s) and a full side run (2.0 s).
2. Does a gun dash cut a fall, as the code says, or not, as S5 says? Check: on a long drop, dash with a gun in hand once the character falls fast. Does it slow down for a moment, as it does with a dash?
3. How high does an up-run climb? Check: film one next to a wall with a known height, or against a standing character.
4. What did frame rate change in play? S16 fixed "movement handling" at 200 and up, and clip titles compare wall climbing at 60, 250 and 3,000 frames per second, but no page was opened that says what differs. Check: the clips "Gunz 250 fps vs 3000 fps" and "Casual TBF attempts at 250fps, 60fps, 3000 fps…" in `references/footage.md`.
5. When does the super dash start: 1.0 s, 1.5 s or 3 s of falling (rule 42)? And do females get it earlier with a melee weapon? In R2 they do not.
6. Closed 2026-12-30: can you wall jump with a rocket launcher or machine gun (rule 37)? Mustafa remembers from `IJJI` that you could, and the code has no rule against it. Only S11 says otherwise.
7. At which angles did a side run work at plain run speed: near 40 to 45 degrees as S21 and S1 say, or 25 to 37 as calculated? And why does S1 find it easier with a gun in hand? Check: run into the same wall at three angles without dashing, once with a sword and once with a gun.
8. Did `IJJI` have any fall damage? The code has the formula, switched off, and no guide mentions such damage. The `JP` wiki of 2007 lists the item property Safe Fall as not implemented (rule 40). Mustafa does not remember any and thinks the very first version may have had it. Check: a guide or patch note from the first years of `KR`.
9. Which service and date do R2's animation files come from, and are they unchanged? Lengths match S5 within 0.03 s, which speaks for the dash and gun dash only.
10. `STEAM`: which moves still lock the view, and what is the quick dash? Check: the game's own options menu.
11. Pages that would help and did not open: GunZ Fandom "Wall Run"; realgunz.net on wall running; the Universe GunZ forum thread "Question about fps".
12. Refused in this round: GameFAQs, Neoseeker, other GunZ Fandom pages (Game Terms, D-Style) and two RaGEZONE threads. If you can paste any of them, movement numbers are the thing to look for. NamuWiki was refused too and has been read since (S22). It gives no movement numbers.

Searched for and not found in English, Korean, Japanese or Portuguese: player-measured run speed, jump height or wall-run length; a dash that cannot be hit; bullets slowing the target; any patch of a MAIET-era service that changed movement.

## Sources

### Code and client files, read 2026-12-26

R1: https://github.com/fxpgunz/gunz-1.0 at commit 4428be6 (14 May 2022). Build: `PS-RG` fork. Its README names Open GunZ and Refined Gunz as its origin and lists no movement change. Paths are under src/.

R2: https://github.com/rafadsm/Gunz1.5 at commit 6a30fdd (16 Jul 2021). Build: `L15` mod. Its README holds only the title. Code paths are under Stable/, client files under GunZ/.

| File | R1: how much was seen | R2: how much was seen |
|---|---|---|
| Gunz/ZMyCharacter.cpp | Lines 1 to 760, 866 to 1030, 1180 to 2340 and 2560 to 2896, of 2,896 | ProcessInput, OnUpdate, OnTumble, WallJump2, UpdateLimit, OnGadget_Hanging, OnBlast, OnDashAttacked, OnKnockback, GetGravityConst, UpdateAnimation: read or compared line by line with R1, ignoring comments and layout. Not seen: the rest of 3,797 lines |
| Gunz/ZMyCharacter.h | IsDirLocked only | Not opened |
| Gunz/ZModule_Movable.cpp | All | All |
| Gunz/ZCharacter.cpp | UpdateVelocity, UpdateHeight, UpdateMotion, UpdateSound, UpdateSpeed, GetMoveSpeedRatio, OnDamagedAnimation, IsCollideable, SetAnimationLower only | The same, except SetAnimationLower; and the animation tables |
| Gunz/ZCharacter.h | Movement constants only | Movement constants only |
| Gunz/ZCharacterObject.cpp | OnKnockback only | OnKnockback only |
| Gunz/ZGame.cpp | CheckMyCharDead, GetFloor only | CheckMyCharDeadByCriticalLine, GetFloor, AdjustMoveDiff only |
| Gunz/ZGameInput.cpp | Constructor, view part of Update, GameCheckSequenceKeyCommand | View part of Update; dash sequence lines |
| Gunz/ZGameConst.h | All | Movement constants only |
| CSCommon/Include/Config.h | The view-lock switch and its note only | Not opened |
| CSCommon/Source/AnimationStuff.cpp | Lower-body animation table only | Does not exist in R2 |
| RealSpace2/Source: RVisualMesh.cpp, RAnimationFile.cpp, RMesh_Load.cpp | How frames advance, how an animation file is laid out, the foot position | Not opened |
| RealSpace2/Source/RealSpace2.cpp | Searched for a frame limit: none found | Frame-limit lines only |
| zitem.xml | Speed, wall, jump and tumble limits, collected with a script | The same, in the client and the server copy |
| Gunz/XML/USA/strings.xml | Does not exist in R1 | Frame-limit lines only |
| Model/man.mrs, Model/woman.mrs | Not in R1 | The animation lists, and lengths for dash, gun dash, jump, fall, wall and launch animations |
| Sound/effect.mrs | Not in R1 | The list of sound names and effect.xml |

The animation and sound archives were read in memory, using the file layout given in the repositories' own code. Only lengths, distances and names were noted. No file was kept or copied.

### Pages opened

| ID | Source | Type | Version | Used for |
|---|---|---|---|---|
| S1 | Kistrael, "Gunz the Duel: ijji Edition Guide" v0.9, 18 Mar 2007, mirror. http://dogecandy.com/walkthroughs/gunz-the-duel-2/ | guide | `IJJI`; weapon list first written for `INT` | Every basic move, heavy-weapon penalty, wall-run angles, climbing, multiple wall runs, recovery, momentum, super dash |
| S2 | StrategyWiki, GunZ The Duel, Controls. https://strategywiki.org/wiki/GunZ_The_Duel/Controls | wiki | unclear | Inputs for every basic move, wall-run angle, climbing by hang |
| S3 | StrategyWiki, Korean-Style and Advanced Techniques. https://strategywiki.org/wiki/GunZ_The_Duel/Korean-Style_and_Advanced_Techniques | wiki | unclear | Super dash, silent gun dash, Light Step, Multi-Wall Run, Wall Spring, locked state |
| S4 | StrategyWiki, Weapons. https://strategywiki.org/wiki/GunZ_The_Duel/Weapons | wiki | unclear | Rocket launcher slows the player |
| S5 | Collectors, a Japanese GunZ fan site, page of motion measurements, last edited 14 Feb 2013. https://w.atwiki.jp/collectors/sp/pages/98.html | wiki | unclear; service not stated | Measured lengths of jump, dash and gun dash, double-tap window, view limit, silent dash. Method: video at 100 frames per second, game at 260 |
| S6 | 4Gamer, reader review, 2 Nov 2006. https://www.4gamer.net/review/rev_con/gunz/gunz.shtml | guide | `JP` | Dash locked after a wall kick, lifted by an air slash; wall running used in real fights |
| S7 | GunZ The Duel wiki on atwiki, pages on techniques, bugs and Gladiator, last edited 5 Sep 2007. https://w.atwiki.jp/gunzwiki/pages/21.html , https://w.atwiki.jp/gunzwiki/pages/31.html and, read on 30 Dec 2026, https://w.atwiki.jp/gunzwiki/pages/24.html . Pages on equipment and on guns, read the same day: https://w.atwiki.jp/gunzwiki/pages/18.html , https://w.atwiki.jp/gunzwiki/pages/37.html | wiki | `JP`; the wiki's top page names the Netmarble service | Silent gun dash, recovery, super dash, Safe Fall, heavy weapons |
| S8 | ErebusClan, technique page, last edited 15 Jun 2006. https://w.atwiki.jp/erebusclan/pages/5.html | guide | unclear; Japanese | Slash lifts the wall-jump state; repeated dashes once the falling motion freezes |
| S9 | GG Game Guide, "GunZ techniques" (Korean), 9 Mar 2005. http://www.ggemguide.com/guide_on_view.htm?uid=486 | guide | `KR` | Wall jump, up-run, side run, endless wall jump |
| S10 | Unknown Worlds forum, June 2005. https://forums.unknownworlds.com/discussion/comment/1496522 | forum | unclear | Dash with a melee weapon, gun dash with anything else |
| S11 | Giant Bomb, GunZ: The Duel. https://www.giantbomb.com/games/3030-2326/ | wiki | unclear | Rocket launchers and machine guns: slow, no wall run, no wall jump |
| S12 | CritPoints, "MTM: Gunz, Legendkiller 2", 21 Apr 2016. https://critpoints.net/2016/04/21/mtm-gunz-legendkiller-2/ | guide | unclear | Claim that a sword dash does not fall |
| S13 | Wikipedia, GunZ: The Duel. https://en.wikipedia.org/wiki/GunZ:_The_Duel | wiki | unclear | Wall running and air dodges as what the game is known for |
| S14 | 4Gamer, download page of the international open beta client. https://www.4gamer.net/patch/demo/gunztheduel/gunztheduel.shtml | news | `INT` | Double tap to leap; hanging from a wall by a long sword |
| S15 | Game Watch, 23 Aug 2005. https://game.watch.impress.co.jp/docs/20050823/gunz.htm | news | `JP`, before launch | Wall running and kicking off pillars as what sets the game apart |
| S16 | Steam news list, https://steamcommunity.com/app/3139440/allnews/, and the patch notes of 13 Aug 2026, https://store.steampowered.com/news/app/3139440/view/452201006698071749 | developer | `STEAM` | Patches of 9 Nov and 13 Aug 2026 |
| S17 | Masangsoft press release, 1 Dec 2025, on Games Press. https://www.gamespress.com/GunZ-The-Duel-Announces-Second-Global-Playtest | developer | `STEAM` | View lock removed for wall running |
| S18 | ZDNet Korea, 19 Nov 2026. https://zdnet.co.kr/view/?no=20261119150332 | news | `STEAM` (the article says "Remaster") | Quick dash among the assist options |
| S19 | Masangsoft, beginner page of the Korean service. https://gz.masangsoft.com/_Gunz/_pages/pop/sample06.html | developer | `KR-MS` | Slash ends the flip; climbing with it |
| S20 | MAIET, International Edition game guide, controls, archived copy. https://gunz.gg/gunz/play.php | developer | `INT` | Which moves the official controls page names |
| S21 | Thomas Zhou, GunZ FAQ v0.81, June 2005. https://www.dlh.net/en/cheats/32450/gunz---the-duel.html | guide | unclear; written in the beta period | Dash against roll, wall-run angle, climbing by hang, recovery, slow weapons |
| S22 | NamuWiki, "건즈 더 듀얼" (GunZ: The Duel), in Korean, page last edited 8 Dec 2026. https://namu.wiki/w/%EA%B1%B4%EC%A6%88%20%EB%8D%94%20%EB%93%80%EC%96%BC . Full text supplied by Mustafa on 30 Dec 2026 | wiki | `KR`; parts on `KR-MS`. Names no sources for its claims on play | Dash against gun dash, no roll after an air slash, super dash, classic channel of 2016 |

S1 was read from the text of the page that Mustafa pasted on 26 Dec 2026: the parts on basic moves, wall moves, Korean style, heavy weapons and glitches in full, the rest searched for movement words. S22 was read in full from the text pasted on 30 Dec 2026. The other pages were read through a page-reading tool that returns quotes and a summary, not the full page. The news list in S16 was served as a copy stored on 24 Nov 2026, so later patch notes are not covered. Japanese and Korean passages are in my own translation.

Opened without use: the movement pages of the GunZ Guide on GitBook, which hold move names and moving pictures but no description.

No footage was watched.

### Player memory

- Mustafa, asked on 2026-12-30 about `IJJI`: wall jumps with heavy weapons (rule 37, question 6) and fall damage (question 8). Not used in the Production Brief.
