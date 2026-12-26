# How Genshin Impact Renders Its Characters

miHoYo has explained two of the five topics in public: the shadow on the face, and part of how shadows and shadow colours work on characters. For outlines, hair highlights and rim light, no statement by miHoYo about Genshin Impact was found. What is known there comes from one frame-capture article, one public project that works from the game's own material settings, and people who watched the game closely.

Date: 2026-12-26. Covers what the renderer adds to playable characters: face shading, hair highlights, shadow colour, self-shadowing, outlines and rim light. It describes Genshin Impact only.

## Short answers

"Reachable now" is the status an aesthetics doc could claim today under the rules of the synthesis skill. None can be Established, because that needs in-game shots of three or more characters. The two stills on file show one character, Amber.

| Topic | Candidate | What the sources support | Weakest point | Reachable now |
|---|---|---|---|---|
| Face shading | C3, mask half | A hand-made mask sets the shape of the face shadow for each light direction, instead of the model's own surface. The developer says so. | Nobody describes what a high or low sun does to it | Sourced |
| Hair highlights | C17 | The shapes are painted. The painted marks limit a highlight that the game calculates live. | No source watched the highlight move, or go into shade | Sourced, thinly |
| Shadow colour | C9 | Each character has its own shadow colours, with a warm set for day and a cool set for night. The surroundings also change them. | Seen in-game on one character | Sourced |
| Self-shadowing and shade | C10 | In 2020 and 2021 players saw no self-shadows and no half-shaded figures. The developer's talk and later versions point the other way. | The sources disagree on the core of it | Emerging |
| Outlines | C11 | A second, slightly swollen copy of the model draws the line. Its colour is set per material. | Whether thickness changes with distance has not been watched | Sourced |
| Rim light | C12 | An even strip along the silhouette, found by comparing depth on screen, not by surface angle | Which sides it appears on, and whether it needs direct light | Sourced for the method, Emerging for the behaviour |

## 1. How to read this report

Every source has a letter that says how its author knows. The letter matters more than the number.

| Letter | How the author knows | Fits the art tag |
|---|---|---|
| D | miHoYo said it about Genshin, directly or in a press report of a talk | `[official]` |
| M | miHoYo said it about other work. Background only, never proof for Genshin | none for Genshin |
| C | Someone captured and opened a frame of the running game | `[breakdown]` |
| G | A public project whose settings are filled from the game's own material files | `[breakdown]`, see the caution below |
| W | Someone watched or played the game and described it | `[breakdown]` or `[community]` |
| R | Someone rebuilt the look. Shows a method that works, not what the game does | `[breakdown]` |

- **Every page cited here was opened.** The quotes were read again on 2026-12-26. Pages were read as extracted text, so pictures and videos inside them were not seen.
- **Translations are ours.** The original words are given where the wording matters.
- **Caution on G1.** The HoyoToon project works from material files taken out of the game. The author of C1 also took models and textures out. No game file was opened, extracted or copied for this report. Facts from that project are described in our own words and always carry the label G1, so they can be removed as a group if they are not wanted.
- G1 also contains additions of its own, made for other uses. Its logic is treated as strong only where a second source says the same.
- Sentences starting with "Reading:" are this report's own conclusion, not a source's.

## 2. Face shading

**The developer on Genshin.**
- Ordinary shading does not give a good result on the face, so the team made its own shadow mask that works from the light's direction. [D1]
- Artists set the mask information by hand for light from the front, the left and right, and behind, so the expression reads well in every situation. [D2, D4]
- Artists control the shape of the shadow for any light direction. [D3]
- One report calls it a "bold light map" needed to make the face look good. [D1]
- A bug fix in version 2.5 names "the shadow effect on the Raiden Shogun's face", so the face shadow is its own effect. [D9]
- A bug fix in version 5.7 says Escoffier's nose highlight could display wrongly "under shadowed lighting conditions". So at least her nose has a separate highlight that depends on shade. [D10]

