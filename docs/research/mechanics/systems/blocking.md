# Blocking
Game: GunZ: The Duel
Reference version: IJJI
Confidence: Medium
Status: draft

Researched 2026-12-26, updated 2026-12-30. This doc says what a block stops, from which side, when it counts, and what it does to both players. How a block interrupts other actions is in [animation-cancel.md](animation-cancel.md) and is not repeated here.

Confidence is Medium. What a block stops and what a blocked slash gives both players is Verified, partly by a 2007 guide to `IJJI` itself. Three times are also given by a Japanese wiki of 2007 (S17): about 2 s for the longest block, about 1 s for the charge it gives, and about 1 s for the attacker's stun. The same wiki gives the angle at which a charged slash is blocked. The other times and angles are Code from other builds, and no written source confirms any of them for `IJJI`.

- Evidence tags follow `_conventions.md`. Version labels follow [versions.md](../versions.md).
- **R1** is fxpgunz/gunz-1.0, the `PS-RG` fork. **R2** is rafadsm/Gunz1.5, the `L15` mod. Both were read on 2026-12-26 and both descend from the developer's code. A line tagged Code with both names was read in both and agrees.
- "Verified" here means that at least two independent player sources say it and the code of both repositories agrees. For a time or an angle, one player source that gives the code's number is enough.
- `S` numbers are pages that were opened. They are listed under Sources.
- S1 is tagged `IJJI` because its author says so. Its sections carry no dates: the guide began in 2005 for `INT`, was overhauled for `IJJI` in March 2007, and says "all the same rules apply" to both.
- In R1 some rules hold only in rooms the fork calls "vanilla". The rules for its other rooms are the fork's own and are listed under Version differences.
- Distances are in the game's own units. Directions are look directions: where the character aims, including up and down.
- "Own client" is the blocking player's computer. "Attacker's client" is the other one.

## Production Brief

