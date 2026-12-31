# Hit registration
Game: GunZ: The Duel
Reference version: IJJI
Confidence: Medium
Status: draft

Researched 2026-12-26, updated 2026-12-30. This doc says which player's computer decides that a hit counts, what it compares when it decides, and what players see when two computers disagree.

Confidence is Medium: for guns, "the target's client decides" is Verified for `IJJI`, and most other rules are Code from two later builds. No `IJJI` build was read.

- Evidence tags follow `_conventions.md`. Version labels follow [versions.md](../versions.md).
- Code was read in two repositories. A code claim holds for that build, not for `IJJI`:
  - **R1, `PS-RG` fork:** fxpgunz/gunz-1.0, a fork of Open GunZ, itself a fork of Refined Gunz (`L10` base). It has rooms it calls "vanilla" that keep older behaviour.
  - **R2, `L15` mod:** rafadsm/Gunz1.5, the "1.5" source with one maintainer's later additions.
- Both descend from MAIET's code, so agreement between them is one source, not two.
- "Client" is a player's own running copy of the game. "Lead" and "anti-lead" are defined in [versions.md](../versions.md): the target's client decides, or the shooter's client decides.
- Distances are in the game's own units. Code is cited as (file, function). Developer notes in Korean are given in my own translation.

## Production Brief

