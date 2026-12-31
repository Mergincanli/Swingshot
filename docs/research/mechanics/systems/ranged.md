# Ranged
Game: GunZ: The Duel
Reference version: IJJI
Confidence: Medium
Status: draft

Researched 2026-12-26, updated 2026-12-30. This doc says how guns, rockets and thrown items behave: what each weapon class does, where a shot goes, how a hit is divided over HP and AP, how reload fills a gun, and what a weapon swap does to a gun.

The build `IJJI` ran could not be read. Rules and values come from two public source repositories built on other versions. What an `IJJI` player saw comes from one long `IJJI` guide of 2007 (S1) and from guides that do not name their version. S1 also lists the weight, ammo, damage and delay of 76 guns, and 73 of them equal the fork's data, 72 the mod's (see Values). Confidence is Medium because the numbers for spread, damage share, blast and reload time are Code from another build that no `IJJI` source confirms. A Japanese wiki of 2007 (S12) gives the damage share of every gun class. It is within 5 points of the code, except for the machine gun and for a shotgun's head hit.

- Evidence tags follow `_conventions.md`. Version labels follow [versions.md](../versions.md).
- Code was read in two repositories on 2026-12-26. Every claim from code carries the repository's build, not `IJJI`:
  - **R1, `PS-RG` fork:** fxpgunz/gunz-1.0, a fork of Open GunZ, itself a fork of Refined Gunz (`L10` base).
  - **R2, `L15` mod:** rafadsm/Gunz1.5, the "1.5" source with later additions.
- "[Code; both]" is short for "[Code; `L15` mod and `PS-RG` fork, read in each, same result]". Both descend from MAIET's code, so together they count as one source. A line is Verified only when guides written from play say the same as the code.
- Code is cited as (file, function). No code is quoted. Developer comments are given in my own translation.
- **Units.** Distances are in game units; the unit is not stated in the code (open question 6). Fire delays are in milliseconds: the code turns the stored number into seconds with a factor of 0.001. Angles are given in degrees, converted from the code's radians.
- A **slot** is one of the five places a weapon or item sits in: melee, primary, secondary, item 1, item 2.

## Production Brief

