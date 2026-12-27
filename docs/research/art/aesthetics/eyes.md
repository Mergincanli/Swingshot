# Eyes (Genshin Impact)

Status: Established. The drawing of the eye holds on seven characters in viewer sheets. Which parts are separate pieces of geometry is Sourced: two people who opened the models describe it, and none of our own views is large enough to show it. In-game, one still shows eyes, and only their colour could be read.

Checked on: Amber, Xilonen, Clorinde, Navia, Zhongli, Wriothesley, Valeriy. Four women and three men, adult builds only.

Candidates taken in: C4, C15.

This doc covers the opening, lashes, lids, white, iris, pupil and highlights, how they are built, and hair that falls in front of the eye. Where the eyes sit on the face, the brows and the blush are in [Face construction](face-construction.md). Light and shadow on the face are in [Face shading](face-shading.md).

Left and right in this doc are as the viewer sees them, not the character's own.

## Production brief: Blender

These rules cover the model and its textures. There is no rule yet for how light changes the eye, or for hair in front of it.

1. Shape the eye opening about a third as high as the eye is wide, and stay between a fifth for a half-closed look and just under a half for the roundest eye.
2. Set the iris and the white back behind the opening as a surface of their own, separate from the face skin.
3. Model the upper lash as a thick, near-black strip that covers the top of the iris and ends in a point or a wing at the outer corner.
4. Give most women one upward spike on that strip, between a third and a half of the way in from the outer corner, and leave it off men.
5. Float one or two thin crease lines just above the lash as strips of their own.
6. Paint the lower lid onto the face texture as a short line or a few small marks, with any coloured accent near the outer corner, and do not close the eye with a full dark line.
7. Paint a grey band across the white directly under the upper lash.
8. Paint the iris darkest at the top and brightest at the bottom, for example `#2E5C87` running to `#ADDAE3`, and mark the pupil as a small upright shape instead of a round black disc.
9. Model one or two highlights per iris as small, flat, hard-edged shapes just in front of it, in white or one bright tint, using a dot, an oval, a star or a crescent.
10. Place the highlights by hand after mirroring the face, so that each sits on the same side in both eyes as the viewer sees them.