1. No server judges hits. During a round the players' clients send shots, slashes and positions straight to each other, and each client works out the hits for itself. [Verified for peer to peer, `IJJI`: [versions.md](../versions.md) N1. Each client tests for itself: Code; `PS-RG` fork + `L15` mod]
2. The target decides. A hit takes HP only when the target's own client finds it. The same hit found on any other client changes no HP. [Verified for guns, `IJJI`: versions.md N2, S1. For slashes, charged slashes and explosions: Code; `PS-RG` fork in lead mode + `L15` mod with lead on]
3. The attacker's hit marker and hit sound come from the attacker's own test, not from the target. So a marker can appear when no damage was done. [Marker without damage: Verified; S1 (`IJJI`), S4, S14. That both come from the attacker's own test: Code; `PS-RG` fork + `L15` mod]
4. A gun shot is a straight line from the sent origin to the sent aim point, tested when it arrives, against where the target stands on its own screen. So the shooter aims ahead of a moving target, further as ping rises. [Aiming ahead: Verified, `IJJI`: S1, S2. The test: Code; `PS-RG` fork + `L15` mod]
5. Each client sends its position 10 times per second. Between updates the others keep moving that character at its last known velocity, and correct its position only when it is more than 20 units off. [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms. Other `PS-RG` fork rooms send every 33 ms]
6. A slash is tested late, on every client including the attacker's: 0.10, 0.15, 0.20 or 0.25 s after it arrives, for combo steps 1 to 4. The test uses where both characters stand on that client at that later moment. [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms]
7. A blocked slash is judged twice. The target's client decides that no damage is taken. The attacker's client decides whether the attacker is stunned, 0.2 s after sending the slash, by whether a target close in front appears to be blocking on the attacker's screen. [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms]
8. A shotgun shot is 12 separate lines, each tested and counted alone, so part of a load can hit. [Code; `PS-RG` fork + `L15` mod]
9. A rocket or grenade is flown separately by every client. It explodes where that client has it and is tested against where characters stand there. The target's client decides the damage. [Code; `PS-RG` fork + `L15` mod]
10. A player's own client declares that player dead and names the last attacker. The server accepts it and tells the room. A shot already on its way still counts after its shooter has died. [Code; `PS-RG` fork + `L15` mod]

Not established: whether `IJJI` used these exact numbers; any `IJJI`-era source on who decides a slash or a block; how often two players killed each other on `IJJI`; whether the `IJJI` client ran the distance check in rule 25; how frame rate affects hits; what the values between 0 and 100 did while `STEAM` anti-lead was a slider, and what its two hit-detection changes of autumn 2026 altered in play.

## What this system covers

Covered: how attacks and positions travel between players, which client decides each kind of hit, which positions and which moment it uses, what the other clients show, what happens when a connection fails, and how a death is reported.

Not covered: movement speeds and wall rules ([movement.md](movement.md)), melee hit shapes and damage ([melee.md](melee.md)), what a block stops ([blocking.md](blocking.md)), weapon stats and spread ([ranged.md](ranged.md)), which state each action interrupts, including when a slash sends its hit ([animation-cancel.md](animation-cancel.md)).

Who decides what, with lead:

| Event | Decided on | Tag |
|---|---|---|
| Bullet or pellet damage | target's client | Verified for `IJJI`; rule 7 |
| Bullet blocked | target's client | Code; both builds |
| Slash damage | target's client | Code; both builds. S6 describes the same |
| Slash blocked, no damage | target's client | Code; both builds |
| Attacker stunned by a block | attacker's client | Code; both builds |
| Charged slash and launch damage | target's client | Code; both builds |
| Rocket or grenade damage and push | target's client | Code; both builds |
| Push from a bullet or slash | target's client | Code; both builds |
| Hit marker and hit sound | attacker's client | Code; both builds |
| Death | the dying player's client, passed on by the server | Code; both builds |

## Rules

### How attacks and positions travel

1. Shots, slashes, skills, position updates, HP updates and death notices are sent straight from client to client over UDP. The server handles the room, the round and the score. [Code; `PS-RG` fork + `L15` mod. MSharedCommandTable.cpp; MMatchClient.cpp, SendCommand. S9 describes the original client the same way]
2. If the direct link to a player fails its test, the same messages go through a relay. In R2 the relay is a separate agent program. In R1 it is the match server. The relay passes messages on and judges nothing. [Code; per build as stated. MMatchClient.cpp, SendCommand; R1: MMatchServer.cpp, OnTunnelledP2PCommand]
3. Over the direct link a lost message is not sent again. The network layer has a resend feature, but these messages do not use it, and a developer note says GunZ does not use it. A shot or position update lost on the way is gone for that receiver. [Code; `PS-RG` fork + `L15` mod for the behaviour, `L15` mod for the note. MSafeUDP.cpp, PushSend and FlushSend]
4. A position update holds a time stamp, position, velocity, facing, the animation state of both body halves and the weapon in hand. It goes out every 100 ms and stops 5 s after the player's own death. [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms. ZGame.cpp, PostBasicInfo; PEERMOVE_TICK = 100]
5. On the receiving client the character keeps moving at the received velocity between updates. A new update moves it at once only if it is more than 20 units from the reported position. [Code; `PS-RG` fork + `L15` mod. SetNetPosition in ZCharacter.cpp (R1) and ZNetCharacter.cpp (R2)]
6. Each client keeps, per player, the difference between that player's clock and its own, measured when updates arrive. The travel time is therefore part of it. Shot times are converted with it, so a shot is tested for about the moment it arrives, not the moment it was fired. [Code; `PS-RG` fork + `L15` mod. ZGame.cpp, OnPeerBasicInfo and OnPeerShot; R1: ZCharacter.cpp, UpdateTimeOffset]

### Bullets

7. Damage needs the target's client to find the hit. In code, a switch that lets damage through is on only for the player's own character and for computer-controlled enemies. A developer note in R2 states the policy: each player's client judges its own character's death. Two posters in a 2014 thread add that no official server had anti-lead, and that anti-lead meant moving hit registration from the receiver's client to the attacker's. [Verified for guns, `IJJI`: versions.md N2, S1, S22. The mechanism: Code; `PS-RG` fork in lead mode + `L15` mod with lead on. ZModule_HPAP.cpp, OnDamage; R2: ZGame.cpp, OnPeerDuelTournamentHPAPInfo]
8. Before testing a shot, every client checks that the shooter is in the game, that the weapon was not fired sooner than its delay allows, and that the shooter has ammo left by that client's own count. A shot that fails is ignored on that client. [Code; `PS-RG` fork + `L15` mod. ZGame.cpp, OnPeerShot]
9. The shot is a line tested against every living character except the shooter. The nearest character or wall is what it hits. [Code; `PS-RG` fork + `L15` mod. PickHistory]
10. The body is three zones: head within 15 units of the head point, upper body within 30 units and legs within 30 units of a line through that half of the body. Head and foot points are raised by 5 units. [Code; `PS-RG` fork + `L15` mod. R1: HitRegistration.cpp, PlayerHitTest; R2: ZCharacter.cpp, HitTest]
11. The builds differ in which position the bullet test uses. R1 looks up the recorded position for the shot's time. R2 uses the position at the moment of the test and ignores the shot's time. [Code; per build as stated. R1: ZCharacter.cpp, GetHistory; R2: ZCharacter.cpp, HitTest and ZObject.cpp, GetHistory]
12. A shotgun shot is 12 lines around the aim direction. Each line is tested, blocked and counted separately. [Code; `PS-RG` fork + `L15` mod. ZGame.cpp, OnPeerShot_Shotgun; SHOTGUN_BULLET_COUNT = 12]
13. The builds differ in whether both players get the same pellet pattern. The pattern is drawn from the shot's time. R1 takes the time as sent, so every client draws the same pattern. R2 takes it after converting it to the local clock, so the shooter's and the target's patterns can differ. A note in R2 says the same pattern everywhere is the aim. [Code; per build as stated. ZGame.cpp, OnPeerShot and OnPeerShot_Shotgun]

### Slashes and blocks

14. Every client holds an arriving slash back by 0.10, 0.15, 0.20 or 0.25 s for combo steps 1 to 4 before testing it. This includes the attacker's own client. Dagger stabs, launches, lunges and charged slashes are held back 0.15 s. [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms. ZGame.cpp, FilterDelayedCommand] S19 says of the kodachi that its fourth slash takes long until it hits, so that the opponent is often in time to block. [Single-source; `JP`]
15. The slash message carries a time and a position, but the test uses neither. It uses where the attacker stands and faces on the testing client when the hold-back ends. [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms. ZGame.cpp, OnPeerShot_Melee]
16. Slash damage follows rule 7, so the target's client decides. A 2023 sword guide for duels on Freestyle GunZ describes the effect: by the time the opponent's client registers your slash, it lands on their block. [Code; `PS-RG` fork + `L15` mod. The effect: Single-source, `PS-FGZ`; S6]
17. A wall between attacker and target stops the slash. R2 cuts the coordinates to whole units first. Its note says each client judges for itself and can get a slightly different result. [The wall test: Code; `PS-RG` fork + `L15` mod. The rounding and note: Code; `L15` mod only. R1: ZGame.cpp, CheckWall; R2: ZGame.cpp, IsWallBlocked]
18. A slash is blocked, on the testing client, when the target is in its block state there and faces the attacker. The builds differ in what follows. In R2 the first blocked target ends the test, so targets after it take nothing. R1 goes on to the next target. [Code; per build as stated. ZGame.cpp, OnPeerShot_Melee]
19. The attacker's stun is a separate decision on the attacker's client. 0.2 s after sending the slash it looks for a living opponent within 200 units (height counted at half), in front, facing the attacker, with no wall between, who appears to be blocking. If there is one, the attacker is stunned. No message from the target is involved. [Code; `L15` mod, and `PS-RG` fork in "vanilla" rooms. ZMyCharacter.cpp, OnShotMelee and OnDelayedWork]
20. Rules 18 and 19 can disagree. The target can take no damage while the attacker is not stunned, and the reverse. On `STEAM`, players report blocks that do not stun at low ping; what causes that is not established. See Version differences. [That the two tests are separate: Code; `PS-RG` fork + `L15` mod]
21. A charged slash is tested by each client for its own character only, using both characters' recorded positions for the moment it was struck. A launch is tested by every client with the positions it shows at that moment, and rule 7 decides whether it does damage. [Code; `PS-RG` fork + `L15` mod. ZGameAction.cpp, OnPeerSkill_LastShot and OnPeerSkill_Uppercut]

### Rockets and grenades

22. The message sent is the launch: start point and direction. Each client then flies its own copy. A rocket explodes where that copy meets a wall or a character, or after 10 s. A grenade bounces off both and explodes after 2 s. [Code; `PS-RG` fork + `L15` mod. ZWeapon.cpp, ZWeaponRocket::Update and ZWeaponGrenade::Update]
23. The explosion is tested against where characters stand on that client at that moment. No wall check is active, so an explosion reaches through walls. A wall check exists in R2 and is switched off. Damage follows rule 7. Every client pushes the characters it sees, and the push that lasts is the one on the target's own client. [Code; `PS-RG` fork + `L15` mod. ZGame.cpp, OnExplosionGrenade]

### What the attacker sees

24. When the attacker's own test finds a hit on a living opponent, that client shows the hit marker and plays the hit sound. No answer from the target is waited for. On every client, blood and slash effects on other characters come from that client's own test in the same way. The charged slash is the exception: its code never calls the hit marker or hit sound. The 2007 Japanese wiki describes the result for guns: a shot that misses for the target still looks like a hit to the shooter. [The result: Single-source for `JP`, S19; for other builds see line 3 of the Production Brief. The mechanism: Code; `PS-RG` fork + `L15` mod. ZGame.cpp, CheckCombo and UpdateCombo; ZGameAction.cpp, OnPeerSkill_LastShot]
25. R2 holds a check that is built in only for the version made for NHN USA, the ijji operator. A shot or slash is ignored when its sent origin is more than about 894 units from where the receiving client has the attacker. The developer note, dated 17 April 2007, allows for about 1 s of delay and compares the limit to two sword dashes. This is the closest code evidence to `IJJI`. Whether the live client ran it is not established. [Code; `L15` mod, NHN USA switch. ZGame.cpp, CanISeeAttacker]

### Deaths and HP

26. Each client sends its own HP and AP to the others once per second. In R2's Duel Tournament mode it is 10 times per second. [Code; `PS-RG` fork + `L15` mod; the exception `L15` mod only. ZGame.cpp, PostHPAPInfo; PEER_HP_TICK = 1000]
27. When a player's own client finds HP at 0, it tells the other clients and the server, and names the last attacker. The server takes the sender as the victim, scores the kill and announces it. It does not check how the damage happened. [Code; `PS-RG` fork + `L15` mod. ZGame.cpp, the CheckMyCharDead functions; R1: MMatchServer_OnCommand.cpp; R2: MBMatchServer_Stage.cpp, OnGameKill]
28. The clients do not check that the shooter is still alive when a shot arrives. A shot fired before its shooter died can still kill, so two players can kill each other. [Code; `PS-RG` fork + `L15` mod. ZGame.cpp, OnPeerShot. How often this happened on `IJJI`: Unknown; searched for trade kills in English]

### Ping and lost connections

29. The ping on the scoreboard is half the round trip between two players. It is measured every 3 s, and only while the scoreboard is open. [Code; `PS-RG` fork + `L15` mod. ZGame.cpp, OnPeerPong and PostPeerPingInfo]
30. A player who sends nothing for more than 1 s gets a lost-connection icon and stands still on the other screens. [Code; `PS-RG` fork + `L15` mod. ZCharacter.cpp, CheckLostConn] S23 describes a shorter stall: on a slow computer, taking a screenshot during a dash or a jump makes the player seem to teleport on the opponent's screen. [Single-source; `KR`]
31. While that icon shows, neither player can hurt the other. [Verified that they cannot fight: S1 (`IJJI`), S5 (version unclear)]
32. A ping of 999 means the two clients cannot reach each other, so neither can hit the other. The Japanese wiki says the same of a ping of 0. [Verified for 999: S2 (`IJJI`), S5, S19 (`JP`). For 0: Single-source, S19]
33. Conflict on whether lag helps the lagging player. (a) It gives no advantage, because the lagging player's own hits fail too (S4). (b) Lagging players teleport, still hurt others and only go down once the lag stops (S7). Not reconciled. [Single-source each; versions unclear]

### How players dealt with it

34. Against a moving target, aim where it will be. S1 says to do this from 100 ping up. S8 says it is already critical at 20 to 40 ping. [Lead: Verified; S1, S2, S3, S8, S19. The threshold: Single-source each; S1 `IJJI`, S8 `PS`]
35. Conflict on how far ahead. S2 says the delay equals the ping. S3 says about twice the ping. S19 says about 0.2 s at around 100 ping, which agrees with S3. S8 gives body widths instead; see Values. By rule 29, twice the shown ping is one full round trip. [Single-source each; S2 `IJJI`, S3 version unclear, S19 `JP`, S8 `PS`]
36. Rockets make lagging targets easier to hit. The Japanese wiki advises luring a high-ping opponent into a narrow passage and firing a shotgun or rockets, so that being slightly off does not matter. [Verified for rockets: S2 (`IJJI`), S19 (`JP`). The passage and the shotgun: Single-source, S19]
37. Rifles and machine guns need the aim held ahead of the target throughout. Swords work well against players at about 120 ping. A block has to be led as well, so that the opponent does not slip out of it. [Single-source; S8, `PS`]
38. Hitting a dashing opponent back gets harder as their ping rises. [Single-source; S6, `PS-FGZ`]

### What a spectator sees

39. A spectator's screen is a third view of the fight. The spectator's client holds what it receives back for 0.2 s and then tests every attack itself. For slashes this replaces the hold-back of rule 14. The hit marker and hit sound for the watched player come from that test, while the HP it shows is what each player's own client reports (rule 26). The two can disagree. [Code; `PS-RG` fork + `L15` mod. ZGame.cpp, OnCommand, OnObserverRun and CheckCombo; ZObserver.h, ZOBSERVER_DEFAULT_DELAY_TIME = 0.2]

### Importance to audience

| Rule | Rating | Why |
|---|---|---|
| 7 and 34, the target decides and the shooter leads | Essential to the feel | Veterans argue about this more than any other build difference (versions.md). One 2012 player says it is "in a way adding to your skill cap" (S12); others say they led "purely out of necessity" (S11) |
| 24, hit marker without damage | Essential to the feel | It is how players explain lead to each other, from 2007 (S1) to 2026 (S14). One wants it gone: "'Hit' should equal 'Hit'" (S11) |
| 19, block stun decided on the attacker's screen | Essential to the feel | When it fails on `STEAM`, players call block "entirely useless" (S16) and open threads about it (S15) |
| 14 to 16, slashes judged late and by the target | Nice to have | The gladiator guide builds its timing on it (S6). No wider discussion was found |
| 28, shots that count after death | Nice to have | `STEAM` players notice and dislike it (S13). No `IJJI`-era comment was found |
| 5 and 30, characters corrected in jumps, lost-connection icon | Nice to have | Teleporting laggers are a reviewer's main complaint (S7), and S1 teaches the icon |
| 25, distance check | Forgettable | No player was found talking about it |

## Values

| Value | Number | Build | Source |
|---|---|---|---|
| Position updates | every 100 ms | `L15` mod; `PS-RG` fork in "vanilla" rooms | ZGame.h, PEERMOVE_TICK |
| Position updates, other rooms | every 33 ms | `PS-RG` fork | Config.h, BASICINFO_INTERVAL |
| Position error before a correction | 20 units | both | SetNetPosition |
| Clock difference that resets at once | 3 s | both | R2: TIME_ERROR_BETWEEN_RECIEVEDTIME_MYTIME |
| HP and AP updates | every 1,000 ms | both | PEER_HP_TICK |
| Ping measurement | every 3,000 ms, scoreboard open | both | PEER_PING_TICK |
| Lost-connection icon | after 1 s without data | both | CheckLostConn |
| Head zone | radius 15 units | both | PlayerHitTest; HitTest |
| Upper body and leg zones | radius 30 units | both | PlayerHitTest; HitTest |
| Shotgun lines per shot | 12 | both | SHOTGUN_BULLET_COUNT |
| Slash hold-back, combo steps 1 to 4 | 0.10, 0.15, 0.20, 0.25 s | `L15` mod; `PS-RG` fork in "vanilla" rooms | FilterDelayedCommand |
| Stab, launch, lunge, charged slash hold-back | 0.15 s | `L15` mod; `PS-RG` fork in "vanilla" rooms | FilterDelayedCommand |
| Block-stun check | 0.2 s after the slash is sent, within 200 units | `L15` mod; `PS-RG` fork in "vanilla" rooms | OnShotMelee; OnDelayedWork |
| Spectator delay | 0.2 s | both | ZOBSERVER_DEFAULT_DELAY_TIME |
| Distance check on the attack's origin | about 894 units (squared limit 800,000) | `L15` mod, NHN USA switch | CanISeeAttacker |
| Rocket life; grenade life | 10 s; 2 s | both | ROCKET_LIFE; GRENADE_LIFE |
| Ping from which to lead | 100 | `IJJI`, 2007 | S1 |
| Lead distance | equal to the ping | `IJJI`, 2007 | S2 |
| Lead distance | about twice the ping | unclear | S3 |
| Lead distance | about 0.2 s at around 100 ping | `JP`, 2007 | S19 |
| Lead at 40 to 60 ping | about 1 body | `PS`, 2010 | S8 |
| Lead at 70 ping | about 1.5 bodies | `PS`, 2010 | S8 |
| Lead at 90 ping | roughly 2 bodies | `PS`, 2010 | S8 |
| Lead at 110 to 130 ping | about 2.5 bodies | `PS`, 2010 | S8 |
| Anti-lead setting | 0 to 100; meaning of the steps Unquantified | `STEAM`, Dec 2025 to 1 Nov 2026 | S17, S20 |
| Anti-lead setting | ON or OFF, per room | `STEAM`, from 2 Nov 2026 | S20 |

Spread, damage and weapon ranges belong in [ranged.md](ranged.md) and [melee.md](melee.md). S8's author calls the body-width figures not fully accurate.

## Version differences

- **`IJJI` against the code:** guns are confirmed by period sources, in rules 7, 24 and 34. No `IJJI`-era source was found for the numbers, or for who decides a slash, a block or an explosion. Mustafa has a vague memory of seeing, on ijji, slashes that connected and did nothing or blocks that did not stun, mostly while spectating, and adds that it may be wrong. The question named both cases at once, so it is not known which one was seen. [Single-source, weak: one memory, asked on 2026-12-26. It fits rules 16, 20 and 39 and proves none of them]
- **`AERIA`, March 2012:** when players asked whether lead had been removed, one answered that an earlier update had a bug that added 20 to 30 ping of lead, and that lead itself was still there. [Single-source; S12. The thread names ijji; the service moved to Aeria that month]
- **Anti-lead, what changes:** it covers guns only. Slashes and explosions stay with the target's client. [Verified, `PS`: S10 for one server, and Code for `PS-RG` fork + `L15` mod]
  - The shooter's client sends the damage, and the target's client applies it without testing position or block again. A bullet can therefore count after the target has reached cover, and a bullet block counts only if the shooter's screen shows it. [Code; `PS-RG` fork + `L15` mod. The cover effect is also reported by players: S11]
  - The push from a bullet still follows the target's own test. [Code; `PS-RG` fork + `L15` mod. ZCharacter.cpp, OnKnockback]
  - Conflict: S10's author writes that guns alone are judged by the server, while a commenter quoted on the same site says HP is worked out by the clients. Not reconciled. [Single-source each; `PS`]
- **`PS-RG` fork:** anti-lead is the default. The server switches sword-only and quest rooms to lead. A third, unfinished mode (versions.md, N7) has the server judge gun shots, rockets and grenades. For gun shots it uses stored positions and the shooter's ping. Outside "vanilla" rooms a slash uses the position and facing the attacker sent, and the block stun is tested 0.1 s after the attacker's client sees the block, within 240 units. [Code; `PS-RG` fork. MMatchStageSetting.h; MMatchServer_Stage.cpp; MMatchServer.cpp, OnPeerShot; ZGame.cpp, OnPeerSlash; ZMyCharacter.cpp, OnDelayedWork]
- **`L15` mod:** anti-lead was added by the maintainer and is on unless the room turns lead on. In the code read, every client whose own test finds a hit sends the damage. No check that the sender is the shooter was seen. Whether damage can then count more than once is not established. [Code; `L15` mod. ZGame.cpp, OnPeerShot_Range_Damaged and OnPeerShotgun_Damaged; ZCharacter.cpp, OnDamagedAntilead]
- **`PS`, APEX: The Duel:** the server checks each hit against its own stored positions, looking back by a limited amount based on the ping it measures. [Single-source, the server's own page; S9]
- **`STEAM`:** see versions.md, N9 to N13, N15 and C7. In short, and added here:
  - Anti-lead is a room option. It was a slider from 0 to 100 until the patch of 2 November 2026 made it ON or OFF. The next day a fix removed "Lead" as its wrong default value. The post does not say what the right default is. [Single-source, developer; S20, S21]
  - The same patch "Changed attacker/victim hit detection". The post does not say what changed. An earlier patch, of 26 October, concerned shotgun hits (versions.md, N15). [Single-source, developer; S20]
  - The player reports below were posted before those patches, as far as their dates show.
  - Below 40 ping (S15) or 30 ping (S16) a block does not stun the attacker. S16 blames a tick-rate change. A third player says a blocked slash almost never staggers, without naming a ping (S16). [Community consensus; `STEAM`, 2026, year not shown in S15]
  - Posts from launch day and the day after describe markers without damage, shots that count after the shooter died, and deaths behind corners. [Community consensus; `STEAM`, Aug 2026; S13, S14]
  - One reviewer calls anti-lead opt-in and asks what 30 on the slider of that time means. [Single-source; `STEAM`, 15 Aug 2026; S16]
  - At setting 100, one player reports kills without hit sound or marker. [Single-source; `STEAM`; S18]
- **`JP`, 2007:** lead, as on `IJJI`. The shooter sees the target where it was one ping ago and has to aim ahead (rules 24, 32, 35 and 36). The page says nothing about who decides a slash or a block. [Single-source; S19]
- **`KR`, `INT`, `BR`, `IN`, `KR-MS`:** Unknown beyond versions.md. Searched in English, Korean and Japanese for a MAIET statement on how hits are judged. None was found. S23, a long Korean wiki article, calls the guns hitscan and does not say who decides a hit.

## Techniques that depend on it

Planned docs, not written yet:

- `techniques/slash-shot.md`: rules 7, 12, 34. The shot has to be led.
- `techniques/butterfly.md`: rules 14 to 20. The slash and the block are judged on different screens.
- `techniques/reload-shot.md`: rule 8. Every client counts the shooter's ammo for itself.

Lead shooting is itself a technique taught in S1, S2, S3 and S8. No doc is planned for it.

## Open questions

Checks that need a running game are parked since 2026-12-30: Mustafa does not run `STEAM` for now, so they wait for clips, screenshots or posts by other players.

1. Did `IJJI` use these values? Check: name someone who kept an ijji client, or a private server known to run unmodified files.
2. On `IJJI`, who decided a slash and a block? Only later code says, and S6 for `PS-FGZ`. Mustafa's memory (Version differences) does not settle it, because it is vague and mostly from spectating, where the screen shows a third client's own test (rule 39). Check: ijji-era sword footage recorded by one of the two fighters, not by a spectator. Look for a slash with a hit marker and no HP loss, and separately for a block that does not stun.
3. Did a blocked target end the slash for everyone behind it, as in R2, or not, as in R1? Check: on any build, slash two opponents standing together while the nearer one blocks. Repeat with their places swapped.
4. Were the shotgun patterns the same on both screens on `IJJI`? R1 and R2 differ (rule 13). Check: an unmodified "1.5" source, ZGame.cpp, OnPeerShot.
5. Did the live ijji client run the distance check (rule 25)? No player report was found.
6. How often did two players kill each other on `IJJI`? Check: period duel footage.
7. Does `STEAM` anti-lead cover slashes, blocks and rockets, or guns only? What is its default now, and what did the patch of 2 November 2026 change between attacker and victim? What the old slider values did can no longer be tested. Check: a screenshot of the room option and its tooltip, for the default. Then two players with high ping in one room, once with ON and once with OFF, slashing at a target that walks past.
8. Does block still fail to stun at low ping on `STEAM`? The reports found do not show whether the patch of 2 November changed it. Check: two players in the same region, one holding block and one slashing, 20 tries, with the ping on screen.
9. Does lag help the lagging player (rule 33)? Text does not settle it.
10. Does frame rate change hits? Nothing was found, and the code was not read for it.
11. Two YouTube clips could show lead shooting at a known ping: n5svsMboxLI ("GunZ ping lag lead shooting guide - 100 ping") and ir-YSZrwvNc (70 ping). Check: watch where the crosshair sits when the target's HP drops, and note the build. Titles were seen in search results only. Mustafa was asked on 2026-12-30 where one had to aim at 100 ping and cannot say, it is too long ago.
12. Pages that refused to open, as leads only: the wikifoundry "Leadshot" guide; RaGEZONE threads 842048, 867355, 929929 and 631371 on anti-lead; the UniverseGunz forum threads 9201 and 9235, one of which asks whether anti-lead applies to close combat; GameFAQs boards. Check: open them in a browser and paste any line on who decides a hit. NamuWiki was refused too and has been read since (S23). It has no such line.

## Sources

### Code

Read on 2026-12-26 from clones of both repositories. No program in them was run.

R1: https://github.com/fxpgunz/gunz-1.0 at commit 4428be6 (14 May 2022). Build: `PS-RG` fork. Paths are under src/.

R2: https://github.com/rafadsm/Gunz1.5 at commit 6a30fdd (16 Jul 2021). Build: `L15` mod. Paths are under Stable/. Its history starts with an import that already holds the maintainer's additions, so it cannot show which lines are MAIET's.

No file was read from start to end. These functions were:

| Subject | R1 | R2 |
|---|---|---|
| Shots, slashes, explosions, hold-back, death, ping | Gunz/ZGame.cpp (5,136 lines): OnPeerShot, DoOneShot, OnPeerShot_Range, OnPeerShot_Shotgun, OnPeerShot_Melee, OnPeerSlash, OnExplosionGrenade, FilterDelayedCommand, CheckCombo, CheckMyCharDead, OnPeerDie, OnCommand, OnObserverRun, PostBasicInfo, PostHPAPInfo, IsAttackable, CheckWall | Gunz/ZGame.cpp (8,005 lines): the matching functions, plus CanISeeAttacker, IsWallBlocked, UpdateCombo, OnPeerPong and the anti-lead message |
| Block stun, own damage | Gunz/ZMyCharacter.cpp: OnDelayedWork, AddRecoilTarget, OnDamaged, OnKnockback | Gunz/ZMyCharacter.cpp: OnShotMelee (end), OnDelayedWork (block stun), ShotBlocked, OnDamaged, OnKnockback |
| Received positions, history, lost connection | Gunz/ZCharacter.cpp: UpdateTimeOffset, SetNetPosition, GetHistory, CheckLostConn, HandleDamage; CSCommon/Source/BasicInfoHistory.cpp | Gunz/ZNetCharacter.cpp; Gunz/ZCharacter.cpp: HitTest, CheckLostConn, OnDamaged, OnDamagedAntilead; Gunz/ZObject.cpp, GetHistory |
| Body zones | CSCommon/Source/HitRegistration.cpp: PlayerHitTest | In ZCharacter.cpp, HitTest |
| HP | Gunz/ZModule_HPAP.cpp | Gunz/ZModule_HPAP.cpp |
| Charged slash, launch, lunge | Gunz/ZGame.cpp: OnPeerMassive and the skill functions | Gunz/ZGameAction.cpp: OnPeerSkill functions |
| Rocket and grenade | Gunz/ZWeapon.cpp: life constants and Explosion functions; the rocket and grenade Update functions in part | Gunz/ZWeapon.cpp: rocket and grenade |
| Sending and relay | Gunz/MMatchClient.cpp: SendCommand; SafeUDP/source/MSafeUDP.cpp: PushSend, FlushSend | CSCommon/Source/MMatchClient.cpp: SendCommand; SafeUDP/source/MSafeUDP.cpp: PushSend, FlushSend; MatchAgent/MMatchAgent.cpp, in part |
| Server | MatchServer/MMatchServer.cpp: OnTunnelledP2PCommand (in part), OnPeerShot; MMatchServer_OnCommand.cpp, the kill message; MMatchServer_Stage.cpp, the mode switches; LagCompensation.cpp | MatchServer/MBMatchServer_Stage.cpp: OnGameKill, ProcessOnGameKill; MBMatchServer_OnCommand.cpp, the kill message |
| Modes and message list | CSCommon/Include/MMatchStageSetting.h; CSCommon/Source/MSharedCommandTable.cpp, in part | The same two files, in part |

### Pages opened

| ID | Source | Type | Version | Used for |
|---|---|---|---|---|
| S1 | RaGEZONE, "Tutorials - everything you'll ever need on GunZ", Omerrok, 12 Nov 2007. https://forum.ragezone.com/threads/tutorials-everything-youll-ever-need-on-gunz.325535/ | forum | `IJJI` (named in the ping section) | Lead from 100 ping; marker without damage; lost-connection icon |
| S2 | Kistrael, "Gunz the Duel: ijji Edition Guide" v0.9, 18 Mar 2007, mirror. https://www.cheatbook.de/wfiles/gunztheduela.htm . The full text, pasted by Mustafa on 2026-12-26 from the dogecandy.com mirror, was checked for these lines | guide | `IJJI` | Lead equal to ping; rockets against laggers; ping 999 |
| S3 | GunZ Guide on GitBook, "Lead & Anti Lead". https://gunz.gitbook.io/gunz-guide/how-to-play-gunz/combat-guide/lead-and-anti-lead | guide | unclear | Lead about twice the ping |
| S4 | GunZ Wiki on Fandom, "Latency". https://gunz.fandom.com/wiki/Latency | wiki | unclear | Hits that do not register on the other client; no unfair advantage |
| S5 | GunZ Wiki on Fandom, "Agent Error". https://gunz.fandom.com/wiki/Agent_Error | wiki | unclear | Ping 999, lag bubble, cannot fight |
| S6 | Steam guide for gladiator players by Menotso, 7 Oct 2023, updated 12 Feb 2025. https://steamcommunity.com/sharedfiles/filedetails/?id=3047171149 | guide | `PS-FGZ`, as in [blocking.md](blocking.md): its listing says "ijji version", its text names Freestyle GunZ as today's main gladiator server | Slash registered by the opponent's client; counter-attacks and ping. Steam shows the guide as removed from the community; a stored copy was read |
| S7 | MMOs.com, "GunZ: The Duel" review, 15 Mar 2015. https://mmos.com/graveyard/gunz-the-duel | guide | unclear | Lagging players teleport and still hurt others |
| S8 | "Leading Various Pings", JoJo, 8 Dec 2010. https://msgclan.wordpress.com/2010/12/08/leading-various-pings/ | guide | `PS` (credits CreativeGunZ) | Lead in body widths per ping; swords, rifles, block |
| S9 | APEX: The Duel, "Netcode". https://playapextheduel.com/netcode/ | server page | `PS`; describes the original client | Direct UDP; server not deciding deaths; its own checks |
| S10 | Japanese blog on UniverseGunz, pages S157 (written Aug 2020) and S158 (1 Jan 2023). https://japangunz.blog.jp/S157 and https://japangunz.blog.jp/S158 | guide | `PS` | Anti-lead covers guns only; who judges |
| S11 | Steam discussion, "MUST DOs FOR MASANG", 6 Nov 2024 to 4 Feb 2025. https://steamcommunity.com/app/3139440/discussions/0/4637112519824028470/ | forum | `IJJI`, `PS`, `STEAM` | Lead out of necessity; cover under anti-lead; "'Hit' should equal 'Hit'" |
| S12 | RaGEZONE, "Ijji Gunz Fix they Leadshot system?", 26 Mar 2012. https://forum.ragezone.com/threads/ijji-gunz-fix-they-leadshot-system.831906/ | forum | `IJJI` to `AERIA` | Extra lead from a bug; lead as skill |
| S13 | Steam discussion on lag, 13 to 14 Aug, no year shown. https://steamcommunity.com/app/3139440/discussions/0/216887925459247753/ | forum | `STEAM`, launch week | Shots after death; deaths behind corners |
| S14 | Steam discussion on damage, 14 Aug, no year shown. https://steamcommunity.com/app/3139440/discussions/0/216887925459327477/ | forum | `STEAM`, launch week | Marker without damage |
| S15 | Steam discussion, "Cant recoil < 40 ping", 21 Oct and 1 Nov, no year shown. https://steamcommunity.com/app/3139440/discussions/0/564797239535478133/ | forum | `STEAM` | No block stun below 40 ping |
| S16 | Steam reviews, top rated, Aug 2026. https://steamcommunity.com/app/3139440/reviews/?browsefilter=toprated | forum | `STEAM` | No block stun below 30 ping; slider |
| S17 | Masangsoft press release, 1 Dec 2025, on Games Press. https://www.gamespress.com/GunZ-The-Duel-Announces-Second-Global-Playtest | developer | `STEAM` | Slider 0 to 100 |
| S18 | Steam discussion, "How Antilead works", 14 Sep, no year shown. https://steamcommunity.com/app/3139440/discussions/0/563667940587736552/ | forum | `STEAM` | Kills without marker |
| S19 | Japanese GunZ wiki on atwiki, techniques page, last changed 5 Sep 2007. https://w.atwiki.jp/gunzwiki/pages/21.html . Kodachi page, read on 2026-12-30: https://w.atwiki.jp/gunzwiki/pages/36.html | wiki | `JP`; the wiki's [top page](https://w.atwiki.jp/gunzwiki/) says it covers the Netmarble service | Lead, 0.2 s at around 100 ping; misses that look like hits; ping 999 or 0; narrow passages; fourth kodachi slash |
| S20 | Steam news, patch notes of 2 Nov 2026. https://store.steampowered.com/news/app/3139440/view/719046160957835876 | developer | `STEAM` | Anti-lead ON or OFF; hit detection changed |
| S21 | Steam news, known issue of 3 Nov 2026. https://store.steampowered.com/news/app/3139440/view/719046730650222719 | developer | `STEAM` | Wrong anti-lead default fixed |
| S22 | Steam discussion in the GunZ 2 forum, "Is Anti-Lead an option?", 27 Feb 2014. https://steamcommunity.com/app/242720/discussions/0/558749190684404879/ | forum | `IJJI`, `AERIA`, `PS` | Hits registered on the receiver's client; no anti-lead on official servers |
| S23 | NamuWiki, "건즈 더 듀얼" (GunZ: The Duel), in Korean, page last edited 8 Dec 2026. https://namu.wiki/w/%EA%B1%B4%EC%A6%88%20%EB%8D%94%20%EB%93%80%EC%96%BC . Full text supplied by Mustafa on 2026-12-30 | wiki | `KR`. Names no sources for its claims on play | Teleporting after a stall; guns called hitscan |

All pages but S23 were read through a tool that returns a summary with short quotes, not the full text. Quoted wording was asked for word for word, but check it against the page before reusing it.

### Not opened

- The Refined Gunz README: the page tool was at its limit for that site each time. Claims that rest on it point to versions.md.
- The Steam patch notes of 26 October 2026. The claim points to versions.md.
- The pages in open questions 11 and 12.
- No footage was watched.

### Player memory

- Mustafa, asked on 2026-12-26 about ijji slashes and blocks. Used under Version differences and in open question 2 only, not in the Production Brief.