1. Bullets and shotgun pellets hit at the moment of firing, along a straight line, and lose no damage with distance. Only rockets and thrown items travel. [Verified for instant bullets and travelling rockets: S1 (`IJJI`), S2 (version unclear), for the bullets also S13 (`KR`) + Code. No damage loss: Code; both]
2. A shotgun fires 12 pellets. Each one tilts away from the aim line by a random angle between 0 and 5.7 degrees, in a random direction. Every angle in that range is equally likely, so pellets crowd toward the centre, but none is guaranteed to go there. Each pellet deals the full listed damage. [Verified for 12 pellets: S1 (`IJJI`), S2, S8 + Code. Verified for random spread: S2, S8 + Code. The angle and the rest: Code; both]
3. The shotgun cone is the same for every shotgun and for every shot. Moving, dashing, jumping and firing again do not change it. [Code; both. S12 (`JP`) says the pellets spread about 30% wider in a slash shot or half step; see rule 18]
4. Every other bullet gun has a spread that grows with each shot, is at its limit by the fourth shot at the latest (from the first for the machine gun), and shrinks only while shoot is released, one step per 0.2 s. [Verified that accuracy falls with continued fire: S1 (`IJJI`), S4 (`INT`), S6, S8, S12 (`JP`) + Code. The numbers: Code; both]
5. A weapon swap sets the new gun back to its smallest spread. Movement never enters the spread. [Verified for the swap: S3 (version unclear, revolvers), S12 (`JP`, every gun) + Code. Movement: Code; both]
6. Each slot has its own fire delay, which keeps running while the weapon is put away. Two guns fired in turn therefore beat the delay of either one. After a shotgun shot the swap waits for the after-shot animation; after a pistol, revolver, SMG or rifle it waits only if the shooter was standing still; after a rocket it never waits. [Verified for the separate delays: S1 (`IJJI`), S3, S8, S9 (`STEAM`), S12 (`JP`) + Code. Verified for the wait of shotguns, revolvers and rockets: S1 (`IJJI`) + Code. The other guns: Code; both]
7. Reload puts the whole missing amount into the magazine in one go, at the end of the reload animation. It never loads shell by shell. Shoot on an empty magazine starts a reload by itself. Single pistols, revolvers and SMGs reload in 1.33 s, every other gun in 2.00 s. [Code; both. The times: Code; `L15` mod only, the fork holds no animation files. A reload of about 2 s is Verified: S11 (measured from video, version unclear, gun not named) + Code]
8. Damage is divided over HP and AP by weapon class. A headshot adds no damage; it sends a larger share to HP. A shotgun sends 20% to HP wherever it hits, a revolver 70% to the body and 90% to the head (60% and 80% in the `L15` mod unless a room setting is on). [Verified for the order revolver, pistol, then rocket and shotgun: S1 (`IJJI`) + Code. Verified, within 5 points, for the shares of pistol, revolver (the fork's), SMG, rifle and rocket and for a shotgun's body hit: S12 (`JP`) + Code. The exact numbers: Code; `L15` mod and `PS-RG` fork, difference as stated. S12 gives a shotgun's head hit 40%]
9. A rocket flies straight at 2,700 units per second, bursts on contact or after 10 seconds, and hurts everyone within 350 units, the shooter included. Blocking and walls do not reduce the blast. [Verified for one fixed speed, the straight line, the 10 seconds and harm to the shooter: S1 (`IJJI`) + Code. Verified that the blast hurts a blocker: S2, S12 (`JP`), S13 (`KR`) + Code. The numbers and the walls: Code; both]
10. With a machine gun or rocket launcher in hand the character runs at 90% speed and cannot start a wall run. All other guns run at full speed. [Verified: S1 (`IJJI`), S2, S7 (walls, launchers), S12 (`JP`, slower and no climbing of walls, both) + Code; both]

Not established: whether `IJJI` used these exact spread, damage-share and blast values; how long reload, draw and after-shot animations lasted in `IJJI`; whether the view kicks when a shotgun fires; whether every `IJJI` client drew the same pellets for one shot; whether a slash shot widened the shotgun's pattern; whether `STEAM` changed any of this.

## What this system covers

Covered: the weapon classes and what separates them, where a shot goes, spread, the HP and AP share, the push of a hit, ammo and reload, slots and weapon swap, weight and run speed, rockets, thrown items.

Not covered here:

- What a reload or a swap interrupts, and what holds a swap back: [animation-cancel.md](animation-cancel.md), its parts on swap weapon and reload. This doc repeats only what is needed to follow a gun.
- Who decides that a shot hit, head and body zones, lead and anti-lead: [hit-registration.md](hit-registration.md).
- What a block stops: [blocking.md](blocking.md).
- Wall-run rules and run speed in numbers: [movement.md](movement.md).
- Melee weapons: [melee.md](melee.md).

## Rules

### Weapon classes

1. Ranged weapons and items fall into nine classes. Pistols, revolvers and SMGs also exist as pairs. A pair deals twice the damage of the single gun and weighs twice as much, with the same fire delay, magazine and total ammo. This holds for all 26 pairs in S1's list and for the same pairs in the code. (zitem.xml) [Verified; S1 (`IJJI`) + Code; both] A pair is less accurate: its spread value is 1.2 times that of the single pistol or revolver and 1.8 times that of the single SMG. [Verified that single guns are more accurate; S2 + Code. The numbers: Code; both]

| Class | What sets it apart in the code | How guides describe it |
|---|---|---|
| Pistol | Low damage, half of it to HP | S1: usable at every range, more accurate than a revolver, but "pistols almost always take a back seat to revolvers." |
| Revolver | High damage per bullet, largest HP share, 6 to 8 rounds | S1: "the strongest single shot" and a long reload |
| SMG | Fastest fire together with the rifles, small HP share, large spread as a pair | S1: "horribly inaccurate", for close to middle range. S4: speed very fast, controllability bad |
| Shotgun | 12 pellets, longest delay of the bullet guns, 2 to 5 shells | S1: "very inaccurate", strongest up close, "over 100 damage at pointblank range"; S7: "the weapon of choice of high level players" |
| Rifle | Fast fire with the smallest spread | S1: "The most accurate weapon", and the Maxwell LX30 is "a must" from level 18; S2: "best accuracy in the game" |
| Machine gun | 120 rounds, always at full spread, slows the carrier | S1: its biggest advantage is the large magazine. S4: controllability very bad |
| Rocket launcher | Travelling shot with a blast, slows the carrier | S1: "largest damage in game", slow, heavy. S4: damage excellent, delay very bad |
| Thrown items | Frag, flash, smoke | S1 calls frags usually a waste outside crowds and smoke "utterly useless" |
| Sniper | One item in the data, with a zoom check in the code | Not among the 76 guns S1 lists for `IJJI`, and in no other guide opened. Whether any build let players use it: Unknown |

[S1: Single-source; `IJJI`. S4: Single-source, developer; `INT`. S2, S7: Single-source; version unclear]

2. The same gun cannot sit in both gun slots, so a player who wants two shotguns takes two models. The test covers only the two gun slots; S1 says two of the same kit or grenade are allowed. (MMatchServer.cpp, ValidateEquipItem) [Verified; S1 (`IJJI`) + Code; both] S8 calls two shotguns "a common means of bypassing the long delay." [Single-source; version unclear, 2019]

### Where a shot goes

3. The crosshair picks a point in the world: the first character or surface under it, ignoring anything behind the shooter's own character. The shot then runs from the gun's muzzle to that point, not from the camera. (ZMyCharacter.cpp, OnShotRange) [Code; both]
4. When the muzzle is inside or behind a wall, the shot starts just in front of the wall instead. A bullet gun fired like this has no spread for that shot and its spread does not grow. A shotgun keeps its cone, but the shot starts 30 units out from the upper spine; the same happens when its muzzle is less than 20 units above the feet. (ZMyCharacter.cpp, OnShotRange and CheckWall) [Code; both]
5. A bullet or pellet reaches 10,000 units, at once. No code that lowers its damage with distance was found in the shot, hit and damage functions, and the gun data holds no range value. S1, S2 and S13 call shotguns weak at long range; in the code this comes from the cone alone. (ZGame.cpp: OnPeerShot_Range and the shotgun functions, CalcActualDamage) [Code; both. Weak at long range: Verified; S1 (`IJJI`), S2, S13 (`KR`) + Code]
6. Shoot is refused while the reload or draw animation plays, during a wall run straight up a wall, a wall hang, hit stun and the knocked-up states. A gun fires for as long as shoot is held, each time its delay is over. (ZMyCharacter.cpp, ProcessShot) [Code; both] The full table is in [animation-cancel.md](animation-cancel.md).

### Shotgun spread

7. A shot is 12 pellets (SHOTGUN_BULLET_COUNT). For each pellet the code draws a tilt between 0 and 0.1 radian, which is 5.7 degrees (SHOTGUN_DIFFUSE_RANGE), and a random turn around the aim line. At any distance the outermost pellet can land about one tenth of that distance away from the aim point, and on average half the pellets land within half of that. (R1: ZGame.cpp, OnPeerShot_Shotgun, and HitRegistration.h, GetSpreadDir. R2: ZGame.cpp, OnPeerShot_Shotgun) [Code; both. The distances are arithmetic on the angle]
8. No pellet is fixed to the centre. The tilt is drawn evenly by angle and not by area, so the pattern is denser in the middle than an even disc. (same functions) [Code; both] iGunZ also calls the original spread random when it announces its replacement: "extremely RNG". [Single-source; `PS-IGZ`, S10]
9. Shotgun items carry a spread value in the data, 60 for the Breakers and 100 for the Avengers, but the pellets never use it. All shotguns share one cone. (zitem.xml; the functions above) [Code; both]
10. Each player's client works out the 12 pellets for itself, starting from the time of the shot. R2's comment says the aim is that everyone gets the same pattern. In the fork that holds, because the time is used as it was sent. In the mod the time is first converted to the receiving player's clock, so two clients can draw different patterns for one shot. (ZGame.cpp, OnPeerShot and OnPeerShot_Shotgun) [Code; per build as stated] What that means for hits belongs in [hit-registration.md](hit-registration.md).
11. Each pellet deals the listed damage, so a full hit is 12 times that: 108 for Breaker 8, 120 for Avenger, 132 for Avenger MK.II. (same functions; zitem.xml) [Code; both] S1 lists the same damage per pellet and 12 pellets, and says the later Breakers and both Avengers do "over 100 damage at pointblank range". S5 says "up to 120 damage per shot". [Verified for the total; S1 (`IJJI`), S5 (version not stated, 2005) + Code]
12. Conflict on the cone's shape. S8 says the cone spreads wide up to a distance and then goes straight. In the code every pellet flies in a straight line from start to end, so the cone never stops widening. [S8: Single-source; version unclear, 2019. Code; both]

### Spread of the other guns

13. Each shot is turned away from the aim line by a random angle between 0 and a maximum, in a random direction. The maximum is the gun's spread value times a growth factor, divided by 1,000, in radians. The factor runs up to 1. The shooter's client draws the angle and sends the finished direction, so all clients test the same line. (R1: HitRegistration.cpp, CalcRangeShotControllability. R2: ZMyCharacter.cpp, CalcRangeShotControllability) [Code; both] S12 explains the control value that players quote for a gun in its own way: how many of 100 single shots at a small target far away miss, so 10 would mean 90 hits. [Single-source; `JP`] The code counts nothing of the kind.
14. The factor starts at one step and gains one step after every shot. Steps: pistol and SMG 0.3, revolver 0.35, rifle and sniper 0.25, machine gun 1. A revolver is at full spread from its third shot; a pistol, SMG or rifle from its fourth; a machine gun from its first. (ZMyCharacter.cpp, GetControllabilityFactor and the CA_FACTOR constants) [Code; both] S12 says that with basically every gun the first shot flies almost straight to the aim and the spread begins after it, and of the revolver that even this first shot strays very slightly. [Verified for the revolver; S12 (`JP`) + Code] In its test with revolvers, aimed at heads from one end of a very long train to the other with 3 s between shots, 7% to 42% of the shots hit, depending on the model. [Single-source; `JP`]
15. The factor shrinks only while shoot is not held: one step for every 0.2 s (CAFACTOR_DEC_DELAY_TIME) since the last shot or the last step, never below one step. Back from full to smallest takes 0.6 s for a pistol, SMG or rifle and 0.4 s for a revolver. A revolver has a fire delay of 0.3 s or more, so tapping shoot and letting go for over 0.2 s between shots keeps it at its first-shot spread. (ZMyCharacter.cpp, UpdateCAFactor) [Code; both. The last two sentences are arithmetic]
16. Guides teach the same behaviour without numbers. S1 advises short bursts with SMGs, rifles and machine guns, and a pause between single shots with pistols and revolvers. The `INT` site defines controllability as falling with faster repeated fire (S4). S6 says to release fire "after 3-5 bullets", and S8 that "Firing in short bursts preserves accuracy". S12 says that single shots with a pause between them are more accurate than holding the button. [Verified that short bursts are more accurate; S1 (`IJJI`), S4 (`INT`), S6, S8 (versions unclear), S12 (`JP`) + Code] S12 disagrees for the SMG: fired a few shots at a time its bullets hardly gather, so it is better to empty it at once when it counts. [Single-source; `JP`] By rule 15 an SMG needs 0.6 s without firing to get back to its smallest spread. S1 ranks rifles as the most accurate, pistols above revolvers, and SMGs as "horribly inaccurate". S12 and S13 put the rifle first too. That is also the order of the angles under Values. [Verified for the order; S1 (`IJJI`), for the rifle also S12 (`JP`), S13 (`KR`) + Code]
17. A weapon swap sets the factor to one step of the new gun. (ZMyCharacter.cpp, OnChangeWeapon) [Code; both] S3 says players who swap between shots "negate the "recoil" effect of the revolvers". S12 says that after a swap every shot counts as a first shot, so that one can fire fast and still hit. [Verified; S3 (version unclear), S12 (`JP`) + Code]
18. Moving, dashing, jumping, wall running and turning do not enter the calculation. (ZMyCharacter.cpp, OnShotRange and the functions above) [Code; both] Conflict: S6 says accuracy during a slash shot is much worse. Nothing in the spread code does this; whether it means the player's own aim is not stated. S11 gives a reason: for about 0.43 s after an air slash the muzzle stays tilted, shots come out to the left, and the shotgun's pellets group worse. The code fits the first half, since a shot starts at the muzzle (rule 3); nothing read makes the cone wider. S12 gives a number: a shotgun fired in a slash shot or half step spreads its pellets about 30% wider than usual, so a hit is likelier and fewer pellets land together. So three player sources see a wider or worse pattern, and the code read shows no cause for one. [Single-source each; S6 and S11 versions unclear, S12 `JP`. Code; both] Not reconciled.
19. The crosshair opens and closes with the factor, so the player can see the current spread. S1 says the same of the game's own crosshairs: they get larger when a gun fires. (ZCrossHair.cpp, Draw) [Verified; S1 (`IJJI`) + Code; both] For a shotgun, machine gun and rocket launcher one step is already the maximum, so in the code their crosshair stays at its widest. (ZMyCharacter.cpp, GetControllabilityFactor) [Code; both] S1 also says the crosshair turns red over an enemy, and that this works through smoke. The mod swaps the crosshair picture over anyone who is not a team mate; in the fork a build option switches that off. (ZCombatInterface.cpp, SetPickTarget; ZCrossHair.cpp, Draw; R1: Config.h) [Verified that it changes over an enemy; S1 (`IJJI`) + Code; `L15` mod. Through smoke: Single-source; S1]
20. What S1 calls recoil is the growing spread, not a moving view. It points at the crosshair that "gets larger when you fire" and says: "This is recoil. All guns in the game recoil, and this affects aim, especially on SMGs." [Single-source for the word; `IJJI`] Neither repository moves the view when a gun fires: R2 holds a camera-kick function that nothing calls, R1 has none. A comment in R2 says the pellets' error was put in as a trial in place of recoil. (R2: ZMyCharacter.cpp, OnRecoil; ZGame.cpp, OnPeerShot_Shotgun) [Code; both] S13 says the same of automatic guns: they have no recoil and the aim does not shake at all. [Verified for automatic guns; S13 (`KR`) + Code] One remark is left unexplained: the `INT` site gives shotguns "a powerful recoil", without saying what moves. [S4: Single-source, developer; `INT`]

### Damage, HP and AP, push

21. Each class sends a fixed share of its damage straight to HP. The rest goes to AP, and what AP can no longer take also goes to HP. A head hit changes the share and never the total. Shares are under Values, next to those of S12. (ZItem.cpp, GetPiercingRatio; ZModule_HPAP.cpp, OnDamage) [Code; both, except the revolver, see Version differences]
22. The `INT` site calls the share "Critical Rate": the ability to reduce HP regardless of AP (S4). S1 uses the same term and ranks by it: revolvers "incredibly good", "often ignoring AP entirely"; pistols "decent"; shotgun pellets and rockets low, so that AP soaks them up. S2 also ranks revolvers highest and shotguns lowest. This is the order in the code. [Verified for the order revolver, pistol, then rocket and shotgun; S1 (`IJJI`), S2 for the two ends + Code; both] Conflict: S4 rates the rifle good and the machine gun bad, while the code gives both the same share. S12 sides with S4: 42% for the rifle, 33% for the machine gun. [Single-source each; S4 developer, `INT`, S12 `JP`. Code; both] Not reconciled.
23. A bullet does not make its target flinch. It pushes the target away. All 12 pellets together push at 800 units per second, a single bullet at 20 to 150 by class. (ZCharacter.cpp, damage functions; ZMyCharacter.cpp, OnKnockback; zeffect.xml) [Code; both]
24. Conflict on pairs. S2 says the listed damage of a pair is done only when both bullets hit. In the code a pair fires one bullet that carries the full listed damage. S1 lists pairs with doubled damage and an undoubled magazine, and does not say how many bullets leave. [S2: Single-source; version unclear. Code; both. ZGame.cpp, OnPeerShot_Range]

### Ammo and reload

25. A player starts each life with a full magazine. The listed total ammo includes that magazine. (ZCharacter.cpp: InitBullet (R1), InitItemBullet (R2); ZItem.cpp, InitBullet) [Code; both] S1 shows the same: its text gives the LX30 as 40 rounds plus 160, and its list as 40 and 200. It also counts 480 shots for two machine guns, which are listed with 240 each. [Verified; S1 (`IJJI`) + Code; both]
26. Reload is accepted when the gun in hand has spare ammo and a magazine that is not full, and the character is not knocked up and not already reloading. It can start while running, dashing or in the air. (ZGameInterface.cpp, Reload; ZItem.cpp, isReloadable) [Code; both]
27. The ammo arrives all at once when the reload animation has played to its end. Rounds still in the magazine are kept. If less is spare than is missing, the gun gets what is left. There is no shell-by-shell loading for shotguns. (ZItem.cpp, Reload; ZGame.cpp, OnReloadComplete) [Code; both]
28. A swap before that moment throws the reload away. This is what lets reload serve as a cancel: see [animation-cancel.md](animation-cancel.md), its part on swap weapon and reload.
29. Pressing or holding shoot on an empty magazine starts a reload if there is spare ammo, and plays an empty click if there is none. (ZMyCharacter.cpp, ProcessShot) [Code; both]
30. A reload lasts as long as the reload animation of the weapon's type. The gun data also holds a reload value per gun, but neither client uses it for timing; R2 has a switched-off block that would have. (ZCharacter.cpp, UpdateSpeed (R2); zitem.xml) [Code; both] In the `L15` mod's animation files a single pistol, revolver or SMG reloads in 1.33 s, and pairs, shotguns, rifles, machine guns and rocket launchers in 2.00 s, the same for male and female characters. (GunZ/Model/man.mrs and woman.mrs; weapon types from GunZ/model.mrs, weapon.xml) [Code; `L15` mod] S11 timed a reload from video at 100 frames per second: 203 to 204 frames, and it calls that about 2 seconds. It does not name the gun. (The page prints the same time as 0.203 s, which does not fit its own frame count.) [Verified for the 2 s; S11 + Code; `L15` mod] The other lengths are in the table "Animation lengths" in [animation-cancel.md](animation-cancel.md). Conflicts: S2 says single sets "reload twice as fast" as pairs, while in these files a single gun takes two thirds of a pair's time. S1 says pistols reload faster than revolvers, while in these files the two take the same time. S1 also calls the reload of machine guns and rocket launchers long; in these files it is as long as a shotgun's. [S2: Single-source; version unclear. S1: Single-source; `IJJI`]

### Slots and weapon swap

31. The five slots can be chosen directly, or stepped through with next weapon and previous weapon. Stepping skips empty slots and used-up items, and is dropped while a draw animation plays; choosing a slot directly is not. A slot whose item is used up cannot be chosen. (ZGameInterface.cpp, ChangeWeapon) [Verified for the slots and both ways of choosing; S1 (`IJJI`), S4 (`INT`) + Code. The rest: Code; both]
32. After a swap the new weapon cannot shoot until its draw animation ends. That animation plays at 1.2 times its authored speed. Its length per weapon type, for the `L15` mod, is in the table "Animation lengths" in [animation-cancel.md](animation-cancel.md). S11 measured about 0.3 s from the swap to the first possible shot. [Verified that the gun must be drawn first; S11 + Code; both]
33. A swap asked for during an after-shot animation waits until that animation is over, unless reload replaces it. Whether there is such an animation depends on the gun and on the legs at the moment of the shot. A shotgun always has one, except when fired during a dash. A pistol, revolver, SMG or rifle has one only when fired while standing still; fired while running, jumping or in any other movement it has none, so the swap goes through at once. (RVisualMesh.cpp, SetAnimation by name; ZMyCharacter.cpp, OnShotRange and OnUpdate; ZGameInterface.cpp, ChangeWeapon) [Code; both] S1 teaches both halves for the swap shot. With revolvers, "constantly moving while you swapshot produces faster firing rates than when you stand still." With shotguns, "their switching time leaves enough delay that you don't have to worry timing it". [Verified for revolvers and shotguns; S1 (`IJJI`) + Code; both] The machine gun is listed under the shotgun's animation type in the mod's weapon file, so there it behaves like a shotgun. (GunZ/model.mrs, weapon.xml) [Code; `L15` mod] S6 fits this: it says the reload shot works "with any weapon that has a long shooting animation". [Single-source; version unclear]
34. Each slot keeps its own fire delay, and a swap resets none of them. S3 describes the result: players "consecutively fire two high delay weapons in an alternating fashion." S1 says it "produces faster fire in slower weapons" and names revolvers, rockets and especially shotguns. (ZMyCharacter.cpp, ProcessShot) [Verified; S1 (`IJJI`), S3, S9 (`STEAM`) + Code; both]
35. Nothing holds a swap back after a rocket. In both repositories firing a rocket launcher starts no after-shot animation. S1 describes the result with two launchers: hold shoot, swap the moment the first rocket fires, and the second follows sooner than in a normal swap shot. It works for the first two rockets only; after that they come at the normal rate again. S1 also says going from rocket launcher to shotgun is faster than from shotgun to rocket launcher. (ZMyCharacter.cpp, OnShotRocket; ZGameInterface.cpp, ChangeWeapon) [Verified; S1 (`IJJI`) + Code; both]
    - S1 adds that rockets "require a slower switch" and that swapping revolvers or rockets too fast loses the shot. In the code a slot chosen during the draw animation goes through at once, and the gun being left has not fired yet (rules 31 and 32). [Verified that the shot is lost; S1 (`IJJI`) + Code; both]
    - Not explained by the code read: S9 says a rocket launcher in a reload shot "jams your shots". [Single-source; `STEAM`]
36. When the last grenade or kit is used, the game steps back to the previous slot as the throw animation ends. A kit put down while moving has no throw animation (rule 49), so this step does not happen then; a comment in R2 calls it a known bug that was left in. (ZMyCharacter.cpp, OnUpdate; RVisualMesh.cpp, SetAnimation by name) [Code; both. The comment: Code; `L15` mod]

### Weight, speed and walls

37. Weight counts only against the carry limit, 100 before bonuses from equipment. No code was found that links total weight to run speed. (MMatchServer.cpp, ValidateEquipItem; ZMyItemList.cpp) [Verified for the limit of 100; S1 (`IJJI`) + Code. The rest: Code; both]
38. The weapon in hand sets the run speed: 90% with a machine gun or rocket launcher, 100% with every other gun. (ZCharacter.cpp, GetMoveSpeedRatio; zitem.xml) [Verified; S1 (`IJJI`, "-10%"), S2 + Code; both]
39. The same two classes, and the sniper item, refuse the start of a wall run while in hand. The check is made only when a wall run starts. S1 and S2 say a player can start the run with a melee weapon and then swap to one of these. (ZMyCharacter.cpp, UpdateLimit and the wall-run test; zitem.xml) [Verified for the two classes; S1 (`IJJI`), S2, S7 (launchers) + Code; both. The sniper item: Code; both]

### Rockets

40. A rocket leaves the muzzle toward the surface under the crosshair. Characters under the crosshair are ignored when the point is chosen, so with a target close and a wall far behind it the rocket aims for the wall. It has no spread and no drop. (ZMyCharacter.cpp, OnShotRocket; ZWeapon.cpp, rocket functions) [Code; both. No spread: Verified; S12 (`JP`) + Code]
41. All launchers fire rockets of the same speed, 2,700 units per second. R2's comment says it was 2,500 before 21 September 2004. S1 names the level 10 and level 50 launchers as equally fast. (ZWeapon.cpp, ROCKET_VELOCITY) [Verified that all are equal; S1 (`IJJI`) + Code. The number: Code; both. The earlier number: Code; `L15` mod]
42. A rocket bursts when it touches the map or a character, or after 10 s. (ZWeapon.cpp, ROCKET_LIFE) [Verified; S1 (`IJJI`) + Code; both]
43. The blast reaches 350 units, measured to a point 80 units above the target's feet. Damage is full within 50 units and falls in a straight line to 30% at the edge. S2 says the same in words: closer means more damage. (ZWeapon.cpp, rocket constants; ZGame.cpp, OnExplosionGrenade) [Verified that it falls with distance; S2 + Code. The numbers: Code; both]
44. The blast does not test for walls between it and the target, does not test for a block, and has no headshot. 40% of its damage goes to HP. R2 still holds the wall test, switched off. (ZGame.cpp, OnExplosionGrenade) [Code; both. Damage to blockers: Verified; S2, S12 (`JP`), S13 (`KR`) + Code. No headshot, and the 40%: Verified; S12 (`JP`) + Code]
45. The blast hurts and pushes the shooter too. The push is strongest at the centre, up to 1,225 units per second for a rocket, and it is given even when the hit does no damage. S1 and S8 warn that players can kill themselves with one. (ZGame.cpp, OnExplosionGrenade) S12 says of a frag that team mates are thrown by it without being hurt. [Verified that the shooter is hurt; S1 (`IJJI`), S8, S12 (`JP`) + Code. Verified for the push without damage; S12 (`JP`) + Code. The rest: Code; both]

### Thrown items

46. Frag, flash and smoke are thrown alike: about 0.07 s after shoot, at 1,200 units per second along the aim, plus 300 upward, plus the thrower's own velocity. They fall and bounce, keeping more speed off walls than off characters. S1 teaches bouncing a frag off a surface as the normal throw, and the direct throw as the exception. S12 teaches the use of the thrower's own movement: thrown out of a forward dash or gun dash a frag flies further, out of a backward one it drops at your feet, while rising in a jump it goes higher and while falling it dives. (RVisualMesh.cpp, grenade part; ZGame.cpp, OnPeerShotSp; ZWeapon.cpp) [Verified that they bounce, off players too, and that the thrower's movement counts; S1 (`IJJI`) for the first, S12 (`JP`) for both + Code. The rest: Code; both]
47. A frag bursts 2 s after it leaves the hand, wherever it is; touching a character does not set it off. It reaches 400 units, with 100 damage at the centre and 20% of that at the edge, under the same rules as a rocket's blast. S1 also has it burst after a set time and lists 100 damage, as does S13. S12 gives about 2 s and 100 damage at the centre, falling steeply outwards, and says a block does not stop it. It puts the reach at about three or four characters, without saying whether side by side or end to end. S1 says one frag almost never kills a player at full health, unless that player has 100 HP, no AP, and stands on it. (ZWeapon.cpp, GRENADE_LIFE and grenade Explosion) [Verified for the timer, S1 (`IJJI`), its 2 s, S12 (`JP`), the 100 damage, S1, S12, S13 (`KR`), and for block, S12, S13 + Code. The other numbers: Code; both]
48. A flash bursts after 3 s and works up to 2,000 units away if nothing blocks the line to it. A smoke canister gives off seven puffs between 3 and 6 s. S2 agrees that both have a longer fuse than the frag. (ZWeapon.cpp) [Verified for the longer fuse; S2 + Code. The numbers: Code; both] What players saw, from S1: a flash blinds and deafens, but standing on it and looking at it stops the blinding, which S1 lists as a glitch. Smoke hides an area, slows the game down, and makes a player who climbs a wall near it lose control and fall. [Single-source; `IJJI`]
49. Medical and repair kits can be put down only while on the ground. Put down while running, a kit shows no throw animation, so the next swap does not wait. A comment in R2 says players used this to run at a wall and use kits in turn, that they complained when the animation was put back, and that the old behaviour was restored to keep the feel. (ZMyCharacter.cpp, ProcessShot; RVisualMesh.cpp, SetAnimation by name) [Code; both. The comment: Code; `L15` mod] S1 teaches it under the name quickmedding: hold forward against a wall and use two different kits in turn. S3 describes the same. [Verified; S1 (`IJJI`), S3 + Code; both] S1 adds that it works for grenades "to a small degree". [Single-source; `IJJI`]

### Importance to audience

| Rules | Rating | Reasoning |
|---|---|---|
| 7 to 11, the shotgun cone | Essential to the feel | S7 calls the shotgun the weapon of high-level players. iGunZ replaced the random cone because of how often it decided fights (S10), and Steam players still argue about it ([versions.md](../versions.md), weapon behaviour) |
| 31 to 34, slots, the wait after a shot and separate delays | Essential to the feel | S1, S3, S6, S8 and S9 all teach moves that rest on firing two guns in turn |
| 27 to 29, reload at the end of the animation | Essential to the feel | The reload shot works only because an unfinished reload can be thrown away (S1, S3, S6, S9) |
| 1 and 5, instant bullets | Essential to the feel | S1 names it as the reason bullets beat rockets |
| 13 to 19, growing spread | Nice to have | Guides teach short bursts, in a few lines each (S1, S6, S8) |
| 21 and 22, HP and AP share | Nice to have | S1 and S2 use it to rank weapons, not to describe how a fight feels |
| 37 to 39, slower with heavy weapons | Nice to have | S1 says heavy weapons are for swapping in and out quickly |
| 40 to 45, rockets | Nice to have | S1 gives them a section of their own and tells players to hit with the blast; S7 says they are "used mostly for fun or for trolling" |
| 46 to 48, thrown items | Forgettable | S1: frags usually a waste, smoke "utterly useless" |
| 49, kits used in turn while running | Nice to have | S1 and S3 teach it, and a comment in R2 says players protested when it changed |
| 3, 4, 10, 23, 25 | Not rated | No player discussion found |

## Values

From code unless a source is named, the same in both repositories unless a build is named. [Code; both]

### How well the code fits `IJJI`

S1 lists 76 guns with weight, magazine, total ammo, damage and delay. Each was compared with the code by name.

- **Equal in all five, and in level: 73 of 76** in the fork, 72 in the mod. [Verified for these guns; S1 (`IJJI`) + Code]
- **Different** (open question 8):

| Item | S1 | Code | S5, June 2005 |
|---|---|---|---|
| Raptor 50, and its pair | Damage 7, pair 14 | Damage 8, pair 16; both | As the code |
| Walcom Warrior 77 | Magazine 34 | Magazine 24; both | As the code |
| Nico R6 | Total ammo 160 | 160 in the fork, 144 in the mod | 160 |
| Smoke grenades, five kinds | 2 to 6 per pack | 3 to 7 per pack; both | 3 in every row |

- S1's list names one rifle Maxwell LX40; its text and the code say LX44. The numbers are the same.
- S1's rows for frags, flash grenades, medical kits and repair kits have the same weight, count and delay as the code. Its five smoke rows repeat its five flash rows number for number.
- **Age of the list.** S1's revision history adds the guns in December 2005 and finishes them in 2006, when the guide was still about `INT`. The version read, of March 2007, was rewritten for `IJJI` and says the same rules apply to both. No line says the numbers were checked again.
- **S5** was compared for 43 of these guns and one frag. All equal the code, with the fork's number for the Nico R6. So for the three guns above where S1 differs from the code, S1 stands alone.

### Shotguns

Fire delay in ms, damage per pellet. S1 (`IJJI`) and S5 have the same delay, damage, ammo and weight for all seven. [Verified; S1 (`IJJI`), S5 + Code; both]

| Gun | Delay | Damage | Full hit | Magazine and total | Weight |
|---|---|---|---|---|---|
| Breaker 3 | 1,100 | 6 | 72 | 3, 15 | 15 |
| Breaker 5 | 1,000 | 6 | 72 | 5, 25 | 18 |
| Breaker 6 | 1,000 | 7 | 84 | 5, 25 | 20 |
| Breaker 7 | 1,000 | 8 | 96 | 5, 25 | 20 |
| Breaker 8 | 1,000 | 9 | 108 | 5, 25 | 20 |
| Avenger | 1,200 | 10 | 120 | 2, 10 | 15 |
| Avenger MK.II | 1,200 | 11 | 132 | 2, 10 | 16 |

(zitem.xml) S5 is a guide of June 2005 that does not state its version. S1 gives SMG delays in ms, which confirms the unit; S5 gives none. The full hit is damage times 12.

### Class ranges

Lowest and highest value over the guns S1 lists. The spread value comes from the code for the same guns; S1 has none.

| Class | Guns | Delay, ms | Damage | Magazine | Total ammo | Weight | Spread value, code only |
|---|---|---|---|---|---|---|---|
| Pistol | 8 | 160 to 250 | 7 to 13 (code: 8 to 13) | 10 to 15 | 60 to 90 | 7 to 9 | 25 to 40 |
| Pistol pair | 8 | 160 to 250 | 14 to 26 (code: 16 to 26) | 10 to 15 | 60 to 90 | 14 to 18 | 30 to 48 |
| Revolver | 9 | 300 to 400 | 14 to 25 | 6 to 8 | 48 to 64 | 7 to 9 | 50 to 70 |
| Revolver pair | 9 | 300 to 400 | 28 to 50 | 6 to 8 | 48 to 64 | 14 to 18 | 60 to 84 |
| SMG | 9 | 80 to 95 | 5 to 11 | 32 to 60 | 160 to 300 | 12 to 16 | 35 to 70 |
| SMG pair | 9 | 80 to 95 | 10 to 22 | 32 to 60 | 160 to 300 | 24 to 32 | 63 to 126 |
| Shotgun | 7 | 1,000 to 1,200 | 6 to 11 per pellet | 2 to 5 | 10 to 25 | 15 to 20 | not used |
| Rifle | 8 | 80 to 120 | 11 to 19 | 32 to 40 (code: 24 to 40) | 120 to 200 | 15 to 20 | 20 to 50 |
| Machine gun | 3 | 100 | 16 to 18 | 120 | 240 | 28 | 70 |
| Rocket launcher | 6 | 800 to 1,200 | 30 to 55 | 3 to 5 | 12 to 20 | 25 to 30 | not used |
| Frag | 5 | 1,500 | 100 | 2 to 6 | 2 to 6 | 2 to 6 | not used |

(zitem.xml) [Verified; S1 (`IJJI`) + Code; both. The spread value: Code; both]

Both repositories also hold guns that S1 does not list, such as the Iris and Iron Crow sets. Some fall outside these ranges: one shotgun has a delay of 900, one rocket launcher 1,400. When they entered the game was not looked up.

### Spread in degrees

Largest possible angle off the aim line. Calculated from the spread values above and rules 13 and 14. [Code; both]

| Class | First shot | Full spread | Full from shot |
|---|---|---|---|
| Shotgun, each pellet | 5.7 | 5.7 | always |
| Pistol | 0.4 to 0.7 | 1.4 to 2.3 | 4 |
| Pistol pair | 0.5 to 0.8 | 1.7 to 2.8 | 4 |
| Revolver | 1.0 to 1.4 | 2.9 to 4.0 | 3 |
| Revolver pair | 1.2 to 1.7 | 3.4 to 4.8 | 3 |
| SMG | 0.6 to 1.2 | 2.0 to 4.0 | 4 |
| SMG pair | 1.1 to 2.2 | 3.6 to 7.2 | 4 |
| Rifle | 0.3 to 0.7 | 1.1 to 2.9 | 4 |
| Machine gun | 4.0 | 4.0 | 1 |

### Share of damage that goes to HP, and push

| Class | Body | Head | S12 (`JP`): body, head | Push of one full hit, units/s |
|---|---|---|---|---|
| Pistol | 50% | 70% | 50%, 73% | 30 |
| Revolver, `PS-RG` fork | 70% | 90% | 72%, 91% | 30 |
| Revolver, `L15` mod | 60%, or 70% with the room's lead setting on | 80%, or 90% | the same row of S12 | 30 |
| SMG | 30% | 50% | 33%, 50% | 20 |
| Shotgun | 20% | 20% | 25%, 40% | 800 for all 12 pellets, 67 each |
| Rifle | 40% | 80% | 42%, 85% | 50 |
| Machine gun | 40% | 80% | 33%, 50% | 150 |
| Rocket, frag | 40% | 40% | 40% for both, no head hit | up to 1,225 and 2,800, by distance |

(ZItem.cpp, GetPiercingRatio; zeffect.xml; ZGame.cpp, OnExplosionGrenade. S12 dates from 2007; the parts read do not say how it found its shares)

### Rockets and thrown items

| Value | What it is | Where |
|---|---|---|
| 2,700 units/s | Rocket speed | ZWeapon.cpp, ROCKET_VELOCITY |
| 10 s | Rocket bursts by itself. Also S1 (`IJJI`) | ZWeapon.cpp, ROCKET_LIFE |
| 350 units, 30% | Rocket blast reach, and damage left at the edge | ZWeapon.cpp, ROCKET_SPLASH_RANGE and ROCKET_MINIMUM_DAMAGE |
| 50 units | Full damage inside this distance, all blasts | ZGame.cpp, OnExplosionGrenade |
| 2 s, 400 units, 20% | Frag fuse, blast reach, damage left at the edge. The fuse also S12 (`JP`), about 2 s | ZWeapon.cpp, GRENADE_LIFE and grenade Explosion |
| 3 s, 2,000 units | Flash fuse and reach | ZWeapon.cpp, FLASHBANG_LIFE and FLASHBANG_DISTANCE |
| 1,000 units/s² | Pull on thrown items | ZWeapon.cpp, grenade Update |

### Reload

| Value | What it is | Where |
|---|---|---|
| 1.33 s, `L15` mod | Reload of a single pistol, revolver or SMG | GunZ/Model/man.mrs and woman.mrs, reload animations |
| 2.00 s, `L15` mod | Reload of every pair, shotgun, rifle, machine gun and rocket launcher | The same |
| 2.03 to 2.04 s, version unclear | Reload measured from video, gun not named | S11 |
| about 0.3 s, version unclear | Swap to a gun until it can fire, measured from video | S11 |

### Kept elsewhere

| Value | Where |
|---|---|
| Length of the draw and after-shot animations, `L15` mod | The table "Animation lengths" in [animation-cancel.md](animation-cancel.md) |
| Reload, draw and after-shot lengths for `IJJI` and for the `PS-RG` fork | Unquantified. No `IJJI` source gives them, and the fork's repository holds no animation files |
| Planned delay after a swap in `KR-MS`, 500 ms | [versions.md](../versions.md), Values |

## Version differences

- **`IJJI` against the code:**
  - Confirmed by S1: weight, ammo, damage and delay for 73 of 76 guns; 12 pellets; the carry limit of 100; one rocket speed and the 10 s rocket life; no doubled gun; 90% speed and no wall run with heavy weapons; the opening crosshair; the shorter wait before a swap when a revolver is fired on the move; no wait after a rocket. The small differences are under Values.
  - Not established for `IJJI`: the numbers for spread, HP share, push, blast and animation lengths. No `IJJI` source gives them. For HP share, S12 does for `JP`; see Values.
  - One more hint that weapon data was shared: R2's client names NHN USA, the ijji operator, among its services, and its per-service item files hold no guns, so in that code every service used one gun list. (R2: Gunz/XML/USA, KOR and BRZ, zitem_locale.xml) [Code; `L15` mod]
- **An ijji-only check in R2:** when built for NHN USA, the client drops a shot whose claimed starting point is too far from the shooter's known position. It limits cheating, not normal play, and belongs in [hit-registration.md](hit-registration.md). (R2: ZGame.cpp, OnPeerShot and CanISeeAttacker) [Code; `L15` mod]
- **`PS-RG` fork against `L15` mod:**
  - Revolver HP share: 70% and 90% in the fork; 60% and 80% in the mod unless the room's lead setting is on, then as in the fork. The setting is one of the mod's later additions, and who chose the lower share is not stated. (ZItem.cpp, GetPiercingRatio) [Code; per build as stated] S12 (`JP`, 2007) has 72% and 91%, which fits the fork. [Single-source; `JP`]
  - HP and AP are whole numbers in the fork and keep fractions in the mod. (ZModule_HPAP.cpp) [Code; per build as stated]
  - Blast at close range: the mod also gives full damage within 50 units of the line of the body; the fork's version has no such clause. (ZGame.cpp, OnExplosionGrenade) [Code; per build as stated]
  - One rifle, the Nico R6 (item 7005), has 160 total ammo in the fork, as in S1, and 144 in the mod. The other 97 shared guns are equal in class, delay, damage, magazine, ammo, weight, spread value and speed. (zitem.xml) [Code; per build as stated]
  - The fork has an option that lets next-weapon swaps pass during the draw animation, and a build option for bouncing rockets. The mod has room settings for endless ammo and for a reload that fills at once. (ZGameInterface.cpp; ZWeapon.cpp; ZGame.cpp, OnPeerReload) [Code; per build as stated]
  - Shotgun pattern: every client draws the same one in the fork, and can draw a different one in the mod (rule 10). The angle and the count are equal. (ZGame.cpp, OnPeerShot) [Code; per build as stated]
- **`JP`, 2007:** S12 agrees with the code on 12 pellets, on a rocket without spread, on a blast that ignores a block, on a frag's 2 s and 100 damage, on the small spread after a swap and on most HP shares. It differs on the machine gun's shares, on a shotgun's head hit and on the shotgun's pattern in a slash shot (rules 18 and 22, and Values). [Single-source; `JP`]
- **Change history:** R1's README names no change to weapons. Both copies read hold only their latest commit, so older changes were not checked.
- **`PS-IGZ`:** replaced the random spread on 17 April 2025: "This spread is completely static. There is no guaranteed bullet at the center." The post does not name shotguns. [Single-source; S10] R1 credits two iGunZ developers but dates from May 2022, before that change.
- **`STEAM`:** guns were renamed and rebalanced, and weights and total ammo changed on 9 November 2026: see [versions.md](../versions.md), weapon behaviour and Values. That patch's notes also add impact sounds for shotguns and name no change to spread or damage. [Single-source, developer; Steam news page] Whether spread, HP share or blast differ from the older builds: Unknown. S9 mentions an option in the controls that reloads by itself after firing. [Single-source; `STEAM`]

## Techniques that depend on it

Planned docs, not written yet:

- `techniques/slash-shot.md`: rules 3 to 6, 7 to 11, 18, 32, 33.
- `techniques/reload-shot.md`: rules 26 to 28, 32 to 35.

Named in S1 and S3, with no doc planned yet: swap shot, also called streaming (rules 17 and 32 to 35), and quickmedding (rule 49).

## Open questions

Checks that need a running game are parked since 2026-12-30: Mustafa does not run `STEAM` for now, so they wait for clips, screenshots or posts by other players.

1. Did `IJJI` have the same reload, draw and after-shot lengths as the `L15` mod? Check: ijji footage with a known frame rate, counting frames from the reload press to the new ammo count, compared with rule 30 and the table "Animation lengths" in [animation-cancel.md](animation-cancel.md). S11's times fit the mod's but name no version.
2. Did `IJJI` use the 5.7 degree cone and the growth steps? No source of the period gives an angle. Check: footage of a shotgun fired at a flat wall from a known distance; the outermost mark should lie about one tenth of the distance from the aim point.
3. Does the view move when a shotgun fires (rule 20)? Only the `INT` site hints at it. Check: fire a shotgun at a wall without touching the aim, and say whether the crosshair is still on the same point.
4. Does a pair fire one bullet or two (rule 24)? Check: fire a pair once at a wall and count the marks, then hit a target and compare the damage with the listed number.
5. Does `STEAM` keep the spread, the HP share and the blast values? The patch notes up to 21 December 2026 name no change to spread, HP share or blast; those of 26 October changed shotgun hit detection without saying how ([versions.md](../versions.md), row N15). Check: the wall test of question 2 on `STEAM`.
6. How large is one unit? Two comments in R2 disagree: one calls 2,000 units 20 metres, another calls 1,500 units 10 metres.
7. Who set the lower revolver share in the `L15` mod, and which value did the untouched 1.5 source have? S12 (`JP`, 2007) has 72% to the body, close to the fork's 70%. Check: an unmodified copy of ZItem.cpp, function GetPiercingRatio.
8. Were three numbers different on `IJJI`, or are they slips in S1: Raptor 50 damage 7 instead of 8, Warrior 77 magazine 34 instead of 24, smoke grenades 2 to 6 per pack instead of 3 to 7? For the guns, S5 and the code agree against S1. Check: a screenshot of the `IJJI` shop or equipment screen.
9. Which shares did a machine gun and a shotgun's head hit send to HP? The code says 40% and 80% for the machine gun and 20% for the shotgun, S12 says 33% and 50%, and 40%. Check: shoot a player who stands still and note HP and AP after each hit.
10. Does a slash shot widen a shotgun's pattern (rule 18)? S6, S11 and S12 say so in their own ways, the code does not. Check: fire at a flat wall from one spot, once standing still and once in a slash shot, and compare the outermost marks.

## Sources

### Code

R1: https://github.com/fxpgunz/gunz-1.0 at commit 4428be6 (14 May 2022). Build: `PS-RG` fork. Paths are under src/.

R2: https://github.com/rafadsm/Gunz1.5 at commit 6a30fdd (16 July 2021). Build: `L15` mod. Paths are under Stable/ unless the table says otherwise. The .mrs archives were read with the format described in the repository's own MZip.cpp; nothing from them is copied here but the lengths.

Both read 2026-12-26.

| File | R1: how much was seen | R2: how much was seen |
|---|---|---|
| CSCommon/Include/HitRegistration.h and Source/HitRegistration.cpp | All | Files do not exist in R2; the same work is done in ZGame.cpp and ZMyCharacter.cpp |
| Gunz/ZMyCharacter.cpp | OnShotRange, the spread functions, OnShotItem, OnShotCustom, OnShotRocket, CheckWall, ProcessShot, OnChangeWeapon, UpdateLimit, OnDamaged, OnKnockback, the start of the wall run, parts of OnUpdate | The same functions, and OnRecoil |
| Gunz/ZGame.cpp | CalcActualDamage, CalcDamageRatio, OnPeerShotSp, CheckWall, the explosion functions, DoOneShot, OnPeerShot, OnPeerShot_Range, OnPeerShot_Shotgun, the reload functions | The same subjects; OnPeerShotSp up to the item-kit case; CanISeeAttacker |
| Gunz/ZWeapon.cpp | Lines 1 to 960 | Constants, rocket Create and Update, grenade in full, flash Explosion and the start of its Update, start of smoke |
| Gunz/ZItem.cpp | All | All |
| Gunz/ZModule_HPAP.cpp | All | First 200 lines |
| Gunz/ZObject.cpp | All | Not opened |
| Gunz/ZCharacter.cpp | ChangeWeapon, OnChangeWeapon in part, CheckValidShotTime, GetMoveSpeedRatio, UpdateVelocity in part, UpdateSpWeapon, HitTest, HandleDamage, InitBullet | ChangeWeapon and OnDamaged in part, CheckValidShotTime, GetMoveSpeedRatio, UpdateSpeed in part, UpdateSpWeapon, HitTest, InitItemBullet |
| Gunz/ZCharacterObject.cpp | OnKnockback only | OnKnockback only |
| Gunz/ZGameInterface.cpp | ChangeWeapon, OnGameUpdate, Reload only | ChangeWeapon, Reload only |
| Gunz/ZCrossHair.cpp | Draw only | Draw only |
| Gunz/ZCombatInterface.cpp | SetPickTarget and its caller only | The same |
| RealSpace2/Source/RVisualMesh.cpp | Grenade throw part, SetAnimation and AniFrameInfo::Frame only | Grenade throw part and SetAnimation only |
| MatchServer/MMatchServer.cpp (R2: CSCommon/Source/MMatchServer.cpp) | End of ValidateEquipItem | ValidateEquipItem |
| Gunz/ZMyItemList.cpp | Weight total only | Weight total only |
| Gunz/XML/zitem.xml | All entries, by script | All entries, by script; also the server's copy |
| GunZ/Model/man.mrs and woman.mrs (outside Stable/) | Not in R1 | The animation lists, and the length of the reload, draw and after-shot animations of the guns |
| GunZ/model.mrs (outside Stable/) | Not in R1 | weapon.xml only, for the animation type of each gun |
| Gunz/XML/zeffect.xml | Push values | Push values |
| Gunz/XML/USA, KOR, BRZ: zitem_locale.xml | Not in R1 | Item types counted in all three; USA read in part |

### Pages opened

| ID | Source | Type | Version | Used for |
|---|---|---|---|---|
| S1 | Kistrael, "Gunz the Duel: ijji Edition Guide" v0.9, 18 Mar 2007, mirror. http://dogecandy.com/walkthroughs/gunz-the-duel-2/ | guide | `IJJI`; parts written earlier for `INT` | List of 76 guns, thrown items and kits; 12 pellets, critical rate, recoil, rocket rules, carry limit, class advice, swap shot, quickmedding. Text supplied by Mustafa on 2026-12-26. Read: equipment, weapon tips, swap shot, reload shot, kits, glitches, FAQ. The rest was searched for weapon words |
| S2 | StrategyWiki, GunZ The Duel, Equipment. https://strategywiki.org/wiki/GunZ_The_Duel/Equipment | wiki | unclear | Pellets and random spread, single and paired guns, speed and wall limits, blast, class ranking |
| S3 | StrategyWiki, GunZ The Duel, Korean-Style and Advanced Techniques. https://strategywiki.org/wiki/GunZ_The_Duel/Korean-Style_and_Advanced_Techniques | wiki | unclear | Swap shot with two slow guns, revolver "recoil", kits used in turn |
| S4 | MAIET, International Edition game guide, archived copy. https://gunz.gg/gunz/weapon.php and https://gunz.gg/gunz/play.php | developer | `INT` | Class ratings, definitions of critical rate and controllability, slots and controls |
| S5 | Thomas Zhou, GunZ FAQ v0.81, 8 June 2005. https://www.dlh.net/en/cheats/32450/gunz---the-duel.html | guide | not stated; written in the `INT` period | Weight, ammo, damage and delay per gun |
| S6 | Gunz Tips and Tricks, "GunZ K-Style Moves", 19 Feb 2009. http://gunztipsandtricks.blogspot.com/2009/02/gunz-k-style-moves.html | guide | unclear; posted while `IJJI` was live | Short bursts, accuracy in a slash shot, which weapons a reload shot is for |
| S7 | Spaceherring MMO, "GunZ: The Duel, epic combos in a pill", 19 Oct 2012. https://spaceherringmmo.wordpress.com/2012/10/19/gunz-the-duel-epic-combos-in-a-pill/ | guide | unclear | Shotguns at high level, launchers and walls, what launchers were used for |
| S8 | Monk, general guide for beginners, 26 Oct 2019, forum of a North American server. https://gunzduel.forumotion.com/t1927-gunz-the-general-gunz-guide-for-beginners | guide | unclear | Random cone of 12, two shotguns, bursts, own blast |
| S9 | GunZ Brasil, Reload Shot guide, 22 Aug 2026. https://gunz.com.br/en/guides/reload-shot/ | guide | `STEAM` | Separate delay per weapon, rocket launcher in a reload shot, reload option |
| S10 | igunz.net news, "Static spread", 17 Apr 2025. https://igunz.net/ | server page | `PS-IGZ` | Original spread random, new spread fixed |
| S11 | Collectors, a Japanese GunZ fan site, page of motion measurements, last edited 14 Feb 2013. https://w.atwiki.jp/collectors/sp/pages/98.html | wiki | unclear; service not stated | Reload time, time from swap to shot, tilted muzzle after an air slash. Method: video at 100 frames per second |
| S12 | GunZ The Duel wiki on atwiki, in Japanese, one page per gun class, last edited 5 Sep 2007. https://w.atwiki.jp/gunzwiki/pages/38.html (pistol), and pages 39 (revolver), 40 (rifle), 41 (SMG), 42 (machine gun), 43 (shotgun), 44 (rocket launcher), 50 (grenade), 37 (guns in general) and 21 (techniques) of the same wiki. Read on 2026-12-30 | wiki | `JP`; the wiki's top page names the Netmarble service | HP and AP share per class, body and head; first shot, bursts and swaps; pellets in a slash shot; rocket and frag |
| S13 | NamuWiki, "건즈 더 듀얼" (GunZ: The Duel), in Korean, page last edited 8 Dec 2026. https://namu.wiki/w/%EA%B1%B4%EC%A6%88%20%EB%8D%94%20%EB%93%80%EC%96%BC . Full text supplied by Mustafa on 2026-12-30 | wiki | `KR`. Names no sources for its claims on play | Rockets against a block, no recoil on automatic guns, accuracy of rifles, shotguns at long range, grenade damage |
| - | Steam news page, patch of 9 Nov 2026. https://steamcommunity.com/app/3139440/allnews/ | developer | `STEAM` | Weight, ammo and sound changes |

S2's text on weapons is largely the same as a post of 8 November 2006 on https://avengerclan.blogspot.com/. The two count as one source. S1 thanks the writer of an "Advanced Techniques Guide" and links to StrategyWiki, so S1 and S3 may share material on techniques. No line here is Verified by those two alone.

All pages but S1 and S13 were read through a tool that returns a summary, not the full text. Quotes from them are short and should be checked against the page before they are reused. Quotes from S1 were checked against its text.

### Not opened

- GameFAQs: an item list for GunZ. Refused by the site.
- Neoseeker, wikifoundry and several weapon pages of the GunZ Fandom wiki. Refused.
- Footage: video pages could not be opened. Clips that look useful by title are listed in `references/footage.md`.

### Searched and not found

Reload time and swap time in numbers for `IJJI`, spread angles, damage loss over distance, blast radius, a sniper class in any guide.
