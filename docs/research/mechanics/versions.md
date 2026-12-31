# Versions
Game: GunZ: The Duel
Reference version: IJJI
Confidence: Low
Status: draft

First researched 2026-11-13, updated 2026-12-30. Confidence stays Low by the rule in `_conventions.md`, because most rows rest on one source, often the developer's own patch notes, and accounts of what `KR-MS` shipped contradict each other (C5). The parts the other docs lean on are firmer: the main timeline and lead on `IJJI` are Verified, and the comparison of the two client generations is Code. Mustafa confirmed the reference version on 2026-11-13.

## How to read this doc

- Labels in `code` are the project's version labels. They became final when Mustafa confirmed the reference version on 2026-11-13. Mustafa approved three more, `LATAM`, `PS-FXP` and `PS-M2O`, on 2026-12-26.
- Evidence tags follow `_conventions.md`. A tag covers the sentence or table row it ends.
- `S` numbers are pages that were opened. `R` numbers are source repositories that were read. `X` numbers are pages that refused to open and were seen only as search-result excerpts. A claim that rests only on `X` sources is marked "excerpt only" and is a lead, not a finding.
- Row numbers (N1, M1, C1, W1) stay fixed, because other docs cite them. New rows are added at the end of each table.
- "Lead" means the target's client decides whether a shot hit. "Anti-lead" means the shooter's client decides. [Verified: S4, S11, S13]
- Steam pages leave the year out for posts of the current year. A date marked * has its year inferred from that.
- Rules and numbers live in the system docs. This doc says only where builds differ.

## Summary

1. The original game ran as separate regional services on MAIET's client: `KR`, `INT`, `IJJI` then `AERIA`, `JP`, `BR`, `IN`, and from 2012 one in Latin America. The North American and European service closed on 31 May 2013. The Korean one ended in 2014. [Verified]
2. Masangsoft relaunched the game in Korea in 2016 (`KR-MS`) and worldwide on Steam on 13 August 2026 (`STEAM`). [Verified] Five test rounds came before the Steam launch. [Single-source, developer]
3. From June 2013 to August 2026, players in North America and Europe had only private servers (`PS`), built from leaked files of two client generations, "1.0" (`L10`) and "1.5" (`L15`). [Verified]
4. Hit registration is the build difference that sources agree on most: lead in `IJJI`, anti-lead added by `PS`, and a room option for either in `STEAM`. [Verified]
5. `IJJI` itself changed client. Its first 1.5 update came on or just before 24 February 2011. Before that date `IJJI` was the older generation. [Single-source: S49]
6. No source describes a change to movement or cancel rules between the official MAIET-era services. One Korean wiki tells of an early bug in slash shot that was fixed there (C18). [Single-source; `KR`] In code, the two client generations share the same movement rules and values, and the same cancel rules apart from two small points. [Code; `PS-RG` fork + `L15` mod]
7. One rule in the code was built only for ijji: attacks that arrive from too far away are ignored. [Code; `L15` mod]
8. Documented rule changes come mostly from Masangsoft's builds: `KR-MS` test channels without block directly after slash, and a run of `STEAM` patches on hit detection, input and weapon values. [Single-source each, mostly the developer]
9. Competitive players have not settled on one build. They use ijji as the yardstick and disagree on lead versus anti-lead. [Community consensus]
10. Reference version: `IJJI`, confirmed by Mustafa on 2026-11-13.

## Builds

### Official services

| Label | Build | Operator | Period | Hit registration | Tag and sources |
|---|---|---|---|---|---|
| `KR` | Korean service, MAIET era | MAIET, published on Netmarble | Closed beta planned for 18 to 25 Dec 2003 (S39). Open beta from 11 Feb 2004 (S40). Paid items from April 2004 (S41). Ended 14 Aug 2014 (S44, S93) | Unknown. Peer to peer (S45) | Operator, 2004 start and 2014 end: Verified (S1, S22, S28, S40, S41, S44). Other dates: Single-source |
| `INT` | International Edition, also called International GunZ or iGunz. An open beta that never left beta | MAIET | First beta by 2 June 2005 (S55). Still running in March 2007, after most players had left for ijji (S3). Shutdown date Unknown | Lead, if the 2007 guide's "all the same rules apply" covers it (S3) | Start in 2005: Verified (S1, S3, S55). Hit registration: Single-source |
| `IJJI` | ijji GunZ, North America and Europe | NHN USA, ijji portal | Closed beta ended 17 Nov 2006, live 29 Nov 2006 (S1). First 1.5 update by 24 Feb 2011 (S49). Moved to Aeria in 2012 | Lead (S3, S11, S13) | Operator, start in Nov 2006 and lead: Verified (S1, S3, S11, S13, S22, S50). Exact days: Single-source |
| `AERIA` | Aeria GunZ, continuation of the ijji service | Aeria Games | March 2012 (S1) or July 2012 (S53) to 31 May 2013 (S1, S54) | Lead (S13) | End date: Verified. Hit registration: Single-source |
| `JP` | Japanese service. From Dec 2008 it was called GUNZWEI | CJ Internet Japan on Netmarble, then GameOn | Open beta 30 Sep 2005 (S56), official 21 Oct 2005 (S27), Netmarble service to end 8 Aug 2008 (S57). GUNZWEI from 17 Dec 2008 (S58) to 13 Oct 2010 (S59) | Lead in 2007 (S60) | Operators: Verified (S22, S56, S58, S66). Dates and lead: Single-source each |
| `BR` | Brazilian service, titled The Duel | Level Up! Games | From July 2006 (S1). Ended 5 Aug 2011 (S61) | Unknown | Operator: Verified (S1, S22, S62). Dates: Single-source |
| `IN` | Indian service | Level Up! Games | Closed beta from 14 April, year not shown (S62). Launch announced 22 June 2006 (S63). End Unknown | Unknown | Operator and 2006 start: Verified (S1, S22, S63) |
| `LATAM` | GunZ Ultra, Latin America | Kaybo | In open beta by 27 Jan 2012, still running 27 Jan 2013 (S64). Later closed, date Unknown (S66). S93 places Kaybo in Spain | Unknown | Existence and operator: Verified (S64, S65, S66). Dates: Single-source |
| `KR-MS` | Korean relaunch | Masangsoft | First test 7 to 14 Jan 2016 (S47), second beta 28 Jan to 4 Feb 2016 (S14), service from 17 March 2016, 18:00 (S46). S93 gives the same dates for the first test and the start. In June 2020 one of its servers had 75 players online (S93). Still running 30 Sep 2024 (S26). Whether it runs now: Unknown | Unknown | Relaunch: Verified (S1, S28, S46). First test and start: Verified (S46, S47, S93). The rest: Single-source |
| `STEAM` | Steam release, marketed as Remastered | Masangsoft | Launch 13 Aug 2026, 17:00 PDT (S8). Test rounds and patches below. Since 19 Nov 2026 players in Korea join the same servers through their own launcher (S48) | Room option, lead or anti-lead (S37) | Verified (S6, S8, S37). Korean access: Single-source |

`STEAM` is a live build that is still being patched. Write the date with every `STEAM` claim, for example "`STEAM`, patch of 9 Nov 2026".

No other official service was found:

- **Philippines:** Level Up! planned a release for 2006 and never made one. [Single-source: S67; S66 also lists it as unreleased]
- **Taiwan, Hong Kong, Macau:** a licence was reported in July 2011. No sign of a launch was found. [Single-source: S92]
- **mpogspain and lggunz:** these two installers in the archive index stand under "custom clients", not under official sites. What they were is not established. [Single-source: S30]
- **Europe:** no operator of its own was found. ijji covered it. [Single-source: S1]

### Test rounds of `STEAM`

| Round | Dates | What the developer said it changed | Source |
|---|---|---|---|
| Closed beta | 25 to 29 Sep 2025 | Player versus player only. No rule change named | S29 |
| Second global playtest | 11 to 14 Dec 2025 | Tick rate raised, anti-lead setting from 0 to 100, no camera lock in a wall run, 20 ms mouse-wheel delay | S9 |
| Third global playtest | 9 to 15 Feb 2026 | None listed. Changes were to be shared later; no list was found | S35 |
| 4th beta test | Unknown. Over by 8 July 2026* | Unknown | S36 |
| Final pre-launch test | 22 to 26 July 2026 | Described as a last check. No rule change named | S36 |

[Single-source per row, the developer. S36 is a player's repost of the developer's message]

### Patches of `STEAM` that touch play

From the Steam news posts between 13 August and 22 December 2026 (S37). Posts not listed name nothing on movement, cancels, hit registration or weapons.