1. Only the sword and the kodachi can block. The dagger cannot. [Verified; S1 (`IJJI`), S10 (`BR`), S7 (`PS`), S6 (`STEAM`, 22 Aug 2026) + code, `L15` mod and `PS-RG` fork]
2. A block protects the front only. [Verified; S1 (`IJJI`), S6 (`STEAM`, 22 Aug 2026) + code] The front is the half circle in the direction the blocker looks: the attack must come from more than 90 degrees against that direction. [Code; `L15` mod + `PS-RG` fork]
3. A block does not cover the legs against bullets. [Verified; S1 (`IJJI`), S2, S8 (version unclear), S6 (`STEAM`, 22 Aug 2026), S17 (`JP`), S18 (`KR`) + code] A blocked bullet does no damage and no knockback, and no number of bullets breaks or shortens the block. [Code; `L15` mod + `PS-RG` fork. S2 disagrees on the number, see rule 8]
4. A block does not count during its start animation. It counts from the end of that animation, or from the moment the input is released if that comes first, until its exit animation has finished. It lasts 2.0 s at most and then needs a new press. [The 2.0 s: Verified; S17 (`JP`), about 2 s + code. The rest: Code; `L15` mod + `PS-RG` fork] The start animation is 0.100 s and the exit animation 0.233 s. [Exit: Verified; S15 measured a short block at about 0.23 s on video (version unclear) + code. Start: Code. Both `L15` mod data files; the `PS-RG` fork's repository holds none]
5. A blocked slash or stab does no damage and no knockback, and gives the blocker a charged slash without charging. [Verified; S1 (`IJJI`), S2, S8 (version unclear), S6 (`STEAM`, 22 Aug 2026) + code] The block drops after that one hit, and the charge lasts 1.0 s. [Drops: Verified; S3 (version unclear), S17 (`JP`) + code. The 1.0 s: Verified; S17 (`JP`), about 1 s + code]
6. The attacker whose slash is blocked is stunned for a moment and cannot act. [Verified; S1 (`IJJI`), S2 (version unclear), S5 (`PS-FGZ`), S7 (`PS`) + code] The attacker's client decides this 0.2 s after the slash's hit was sent, and only if the target is then still shown as blocking. [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms] So a block whose button was let go still protects during its exit animation but does not stun. [Single-source for play: S17 (`JP`). Code; as before] The stun lasts 1.000 s. [Verified; S17 (`JP`), about 1 s + code, `L15` mod data files only]
7. An attacker who looks almost straight up or down while slashing is not stunned, but the blocker's block still drops. [Not stunned when looking down: Verified; S3 (version unclear), S17 (`JP`) + code. The rest: Single-source for play: S3. Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms]
8. A charged slash is blocked only if the two players' look directions point against each other, more than 90 degrees apart, up and down included. An attacker who turns away hits through the block. Looking up while blocking stops most of those too, but not one made while looking up. [Verified; S3 (version unclear), S5 (`PS-FGZ`), for turning away also S18 (`KR`), for the angle S17 (`JP`) + code, `L15` mod and `PS-RG` fork] A blocked charged slash pushes the blocker back, leaves the block up and gives no charge. [Code; `L15` mod + `PS-RG` fork]
9. Explosions ignore a block. [Verified for rockets; S2 (version unclear), S10 (`BR`), S17 (`JP`), S18 (`KR`) + code. Verified for grenades; S17 (`JP`), S18 (`KR`), which says it of explosions in general + code] So does the dagger lunge. [Verified; S7 (`PS`), S16 (version unclear), S17 (`JP`) + code] So does the launch. [Verified; S7 (`PS`), S4 (version unclear), S17 (`JP`) + code] A launch also ends the block. [Code; `L15` mod + `PS-RG` fork]
10. A block that is up when a stun begins keeps protecting while it is held. [Verified; S5 (`PS-FGZ`), S17 (`JP`) + code] Releasing it leaves the player protected from the front, with no block shown, until the stun ends. [Protected with no block shown: Verified; S5 (`PS-FGZ`), S17 (`JP`) + code. That releasing brings it about: S5 and code; S17 says it of a button that is kept down, see rule 21]

Not established: whether `IJJI` used these exact times and angles; whether connection delay decides if the attacker is stunned; whether a block that is still held survives the end of a stun; what blocking changed between official versions.

## What this system covers

Covered: which weapons block, how long a block lasts and when it counts, what it stops and from which direction, what happens to both players when it works, what goes through it, and which client decides.

Not covered: which actions a block interrupts and the inputs that start it ([animation-cancel.md](animation-cancel.md)), slash range and damage ([melee.md](melee.md)), bullets and spread ([ranged.md](ranged.md)), lead and anti-lead in full ([hit-registration.md](hit-registration.md)), running and jumping ([movement.md](movement.md)).

Words used:

- **Block stun:** the stun of an attacker whose slash was blocked. Players call it recoil (S5).
- **Hit stun:** the stun of a player who was hit.
- **Charged slash:** the strong slash. Players call it a massive.
- **Turtling:** staying in a block to wait for an attack (S1, S4).
- **Sky block, ground block:** blocking while looking up or down (S3, S5).

## Rules

### Weapon and input

1. The selected weapon must be a sword or a kodachi. A dagger or dual dagger cannot block. [Verified for the dagger; S1 (`IJJI`), S10 (`BR`), S17 (`JP`), S18 (`KR`), S6, S7 + code. Dual dagger: Single-source for play, S6 (`STEAM`, 22 Aug 2026), and code] The large sword cannot block in either repository. R2 also lets an item called "spy case" block. (ZMyCharacter.cpp, ProcessGuard) [Code; `L15` mod + `PS-RG` fork. Player sources disagree on the large sword, see Version differences]
2. Block is a held action with its own input, or slash and alt attack held together. [Verified; S1, S2 + code] The timing of the second way is in [animation-cancel.md](animation-cancel.md).
3. A block cannot start while dead, during a dash, a wall run, a wall jump or a charged slash, or while knocked up or knocked down. Being stunned does not refuse it; see rule 21. (ZMyCharacter.cpp, ProcessGuard) [Code; `L15` mod + `PS-RG` fork]
4. While blocking, the player can run and jump, and no speed rule looks at the block. Slash, alt attack, dash, wall run and wall jump are refused. [Verified for the dash; S1 (`IJJI`), S6 (`STEAM`, 22 Aug 2026), S7 (`PS`) + code. Slash: Verified; S6, S7 + code. The rest: Code; `L15` mod + `PS-RG` fork] (ZMyCharacter.cpp: ProcessInput, UpdateAnimation, OnShotMelee, ProcessGadget, OnTumble)

### When a block counts

5. A block has three phases. "Own client" decides slashes, stabs and charged slashes, and bullets under lead (rule 22).

| Phase | Lasts | Counts on own client | Counts on other clients |
|---|---|---|---|
| Start animation | 0.100 s, sword and kodachi, both sexes | No | No |
| Held | Until the input is released, a slash is blocked, or 2.0 s have passed since the start | Yes | Yes |
| Exit animation | 0.233 s, sword and kodachi, both sexes | Yes | R2: no. R1: yes for damage, no for the block-stun test |

[Phases, 2.0 s and what counts: Code; `L15` mod + `PS-RG` fork. Lengths: Code; `L15` mod data files] (ZMyCharacter.cpp: ProcessGuard, OnUpdate, IsGuard; in R1 IsGuardNonrecoilable and IsGuardRecoilable. ZCharacter.cpp, the functions of the same names)

6. Releasing the input during the start animation skips the rest of it and goes straight to the exit phase, which counts. So a tapped block protects from the moment of release until the exit animation ends. (ZMyCharacter.cpp, OnUpdate) [Code; `L15` mod + `PS-RG` fork] S15 measured one short block at about 0.23 s and three in a row at about 0.69 s, and says it lasts longer the longer the button is held. [Single-source; version unclear] S17 describes the exit phase from play: from letting go of the button until the sword is back in its place you stay protected, but whoever hits you in that time does not bounce off. [Single-source for play: S17 (`JP`). Code; `L15` mod + `PS-RG` fork, rule 16]
7. A block that reaches 2.0 s ends by itself, and holding the input does not restart it. It must be pressed again. (ZMyCharacter.cpp, OnUpdate, GUARD_DURATION) [Code; `L15` mod + `PS-RG` fork] That a block runs out and needs a new press is also said by S8. S2 says it fails "after a certain period of time". Neither gives a number. S17 does: about 2 s while the button is held. [Verified for the rule, versions unclear, and for the number, S17 (`JP`) + code] S1 says the blade is raised "for a few moments". It adds that the block sometimes sticks after the key is let go, and that it lets go by itself if you "wait just a few seconds". [Single-source; `IJJI`] Nothing in the code that was read explains the sticking.
8. Conflict on bullets. S2 says a block also fails after a certain "amount of bullets". [Single-source; version unclear] In the code a blocked bullet is not counted anywhere and does not change the block's time. (ZMyCharacter.cpp, OnGuardSuccess and OnUpdate) [Code; `L15` mod + `PS-RG` fork] S18 points the same way: a burst from a machine gun is of little use against someone who blocks with a sword. [Single-source; `KR`]

### Bullets

9. A bullet is blocked when all three are true: the block counts, the bullet did not hit the legs, and the bullet's flight direction and the blocker's look direction are more than 90 degrees apart, up and down included. Shotgun pellets are tested one by one. (R1: ZGame.cpp, DoOneShot. R2: ZGame.cpp, OnPeerShot_Range_Damaged and OnPeerShotgun_Damaged; a developer note there says legs cannot be blocked) [Code; `L15` mod + `PS-RG` fork. Legs and front only: Verified, see brief lines 2 and 3]
10. For this test the character has three zones: a head sphere, a body cylinder, and a leg cylinder that starts 20 units above the midpoint between head and feet. The body is tested before the legs. (R1: HitRegistration.cpp, PlayerHitTest. R2: ZCharacter.cpp, HitTest) [Code; `L15` mod + `PS-RG` fork]
11. A blocked bullet shows a spark and plays a short reaction of the blocking arm. Bullets that keep coming within 0.2 s of each other lead to a second, longer reaction. The block keeps counting during both. The blocker gains no charge. (ZMyCharacter.cpp, OnGuardSuccess, OnUpdate and UpdateAnimation) [Code; `L15` mod + `PS-RG` fork]

### Slashes and stabs

12. A slash or stab is blocked when the block counts and the two players face against each other as seen from above. Looking up or down makes no difference here, and there is no leg exception. (ZGame.cpp, OnPeerShot_Melee) [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms] Conflict: S17 says, on its page about sword fights, that attacks from behind and from the feet cannot be blocked. [Single-source for the feet; `JP`] What follows from the test on facing: a slash by an attacker whose back is turned is not blocked. S18 teaches it under the name reverse guard: jump at the blocker, turn round, dash backward and slash once in reach. Because a slash is so wide, one need not get behind them. [Single-source for play; `KR`]
13. On the blocker's side a blocked slash or stab does three things at once: no damage and no knockback, the block goes into its exit phase and needs a new press, and the blocker is charged for 1.0 s. A normal charge lasts 15 s. The next slash inside that second is a charged slash, and it cannot start before the exit animation is over. (ZGame.cpp, OnPeerShot_Melee; ZMyCharacter.cpp, OnMeleeGuardSuccess; ZGameAction.h, COUNTER_CHARGED_TIME and CHARGED_TIME) [Code; `L15` mod + `PS-RG` fork. That a block gives a charge, ends after one attack and leaves about 1 s for it: Verified, see brief line 5] S2 and S18 add that the glow from a block does not last as long as the glow from charging. [Verified; S2 (version unclear), S18 (`KR`) + code] Mustafa remembers, from `IJJI`, a glow around the pommel of the sword after blocking a melee attack. [Single-source: player memory]
14. S7 notes that "not every block will give a massive". [Single-source; `PS`] In the code every blocked slash or stab gives one and a blocked bullet or charged slash never does, unless a room setting in R2 turns charged slashes off. [Code; `L15` mod + `PS-RG` fork]

### Block stun

15. The block stun is a separate test. The attacker's client runs it 0.2 s after a slash or stab sent its hit. For the first ground slash that is 0.3 s after the slash began, for all others 0.2 s. It does not ask whether the slash hit, and cancelling the slash into a block or a swap does not call it off. (ZMyCharacter.cpp, OnShotMelee, OnUpdate and OnDelayedWork) [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms]
16. The attacker is stunned if any living enemy meets all of these at that moment [Code; same builds and functions as rule 15]:
    - Less than 200 units away, measured from a point 10 units in front of the attacker, with height difference counted at half.
    - No wall between the two.
    - Within about 84 degrees of the attacker's look direction, up and down included.
    - Look directions of the two more than 90 degrees apart, up and down included.
    - Shown on the attacker's client in the held phase, bullet reactions included. The start and exit phases do not count.
17. A stunned attacker stops dead and any slash or charged slash ends. Moving, jumping, dashing, slashing and shooting are refused until the stun animation ends. It lasts 1.000 s for every melee weapon and both sexes. (ZMyCharacter.cpp: ShotBlocked, ProcessInput, OnShotMelee, OnTumble, ProcessShot, UpdateAnimation) [Rule: Code; `L15` mod + `PS-RG` fork. Length: Verified; S17 (`JP`), about 1 s + code, `L15` mod data files] Mustafa remembers about 1 to 1.5 s on `IJJI`. [Single-source: player memory] S5 says the same of play: "all your movement is completely halted and you freeze in place". [Single-source; `PS-FGZ`] S1 describes it on a wall: an opponent who slashes up a wall into your block will "drop". [Single-source; `IJJI`]
18. An attacker who looks almost straight up or down fails the 84 degree part of rule 16 and is not stunned, while rule 12 still blocks the slash and drops the block. [Code; as rules 12 and 16] S3 describes both halves: looking straight down or up while slashing keeps the attacker from bouncing off, and the opponent's guard falls because "their game client" tells them they blocked an attack. [Single-source; version unclear] S17 has the first half for looking down: attack while facing straight down and you do not bounce off, even if it is blocked. [Verified for looking down; S3, S17 (`JP`) + code] S18 teaches dagger players to stab a blocker with the view turned up or down and to dash back at once. [Single-source; `KR`] S5 puts it as a rule: slash someone who looks directly at you without changing your angle and you are stunned. [Single-source; `PS-FGZ`]

### Charged slash

19. A charged slash is blocked when the block counts and the two look directions are more than 90 degrees apart, up and down included. It hits all round the attacker, so where the attacker stands does not matter, only where both look. (R2 and R1 "vanilla" rooms: ZGameAction.cpp, OnPeerSkill_LastShot. R1 other rooms: ZGame.cpp, OnPeerMassive) [Code; `L15` mod + `PS-RG` fork] S17 states the same rule with the same number: it can be blocked only while the two lines of sight are 180 degrees apart, give or take about 90, so not at all by someone the attacker has turned away from. [Verified; S17 (`JP`) + code] What other players report fits this:

| Attacker | Blocker | Player sources | Code |
|---|---|---|---|
| Level, facing the blocker | Level, facing the attacker | Blocked: S1 speaks of blocking one (`IJJI`), S17 says a blocked one does no damage (`JP`). Not blocked: S8 says only a sky block stops it (version unclear) | Blocked |
| Turned away | Facing the attacker | Goes through: S3, S5, S8, S17 (`JP`), S18 (`KR`) | Goes through |
| Turned away | Looking up | Blocked most of the time, not always: S3, S8. Always, as long as the attacker looks somewhere between level and straight down: S17 (`JP`). `KR` players knew the sky block by Sep 2006 as the answer to the charged slash made while turning: S9. A guide of Nov 2007 teaches it in English: S14 | Blocked if the attacker looks below level by enough to bring the two directions more than 90 degrees apart |
| Looking up | Looking up | Goes through: S3, S5 | Goes through |
| Looking down | Looking down | Goes through: S5 | Goes through |

S8 advises mirroring instead: turn away and look up against an attacker who turned away and looks up, and look down against one who looks down. [Single-source; version unclear] S17 teaches the turn too: against an attacker who has turned away, turn away yourself and block. [Verified for the turn; S8 (version unclear), S17 (`JP`) + code] In the code all this works only while the two look directions stay more than 90 degrees apart.

20. A blocked charged slash does no damage and no stun. The blocker is thrown away from the attacker at 500 units per second and upward at 200. The block stays up and gives no charge. The test of rule 16 runs before the hit of a charged slash is sent: at 0.25 s against 0.3 s on the ground, and at 0.15 s against 0.2 s in the air. An attacker who is stunned there never sends the charged slash. (ZMyCharacter.cpp, ChargedShot, JumpChargedShot and OnDelayedWork; ZGameAction.cpp, OnPeerSkill_LastShot) [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms]

### Block during a stun

21. A stun does not switch a block off, whether it comes from rule 17 or from being hit. What happens depends on the input. (Traced through ZMyCharacter.cpp: ProcessGuard, UpdateAnimation, OnUpdate, ShotBlocked and IsGuard) [Code; `L15` mod + `PS-RG` fork]
    - Block was already up and stays held: it keeps counting and other players still see it.
    - Block is pressed during the stun and held: it waits in its start phase and does not count until the stun is over.
    - Block is released during the stun: the exit animation cannot play until the stun is over, and the exit phase counts on the player's own client. The player is protected from the front for the rest of the stun with no block shown.

    S5 describes the first and third from play and calls the third a ghost block: "As soon as you release block, it will disappear and enter into the ghost block stage". It says the same protection holds against charged slashes during a hit stun, and that players tap block repeatedly for it. [Single-source; `PS-FGZ`] Conflict: S5 also says that when the block stun ends the block goes down "no matter what". In the code only a released block does; a held one stays up until its 2.0 s are over.

    S17 describes both as well. Keep block down from your slash on, and your own block stays up while you are stunned: it stops the counterattack and stuns whoever makes it. You still cannot move, so a launch gets through. A charged slash that gets past a raised block leaves the block up too: it stops bullets for the whole stun, but not at the feet, and the player can turn meanwhile. [First point: Verified; S5, S17 (`JP`) + code. The stun it gives: Single-source for play, S17; Code. Turning: Single-source; S17] And after being hit by a charged slash, press block at once and keep it down: attacks from the front are blocked although the screen shows no block, but the attacker is not stunned. [Protected with no block shown: Verified; S5, S17 (`JP`) + code. No stun for the attacker: Single-source for play, S17; Code, rule 16] Conflict: S17 says this of a button that is kept down, while in the code it takes a release. S17 also says that during a block stun you can no longer block once you have let go, against S5 and the code. [Single-source; `JP`] Not reconciled.

### What goes through a block

| Attack | Result | Tag |
|---|---|---|
| Bullet to the legs | Full effect | Verified, brief line 3 |
| Any attack from behind | Full effect | Verified, brief line 2 |
| Rocket or grenade explosion | Full damage and knockback. There is no block test in it. A rocket that hits the blocker directly simply explodes. (ZGame.cpp, OnExplosionGrenade; ZWeapon.cpp) | Rockets: Verified; S2, S10 (`BR`), S17 (`JP`), S18 (`KR`) + code. Grenades: Verified; S17 (`JP`), S18 (`KR`, explosions in general) + code |
| Status effects | Not stopped, says S18, without saying which ones. Not looked for in the code | Single-source; S18 (`KR`) |
| Launch with a sword or kodachi | Full effect from any side, and the block ends. It throws the target up and does no damage. (ZGameAction.cpp, OnPeerSkill_Uppercut; ZMyCharacter.cpp, OnBlast) S7: it "cannot be blocked". S4 tells players to use it to "temporarily break the block". S17: an attack that cannot be blocked | Verified; S7 (`PS`), S4 (version unclear), S17 (`JP`) + code |
| Lunge with a dagger | Full effect from any side. (ZGameAction.cpp, OnPeerSkill_Dash) S7, S16 and S17 all say it cannot be blocked | Verified; S7 (`PS`), S16 (version unclear), S17 (`JP`) + code |

### Which client decides

22. Damage from slashes, stabs and charged slashes is decided on the blocker's own client, with the phases as that client knows them. Bullets under lead are decided there too. Under anti-lead the shooter's client decides, with the block as shown to the shooter. (ZGame.cpp and ZGameAction.cpp, functions named above) [Code; `L15` mod + `PS-RG` fork] [versions.md](../versions.md) records `IJJI` as lead.
23. The block stun is decided on the attacker's client, with the block as shown to the attacker (rule 16). What one client shows of another is refreshed 10 times per second. (R2: ZGame.cpp, PostBasicInfo. R1, "vanilla" rooms: the same) [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms]

### Importance to audience

| Rules | Rating | Reasoning |
|---|---|---|
| 12 to 17, a blocked slash stuns one player and charges the other | Essential to the feel | S1, S2, S5, S6 and S7 all describe it as what a block earns, and `STEAM` launch reviews complain when the stun fails (S12) |
| 5 to 7, short block, front only | Essential to the feel | S5 limits a useful block to half a second or so, and S6 teaches block as part of the slash rhythm |
| 18 and 19, looking up, down or away | Essential to the feel | S3, S5, S8 and S9 each name moves built on it, S9 already in Korea in 2006 |
| 9 and 10, legs | Essential to the feel | S1, S6 and S14 point to the legs as the answer to a blocker |
| 21, block during a stun | Nice to have | Only S5 and S17 discuss it, both for sword-only fights |
| Explosions, launch and lunge | Nice to have | S16 builds a dagger answer to butterfly on the lunge; the others mention these in a line each |

## Values

Code values are the same in R1 and R2 unless a build is named. None is confirmed for `IJJI`.

| Value | What it is | Where | Tag |
|---|---|---|---|
| 2.0 s | Longest block, counted from the press | ZMyCharacter.cpp, GUARD_DURATION | Verified; S17 (`JP`), about 2 s + code, `L15` mod + `PS-RG` fork |
| 0.100 s | Start animation: 3 frames at 30 per second | man.mrs and woman.mrs, sword and kodachi | Code; `L15` mod data files |
| 0.233 s | Exit animation: 7 frames | Same files | Code; `L15` mod data files |
| About 0.23 s | A short block, measured by a player on video at 100 frames per second | S15 | Single-source; version unclear |
| 1.000 s | Block-stun animation: 30 frames | Same files | Verified; S17 (`JP`), about 1 s + code, `L15` mod data files |
| 0.200 s, 0.400 s | First and second bullet reaction | Same files | Code; `L15` mod data files |
| 0.2 s | Bullets closer together than this lead to the second reaction | ZMyCharacter.cpp, OnUpdate | Code; `L15` mod + `PS-RG` fork |
| More than 90 degrees | Between the attack's direction and the blocker's look direction | ZGame.cpp, ZGameAction.cpp | For a charged slash: Verified; S17 (`JP`) + code. The rest: Code; `L15` mod + `PS-RG` fork |
| 1.0 s | Charge gained by blocking a slash or stab | ZGameAction.h, COUNTER_CHARGED_TIME | Verified; S17 (`JP`), about 1 s + code, `L15` mod + `PS-RG` fork |
| 15 s | Normal charge, for comparison | ZGameAction.h, CHARGED_TIME | Code; `L15` mod + `PS-RG` fork |
| 0.2 s | Block-stun test after a slash or stab sent its hit | ZMyCharacter.cpp, OnShotMelee and OnUpdate | Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms |
| 0.25 s, 0.15 s | Block-stun test after a charged slash starts, on the ground and in the air | ZMyCharacter.cpp, ChargedShot and JumpChargedShot | Code; same builds |
| 200 units, about 84 degrees | Reach and angle of the block-stun test | ZMyCharacter.cpp, OnDelayedWork | Code; same builds |
| 500 and 200 units per second | Push from a blocked charged slash, away and up | ZGameAction.cpp, OnPeerSkill_LastShot | Code; same builds |
| 20 units above the midpoint | Top of the leg zone, on the line from head to feet | HitRegistration.cpp (R1), ZCharacter.cpp (R2) | Code; `L15` mod + `PS-RG` fork |
| 100 ms | Time between two updates of what other clients show | ZGame.h, PEERMOVE_TICK | Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms |
| 40 degrees each way | Width of a block as players of sword-only duels use it, sideways and up and down | S5 | Single-source; `PS-FGZ` |
| 50 degrees | Looking this far up or down is said to give a full sky or ground block | S5 | Single-source; `PS-FGZ` |

The start and exit lengths are also in the table of animation lengths in [animation-cancel.md](animation-cancel.md), read separately. All lengths come from the frame counts in the files and the normal playback speed in the code (RVisualMesh.cpp, AniFrameInfo::Frame; ZCharacter.cpp, UpdateSpeed). The game checks for the end once per drawn frame, so a phase ends on the first frame after its length.

S5's 40 and 50 degrees do not match the 90 degree tests in the code. Both are recorded and not reconciled; see open question 5.

## Version differences

- **`IJJI`:** S1 is a guide to this build. It confirms the weapons, front only, no leg cover, no dash while blocking, the block stun and the charge. It gives no times and no angles. The values above are therefore not confirmed for `IJJI`. Mustafa's memory of the stun, about 1 to 1.5 s, fits the 1.0 s and proves nothing more.
- **`JP` and `KR`:** S17 (2007) and S18 (a Korean wiki in its state of December 2026, with the operator's old controls page) give the same rules. They differ on the feet in a sword fight (rule 12), and S17 on what holding and letting go of block do during a stun (rule 21).
- **Large sword.** S2, whose text was already on a clan blog on 8 Nov 2006, and S11 say the large sword does block, for a split second when block is released, without stunning the attacker but with the charge. S11 also says that the large sword was not in the `IJJI` version and that most servers cannot block with it. [Community consensus; version unclear] In both repositories the large sword cannot block. The `L15` mod's animation list has held, reaction and exit animations of a block for it but no start animation. (man01.xml inside man.mrs) [Code; `L15` mod]
- **`PS-RG` fork, rooms that are not "vanilla":** the fork's own rules. The hit of a slash and the block test use its own command. The block stun is started when the attacker's client sees its slash blocked, and is tested 0.1 s later within 240 units and 60 degrees instead of rule 16. A charged slash has no block-stun test. Updates are sent every 33 ms. (ZGame.cpp, OnPeerSlash and OnPeerMassive; ZMyCharacter.cpp, AddRecoilTarget and OnDelayedWork; Config.h) [Code; `PS-RG` fork]
- **`PS-RG` fork, switches:** one that is on makes the exit phase count on other clients too. Two that are off would let the start phase count and let a block send rockets back. (Config.h: GUARD_CANCEL_FIX, GUARD_START_CAN_BLOCK, REFLECT_ROCKETS) [Code; `PS-RG` fork]
- **`L15` mod only:** a slash that meets a blocker stops looking for further targets, while the fork goes on to the next one. A room setting named "no massive" removes the charge. (ZGame.cpp, OnPeerShot_Melee; ZMyCharacter.cpp, OnMeleeGuardSuccess) [Code; `L15` mod]
- **`STEAM`:** S6 gives the same rules as `IJJI`: sword and kodachi only, front only, no legs, charge for the blocker. [Single-source; `STEAM`, 22 Aug 2026] Two launch reviews say a blocked slash often does not stun; one blames low ping (S12). A discussion thread says players below 40 ping neither stun nor are stunned (S13). [Community consensus; `STEAM`, Aug 2026 and later] More on this is in [hit-registration.md](hit-registration.md) and in [versions.md](../versions.md), row C7.
- **`KR-MS`:** a plan to remove the block directly after a slash is in [versions.md](../versions.md), row C3.
- Between the older official services no change to blocking was found. Searched: guides and forum pages from 2005 to 2012 in English, Korean and Portuguese. Unknown.

## Techniques that depend on it

None of these docs is written yet.

- `techniques/butterfly.md`: rules 4 to 7 and 12 to 18.
- `styles/k-style.md`: the same.

Named by players and built on these rules, with no doc planned yet: turtling, sky and ground block, charged slash while turned away or looking up (rule 19), slashing while looking up or down to avoid the block stun (rule 18), reverse guard (rule 12), ghost block (rule 21), block rush, and pressing block in an even rhythm so that the next one starts as the last one ends (rule 7; S17, which elsewhere calls it a waste against a fast butterfly and says to hold until the sword glows, let go for a moment and block again).

## Open questions

Checks that need a running game are parked since 2026-12-30: Mustafa does not run `STEAM` for now, so they wait for clips, screenshots or posts by other players.

1. Did `IJJI` use these times? S17 gives the same 2 s and 1 s for `JP`, and Mustafa remembers a stun of about 1 to 1.5 s. Check: ijji-era footage with a known frame rate. Count the frames of a block stun, and of one block held until it drops.
2. Does connection delay decide whether the attacker is stunned? The blocker's block enters its exit phase as soon as the slash arrives, and the attacker's client then has until 0.2 s after the slash to still show the held phase (rules 13, 16 and 23). No source connects this with the `STEAM` reports of S12 and S13. Check: on `STEAM`, slash the same blocker with low ping and with high ping, ten times each, and count the stuns.
3. Does a held block survive the end of a block stun (rule 21, code against S5)? S17 confirms that it stays up during the stun and does not say what happens when the stun ends. Check: get your slash blocked with block already held, keep holding, and say whether the block stays up when you can move again.
4. Is there a bullet limit (rule 8, S2 against the code)? S18 supports the code without naming a limit. Check: hold block against a submachine gun and say whether it drops before two seconds.
5. How wide is a block in play against bullets and slashes: S5's 40 degrees or the code's 90? For a charged slash S17 gives about 90, as the code does. Check: let someone shoot a blocker from the front, then from ever further to the side, and note where bullets start to hit.
6. Closed 2026-12-30: does a grenade go through a block in play, as it does in the code? Yes. S17 says on its page about grenades that they cannot be guarded, and S18 says it of explosions.
7. How long is the block stun on `STEAM`? Check: film one at 60 frames per second and count.
8. Closed 2026-12-30: how long is the attacker stunned, and does the block drop after one slash? Mustafa was asked to watch "Blocking Tutorial - Gunz the Duel", https://www.youtube.com/watch?v=fJxaPr31ZHI, and answered from memory instead: about 1 to 1.5 s. S17 says that one blocked attack ends the block. The clip is still unwatched, only its title was seen, and it could help with question 3.
9. Pages that refused to open, with likely block content: the Block, Turtling and Massive pages on GunZ Fandom; GameFAQs guides 39739 and 50467; Neoseeker; the sword duel guide on the Korean official board (gz.masanggames.co.kr, post 1919660). Their text would have to be pasted. NamuWiki was refused too and has been read since (S18).

## Sources

### Code and data files

R1: https://github.com/fxpgunz/gunz-1.0 at commit 4428be6 (14 May 2022), `PS-RG` fork, paths under src/. R2: https://github.com/rafadsm/Gunz1.5 at commit 6a30fdd (16 Jul 2021), `L15` mod, paths under Stable/ unless noted. Read on 2026-12-26. Both histories begin with one large import and no later change note mentions block, guard or recoil, so they cannot show what was changed from the developer's original.

A search for every use of the block test was run over both repositories. The files with a hit, and what was read:

| File | R1: how much was read | R2: how much was read |
|---|---|---|
| Gunz/ZMyCharacter.cpp | ProcessGuard, UpdateAnimation, OnUpdate, OnShotMelee, ProcessGadget, OnTumble, OnBlast, OnDashAttacked, IsGuard functions, OnDelayedWork, ChargedShot, JumpChargedShot, ShotBlocked, OnMeleeGuardSuccess, OnGuardSuccess, AddRecoilTarget | The same functions, where they exist |
| Gunz/ZCharacter.cpp | IsGuard functions, UpdateSpeed, OnMeleeGuardSuccess | The same, and HitTest and the animation tables |
| Gunz/ZGame.cpp | OnPeerShot_Melee, OnPeerSlash, OnPeerMassive, DoOneShot, OnExplosionGrenade, the update interval | OnPeerShot_Melee, OnPeerShot_Range_Damaged, OnPeerShotgun_Damaged, OnExplosionGrenade, PostBasicInfo |
| Gunz/ZGameAction.cpp and .h | OnPeerSkill_LastShot, OnPeerSkill_Uppercut, OnPeerSkill_Dash, the two charge times | The same |
| Gunz/ZWeapon.cpp | The rocket part only | The rocket part only |
| CSCommon: HitRegistration.cpp, Config.h, AnimationStuff.cpp and .h | PlayerHitTest, the switches, the state lists and tables | Not in R2 |
| RealSpace2/Source/RVisualMesh.cpp | AniFrameInfo::Frame | AniFrameInfo::Frame, SetAnimation |
| GunZ/Model/man.mrs and woman.mrs (outside Stable/) | Not in R1 | man01.xml and woman01.xml, block and block-stun entries only; the frame counts of the animation files they name |

### Pages opened

S1 and S18 were read in full text, supplied by Mustafa on 2026-12-26 and 2026-12-30. All other pages were read through a page-reading tool that returns excerpts, not the full page, S17 on 2026-12-30 and the rest on 2026-12-26, and every quote was read twice.

| ID | Source | Type | Version |
|---|---|---|---|
| S1 | Kistrael, "Gunz the Duel: ijji Edition Guide" v0.9, 18 Mar 2007, mirror. http://dogecandy.com/walkthroughs/gunz-the-duel-2/ | guide | `IJJI` |
| S2 | StrategyWiki, GunZ The Duel, Equipment. https://strategywiki.org/wiki/GunZ_The_Duel/Equipment . The block text is also on https://avengerclan.blogspot.com/ , 8 Nov 2006 | wiki | unclear |
| S3 | StrategyWiki, Korean-Style and Advanced Techniques. https://strategywiki.org/wiki/GunZ_The_Duel/Korean-Style_and_Advanced_Techniques | wiki | unclear |
| S4 | StrategyWiki, Strategy. https://strategywiki.org/wiki/GunZ_The_Duel/Strategy | wiki | unclear |
| S5 | Menotso, "Scuba Guide", 7 Oct 2023, updated 12 Feb 2025. https://steamcommunity.com/sharedfiles/filedetails/?id=3047171149. Read as a stored copy; Steam marks the page as removed. Its listing says "ijji version", its text names Freestyle GunZ as the server for these duels | guide | `PS-FGZ` |
| S6 | GunZ Brasil, Butterfly guide, 22 Aug 2026. https://gunz.com.br/en/guides/butterfly/ | guide | `STEAM` |
| S7 | Monk, "The General GunZ Guide for Beginners", 26 Oct 2019. https://gunzduel.forumotion.com/t1927-gunz-the-general-gunz-guide-for-beginners | forum | `PS` (a North American private server of 2018) |
| S8 | Freestyle Gunz blog, 27 Jun 2009. http://freestylegunz.blogspot.com/ . Reposted with small changes on 12 Nov 2011, which is where the mirroring advice was read: http://fgunztutorial.blogspot.com/2011/11/?m=1 | guide | unclear |
| S9 | GG Game, beginner guide by 폐인천하, 24 Sep 2006, in Korean. https://www.ggemguide.com/guide_on_view.htm?uid=1386 | guide | `KR` |
| S10 | TibiaBR forum, "GunZ (The Duel): Comandos Gerais, K-Style, Armas", 20 Nov 2007, in Portuguese. https://forums.tibiabr.com/threads/201745-GunZ-(The-Duel)-Comandos-Gerais-K-Style-Armas | forum | `BR` |
| S11 | GunZ Fandom, Large Sword category. https://gunz.fandom.com/wiki/Category:Large_Sword | wiki | unclear |
| S12 | Steam reviews, top rated, reviews of 13 and 15 Aug 2026. https://steamcommunity.com/app/3139440/reviews/?browsefilter=toprated | forum | `STEAM` |
| S13 | Steam discussion, "Cant recoil < 40 ping", 21 Oct and 1 Nov, no year shown. https://steamcommunity.com/app/3139440/discussions/0/564797239535478133/ | forum | `STEAM` |
| S14 | RaGEZONE, Omerrok, "Tutorials - everything you'll ever need on GunZ", 12 Nov 2007. https://forum.ragezone.com/threads/tutorials-everything-youll-ever-need-on-gunz.325535/ | forum | unclear |
| S15 | Collectors, a Japanese GunZ fan wiki, motion measurements, last edited 14 Feb 2013. https://w.atwiki.jp/collectors/sp/pages/98.html | wiki | unclear |
| S16 | SoV Gunz Guides, D-Style Guide by Cysote, undated. http://darkstorm.villanousity.com/quest.shtml | guide | unclear |
| S17 | GunZ The Duel wiki on atwiki, in Japanese, last edited 5 Sep 2007: techniques, https://w.atwiki.jp/gunzwiki/pages/21.html ; Gladiator, https://w.atwiki.jp/gunzwiki/pages/24.html ; melee weapons, https://w.atwiki.jp/gunzwiki/pages/33.html ; dagger, https://w.atwiki.jp/gunzwiki/pages/35.html ; rocket launcher, https://w.atwiki.jp/gunzwiki/pages/44.html ; grenade, https://w.atwiki.jp/gunzwiki/pages/50.html | wiki | `JP`; the wiki's top page names the Netmarble service |
| S18 | NamuWiki, "건즈 더 듀얼" (GunZ: The Duel), in Korean, page last edited 8 Dec 2026. https://namu.wiki/w/%EA%B1%B4%EC%A6%88%20%EB%8D%94%20%EB%93%80%EC%96%BC . Its controls section says it repeats the page of the Korean operator, CJ Netmarble. It names no sources for its other claims on play | wiki | `KR` |

S2, S3 and S4 are pages of one wiki and count as one source.

Set aside as unreliable: gunz-the-duel-wiki.wiki, which gives a 70 percent reduction and a stamina cost that no other source and neither repository has.

### Player memory

- Mustafa, asked on 2026-12-30 about `IJJI`: length of the block stun (rule 17) and the glow after a block (rule 13). Not used in the Production Brief.