Sources for this brief:
- Separate parts in rules 2, 3, 5 and 9, and the painted lower lashes in rule 6: [a Blender study of one of miHoYo's own free models](https://blog.tenp-kukan.com/10741/). Highlights as geometry in rule 9: [a frame capture of the mobile build](https://habr.com/en/articles/874866). All other rules rest on our character docs.
- The two colours in rule 8 are viewer readings from Navia, not in-game values.
- Texture Paint: [Blender Manual, Texture Paint introduction](https://docs.blender.org/manual/en/latest/sculpt_paint/texture_paint/introduction.html)
- Mirroring: [Blender Manual, Mirror Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/mirror.html)
- Both manual pages were opened for the character docs in November 2026. They now refuse automated reading, so they were not opened again for this doc.

## Production brief: Three.js / WebGPU

The model and textures are authored elsewhere. These rules cover what the runtime must keep intact. There is no rule yet for how light changes the eye, or for hair in front of it. Whether the highlights dim in shade is not known, so rule 2 may change once in-game shots show it.

1. Take the iris gradient, the pupil, the grey band on the white and the lower lid marks from the base-colour maps, and set `colorSpace = SRGBColorSpace` on those maps.
2. Draw each highlight as its own small mesh with a `MeshBasicMaterial` and no `envMap`, so that neither the lights nor the camera change its shape.
3. Add the highlight meshes to the same parent as the iris with `add()`, and never compute their position from the camera or a light.
4. Do not add a specular highlight, an environment map or any other reflection to the iris material.
5. Do not make the second eye by giving a group that contains highlights a negative scale, because that moves each highlight to the opposite side.
6. Set `polygonOffset` on the highlight material, with a negative factor and negative units, if the highlight flickers against the iris.
7. Draw the upper lash and the crease lines from the supplied meshes, and do not generate them with an edge-detection pass.

Sources for this brief:
- Highlights as geometry in rule 2: [a frame capture of the mobile build](https://habr.com/en/articles/874866) and [a Blender study of one of miHoYo's own free models](https://blog.tenp-kukan.com/10741/). Lash and crease meshes in rule 7: the second of these.
- Texture colour space: [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html) and [three.js docs, Texture](https://threejs.org/docs/pages/Texture.html)
- Unlit material: [three.js docs, MeshBasicMaterial](https://threejs.org/docs/pages/MeshBasicMaterial.html)
- Parenting: [three.js docs, Object3D](https://threejs.org/docs/pages/Object3D.html)
- Depth offset: [three.js docs, Material](https://threejs.org/docs/pages/Material.html)

## What holds

Finding: The eye is a flat graphic shape with one heavy line. A thick dark lash band crosses the top, the lower lid is almost open, and the iris runs from dark at the top to its brightest tone at the bottom. This holds on all seven characters. [doc: amber, axis 3] [doc: xilonen, axis 3] [doc: clorinde, axis 3] [doc: navia, axis 3] [doc: zhongli, axis 3] [doc: wriothesley, axis 3] [doc: valeriy, axis 3]

Where separate highlights can be seen, on the four women, each iris has one or two. They stay in place from three camera angles, and both eyes carry them in the same place. [doc: amber, axis 3] [doc: xilonen, axis 3] [doc: clorinde, axis 3] [doc: navia, axis 3]

Per character:

Opening, lashes and lids. "Opening" is the height under the lash divided by the width of the eye.

| Character | Opening | Outer end of the upper lash | Upward spike | Crease lines | Lower lid | Evidence |
|---|---|---|---|---|---|---|
| Amber | Not recorded | Pointed wing | One, a third of the way in | One | Thin, short line; outer edge orange-red | [doc: amber, axis 3] |
| Xilonen | 0.35 | Spiky wing | One, near the middle | One | Thin teal line with small spikes at the outer corner; violet tint below | [doc: xilonen, axis 3] |
| Clorinde | About a third | Short point | None | One | Two or three small dark marks; no line | [doc: clorinde, axis 3] |
| Navia | 0.45 | Pointed wing | One, a third of the way in | One | Short dark line at the outer end | [doc: navia, axis 3] |
| Zhongli | About a third | Point | None | Two | Red-orange mark along the outer half | [doc: zhongli, axes 2 and 3] |
| Wriothesley | About a third | Short point | None | Two | None recorded | [doc: wriothesley, axis 3] |
| Valeriy | About a fifth | Long pointed wing | None | One | None recorded | [doc: valeriy, axis 3] |

Iris, pupil and highlights. "Size" is the width of the iris in our largest view. It shows how much could be seen.

| Character | Size | Iris, top to bottom | Pupil | Separate highlights | Evidence |
|---|---|---|---|---|---|
| Amber | 35 px | Dark red-brown, orange, bright yellow patch; darker ring at the edge | Small dark upright mark | Two: white dot at upper right, smaller pink oval at upper left | [doc: amber, axis 3] |
| Xilonen | 20 px | Dark blue-green, bright yellow-green; scalloped border between them | Upright slit | One: white dot at top centre | [doc: xilonen, axis 3] |
| Clorinde | 17 px | Dark indigo, brighter violet ring, pink band | Not observable | One: white crescent at bottom centre | [doc: clorinde, axis 3] |
| Navia | 20 px | Dark blue, pale cyan; dark blue ring at the edge | Pale oval with a dark U-shaped line under it | Two: white four-point star at left, small cyan oval at upper right | [doc: navia, axis 3] |
| Zhongli | 14 px | Dark red-brown, orange, bright yellow | Not observable; small pale mark at the centre | None can be made out | [doc: zhongli, axis 3] |
| Wriothesley | 13 px | Dark to mid blue, pale blue crescent | Dark and upright | None can be made out | [doc: wriothesley, axis 3] |
| Valeriy | 12 px | Dark violet, pale lilac crescent | Not observable | None can be made out | [doc: valeriy, axis 3] |

Range:
- **Opening.** From about a fifth on Valeriy to 0.45 on Navia. Four of the six measured characters sit at about a third. [doc: valeriy, axis 3] [doc: navia, axis 3]
- **Lash colour.** Near-black in most cases. On Xilonen the band is red-brown on the inner half and dark teal on the outer half. Navia has red-brown strokes over the inner half, and Amber a red-brown tint at the outer corner. [doc: xilonen, axis 3] [doc: navia, axis 3] [doc: amber, axis 3]
- **Colour at the lower lid.** Three characters have a coloured line or mark there, mostly toward the outer corner. It is warm on Amber and Zhongli, and teal and violet on Xilonen. [doc: amber, axis 3] [doc: zhongli, axis 2] [doc: xilonen, axis 3]
- **White of the eye.** A grey or grey-lilac band under the lash on the four women; described as greyer under the lash on Zhongli and Wriothesley. [doc: amber, axis 3] [doc: xilonen, axis 3] [doc: clorinde, axis 3] [doc: navia, axis 3] [doc: zhongli, axis 3] [doc: wriothesley, axis 3]
- **Bottom of the iris.** The brightest tone is a patch or a wide area on Amber, Xilonen, Navia and Zhongli, and a narrow band or crescent along the lower rim on Clorinde, Wriothesley and Valeriy. [doc: amber, axis 3] [doc: xilonen, axis 3] [doc: navia, axis 3] [doc: zhongli, axis 3] [doc: clorinde, axis 3] [doc: wriothesley, axis 3] [doc: valeriy, axis 3]
- **Side of the highlights.** Only Amber and Navia can show whether highlights are mirrored, because theirs sit off-centre. On both they are not mirrored. The larger one sits at the right on Amber and at the left on Navia, so the cast does not share one light side. [doc: amber, axis 3] [doc: navia, axis 3]
- **Hair in front of the eye.** In the viewers, a lock hides part of one eye on Clorinde and on Wriothesley, and fringe locks fall across Valeriy's eyes. [doc: clorinde, axis 2] [doc: wriothesley, axis 2] [doc: valeriy, axis 2] A viewer does not show what the game's renderer does there.

Colour values are viewer readings. Neither viewer is a reference for brightness, as recorded in [references/viewers.md](../references/viewers.md). In the one in-game still where the irises can be read, Amber's are yellower than in either viewer. [shot: ingame-front] [doc: amber, axis 3]

| Part | Colour | Saturation, value | Evidence |
|---|---|---|---|
| Navia, iris top | `#2E5C87` | 66%, 53% | [doc: navia, axis 10] |
| Navia, iris bottom | `#ADDAE3` | 24%, 89% | [doc: navia, axis 10] |
| Navia, cyan highlight | `#3CDAF1` | 75%, 95% | [doc: navia, axis 10] |
| Navia, lash band | `#23252E` | 24%, 18% | [doc: navia, axis 10] |
| Navia, red-brown lash strokes | `#624340` | 35%, 38% | [doc: navia, axis 10] |
| Clorinde, iris top | `#31316E` | 55%, 43% | [doc: clorinde, axis 3] |

On Navia the iris gets much lighter and much less saturated toward the bottom, while the hue moves only from blue to cyan. [doc: navia, axis 10]

Exceptions:
- **The spike.** Clorinde and the three men have none. It is common on the women seen so far, not a rule for the game. [doc: clorinde, axis 3] [doc: zhongli, axis 3] [doc: wriothesley, axis 3] [doc: valeriy, axis 3]
- **The white.** Valeriy's reads grey throughout, so no band can be told apart. [doc: valeriy, axis 3]
- **The men's highlights.** Not observable, which is not a break. Their irises are 12 to 14 px wide in our views, and the smallest iris that shows a highlight is 17 px. [doc: zhongli, axis 3] [doc: wriothesley, axis 3] [doc: valeriy, axis 3] [doc: clorinde, axis 3]

## How it is made

The developer says:
- Nothing was found on how Genshin's eyes are built or lit. Five press reports of the 2021 talk and a transcript of the console rendering talk do not mention them. [official: S9]
- On hair and eyes, one line in the patch notes for version Luna V, February 2026. A bug fix says that, after switching to the character Nefer, her hair texture could briefly show wrongly "where her bangs overlap with her eyebrows and eyelashes". [official: S6] So on at least one newer character, that overlap is something the game handles. The note does not say what it should look like.
- Background only, not about Genshin. In a 2018 talk on its other work, miHoYo said that ordinary cartoon models leave the white empty and sink the pupil inward. Its own method there was a round eyeball with refraction and a light pattern inside the iris. [official: S8] It must not be used to describe Genshin.

Recreations do:

People who opened a model or a frame:
- In the mobile build, the highlights in the eyes are geometry, 18 triangles each. The same author found hair and eyes together on one texture sheet, and marked that as odd. [breakdown: S1]
- One of miHoYo's own free models, studied in Blender, has these parts. The upper lash is a separate object, and the lower lashes are only painted. The line of the double eyelid is an object that floats slightly off the skin. The eye is sunk inward and fairly deep, a glossy white object overlaps it, and the highlights are a separate mesh. [breakdown: S2] The page does not name the character. Its author suspects that some effects made for the game were removed from the free model.
- The same page says matching parts such as the two irises seem to share one place on the texture. [breakdown: S2]
- In miHoYo's free model of the Raiden Shogun, the material of the iris uses the hair's texture file. [community: S3]
- HoyoToon, which works from the game's own material settings, tells its users to separate the eyes from the hair material before using one of its features. [breakdown: S4, G1] That agrees with the two points above on hair and eyes sharing a texture.
- HoyoToon also has a switch for glowing eyes, off by default. It finds the eye area through one channel of the shading texture. [breakdown: S4, G1] Whether the game uses it, and on whom, is unverified.

People who rebuilt the look:
- One leaves the eyes and brows out of the light calculation and treats them as shaded, because lighting them looked bad. The author describes their own rebuild, not the game. [breakdown: S5]
- The two recreations cited most in our docs say nothing about eyes. [breakdown: S10, S11]

Our reading: separate highlights would explain why they are not mirrored even if both irises share one picture. [inferred]

Disagreements:
- **Painted or modelled highlights.** Until 2026-12-26 our seven character docs and their briefs took the highlights, the upper lash and the crease line for paint, because the highlights do not move with the viewer's camera. [inferred] The two sources that opened the models say geometry. [breakdown: S1, S2] Our observation fits both. A mark that stays put is not calculated from the camera, but it can be paint or a small fixed mesh. Their copies are the mobile build and a free model, not the PC or console game. A close-up of one eye from the front and from a steep side angle would settle it: a separate piece shifts against the iris, and paint does not.
- **Whether light changes the eye.** S5 leaves it out. In HoyoToon, no light rule for the eye other than the glow was found in the parts read, so there the eye seems to be shaded like hair. [breakdown: S4, G1] Neither shows what the game does. The same face in sun, in shade and at night would settle it.
- **Hair in front of the eye.** A fan article says many early characters have a solid fringe that hides the eyes, and that newer ones let the eyes show through, with Skirk as an early example. It gives no evidence. [community: S7] The patch note on Nefer fits this but does not confirm it. [official: S6] The Japanese player wiki says that Skirk and Dahlia, released together, are the first with see-through hair, and that up close the eyes and brows show through it. It gives no source. [community: S12] One close-up each of an early and a recent character with hair over an eye would settle it.

## Sources

- S1. [Pavel Kornev on Habr, frame capture of the mobile build](https://habr.com/en/articles/874866), 2025, in Russian. Run in an emulator at maximum quality. Game version not stated.
- S2. [tenp-kukan, a free Genshin model opened in Blender to study how it is built](https://blog.tenp-kukan.com/10741/), 2026-11-24, in Japanese. One model, which the page says miHoYo released in October 2020. Read as text; its pictures were not seen.
- S3. [Yahoo! Chiebukuro, question on editing the eye texture of the Raiden Shogun's free model](https://detail.chiebukuro.yahoo.co.jp/qa/question_detail/q10278917515), April 2023, in Japanese. The best answer names the texture file.
- S4 (G1). [HoyoToon, source code of its Genshin shader](https://github.com/Melioli/HoyoToon). Its settings come from files taken out of the game. Facts only, in our own words; nothing copied. Parts read on 2026-12-26, not all of it. Labelled G1 as in the [rendering report](../references/reports/2026-12-26-character-rendering.md).
- S5. [himoqiuhan, recreation of Genshin character rendering](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html), 2023, in Chinese.
- S6. [Icy Veins, patch notes for version Luna V](https://www.icy-veins.com/genshin-impact/news/genshin-impact-luna-v-released-patch-notes/), 2026-02-24. Reproduces HoYoverse's text. A [Chinese copy](https://cg.163.com/static/content/699e5a9c059a5a48b7a9486f) carries the same fix.
- S7. [Topuplist, how character models changed from version 1.0 to 7.0](https://topuplist.com/blogs/detail/genshin-impact-character-model-evolution-version-1-0-to-7-0), 2026-08-26. A fan article on a top-up shop's site, with no named author and no sources.
- S8. miHoYo's 2018 talk on its other work: [write-up on GameRes](https://www.gameres.com/807345.html), in Chinese, and [slides](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd), slide 28. Background only.
- S9. Silent on eyes. Reports of the 2021 talk: [Famitsu](https://www.famitsu.com/news/202107/23228135.html), [4Gamer](https://www.4gamer.net/games/486/G048621/20210724002/), [Youxi Putao on Sohu](https://www.sohu.com/a/480331378_204824), [GameLook](http://www.gamelook.com.cn/2021/07/448744/) and [Inven](https://m.inven.co.kr/webzine/wznews.php?site=genshin&l=246468&p=5&idx=259636). Console talk: [transcript on GameRes](https://www.gameres.com/876921.html).
- S10. [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader). Opened for this topic and silent on it.
- S11. [Adrian Mendez, "Genshin Impact Character Shader Breakdown (Unity URP)"](https://adrianmendez.artstation.com/projects/wJZ4Gg). Opened for this topic and silent on it.
- S12. [Japanese Genshin wiki, Skirk](https://wikiwiki.jp/genshinwiki/%E3%82%B9%E3%82%AB%E3%83%BC%E3%82%AF), in Japanese. Written by players; it gives no source for the claim.
- Character docs: [amber.md](../characters/amber.md), [xilonen.md](../characters/xilonen.md), [clorinde.md](../characters/clorinde.md), [navia.md](../characters/navia.md), [zhongli.md](../characters/zhongli.md), [wriothesley.md](../characters/wriothesley.md), [valeriy.md](../characters/valeriy.md).
- Viewer limits: [references/viewers.md](../references/viewers.md).

Tool documentation is listed under each brief.

## Open questions

1. Are the highlights, the upper lash and the crease line separate pieces on the PC and console versions too? One eye in close-up, from the front and from a steep side angle, would show it.
2. Do Zhongli, Wriothesley and Valeriy have separate highlights? A face close-up with an iris at least 35 px wide would show it.
3. How does the eye change in shade and at night, and do the highlights dim with it? The same face in sun, in shade and at night would show it.
4. Do the highlights move with the iris when a character looks aside? A short clip of an idle animation would show it.
5. Does hair hide the eye, or does the eye show through? One early and one recent character with hair over an eye would show it. Clorinde and Wriothesley would do for the early side.
6. How large are the iris and the highlights against the opening, and how high is Amber's opening? The character docs do not record it. The existing viewer sheets would be enough to measure it.
7. Do characters from version 7.0 on have a different eye? Valeriy is the only one here, from one viewer at 12 px.