| Date (2026) | Change, as the notes word it | Row |
|---|---|---|
| 24 Aug | "Fixed female character dagger animation interruption": the animation broke off when a jump attack followed a charged dagger attack | C15 |
| 1 Sep | Network port settings of the matching server changed | N11 |
| 7 Sep | Key inputs were "occasionally not registered correctly" | M9 |
| 26 Oct | "Improved the accuracy of shotgun attack and hit detection" | N15 |
| 28 Oct | A face item lost its "AP+30" | W6 |
| 2 Nov | "Changed attacker/victim hit detection". The anti-lead slider in the room options became an ON/OFF toggle | N9, N15 |
| 3 Nov | The anti-lead room option no longer defaults to "Lead" | N9 |
| 9 Nov | Movement at 200 frames per second and up. Weights and maximum ammo | M3, W5 |
| 30 Nov | Right-click with "Long Sword and Dual Swords" is kept when held through a block's end or an aerial dash | C14 |
| 7 Dec | "Improved the detection method for double-tap dash input" | M9 |
| 21 Dec | Smoke grenades block the view better | none |

[Single-source, developer: S37]

No post that was read states a number for weapon damage, delay or spread. The page of the 30 November notes was last modified on 14 December, so the day the right-click change went live is not certain. [Single-source: S37]

### Leaked files and source

| Label | What it is | Origin | Tag and sources |
|---|---|---|---|
| `L10` | "1.0" generation. Server files dated 13 June 2007, October 2007 and 21 July 2008, and a source leaked around 2007 | Forum posters tie the June 2007 files to the Brazilian service (S73) and the October 2007 files to a leak from Level Up! Brazil (S74). Where the source and the July 2008 files came from: Unknown | Existence: Verified (S4, S30, S73). Origin: Single-source each |
| `L15` | "1.5" generation source, named "Summer 2011", released on RaGEZONE in November 2011 (S30, S34). A fuller copy of the same summer followed on 2 Oct 2021 (S76) | MAIET's own repository, by its poster (S76). A 1.5 file release of 22 Nov 2011 thanks NHN USA, the ijji operator, for poor protection of its files (S75) | Existence: Verified (S30, S34, S76). Origin: Single-source each |

What the code says about its services:

- The `L15` mod builds six services from one source: Korea, International, NHN USA (ijji), Japan, Brazil and India. The files for movement, cancels and weapons hold no switch per service. One switch touches hits; see N14. [Code; `L15` mod: Gunz.vcproj, MBaseLocale.h, ZMyCharacter.cpp, ZCharacter.cpp, ZGameInput.cpp, ZItem.cpp, ZGame.cpp]
- The `PS-RG` fork lists the same services without NHN USA. [Code; `PS-RG` fork: MBaseLocale.h] What that says about its origin is not established.
- Dated developer notes in the `L15` mod run to April 2011, which fits "Summer 2011". [Code; `L15` mod: CSCommon/Source/MMatchDBMgr.cpp]

Client generation is a second axis next to the service. When a claim depends on it, write `IJJI (1.0 client)` for the time before 24 February 2011 and `IJJI (1.5 client)` from then on. The older client was not one fixed build: ijji added modes to it (S50), and a forum post also speaks of an "09" client (S75).

### Private servers

| Label | Server | Base | Hit registration | Tag and sources |
|---|---|---|---|---|
| `PS` | The family as a whole, 2007 to today | `L10` or `L15`, usually heavily customised | Mostly anti-lead. Several servers let the player pick lead by room or channel | Verified (S13, S18, S33, S68) |
| `PS-FGZ` | Freestyle GunZ, created early 2007 | 1.5 client by May 2013 | "Anti-Lead + Lead" | Verified (S13, S18) |
| `PS-RG` | Refined Gunz, a codebase other servers build on | `L10` | Three selectable modes: lead, anti-lead, server-based (unfinished) | Verified (S4, R1) |
| `PS-IGZ` | International GunZ at igunz.net, with a ranked queue and ladder | Open GunZ, a fork of Refined Gunz kept by the igunz.net developers | Lead and anti-lead (X5, excerpt only) | Base: Single-source (S5). Ranked play: Single-source (S19) |
| `PS-FXP` | FxP GunZ. Its listing dates from 22 Oct 2021 and calls the server RageGunz in one line | "Gunz 1.5 based" | "Anti-Lead and Lead, so you can choose whatever you prefer" | Its own listing: Single-source (S68). Tick rate, frame cap and spread: Unknown |
| `PS-M2O` | GunZ: The Last Duel, by M2O. Advertised 20 Feb 2016 as an "Ijji replica" | "original Gunz 1.5 source" | "lead style" in 2016 (S70). Players name both lead and anti-lead in March 2021 (S71) | Verified that it ran (S22, S70, S71). Base: Single-source, its own advertisement |

FxP GunZ is one of the two servers a player recommended over `STEAM` in August 2026* (S15). Its Discord shows 8,487 members (S69). [Single-source each]

The repository `fxpgunz/gunz-1.0`, which these docs read as the "`PS-RG` fork", carries the server's name on GitHub, but its README calls it a deliberately vulnerable server based on Refined Gunz. The live server says it is based on 1.5. No source links the two, so code from that repository must not be labelled `PS-FXP`. [Single-source each: R1, S68]

Other servers named in sources: APEX: The Duel, in closed beta, where the match server checks hits against stored positions and movement stays with the client (S72); RealGunZ, anti-lead on by default and switchable by the room host (S32); gunz.vn, where a room tag turns anti-lead off (S33); DarkGunZ, ArticGamers and Hero Gamers (S2); a port of the game to the browser, reported finished on 23 March 2026 under the working name WebGunZ, maker and base not stated (S93). [`PS`; Single-source each]

### Labels added on 2026-12-26

Approved by Mustafa. The earlier labels are unchanged.

| Label | For | Why a label |
|---|---|---|
| `LATAM` | Kaybo's GunZ Ultra, 2012 on | An official MAIET-era service that was missing from this doc |
| `PS-FXP` | FxP GunZ | Players name it next to Freestyle GunZ, and its name is easily confused with the `PS-RG` fork |
| `PS-M2O` | GunZ: The Last Duel | The one server found that advertised unedited 1.5 content with lead, so the nearest thing to a playable `IJJI` |

GUNZWEI needs no label. Write `JP (GUNZWEI)` where the period matters.

### Names that cause confusion

- "International GunZ" and "iGunZ" mean two things: MAIET's 2005 beta (`INT`) and the private server at igunz.net (`PS-IGZ`). [Verified: S3, S5, S19]
- "Classic" in Korea is not the original game. It is the name of a `KR-MS` rule set planned in January 2016 (S14), and later of a channel with changed weight and movement speed (S93). [Single-source each]
- "Remastered" is the Steam release (S1, S31, S48). [Verified; `STEAM`] The private server gunz.vn also calls its version "Remastered" (S33). [Single-source; `PS`]
- "GunZ Ultra" is the Latin American service, not an edition of the game. [Verified: S64, S66]
- GunZ 2: The Second Duel is a separate sequel, not a build of this game (S1). It is out of scope. [Single-source]
- One wiki uses the nicknames KGunZ, IGunZ, JGunZ, InGunZ, NAGunZ and BGunZ for the regional services (S22). [Single-source]

### Date conflicts

- **Korean start.** Korean press and MAIET's chief executive give February 2004 (S40, S41). June 2003 (S1) and June 2004 (S2) have no Korean source behind them. S2 links to S1's article, so it is not an independent source. S93 counts a million members in June 2004, four months after the opening, which fits February; one of its footnotes says 2003.
- **`INT` start.** June 2005 (S1) fits a forum post of 5 June 2005 that calls it "the first beta release" (S55). February 2005 is excerpt only (X6).
- **ijji closed beta end.** 17 Nov 2006 (S1) or 15 Nov 2006 (X6, excerpt only).
- **Move to Aeria.** March 2012 (S1), or July 2012 by the press release of 24 July 2012 (S53) and a second Wikipedia article (S88). Not reconciled.
- **Japanese start.** 2004 (S26) is contradicted by Japanese news of 2005 (S27, S56).

## What differs between builds

### Netcode and hit registration

The rules themselves are in [systems/hit-registration.md](systems/hit-registration.md).