**miHoYo on other work.** In 2018 the studio's method was simpler: a mask stored on the model's points made the shading on the face weaker. No direction-dependent mask is mentioned. [M1, M2] Reading: the mask described in 2021 looks like a later method.

**Game data.**
- The face has its own shadow texture, separate from the body's shading textures. [G1]
- The mask compares only the horizontal direction of the light with the direction the head faces. For light from the other side the texture is mirrored. [G1]
- The edge is almost hard by default, with a setting to soften it. [G1]
- Blush is stored as a mask on the face. Since version 3.0 or shortly after, certain faces also have a separate mask for a tinted nose. [G1]

**Watching.**
- The face shadow is not made by bending the surface directions of the model. A light map shifts and mirrors as the light turns. [W1]
- The yellow and red bands that skin and hair show at the shadow edge are missing on the face. [W1]
- The area under the eye is not in shadow, and light from one side makes no extra shadow on the other side of the face, unlike in Guilty Gear. [W6]
- A 2020 analysis describes the face as ignoring the model's surface directions in favour of an image. [W3]

**Rebuilds.** The three that explain their face shadow use a horizontal-only, mirrored mask. With the light behind the head, one of them makes the face fully shaded. [R1, R2, R3]

**Where sources disagree.** Not on the method. The one gap is height: no source says whether a high sun changes the face shadow. The rebuilds assume it does not.

**What an in-game shot must show.**
- The same face lit from the front, from each side and from behind (shot 1).
- The same side light with a high and a low sun (shot 2).

## 3. Hair highlights

**The developer on Genshin.** Nothing found. None of the five press reports of the 2021 talk mentions hair highlights. [D1, D2, D3, D4, D5]

**miHoYo on other work.**
- In 2018 the studio described a highlight that slides along the strands as the light and the camera move, built from two layers with noise. It was for real-time films and future games. [M1, M2]
- Two miHoYo patents filed on 2020-06-01, before Genshin's release, describe cartoon hair highlights. The position comes from the light, the view and the model's upward direction. The shape comes from a width setting and the hair's texture layout, with optional noise. A second patent stores smoothness, offset and colour curves for each strand type in a texture. Neither names a game. [M3, M4]
- Reading: the patents show the studio had such a method. They do not show that Genshin uses it. The next two groups describe something simpler.

**Game data.**
- No highlight made only for hair was found in the parts of this project that were read. Hair uses the same highlight as cloth. [G1]
- That highlight depends on both light and camera. One channel of the shading texture sets its strength, and another cuts its shape with a hard edge. [G1]
- In this project the non-metal highlight is not switched off in shade. Only the metal highlight is weakened there. [G1] Whether the game does the same is unverified.

**Watching.** The shine marks are painted into the hair texture. They also act as a mask for what looks like a highlight calculated live. The author worked with a character model and textures that miHoYo released for free. The page does not say whether the marks move or fade. [W1]

**Rebuilds.** Several rebuilds use the painted marks to limit a standard light-and-camera highlight. They disagree on which texture channel holds shape and which holds strength. [R1, R2, R3, R4]

**Where sources disagree.** The patents calculate the shape; the game data and W1 paint it.

Reading: a painted mask read differently by two viewers would explain why one viewer draws crisp white marks and the other draws none, as recorded under C17. This is not proven.

**What an in-game shot must show.** Hair from two camera heights and after a quarter turn, first in sun, then in shade (shot 6). If the marks stay in place and only appear or fade, they are painted. If they slide along the hair, they are calculated.

## 4. Shadow colour

**The developer on Genshin.**
- The darkness of shadows changes with the colour of the surroundings, and the artist's preference can also be applied. [D1]
- The colour of the darker areas can be adjusted to the surroundings and to the artist's taste. [D3]
- The step from light to shadow can be tuned by hand for each material and light strength. [D3]
- Characters and scenery are drawn by separate pipelines, so a character keeps its look, including shadow tones that take the background into account. [D2, D4]
- When the ambient light changes, the character's brightness changes with it. [D3]