| # | Difference | Builds | Tag | Sources |
|---|---|---|---|---|
| N1 | Combat traffic runs peer to peer between players' clients "in most parts of the game". | MAIET-era services in general (S1); `KR` (S45); `IJJI` (S11); `PS-RG` fork and `L15` mod in code | Verified | S1, S11, S45, R1, R2 |
| N2 | Lead: the target's client registers the hit, so the shooter aims ahead of a moving target, further ahead as ping rises. S4 words the mode as "target does immediate hit registration". | `IJJI`, `AERIA`, `JP` | Verified for `IJJI`; Single-source for `AERIA` (S13) and `JP` (S60) | S3, S4, S11, S13, S60 |
| N3 | No official MAIET-era service had anti-lead. The post speaks of official servers in general and does not list them. | Official MAIET-era services | Single-source | S13 |
| N4 | Anti-lead: the shooter's client registers the hit at once. Private servers added it. Several keep lead as a choice. | `PS` | Verified | S4, S13, S18, S33, S68 |
| N5 | Conflict on how far to aim ahead under lead. (a) By the target's ping, so 0.1 s at 100 ping (S3). (b) By about twice the ping (S20). (c) About 0.2 s at around 100 ping (S60), which agrees with (b). In code the shown ping is half of the round trip. | `IJJI` (a); version unclear (b); `JP` (c) | Single-source each; the ping display: Code, `PS-RG` fork + `L15` mod | S3, S20, S60 |
| N6 | Position updates go out 10 times per second in both client generations. Refined Gunz sends one every 33 ms, about 30 per second, except in rooms it calls "vanilla". Its README writes "33" per second. | `L10` line and `L15`; `PS-RG` | Code; `L15` mod, `PS-RG` fork | S4; R1 Config.h, ZGame.cpp, PostBasicInfo; R2 ZGame.h |
| N7 | Refined Gunz adds an unfinished third mode: players do not connect to each other and the server registers hits with lag compensation. | `PS-RG` | Single-source | S4 |
| N8 | "Original GunZ" supported players behind NAT, firewalls and shared-IP routers. The International Edition did not yet. The answer comes from MAIET's International forum. Which service "original" means is not stated. | `INT` | Single-source | S3 |
| N9 | Anti-lead is a room option. Planned in June 2025 as something players set when they make a room (S38), added in December 2025 as a value from 0 to 100 (S9), and changed on 2 Nov 2026 to ON or OFF. A default of "Lead" was then fixed as a fault on 3 Nov. The post does not name the right default. What the values between 0 and 100 did: Unknown. | `STEAM`, from Dec 2025 | Verified that it exists and is set per room; the dates: Single-source, developer | S9, S12, S37, S38, S87 |
| N10 | Tick rate was raised for the second playtest. Value: Unquantified. | `STEAM`, from Dec 2025 | Single-source, developer | S9 |
| N11 | A player says most traffic is still peer to peer (S79), and a beta player takes it for granted (S17). No developer statement was found. Official notices name match servers for North America West, agent servers starting with Europe, and network ports of a matching server. | `STEAM`, Sep 2025 to Sep 2026 | Single-source | S17, S37, S79 |
| N12 | One player's test with anti-lead at 100: kills on a 20 to 30 ping target sometimes come without hit sound or marker, which the tester says other players confirmed. Shots at 100 to 150+ ping targets register less reliably when ping is spiking. They call the second part mostly anecdotal. | `STEAM`, 14 Sep 2026* | Single-source | S12 |
| N13 | Before the first test the developer described the trade-off: with anti-lead the shooter sees hits count, and the target can be hit after reaching cover. A poll of 2,471 votes gave 55% for anti-lead, 40% for a room option and 5% against. | `STEAM`, Jan to Mar 2025 | Single-source each | S10, S25 |
| N14 | Built only for ijji: a shot or slash is ignored when its reported origin is more than about 894 units from where the receiving client shows the attacker. The note, dated 17 April 2007, allows for about 1 s of delay. Whether the live service ran it: Unknown. | `L15` mod, NHN USA build. Absent from the `PS-RG` fork | Code | R2 ZGame.cpp, OnPeerShot, CanISeeAttacker |
| N15 | Hit detection was changed twice after launch: for shotguns on 26 Oct 2026, and between "attacker/victim" on 2 Nov 2026. What changed in play is not stated. | `STEAM` | Single-source, developer | S37 |
| N16 | The two client generations judge hits in the same way, with small differences. Two of them: in the mod the two players can draw different shotgun patterns, in the fork they draw the same one; and a blocked target ends the slash in the mod, while the fork goes on to the next target. Either could be one maintainer's own change. The rest are in hit-registration.md and melee.md. | `PS-RG` fork against `L15` mod | Code | R1, R2 ZGame.cpp, OnPeerShot, OnPeerShot_Shotgun, OnPeerShot_Melee |

Lead or anti-lead on `KR`, `BR`, `IN`, `KR-MS` and `LATAM`: Unknown. Searched in English, Korean, Portuguese and Spanish.

### Movement

The rules themselves are in [systems/movement.md](systems/movement.md).

| # | Difference | Builds | Tag | Sources |
|---|---|---|---|---|
| M1 | The one source that compares services says all versions are "essentially the same in game mechanics" and the same rules apply to `INT` and `IJJI`. | `INT`, `IJJI`, MAIET-era services in general | Single-source | S3 |
| M2 | No difference in dash, gun dash, wall run, wall jump or air control was found. No text describes one, and the movement code of the two generations gives the same speeds, gravity, jump heights, wall angles and timers. | `L10` line and `L15` in code; the services by silence only | Code; `PS-RG` fork + `L15` mod | R1, R2: ZMyCharacter.cpp, ZCharacter.cpp and their headers; S23 |
| M3 | The 9 Nov 2026 patch changed how movement data is updated and how frame intervals are handled in "environments running at 200 FPS or higher". What behaved differently before the patch is not stated. | `STEAM`, patch of 9 Nov 2026 | Single-source, developer | S7 |
| M4 | Frame rate. (a) A forum moderator reported on 31 May 2011 that MAIET had added a frame limiter; which service got it is not stated (S51). (b) The `L15` mod has the option, and of its text files only the one for ijji names it: unlimited, 60, 120, 240. The code sets 67, 125 and 250. (c) A player recalled that slowing the client on ijji gave "a unfair advantage" (S52). (d) Private-server advice to cap at 250 or 333 is excerpt only (X4, X12). | (a) unclear; (b) `L15` mod; (c) `IJJI`; (d) `PS` | (a) and (c) Single-source; (b) Code; (d) excerpt only | S51, S52; R2 RealSpace2.cpp, XML/USA/strings.xml |
| M5 | Camera lock during wall-run was removed for the second playtest. The older code locks the view there; see movement.md. | `STEAM`, from Dec 2025 | Single-source, developer | S9 |
| M6 | Hitboxes: in January 2025 the developer said the character structure was "slightly changed" and took care that hitboxes did not. A launch-day reviewer says the male character's larger hitbox no longer gives a benefit. Not reconciled. | `STEAM` | Single-source each | S10, S15 |
| M7 | Shoes add movement speed in the January 2016 plan, for both rule sets. In the second beta all boots gave 5% more. | `KR-MS` (plan and beta) | Single-source each | S14 |
| M8 | A launch-day reviewer compares the feel to being under water. | `STEAM`, 13 Aug 2026 | Single-source | S15 |
| M9 | Two input changes: keys that were at times not registered (7 Sep 2026), and how a double-tap dash is detected (7 Dec 2026). What was wrong with the dash input is not stated. | `STEAM` | Single-source, developer | S37 |

### Cancels

The rules themselves are in [systems/animation-cancel.md](systems/animation-cancel.md).