**miHoYo on other work.** The 2018 talk says shading made only of lighter and darker values looks dirty in the shadows, so each shading layer gets its own colour. [M2]

**Game data.**
- Shadow colours come from a small colour strip per character. It has a warm set for day and a cool set for night, with one row per material, up to five materials. [G1]
- Without the strip there are two plain shadow colours per material, one for day and one for night. [G1]
- A painted mask fixes some places as always lit or always shaded. The areas between react to the light. [G1]

**Watching.**
- Shadow colour strips are used "for each character". Daylight and night look clearly different. [W1]
- On Noelle's hair there is a faint yellow band on the lit side of the shadow edge and a faint red band inside the shadow. [W1]
- The edge is slightly soft, not razor hard, and a thin extra band of another colour runs along it. [W2]
- An extra transition colour sits at the boundary. Painted shadow areas stay visible in dark places too. [W3]

**Rebuilds.** One describes ten rows: five warm for day and five cool for night. [R1] Another uses the same layout. [R4] A third says body and hair have separate strips, and that the number of bands differs: on Ganyu, five for the body and four for the hair. [R3]

**Where sources disagree.** Only on the number of rows, which may differ per character.

Our own docs add one case: on Amber's white boots in dim light, the shadow is shifted in hue and not just darker. [doc: [amber, axis 10](../../characters/amber.md)]

**What an in-game shot must show.** One pose in sun, in shade and at night (shot 5), close enough to sample both sides of a shadow edge on skin, cloth and hair.

## 5. Self-shadowing and standing in shade

These are two separate questions. Candidate C10 joins them.

**Question 1: does a character cast shadows on itself?**

| Says no | Says yes, or points that way |
|---|---|
| "Characters have no self-shadow at all" ("原神人物完全没有自阴影"). Mainly on a phone, version 1.0, October 2020. [W3] | On PS5 the team "made significant upgrades to character shading", so that characters show more detailed real-time shadows at different times and places. October 2021. [D7] Unity's own interview says only "better character shading". [D8] |
| "In almost all cases" a model and its accessories cast no shadow on itself. Mona's hat brim and Ganyu's arm are the examples. June 2021. [W1] | Changing PC settings from low to high changed "the shadows, reflected on the character's face". But these screenshots are from before release. [W7] |
| Shadows are not applied to characters. Captured on the mobile build, published January 2025. [C1] | A separate pass draws the fringe's shadow on the face, faint and black, with a day and a night colour. [G1] Its match with the game is unverified. |

The console talk adds a soft stand-in: a contact shade calculated from simple capsules around the limbs and torso. The stated reason is that a character standing in the shade of a mountain or building has no contrast with its surroundings, and seems to float. [D6]

Reading: "no self-shadow" is best supported for the 2020 and 2021 versions and for mobile. For PC and PS5 today it is open.

**Question 2: can a character be half in shade?**

| Says no, the whole figure switches | Says yes, or points that way |
|---|---|
| "Even when standing on the edge of a shadow, it is not partially cast on the character." [W1] | When Eula walks under a tree, dappled shade moves over her body ("斑驳的树影会在她身上流徙"). [D3] |
| In shade the lit result is dropped at once, so the lit and unlit sides look the same. [W3] | Special shading lets a tree's shadow fall on a walking character. [D2] |
| The light on a character jumps at a shadow's edge, with a visible delay when moving fast. [W4] | |
| The whole character gets darker when it enters a shadow ("он целиком уменьшает свою яркость"). [C1] | |
| The change is sudden, with no half-shaded state. Probably from video of 2019, before release. [W5] | |

The press reports describe the same tree demonstration in four different ways: dappled shade on the body [D3], a tree's shadow falling on the character [D2], a tree's influence inside the character's own shadow [D4], and simply that a character must look different under a tree and in the sun [D5]. The recording of the talk would settle what was shown. It was found but not watched: [GDC on YouTube](https://www.youtube.com/watch?v=-JFyAdI_rO8).

Reading: both can be true if trees are a special case and buildings are not. Nobody has said so.

**Night and dark places.** Before version 4.0, faces stayed clearly lit even in pitch darkness, according to one article. [W10] A 2020 analysis also says characters stay quite bright in dark places. [W3] Version 4.0 added global illumination, a setting for bounced light. No source says what it changed on characters.

**Settings.** At the lowest shadow quality only a round shadow remains under the feet. From low upwards the shadow follows the light. PC, version 2.4. [W8]

**What an in-game shot must show.** An arm or hat brim between the sun and the body (shot 3). A figure standing across a building's straight shadow edge, then under a tree (shot 4).

## 6. Outlines

**The developer on Genshin.** Nothing found on character outlines in the five press reports. One mentions line treatment, but for trees. [D4]

**miHoYo on other work.** The 2018 talk draws character outlines with a back-facing copy of the model. The model's points control the width, and the width is corrected for distance. For hair, an outline colour per material is listed. An image-based outline is described as suited to scenery. [M1, M2]

**Capture.** In the mobile build, a slightly swollen copy of the character is drawn after its colours, to make the ink outline ("для создания ink-обводки"). This is the only direct look at the game's own drawing steps. [C1]

**Game data.**
- There are up to five outline colours, one per material. The final line can also mix in a darkened version of the surface colour under it. [G1]
- Width is stored on the model's points. Newer files can add a width texture, supported in the project since October 2024. On the face, one channel of the face texture scales the width. [G1]
- Width is adjusted at three distances and for the camera's field of view. [G1]
- Reading: with the project's default values, the line stays about equally thick on screen up to a middle distance and gets thinner beyond it. These are the project's defaults, not confirmed game values.

**Watching.**
- All characters have "a thin, dark outline", and some materials tint it slightly to match their own colour. [W1]
- Only characters have outlines; other objects do not. Probably seen in video from before release. [W5]
- At a render resolution of 0.6 the lines get thicker and the eyelid line breaks. "Character dynamic resolution" makes outlines and curves smoother. [W9, W11]

**Rebuilds.** Four of the rebuilds push out a copy of the model. In three of them the vertex colour's alpha channel sets the width. Each author chose their own way to handle distance. [R1, R2, R3, R5] W2 uses an image-based outline instead, but never says the game does.

**Where sources disagree.** Less than our docs suggest. The two recreations cited so far use different methods, but only W1 describes the game. The capture supports W1.

Our own docs add one case: Amber's line is dark wine, warm brown and dark brown, never black. [doc: [amber, axis 6](../../characters/amber.md)]

**What an in-game shot must show.** One pose close and far at the same settings (shot 7). Line colour on skin, hair, cloth and metal, from a sharp close-up at high render resolution.

## 7. Rim light

**The developer on Genshin.** Nothing found on characters in the five press reports. One mentions rim highlights, but for clouds. [D1]

**miHoYo on other work.** The 2018 talk uses a different kind of rim, based on the angle of the surface to the camera. Shade and painted occlusion mask it. [M2] It should not be used to describe Genshin.

**Capture.** The mobile capture does not mention a rim light. [C1] It is unverified whether mobile has one.

**Game data.**
- "Genshin Impact uses a screenspace effect for its main set of rim lights." [G1]
- The project keeps two versions, which its authors describe as based on the game as of 1.5 and as of 4.0 and later. [G1] If that is right, the rim changed between those versions, and older descriptions may be out of date.
- In the newer version depth is compared only to the left and right, never up or down. The strength follows the light, with separate settings for a front and a back rim. The colour is a strongly brightened version of the surface colour, multiplied by the light's colour. [G1]
- In the older version each material has its own rim colour. [G1]

**Watching.**
- The rim is "on both sides of the object", does not follow the shape of the mesh, and has "an even thickness". [W1]
- It comes from two depth readings at a fixed distance left and right. Its strength depends on the direction of the direct light. The author worked this out from the look and had not captured a frame. [W3]
- It is a "white outline around the character like in most Animes". [W2]