| # | Difference | Builds | Tag | Sources |
|---|---|---|---|---|
| C1 | K-style cancels exist in every MAIET-era build that a source describes, and MAIET left them in. A 2007 guide calls them "an oversight in the game's code" that MAIET then "programmed AROUND". Korean and Japanese press taught or described slash shot and butterfly in 2005 and 2006. A Korean wiki says MAIET's own guidebook explained how to do such moves, and that this was all the support they got. | `KR`, `INT`, `IJJI`, `JP`, `BR` | Verified that MAIET-era builds had them, with one source per service: S89 `KR`, S90 `JP`, S3 `IJJI`, S91 `BR`. MAIET's stance: Single-source each | S3, S21, S89, S90, S91, S93 |
| C2 | Conflict. (a) MAIET once shipped a fix for K-style and withdrew it after an outcry. S21 puts it in the first months after release, S77 in a February 2004 beta, S14 in the ijji years with a return after 24 to 48 hours. None names a source. (b) No patch and no balance change was ever aimed at K-style under MAIET; only a few bugs were fixed, such as one that made attacks faster. The first real change came with Masangsoft's relaunch (S93). No patch note or press report of a fix was found. | `KR` or `IJJI` for (a); `KR` for (b) | Community consensus for (a), with no primary evidence and no agreed date; Single-source for (b) | S14, S21, S77; S93 |
| C3 | Planned "Masangsoft Server" rule set: block directly after slash removed, which the source labels "BF and DBF" (butterfly and double butterfly); the roughly 400 ms shooting delay after a slash shot made to vary by weapon; 3 seconds of invulnerability after spawn. | `KR-MS` (plan, Jan 2016) | Single-source (fan translation of a developer note) | S14 |
| C4 | Planned "Classic Server" rule set: block directly after slash kept; animation delay after swap weapon reduced to 500 ms. A blog of March 2016 describes a classic mode with a longer swap delay "to nerf K-Style"; it links a thread about a possible remake and names neither Korea nor Masangsoft. | `KR-MS` (plan, Jan 2016) | Single-source each | S14; S24 |
| C5 | Conflict on what shipped in Korea. (a) A wiki: a free channel that allows K-style and a classic channel with changed weight and movement speed. By June 2020 the classic one was as good as abandoned, and after protests Masangsoft decided to return to the old version, date not given. (b) Board posts describe the reverse: a free channel where steps are blocked except butterfly and dagger steps and where reload cancelling does not work, and a classic channel where steps work. The posts are undated. Not reconciled. | `KR-MS`, 2016 onward | (a) Single-source; (b) excerpt only | S93; X2 |
| C6 | The developer says K-style is kept ("maintain the iconic K-style gameplay"). A community guide says the butterfly sequence "has not changed". | `STEAM` | Single-source each | S10, S82 |
| C7 | Reviewer reports that slash range was increased. Three players report that a blocked slash rarely or never stuns; two of them tie it to a low ping, below 30 or below 40. One blames the tick-rate change. | `STEAM`, 13 Aug to 21 Oct 2026* | Slash range: Single-source (S15). Missing stun: Community consensus (S15, two reviews; S83) | S15, S83 |
| C8 | A 20 ms mouse-wheel delay was added for the second playtest. What it gates is not stated. | `STEAM`, from Dec 2025 | Single-source, developer | S9 |
| C9 | The cancel rules of the two generations agree, except: the shortest gap between two hits with kodachis or dual daggers is 0.11 s in the fork and 0.099 s in the mod, where a note says 0.11 s often lost a second hit; and an alt attack pressed during a block is lost in the mod, while the fork performs it when the block ends if it is still held. | `PS-RG` fork against `L15` mod | Code | R1, R2: ZCharacter.cpp, CheckValidShotTime; the comparison in animation-cancel.md |
| C10 | Private servers offer room switches that remove single techniques, such as no flip and no massive. These are room options, not build differences. | `PS` | Verified | S32, S33 |
| C11 | A guide notes that a technique it calls Spawn Shot may have been patched. It gives no date or build. | Version unclear | Excerpt only | X14 |
| C12 | The charged slash was not in the game from the start. Charging and the charged slash were "newly added" by an update reported on 30 Nov 2004. An update of October 2004 had made the defence controls simpler, without saying how. | `KR` | Single-source each | S42, S43 |
| C13 | In the second beta, block directly after slash was off in the "casual channel" and on in the other channels. | `KR-MS`, 28 Jan to 4 Feb 2016 | Single-source | S14 |
| C14 | With "Long Sword and Dual Swords", a right-click held until the block animation ends, or held in a forward aerial dash until landing, is now kept as the next alt attack. For the block, the fork already works this way and the mod does not (C9). | `STEAM`, notes of 30 Nov 2026 | Single-source, developer | S37 |
| C15 | A jump attack right after a charged dagger attack no longer breaks off. The heading limits it to female characters; the text does not. | `STEAM`, 24 Aug 2026 | Single-source, developer | S37 |
| C16 | Conflict on the shotgun switch. One player says an "entire second" between shots has gone missing since ijji. Another says "It hasn't changed one bit" and that the client comes from the same 1.5 source as ijji's. Neither gives evidence. | `STEAM`, 9 Aug 2026*, before launch | Single-source each | S81 |
| C17 | MAIET's only statement found on K-style is about the sequel: it would not be in GunZ 2, because it "holds many derivative problems". | MAIET, Nov 2011 | Single-source | S78 |
| C18 | A bug in the first period of the service: in a slash shot or a half step the sword's motion was dropped and the gun fired a third faster. It was fixed. No date is given. | `KR` | Single-source | S93 |

### Weapon behaviour

The rules themselves are in [systems/ranged.md](systems/ranged.md) and [systems/melee.md](systems/melee.md).

| # | Difference | Builds | Tag | Sources |
|---|---|---|---|---|
| W1 | The first 1.5 update of ijji added a grenade that explodes on contact, a fire circle, vials and pills that heal over time, and new animations. Dynamite, fire and frost fields, buffs, potions and avatars were left for a second part. No source describes changed weapon rules. Duel Tournament and Survival were on ijji before it (S50). | `IJJI (1.5 client)`, 24 Feb 2011 | Single-source each | S49, S50 |
| W2 | Weapon stats differ by build. See Values. | `IJJI`, `PS-IGZ`, `STEAM` | Single-source each | S3, S16; X13 |
| W3 | Weapon spread on igunz.net is fixed: "This spread is completely static. There is no guaranteed bullet at the center." The post does not name shotguns. In both code lines a shotgun fires 12 pellets in a random cone of the same width. | `PS-IGZ`, 17 Apr 2025; `PS-RG` fork and `L15` mod | Single-source; Code | S19; R1, R2 ZGame.cpp, OnPeerShot_Shotgun |
| W4 | Weapons carry type-code names such as AV-Type Shotgun and ZR-Type Revolver. MAIET-era names also remain, for example "Breaker 3 BR" and "Renard LN" among the starting items since 16 Nov 2026. | `STEAM` | Single-source, developer | S7, S16 |
| W5 | Weapons were rebalanced by type and weight for launch. Weight and maximum ammo changed again on 9 Nov 2026. | `STEAM` | Single-source, developer | S7, S8 |
| W6 | Conflict on equipment stats. The launch press release says equipment is "purely cosmetic". A launch-day reviewer says shop upgrades double a new player's AP (S15), a player counts 190 HP and 150 AP (S16), and a patch of 28 Oct removed "AP+30" from a face item (S37). | `STEAM`, Aug to Oct 2026 | Single-source each | S8; S15, S16, S37 |
| W7 | Player claims after launch: shotgun damage is higher than in the original, revolvers were made heavier, rockets carry one spare magazine. For the first, two players give 13 now against 8 or 9 before. The ijji guide lists 8 and 9 for its best standard shotguns, so that half of the claim holds. | `STEAM`, Aug and Sep 2026* | Community consensus for the shotgun; Single-source for the rest | S3, S15, S16, S80 |
| W8 | January 2016 Korean plan, for both rule sets: no level limit on weapons; gloves add ammo, rings add maximum weight, torso adds maximum HP, bottoms add AP. | `KR-MS` (plan) | Single-source | S14 |
| W9 | Private servers edit items heavily: about 2,000 items on Freestyle GunZ in 2013. | `PS-FGZ` | Single-source | S18 |
| W10 | The gun data of the two generations is nearly the same: 97 of 98 shared guns are equal in both, and 73 of the 76 guns in the ijji guide equal the fork's data. | `PS-RG` fork, `L15` mod, `IJJI` | Code; for the 73 guns Verified | S3, R1, R2; the comparison in ranged.md |
| W11 | Revolvers send 70% of a body hit straight to HP in the fork. The mod does the same with its lead setting on and 60% with it off. Who chose the lower share is not stated. A Japanese wiki of 2007 gives 72%, close to the higher one. | `PS-RG` fork, `L15` mod; `JP` | Code; Single-source for `JP` | R1, R2 ZItem.cpp, GetPiercingRatio; S60 |
| W12 | The same wiki gives other HP shares than both code lines in two places: machine gun 33% to the body and 50% to the head, against 40% and 80%, and a shotgun's head hit 40%, against 20%. Whether the service differed or the wiki is off is not known. The other shares are within 5 points; see ranged.md. | `JP`, 2007; `PS-RG` fork, `L15` mod | Single-source; Code | S60; R1, R2 ZItem.cpp, GetPiercingRatio |

### Values

Only numbers that differ between builds, or that mark a change. All others are in the system docs.

| Value | Number | Build | Source |
|---|---|---|---|
| Shooting-animation delay in a slash shot | 400 ms. The translator says this passage is unclear | `KR`, as inherited by `KR-MS` | S14 |
| Planned animation delay after swap weapon | 500 ms | `KR-MS` classic rule set (plan) | S14 |
| Planned invulnerability after spawn | 3 s | `KR-MS` Masangsoft rule set (plan) | S14 |
| Movement speed from boots | 5% more | `KR-MS`, second beta, 2016 | S14 |
| Position updates | 10 per second; one per 33 ms | `L15` mod and `PS-RG` fork in "vanilla" rooms; `PS-RG` fork in other rooms | R1, R2 |
| Distance check on an attack's origin | About 894 units | `L15` mod, NHN USA build | R2 |
| Shortest gap between two kodachi or dual-dagger hits | 0.11 s; 0.099 s | `PS-RG` fork; `L15` mod | R1, R2 |
| Lead distance | Equal to the ping; about twice the ping; about 0.2 s at around 100 ping | `IJJI`; unclear; `JP` | S3; S20; S60 |
| Anti-lead setting | 0 to 100, then ON or OFF | `STEAM`, Dec 2025 to 1 Nov 2026; from 2 Nov 2026 | S9; S37 |
| Tick rate | Unquantified | `STEAM` | S9 |
| Frame limits offered | Unlimited, 60, 120, 240 in the text; 67, 125, 250 in the code | `L15` mod, NHN USA text | R2 |
| Frame rate named in the movement patch | 200 FPS and above | `STEAM`, 9 Nov 2026 | S7 |
| Avenger shotgun | Damage 10, delay 1200. The guide's submachine-gun text gives the same column in ms | `IJJI`, March 2007; the table was written for `INT` in 2005 and 2006 | S3 |
| Best standard shotguns, Breaker 7 and Breaker 8 | Damage 8 and 9, 5 shells | as above | S3 |
| High-end shotgun | Damage 13 with 6 shells. Player claim | `STEAM`, Aug 2026* | S16 |
| Avenger shotgun damage | 12 lowered to 11 | `PS-IGZ`, 2017 | X13, excerpt only |
| HP and AP | Default 125 and 100 in vanilla rooms | `PS` (gunz.vn) | S33 |
| HP and AP | 190 and 150. Player claim; the same player expects 110 to 140 | `STEAM`, Aug 2026* | S16 |
| Weapon weight | ZR-Type Revolver x2 35 to 30; AV-Type Shotgun 35 to 30 | `STEAM`, 9 Nov 2026 | S7 |
| Maximum ammo, single guns | RP Pistol 85 to 120; RV Pistol 65 to 90; MN Revolver 32 to 60; ZR Revolver 24 to 40; LN SMG 160 to 220; WL SMG 140 to 180; AV Shotgun 18 to 21; NC Rifle 180 to 210; MX Rifle 140 to 160; GL Rocket 10 to 12; LR Rocket 4 to 6 | `STEAM`, 9 Nov 2026 | S7 |
| Maximum ammo, paired guns | RP Pistol 85 to 90; RV Pistol 65 to 70; MN Revolver 32 to 40; ZR Revolver 24 to 30; LN SMG 160 to 192; WL SMG 140 to 168 | `STEAM`, 9 Nov 2026 | S7 |
| League format | 4 versus 4 elimination, first to 5 points, 5-minute rounds. Labelled a test | `STEAM`, pre-season from 9 Nov 2026 | S7 |

## Which build competitive players treat as the reference

Not settled. No source names one build as the standard for competitive play.

1. Players use ijji as the yardstick when they describe other builds. A private server was sold as an "Ijji replica" (S70), and its players praised it as "the only server that feels like ijji" (S71). Another states its rates relative to ijji (S18). A 2007 guide says everyone moved to ijji's version (S3). Steam posters count their experience from ijji and compare shotgun damage with it (S11, S16, S80). [Community consensus; `IJJI`]
2. From June 2013 to August 2026 there was no official service for North America and Europe, so competitive play in English ran on private servers (S1, S54). Both modes were in use: lead on M2O in 2016 (S70), both on Freestyle GunZ (S18) and FxP GunZ (S68). Which mode most tournaments used: Unknown. [Verified; `PS`]
3. Veterans disagree on lead versus anti-lead. In one Steam thread, posters who played both eras argue each side: some call anti-lead simply better and say lead was only ever a workaround for peer-to-peer connections; others say lead can be learned, makes movement count for more than aim, and avoids deaths behind cover (S11). The developer's poll split 55, 40 and 5 (S25). [Verified that the split exists; `IJJI`, `PS`, `STEAM`]
4. Private servers are not one build. They sit on different bases and change items, stats, spread and rates (S4, S5, S18, S19, S33). [Verified; `PS`]
5. Official competition existed on ijji. A 16-team tournament ran in October 2007 (S84). In April 2009, 32 clans played 4 versus 4 team deathmatch to 11 round wins; the rules that were found set no limit on weapons, frame rate or lead (S85). [Single-source each; `IJJI`]
6. Competitive play now also runs on `STEAM`. The first clan tournament had 16 teams and ended on 20 September 2026 (S86). The next one was postponed "until further notice" on 8 November, and a league has run since 9 November (S7). Whether these events fix the anti-lead option: Unknown. Launch reviews are split. Some call it worse than private servers (S15); one says it feels like ijji (X8, excerpt only). [Single-source each; `STEAM`]
7. A statement from a ladder, a tournament organiser or recognised top players that names a reference build: Unknown. Searched in English, Korean, Japanese, Portuguese, Spanish and Vietnamese. No Reddit page was returned by any search.

## Reference version

`IJJI`, confirmed by Mustafa on 2026-11-13. It is read as ijji GunZ with its own hit registration, which is lead. Use `IJJI (1.0 client)` or `IJJI (1.5 client)` only where a claim depends on the client generation.

Reasoning, in the order `_conventions.md` sets:

1. Competitive consensus. There is none on a single build. The nearest thing to it is that players measure every other build against ijji.
2. Original international release. Taken literally this is `INT`, MAIET's 2005 beta. It never left beta, most players had left it by March 2007, and the one source that compares the two says the same rules apply (S3). A wiki page seen only as an excerpt calls it a very limited version with player-versus-player matches and basic items (X7). Almost nothing documents `INT` on its own. `IJJI` is the first full international service, and it is the build the dated English guide found describes (S3). On the evidence so far, choosing `IJJI` over `INT` changes the label and not the content.
3. Steam release. `STEAM` comes third and is recorded as a difference in each doc.

What the choice means for the other docs: each doc describes `IJJI`. Anti-lead on `PS`, the `KR-MS` rule sets and the `STEAM` changes go under "Version differences".

Three facts to keep in mind when using it:

- The ijji service moved to Aeria in 2012 and Aeria closed it in 2013. `IJJI` can be checked only through period guides, period footage and private-server recreations.
- The `L15` source is the closest code to `IJJI`: it has a build for NHN USA. It is still not the ijji client. The copy that can be read has one maintainer's changes in it, and the ijji service ran the older client for more than four years before it (S1, S49).
- `STEAM` is an official build that can be opened today (S6). It is also still changing: hit detection, dash input and sword input were all patched between October and December 2026 (S37).

## Importance to audience

- Lead versus anti-lead: Essential to the feel. It is the build difference veterans argue about most, and both sides tie it to how much movement and aim are worth (S11).
- Sword cancels being present, above all block directly after slash: Essential to the feel. When the Korean plan to remove it became known, a player doubted anyone would play a version without the game's famous exploits (S14), and the developer promised to keep K-style (S10).
- Block that stuns the attacker: Essential to the feel. Where it fails on `STEAM`, a reviewer calls block "entirely useless" (S15).
- Shotgun damage per build: Nice to have. Steam players compare it with ijji in two separate threads (S16, S80), but no one ties it to whether the game still feels like GunZ.
- Frame-rate effects: not rated. One ijji player's memory (S52) is the only opened player report.
- Regional differences between `KR`, `JP`, `BR` and `IN`: not rated. No player discussion was found.

## Open questions

Checks that need a running game are parked since 2026-12-30: Mustafa does not run `STEAM` for now, so they wait for clips, screenshots or posts by other players.

1. Which service did the `L10` source come from, the one Refined Gunz builds on? Forum posts tie two sets of server files to Brazil (S73, S74), not the source. Check: the first posts of the RaGEZONE thread for the 2007 source, which did not open (X3). Read only.
2. Did ijji's own change of client on 24 February 2011 alter any movement, cancel or weapon rule? Code of both generations says no; no player report was found either way. Check: ijji footage of the same technique from before and after that date.
3. Did MAIET ever ship and withdraw a K-style fix (C2)? Three posts say so and give three different periods. S93, a Korean wiki, says no patch was ever aimed at K-style. None of the four names a source. Check: a notice or news post of the time that announces the fix or its return.
4. What did the Korean relaunch ship, what do its channels do, and does it still run beside `STEAM` (C5)? S93 answers the first two and names no source; the board posts say the reverse. Check: the three Korean board posts (X2).
5. What did the `STEAM` anti-lead values between 0 and 100 do, what is the default now, and does the option cover slashes? Check: a screenshot of the room options with the tooltip.
6. What is the `STEAM` tick rate, and what was it before (N10)? Check: ask in the official Discord's developer-notes channel.
7. Which techniques behave differently on `STEAM` than on `IJJI` (C6, C7, C16, M6)? Text cannot settle this. Check: film slash range, block stun at a known ping, one butterfly and one shotgun switch on `STEAM`, and compare with a period ijji clip.
8. How did frame rate change movement and cancels on `IJJI`, and did the limiter of May 2011 reach it (M4)? Check: on `STEAM`, film one dash chain at 60 and at 240 frames per second; for ijji, a screenshot of its options screen from 2011 or later.
9. When did `INT`, `IN` and `LATAM` shut down?
10. Did `INT` and `IJJI` differ in any rule in scope? Only S3 addresses it.
11. When did the 4th beta test run, and what did the third, fourth and final tests change? Check: the developer notes in the official Discord.
12. Does `STEAM` still send shots from client to client (N11)? A forum title and excerpt speak of a peer-to-peer combat layer in the Steam client (X3, excerpt only). Check: ask the developer in the Discord.
13. Do today's top competitive players name a reference build, and which anti-lead setting do `STEAM` tournaments use? Check: ask in the clan-war or ladder channels of the largest Discord servers, and record who said what.
14. Was any technique patched out of a MAIET-era build? One guide hints at Spawn Shot (C11). Check: open the GameFAQs guide (X14) and paste what it says about patches.
15. Do FxP GunZ and Freestyle GunZ change movement, spread or update rate? Check: their Discord rules and changelog channels.

## Sources

### Code

Read on 2026-12-26 from clones. No program in them was run. No file was read from start to end.