**Rebuilds.** Three compare depth on screen. [R2, R3, R5] One uses a surface-angle rim instead, but says the game seems to use the depth method. [R1]

**Where sources disagree.**

| Point | One side | Other side |
|---|---|---|
| Sides | Both sides, with no mention of the light [W1] | Strength depends on the light's direction [W3, G1] |
| Colour | White [W2] | Brightened surface colour [G1] |

Our own docs add one case: on Amber's white boots, a lighter strip shows on the same side of both boots. The other side was not sampled. [doc: [amber, axis 5](../../characters/amber.md)] White boots cannot separate a white rim from a brightened surface colour.

Reading: if depth is compared only left and right, then the top of the head and the tops of the shoulders should have no rim. One shot can test that.

**What an in-game shot must show.** A dark-clothed figure against a dark background, lit from one side, with both edges and the top of the head visible. Then the same in shade and at night (shots 5 and 8).

## 8. Things that affect all five topics

- **Platform.** PC and console use one rendering pipeline and mobile uses another. [D6] The only frame capture is of the mobile build. [C1] It cannot prove what PC shows.
- **How characters are drawn.** The developer says forward rendering, where each object is lit as it is drawn. [D3] The mobile capture shows characters shaded in a later pass over the image. [C1] A 2020 analysis of PC says forward, by inference. [W4] The platforms may differ.
- **Point lights.** In the mobile capture, lamps and similar lights do nothing to characters. [C1] The developer says real-time lights affect characters. [D1, D3]
- **Version.** Most descriptions are from 2020 and 2021. Since then came PS5 character shading (2021), global illumination (4.0), character dynamic resolution (4.4) and a visual upgrade for new characters (7.0). [D7, W10, W11, D12]
- **Version 7.0 matters for our set.** The official notice speaks of better visuals for new characters. Older ones are not mentioned. [D12] A broadcast in April 2026 said of upcoming characters that the style stays and the visuals get a large upgrade, and that artists adjust many light effects and texture details one by one, or paint them by hand. [D11] Reading: Valeriy came in 7.2 and the other six are older, so he may follow different rules.
- **Output colour.** Many of the game's art assets rely on a hue shift caused by the final brightness curve. [D6] The talk does not say this about characters. Colours sampled from a screenshot may differ from the texture for this reason.

## 9. What this means for docs already in the repo

Nothing was changed. These are points for whoever updates them next.

| Where | Point |
|---|---|
| C4, painted eye highlights | The mobile capture found eye highlights made as small separate geometry, 18 triangles each. [C1] The candidate says they are painted. |
| C9 | Developer evidence exists and is not cited yet: shadow strength and colour follow the surroundings and the artist's taste. [D1, D3] |
| C10 | It joins two questions that have different evidence. The developer reports challenge the "not partly" half. [D2, D3] |
| C11 | Gains a second source for a colour per material. [G1] |
| C12 | "Even-width" is supported. [W1] Which sides, and the link with light direction, are open. |
| Outline disagreement in [painted-lines-and-fold-shapes.md](../../aesthetics/painted-lines-and-fold-shapes.md) | One of the two sources describes the game and the other only its own rebuild. [W1, W2] |
| Same doc, question about line width with distance | The game's files hold a texture for detail lines whose thickness changes with distance. [G1] This may be the extra line system that doc asks about. |
| Every use of Adrian Mendez as a source | About the game itself the page claims three things: a slightly soft shadow edge, a thin extra shadow band of another colour, and a white edge around the character. The rest is the author's own method. [W2] |

## 10. In-game shots that would settle the most

Eight setups. Three characters are needed for Established. Clorinde and Navia wear hats, which suits shot 3. A short clip answers shots 4 and 6 better than stills.

With each one, record: game version, platform, graphics preset, shadow quality, render resolution, anti-aliasing, global illumination, character dynamic resolution, and the in-game time.

| Shot | Setup | Settles |
|---|---|---|
| 1 | Face close-up in clear sun: lit from the front, the left, the right and behind | Face mask, mirroring, hard edge, missing colour bands |
| 2 | Side-lit face at noon and with a low sun | Whether light height matters |
| 3 | Hat brim or raised arm between the sun and the body | Self-shadow |
| 4 | Standing across a building's straight shadow edge; then under a tree, moving slowly | Half shade, and whether trees are a special case |
| 5 | Same place and pose in sun, in shade and at night | Shadow colours, day and night sets, rim and highlights in each |
| 6 | Hair close-up at eye height, from above and after a quarter turn, in sun and then in shade | Painted or calculated highlight |
| 7 | Full body close and far, same settings | Outline width with distance |
| 8 | Dark-clothed figure against a dark background, lit from one side | Rim on which sides, its colour, and the top of the head |

If only two are possible, take 4 and 5. They touch four of the five topics.

Shot 3 is worth repeating on mobile, or at the lowest and highest shadow quality, because the sources differ most by platform there.

## 11. Not found

Searched in English, Chinese, Japanese, Korean and Russian.

- Any statement by miHoYo on outlines, hair highlights or rim light in Genshin.
- A frame capture of the PC or console version that could be opened.
- Anyone describing how the hair highlight behaves when the camera turns or in shade.
- Anyone measuring outline width against distance in play.
- Whether brows or eyes show through the fringe.
- What the subsurface scattering setting does to skin. One guide says it is hard to notice in normal play. [W8]
- What rain, water or coloured region light does to outlines or rim.