| ID | Repository | Build | Read for this doc |
|---|---|---|---|
| R1 | https://github.com/fxpgunz/gunz-1.0 at commit 4428be6 (14 May 2022) | `PS-RG` fork | Under src/: Gunz/ZGame.cpp (PostBasicInfo, OnPeerShot, OnPeerShot_Shotgun, OnPeerShot_Melee, CalcActualDamage), Gunz/ZMyCharacter.cpp (ProcessInput, CheckWall, WallJump2, UpdateLimit, OnTumble, GetGravityConst), Gunz/ZCharacter.cpp (UpdateVelocity, UpdateSpeed, UpdateHeight, GetMoveSpeedRatio, CheckValidShotTime), Gunz/ZItem.cpp (GetPiercingRatio), the constants in their headers, CSCommon/Include/Config.h and MBaseLocale.h, README |
| R2 | https://github.com/rafadsm/Gunz1.5 at commit 6a30fdd (16 Jul 2021) | `L15` mod | Under Stable/: the matching functions, plus CanISeeAttacker in Gunz/ZGame.cpp; every line that names a service (a search over Gunz, CSCommon, MatchServer and Locator); Gunz/Gunz.vcproj; CSCommon/MFeatureDefine.h and Include/MBaseLocale.h; RealSpace2.cpp (RSetFrameLimitPerSeceond); the frame-limit lines in Gunz/XML/USA/strings.xml |