**Could not be opened:** Zhihu, which holds many of the best-known Chinese analyses; several CSDN articles, two of which appear to be frame captures; and a third miHoYo patent on cartoon light and shadow, CN107749077B. A press piece also mentions a miHoYo patent on [drawing outlines](https://cloud.tencent.com/developer/news/659874). It was not found, and it would be the first developer evidence on outlines.

## Sources

**D. miHoYo on Genshin**
- D1. [Famitsu, report of the GDC 2021 talk by Haoyu Cai](https://www.famitsu.com/news/202107/23228135.html), 2021-07-23, Japanese
- D2. [4Gamer, report of the same talk](https://www.4gamer.net/games/486/G048621/20210724002/), 2021-07-24, Japanese
- D3. [Youxi Putao on Sohu, translation of the same talk](https://www.sohu.com/a/480331378_204824), 2021-07-29, Chinese
- D4. [GameLook, report of the same talk](http://www.gamelook.com.cn/2021/07/448744/), July 2021, Chinese
- D5. [Inven, report of the same talk](https://m.inven.co.kr/webzine/wznews.php?site=genshin&l=246468&p=5&idx=259636), 2021-07-23, Korean
- D6. [Zhenzhong Yi, console rendering talk, slides](https://image.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi), and a [Chinese transcript on GameRes](https://www.gameres.com/876921.html)
- D7. [GamesRadar, the miHoYo team on the PS5 version](https://www.gamesradar.com/genshin-impact-on-ps5-was-built-almost-entirely-from-the-ground-up/), 2021-10-28
- D8. [Unity blog, interview with Zhenzhong Yi on PS5](https://blog.unity.com/de/games/explore-the-immersive-world-of-genshin-impact-with-next-gen-performance-on-playstationr5). Says only "better character shading"
- D9. [Gematsu, version 2.5 patch notes](https://www.gematsu.com/2022/02/genshin-impact-version-2-5-update-now-available), February 2022
- D10. [Sportskeeda, version 5.7 patch notes](https://www.sportskeeda.com/esports/genshin-impact-5-7-patch-notes-new-characters-events), June 2025
- D11. [Arca.live, player transcript of broadcast remarks on upcoming characters](https://arca.live/b/genshin/168681672), 2026-04-24, Korean. The transcript does not name the version
- D12. [AUTOMATON, official notice for version 7.0](https://automaton-media.com/articles/newsjp/20260709-454122/), 2026-07-09, Japanese

**M. miHoYo on other work**
- M1. [Jack He, Unite Tokyo 2018, slides](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd). The title names Honkai Impact 3rd. The slides name no game for the character part
- M2. [GameRes, write-up of the same talk in Beijing](https://www.gameres.com/807345.html), Chinese. The title names Honkai Impact 3rd. The text says the character methods are for real-time animation or next-generation games and were used in two music videos
- M3. [Patent CN113763526B, hair highlights](https://patentimages.storage.googleapis.com/3f/a8/28/15c5555f7c32f0/CN113763526B.pdf), filed 2020-06-01, Chinese
- M4. [Patent CN113763527A, hair highlights](https://patentimages.storage.googleapis.com/f3/fd/f2/05ad78c86df89b/CN113763527A.pdf), filed 2020-06-01, Chinese

**C. Frame capture**
- C1. [Pavel Kornev on Habr](https://habr.com/en/articles/874866), 2025-01-20, Russian. Mobile build in an emulator at maximum quality. The PC build could not be captured. Game version not stated

**G. Game data**
- G1. HoyoToon, a public shader project: [guide to its Genshin shader](https://github.com/Melioli/HoyoToon/wiki/Using-the-Genshin-Shader) and [source code](https://github.com/Melioli/HoyoToon), read at commit d9e5ca2 of 2026-08-10. Parts of the shader were read, not all of it

**W. Watching the game**
- W1. [Ben Ayers (bjayers), "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), 2021-06-04. Same text as the [ArtStation page](https://bjayers.artstation.com/blog/category/5) already cited in our docs
- W2. [Adrian Mendez, "Genshin Impact Character Shader Breakdown"](https://adrianmendez.artstation.com/projects/wJZ4Gg). Mostly the author's own rebuild
- W3. [flashyiyi on Sohu](https://www.sohu.com/a/425444242_667928), October 2020, Chinese. Version 1.0. The author says they had not captured frames themselves
- W4. [2401DEM on Sohu](https://www.sohu.com/a/425988362_667928), 2020-10-19, Chinese. PC at maximum quality. The pipeline is inferred
- W5. [liangz0707, guesses about how Genshin is made](https://liangz0707.github.io/whoimi/blogs/GameAnalysis/%E7%B1%B3%E5%93%88%E6%B8%B8%E5%8E%9F%E7%A5%9E%E7%BB%86%E8%8A%82%E5%AE%9E%E7%8E%B0%E7%8C%9C%E6%B5%8B.html), Chinese. From low-resolution video. Image names suggest June 2019
- W6. [Yuzu on Qiita](https://qiita.com/Yuzu_Unity/items/d9379bd91445693c41a7), 2021-05-02, Japanese
- W7. [HoYoLAB, comparison of low and high PC settings](https://www.hoyolab.com/article/15008). Screenshots from before the final closed beta ended
- W8. [sttty, PC graphics settings for version 2.4](https://sttty1022.com/blog/genshin_graphic_2_4/), Japanese
- W9. [genlab, graphics settings](https://genlab.moe/genshin/graphic-setting/), dated 2025-03-15, Japanese
- W10. [Tencent News, global illumination in version 4.0](https://news.qq.com/rain/a/20230906A01H1J00), 2023-09-06, Chinese
- W11. [trivia.k-oshiro, character dynamic resolution](https://trivia.k-oshiro.com/2024/02/02/genshin-character-modeling/), 2024-02-02, Japanese. Added in version 4.4

**R. Rebuilds**
- R1. [ShaderJoy on Juejin](https://juejin.cn/post/7207631397094948920), Chinese. The author says they did not take the game's shader apart
- R2. [himoqiuhan](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html), 2023-12-07, Chinese
- R3. [yuilu](https://yuilu.github.io/posts/44076.html), Chinese
- R4. [KallkaGo on Juejin, highlights and shadow colours](https://juejin.cn/post/7384629198130151463), Chinese
- R5. [KallkaGo on Juejin, outline and rim light](https://juejin.cn/post/7551614404133126190), Chinese