Twelve core files of R1, among them ZMyCharacter.cpp, ZCharacter.cpp, ZGame.cpp and ZItem.cpp, are identical in Open GunZ (https://github.com/TriForceX/OpenGunZ, commit b46e3e1). R1 and Open GunZ therefore count as one source. R1 and R2 both descend from MAIET's code, so their agreement shows that a rule was not changed between generations. It is not two independent sources.

### Opened

| ID | Source | Build it describes | Used for |
|---|---|---|---|
| S1 | Wikipedia, "GunZ: The Duel". https://en.wikipedia.org/wiki/GunZ:_The_Duel | all but `LATAM` | Release dates, operators, peer-to-peer statement, closure, Masangsoft, Steam. It does not name NHN USA |
| S2 | MMOHuts, "GunZ: The Duel" review, published 15 Mar 2015. https://mmohuts.com/review/gunz-the-duel | `KR`, `IJJI`, `AERIA`, `BR`, `PS` | Private servers named. Its dates follow S1 |
| S3 | Kistrael, "Gunz the Duel: ijji Edition Guide" v0.9, 18 Mar 2007, mirror. http://dogecandy.com/walkthroughs/gunz-the-duel-2/ . Mustafa supplied the full text on 2026-12-26 | `IJJI`, `INT` | State of `INT` in 2007, same rules claim, lead shooting, NAT support, MAIET's stance, shotgun table |
| S4 | Refined Gunz README. https://github.com/Asunaya/refinedgunz | `L10`, `PS-RG` | 1.0 source, three netcode modes, update rate |
| S5 | Open GunZ README. https://github.com/TriForceX/OpenGunZ | `PS-IGZ` | Fork lineage of igunz.net |
| S6 | Steam store page, GunZ: The Duel. https://store.steampowered.com/app/3139440/GunZ_The_Duel/ | `STEAM` | Release date, developer, publisher |
| S7 | Steam community hub and news list, read 2026-11-13 and 2026-12-26. https://steamcommunity.com/app/3139440 and https://steamcommunity.com/app/3139440/allnews/ | `STEAM` | Patches of 9 and 16 Nov 2026, league format, postponed tournament |
| S8 | Masangsoft launch press release, on Games Press. https://www.gamespress.com/Legendary-Action-Shooter-GunZ-The-Duel-Returns-Launching-Globally-on-S . The copy on Game Developer first cited here now shows a list of releases | `STEAM` | Launch date and time, rebalance, equipment stats |
| S9 | Masangsoft press release, 1 Dec 2025, on Games Press. https://www.gamespress.com/GunZ-The-Duel-Announces-Second-Global-Playtest | `STEAM` | Second playtest: dates, tick rate, anti-lead setting, wall-run camera, mouse-wheel delay |
| S10 | PinoyTechSaga, 8 Jan 2025, relaying the developer's Discord notes. https://pinoytechsaga.blogspot.com/2025/01/gunz-new-updates-steam-release.html | `STEAM` | Anti-lead trade-off, engine kept, hitboxes, K-style kept |
| S11 | Steam discussion, "MUST DOs FOR MASANG", 6 Nov 2024 to 4 Feb 2025. https://steamcommunity.com/app/3139440/discussions/0/4637112519824028470/ | `IJJI`, `PS`, `STEAM` | Veterans on lead and anti-lead, original netcode |
| S12 | Steam discussion, "How Antilead works", 14 Sep 2026*. https://steamcommunity.com/app/3139440/discussions/0/563667940587736552/ | `STEAM` | Anti-lead slider, player test |
| S13 | Steam discussion in the GunZ 2 forum, "Is Anti-Lead an option?", 27 Feb 2014. https://steamcommunity.com/app/242720/discussions/0/558749190684404879/ | `IJJI`, `AERIA`, `PS` | No anti-lead on official servers, receiver-side registration |
| S14 | Steam discussion in the GunZ 2 forum, "Known Masangsoft plan for Gunz and Gunz 2", from 5 Jan 2016, pages 1, 2 and 4. https://steamcommunity.com/app/242720/discussions/0/458605578276300996 | `KR-MS`, `IJJI` | Two planned rule sets, second beta notes (post 59), a withdrawn K-style fix (post 28) |
| S15 | Steam reviews, top rated and negative, 13 to 19 Aug 2026*. https://steamcommunity.com/app/3139440/reviews/?browsefilter=toprated and https://steamcommunity.com/app/3139440/negativereviews/?browsefilter=toprated&filterLanguage=english | `STEAM` | Player reports on slash range, block stun, AP, hitboxes, private servers |
| S16 | Steam discussion, "ShotGunZ: The Duel...", page 3, 21 to 23 Aug 2026*. https://steamcommunity.com/app/3139440/discussions/0/587309530805829446/?l=english&ctp=3 | `STEAM` | Player claims on weapon values |
| S17 | Steam discussion, "I hope they fix the how easy it is to hack", 25 to 27 Sep 2025. https://steamcommunity.com/app/3139440/discussions/0/595161023680590106/?l=italian | `STEAM` | Peer-to-peer taken for granted by a player |
| S18 | RaGEZONE, Freestyle GunZ advertisement, 5 May 2013. https://forum.ragezone.com/threads/gunz-freestyle-gunz-gunz-1-5-anti-lead-24-7-online-no-lag-more.929466/ | `PS-FGZ` | 1.5 client, anti-lead and lead, creation year |
| S19 | igunz.net home page and news, notes of April and May 2025. https://igunz.net/ and https://igunz.net/news | `PS-IGZ` | Ranked queue, static spread |
| S20 | GunZ Guide on GitBook, "Lead & Anti Lead". https://gunz.gitbook.io/gunz-guide/how-to-play-gunz/combat-guide/lead-and-anti-lead | unclear | Lead distance |
| S21 | GunZ Wiki on Fandom, "K-Style". https://gunz.fandom.com/wiki/K-Style | unclear | Withdrawn fix claim |
| S22 | GunZ Wiki on Fandom, "GunZ: The Duel". https://gunz.fandom.com/wiki/GunZ:_The_Duel | `KR`, `INT`, `IJJI`, `JP`, `BR`, `IN`, `PS-M2O` | Regional versions and operators |
| S23 | StrategyWiki, "Korean-Style and Advanced Techniques". https://strategywiki.org/wiki/GunZ_The_Duel/Korean-Style_and_Advanced_Techniques | unclear | Checked for version notes; it has none |
| S24 | CritPoints, "Gunz 1 to 2", 11 Mar 2016. https://critpoints.net/2016/03/11/gunz-1-to-2/ | unclear; a proposed remake | Longer swap delay in a classic mode |
| S25 | gunz-online.net, anti-lead vote results, 22 Mar 2025. Site ownership not stated. https://gunz-online.net/gunz-the-duel-anti-lead-system-vote-results-are-in/ | `STEAM` | Poll numbers |
| S26 | Game*Spark, 30 Sep 2024. https://www.gamespark.jp/article/2024/09/30/145570.html | `STEAM`, `JP`, `KR-MS` | Korean service running in 2024 |
| S27 | 4Gamer, 21 Oct 2005. https://www.4gamer.net/news/history/2005.10/20051021160758detail.html | `JP` | Japanese official launch |
| S28 | MMO Culture, GunZ tag page. https://backend.mmoculture.com/tag/gunz | `KR`, `KR-MS` | Korean service 2004 to 2014, relaunch |
| S29 | COGconnected, 17 Sep 2025. https://cogconnected.com/?p=372320 | `STEAM` | Closed beta dates |
| S30 | WhyWolfie, GunZ-The-Duel archive index on GitHub. https://github.com/WhyWolfie/GunZ-The-Duel | `IJJI`, `KR-MS`, `L10`, `L15` | Existence of the 1.0 and 1.5 sources, installers under custom clients |
| S31 | Official site; gz.masanggames.com redirects to it. https://gz.ludenus.com/ . Read 2026-11-13; on 2026-12-26 it returned no text | `STEAM` | "Remastered" |
| S32 | RealGunZ, its own page on private servers. https://realgunz.net/guides/most-popular-active-private-servers-gunz-realgunz . Read 2026-11-13; server error on 2026-12-26 | `PS` | Anti-lead default, room tags |
| S33 | gunz.vn server info. https://gunz.vn/gunz/info | `PS` | Room tags, default HP and AP |
| S34 | Repost of emisand's source build guide, 20 Nov 2011. https://tutorialprivateserver.blogspot.com/2011/11/build-gunz-source-code.html | `L15` | 1.5 source release |
| S35 | Masangsoft press release, 2 Feb 2026, on Games Press. https://www.gamespress.com/GunZ-The-Duel-Joins-Steam-PvP-Fest-with-Third-Global-Playtest | `STEAM` | Third playtest |
| S36 | Steam discussion, 8 July 2026*, a player's repost of a message signed PD Max. https://steamcommunity.com/app/3139440/discussions/0/562535810309819785/ | `STEAM` | 4th beta test, final pre-launch test |
| S37 | Steam news posts of the game, 14 Aug to 22 Dec 2026, read through the store's event list. https://store.steampowered.com/events/ajaxgetadjacentpartnerevents?appid=3139440&count_before=0&count_after=100&l=english . Single posts: [24 Aug](https://store.steampowered.com/news/app/3139440/view/699899521489962436), [2 Nov](https://store.steampowered.com/news/app/3139440/view/719046160957835876), [3 Nov](https://store.steampowered.com/news/app/3139440/view/719046730650222719), [30 Nov](https://store.steampowered.com/news/app/3139440/view/719048701512780612), [7 Dec](https://store.steampowered.com/news/app/3139440/view/719049336226318524), [North America West, 14 Aug](https://store.steampowered.com/news/app/3139440/view/452201006698072265) | `STEAM` | Every patch in the table above but that of 9 Nov |
| S38 | PinoyTechSaga, questions and answers with PD Max, 14 June 2025. https://pinoytechsaga.blogspot.com/2025/06/gunz-duel-closed-beta-test-august.html | `STEAM` | Anti-lead planned as a room setting |
| S39 | GameMeca, 12 Dec 2003, in Korean. https://www.gamemeca.com/view.php?gid=46544 | `KR` | Closed beta dates |
| S40 | GameMeca, 12 Feb 2004, in Korean. https://www.gamemeca.com/view.php?gid=47473 | `KR` | Open beta date |
| S41 | Inven, interview with MAIET's chief executive, 1 Feb 2012, in Korean. https://www.inven.co.kr/webzine/news/?news=41890 | `KR` | Service start, paid items |
| S42 | GameMeca, 28 Oct 2004, in Korean. https://www.gamemeca.com/view.php?gid=51854 | `KR` | Simpler defence controls |
| S43 | GameMeca, 30 Nov 2004, in Korean. https://www.gamemeca.com/view.php?gid=52362 | `KR` | Charge and charged slash added |
| S44 | Ruliweb, repost of the closing notice, 14 July 2014, in Korean. https://m.ruliweb.com/pc/board/1003/read/1455113 | `KR` | End of service |
| S45 | The Games Daily, 15 July 2009, in Korean. http://www.tgdaily.co.kr/news/articleView.html?idxno=140772 | `KR` | Peer to peer, named as something GunZ 2 would replace |
| S46 | GameMeca, 14 Mar 2016, in Korean. https://www.gamemeca.com/view.php?gid=1035784 | `KR-MS` | Service date |
| S47 | RaGEZONE, "K-GunZ Is back", 5 Jan 2016. https://forum.ragezone.com/threads/k-gunz-is-back-start-ripping.1090255/ | `KR-MS` | First test dates |
| S48 | Kyunghyang Games, 19 Nov 2026, in Korean. https://www.khgames.co.kr/news/articleView.html?idxno=310492 | `STEAM` | Korean access on the same servers |
| S49 | RaGEZONE, "GunZ 1.5 Update - Ijji (Phase 1)", 24 to 26 Feb 2011. https://forum.ragezone.com/threads/gunz-1-5-update-ijji-phase.730768/ | `IJJI (1.5 client)` | Date and content of ijji's 1.5 update |
| S50 | OnRPG, interview with ijji's project manager, undated, almost four years after Nov 2006. https://www.onrpg.com/news/gunz-the-duel-interview-getting-better-with-time/ | `IJJI` | Duel Tournament and Survival before 1.5, start in Nov 2006 |
| S51 | RaGEZONE, "MAIET finally added a FPS limiter to GunZ", 31 May 2011. https://forum.ragezone.com/threads/maiet-finally-added-a-fps-limiter-to-gunz.753613/page-2 | unclear | Frame limiter |
| S52 | RaGEZONE, "GunZ Challenge ProMode", post 8, 4 Sep 2013. https://forum.ragezone.com/threads/gunz-challenge-promode-early-wip.955742/ | `IJJI` | Slowing the client on ijji |
| S53 | WorthPlaying, 24 July 2012, Aeria press release. https://worthplaying.com/article/2012/7/24/news/86631-aera-games-integrates-three-ijji-games-titles | `AERIA` | Move to Aeria |
| S54 | RaGEZONE, closing notice of Aeria quoted by a player, 3 May 2013. https://forum.ragezone.com/threads/gunz-is-closing-down-r-i-p.929104/ | `AERIA` | Closing date |
| S55 | Neowin forum, 2 to 8 June 2005. https://www.neowin.net/forum/topic/327291-gunz-the-duel/ | `INT` | First beta |
| S56 | Dengeki Online, 30 Sep 2005, in Japanese. https://dengekionline.com/data/news/2005/9/30/dd234144e49dbc9daef46d8bfc741f5d.html | `JP` | Open beta date, operator |
| S57 | 4Gamer, 1 Aug 2008, in Japanese. https://www.4gamer.net/games/012/G001225/20080801054/ | `JP` | End of the Netmarble service, licence to GameOn |
| S58 | 4Gamer, 17 Dec 2008, in Japanese. https://www.4gamer.net/games/012/G001225/20081217037/ | `JP (GUNZWEI)` | Start of GUNZWEI |
| S59 | 4Gamer, 26 Aug 2010, in Japanese. https://www.4gamer.net/games/012/G001225/20100826009/ | `JP (GUNZWEI)` | End of GUNZWEI |
| S60 | Japanese GunZ player wiki, last changed 5 Sep 2007. https://w.atwiki.jp/gunzwiki/pages/21.html . Gun pages, read on 2026-12-30: https://w.atwiki.jp/gunzwiki/pages/39.html (revolver), and pages 42 (machine gun) and 43 (shotgun) of the same wiki | `JP` | Lead, distance to aim ahead; HP shares |
| S61 | GameVicio, 20 June 2011, quoting Level Up!, in Portuguese. https://www.gamevicio.com/noticias/2011/06/depois-de-5-anos-the-duel-br-chega-ao-fim/ | `BR` | End of service |
| S62 | MAIET news page, in Korean. https://www.maiet.co.kr/news/ | `BR`, `IN` | Contract with Level Up! of 11 Nov 2005, Indian closed beta |
| S63 | AnimationXpress, 22 June 2006. https://www.animationxpress.com/games/level-up-announces-india-launch-of-gunz-the-duel/ | `IN` | Launch announcement |
| S64 | Foros Perú, 27 Jan 2012 to 27 Jan 2013, in Spanish. https://www.forosperu.net/temas/kaybo-lanza-gunz-ultra.283926/ | `LATAM` | Open beta, still running a year later |
| S65 | Perú21, original date not shown, in Spanish. https://peru21.pe/cheka/videojuegos/lanzan-servidor-oficial-gunz-20752-noticia/ | `LATAM` | "el único servicio oficial en Latinoamérica" |
| S66 | GunZ Wiki on Fandom, "GunZ versions". https://gunz.fandom.com/wiki/GunZ_versions | all but `KR-MS` and `STEAM` | Latin America, Philippines, GameOn |
| S67 | GameIndustry.ph, 3 Sep 2026. https://www.gameindustry.ph/article/gunz-the-duel | none | No Philippine release |
| S68 | FxP GunZ listing, member since 22 Oct 2021. https://private-server.ws/details/fxpgunz1/ | `PS-FXP` | Base, lead and anti-lead |
| S69 | FxP GunZ Discord invite, read 2026-12-26. https://discord.com/invite/fxp-gunz-872399821909159966 | `PS-FXP` | Member count |
| S70 | elitepvpers, advertisement for GunZ: The Last Duel, 20 Feb 2016. https://www.elitepvpers.com/forum/private-server-advertising/4001367-m2o-gaming-network-launches-gunz-last-duel-ijji-replica-original-contents.html | `PS-M2O` | 1.5 source, lead style, ijji replica |
| S71 | Steam discussion in the GunZ 2 forum, 5 Mar 2021 to 9 Nov 2024. https://steamcommunity.com/app/242720/discussions/0/3109144584157869248/ | `PS-M2O` | Players on lead, anti-lead and likeness to ijji |
| S72 | APEX: The Duel, home page, dated 8 Oct 2026. https://playapextheduel.com/ | `PS` | Server-side hit checks |
| S73 | RaGEZONE, thread on the June 2007 server files, 23 July 2008. https://forum.ragezone.com/threads/gunz-13-june-2007-full-server-files-client-xiao-s-runnable-rev5.437736/ | `L10` | Tied to the Brazilian service |
| S74 | RaGEZONE, thread on the July 2008 server files, post 146, 3 Jan 2010. https://forum.ragezone.com/threads/gunz-21-july-2008-full-server-files.632968/page-8 | `L10` | October 2007 files tied to Level Up! Brazil |
| S75 | RaGEZONE, thread on 1.5 files, 22 Nov 2011. https://forum.ragezone.com/threads/maiet-gunz-files-10-26-11-gunz-1-5-09-only.796789/ | `L15` | Credit to NHN USA, "09" client |
| S76 | RaGEZONE, thread on the fuller 1.5 repository, 2 Oct 2021. https://forum.ragezone.com/threads/gunz-1-5-complete-source-repo.1200915/ | `L15` | "Summer of 2011", earlier leak held one branch |
| S77 | tl.net, "Accidents, GunZ: The Duel, and StarCraft II", undated, comments of May 2010. https://tl.net/forum/starcraft-2/124399-accidents-gunz-the-duel-and-starcraft-ii | unclear | Withdrawn fix claim, no source given |
| S78 | MMOBomb, MAIET's answers on GunZ 2, 19 Nov 2011. https://www.mmobomb.com/news/gunz-2-some-answers-and-trailer-revealed | GunZ 2, on the first game | MAIET on K-style |
| S79 | Steam discussion in Portuguese, reply of 18 Aug 2026*. https://steamcommunity.com/app/3139440/discussions/0/801220136404020809/ | `STEAM` | "maioria do trafego é p2p" |
| S80 | Steam discussion, post of 14 Sep 2026*. https://steamcommunity.com/app/3139440/discussions/0/587309829717010274/ | `STEAM`, `IJJI` | Shotgun damage against ijji |
| S81 | Steam discussion on the shotgun switch, 9 Aug 2026*. https://steamcommunity.com/app/3139440/discussions/0/591812126801383161/ | `STEAM` | Conflicting player reports |
| S82 | GunZ Brasil, butterfly guide, 22 Aug 2026. https://gunz.com.br/en/guides/butterfly/ | `STEAM` | Sequence unchanged |
| S83 | Steam discussion, "Cant recoil < 40 ping", 21 Oct 2026*. https://steamcommunity.com/app/3139440/discussions/0/564797239535478133/ | `STEAM` | No stun below 40 ping |
| S84 | Clan forum, "ijji official gunz tournament", 30 Sep to 14 Oct 2007. https://magicians.forumotion.com/t133-ijji-official-gunz-tournament | `IJJI` | 16-team tournament |
| S85 | Clan forum, ijji tournament of April 2009. https://magicians.forumotion.com/t363-ijji-gunz-clan-tournament-april-2009 | `IJJI` | Format and rules |
| S86 | GunZ Brasil, 1 Oct 2026. https://gunz.com.br/en/news/clan-battle-season-1-expert-champion | `STEAM` | First clan tournament |
| S87 | Steam discussion, 28 Aug 2026*. https://steamcommunity.com/app/3139440/discussions/0/580554765071872900/ | `STEAM` | Anti-lead called a room setting |
| S88 | Wikipedia, "Ijji". https://en.wikipedia.org/wiki/Ijji | `IJJI`, `AERIA` | July 2012 transfer |
| S89 | Electronic Times, 16 July 2005, in Korean. https://m.etnews.com/200507160004 | `KR` | Slash shot, half step and butterfly taught in the press |
| S90 | 4Gamer, reader review, 2 Nov 2006, in Japanese. https://www.4gamer.net/review/rev_con/gunz/gunz.shtml | `JP` | Slash shot and butterfly |
| S91 | Ultima Ficha, 7 Aug 2018, in Portuguese. https://ultimaficha.com.br/2018/08/07/gunz-the-duel-a-k-a-the-duel-no-brasil-e-seus-eternos-orfaos-frustrados/ | `BR` | K-style on the Brazilian service |
| S92 | Sina Games, 18 July 2011, in Chinese. http://games.sina.com.cn/y/n/2011-07-18/1041514460.shtml | none | Licence for Taiwan, Hong Kong and Macau |
| S93 | NamuWiki, "건즈 더 듀얼" (GunZ: The Duel), in Korean, page last edited 8 Dec 2026. https://namu.wiki/w/%EA%B1%B4%EC%A6%88%20%EB%8D%94%20%EB%93%80%EC%96%BC . Mustafa supplied the full text on 2026-12-30. It names no sources for what is used here | `KR`, `KR-MS`, `LATAM` | K-style under MAIET, early slash-shot bug, channels and dates of the relaunch, browser port |

### Not opened, seen as search excerpts only

These refused the fetch. Do not file them in `references/sources.md` until someone has opened them. X9, X10 and X11 of the first version have been opened since and are now S35, S88 and S70. X1 is now S93.

| ID | Page | What the excerpt said |
|---|---|---|
| X2 | Masangsoft Korean board posts: gz.masanggames.co.kr/GZ_BOARD5/1529266, www.masanggames.co.kr/GZ_BOARD3/1686267, nx.masanggames.co.kr/GZ_BOARD3/2826060 | Which channel allows steps, reload shot in each channel |
| X3 | RaGEZONE threads: "[STEAM GUNZ] Steam GunZ Private Server Developement Blog" and the release thread of the 2007 source behind Refined Gunz | Peer-to-peer combat layer in the Steam client; origin of the 1.0 source |
| X4 | Universe GunZ forum, thread 2346 (now redirects to the home page) | Frame-rate advice of 250 and 333 |
| X5 | International GunZ on X, 3 Apr 2020. https://x.com/iGunZTheDuel/status/1246198794120843264 | Lead and anti-lead both supported |
| X6 | A 2007 copy of the Wikipedia article (xenorr.blogspot.com) and Wikipedia's talk archive 2 | `INT` start February or June 2005, ijji closed beta dates |
| X7 | GunZ Wiki on Fandom, "North-American GunZ" | `INT` described as a very limited version |
| X8 | Steam reviews not shown on the opened page | A review saying it feels like ijji |
| X12 | RealGunZ K-style guide; gunz.com.br reload shot guide | Frame-rate advice |
| X13 | PinoyTechSaga, 2017, on International GunZ | Avenger damage 12 to 11 |
| X14 | GameFAQs, GunZ The Duel FAQ by sulfre | Spawn Shot "may or may not have been patched"; reload shot described as a later discovery |

Could not be opened at all, with no usable excerpt: the MMOFury interview of 2008 cited by Wikipedia, the Neoseeker copy of S3, the FxP GunZ website, the RaGEZONE advertisement for FxP GunZ, the Freestyle GunZ update threads of 28 Sep 2020 and 6 Nov 2024, and the rulebook of the `STEAM` clan tournament.

### Excluded

gunz-the-duel.wiki, gunztheduel.online and the ExitLag blog. They read as generated search-engine pages, give no sources, and one dates the Steam launch to early 2026 against the store page's 13 August 2026. The first gives 12 May 2026 as the end of the 4th beta test; that date was not used.

### Searched and not found

- A patch note or statement from MAIET, NHN USA or Aeria that changed movement, cancels, hit registration or weapon timing on an English-language service. Searched for: ijji GunZ patch notes, Aeria GunZ patch notes, K-style nerf, reload shot patched, slash and block patched, spawn shot.
- A patch or statement on K-style from the Korean service. Searched in Korean for step, slash shot and butterfly patches, rollback and developer interviews.
- A description in text of rule differences between the 1.0 and 1.5 clients.
- An official statement that `STEAM` is or is not peer to peer, a tick-rate number, and the meaning of the anti-lead values.
- Dates and changes of the 4th beta test, and change lists for the third and final tests. Searched in English, Korean, Japanese and Portuguese.
- What the released `KR-MS` service did with block after slash and swap delay, a firm account of its channels (C5), and whether it has closed.
- A competitive body or top player naming a reference build.
- Shutdown dates for `INT`, `IN` and `LATAM`.
- Official services in mainland China, Vietnam, Thailand, Indonesia, Malaysia, Singapore, Turkey, Russia, Germany, France or Spain.
- Lead or anti-lead on `KR`, `BR`, `IN`, `KR-MS` and `LATAM`.
