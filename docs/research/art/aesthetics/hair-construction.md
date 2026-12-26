# Hair construction (Genshin Impact)

Status: Established. The finding is on the shape side: the cap, the pointed locks and the painted strand lines show on all seven characters in viewer sheets. Only Amber's hair has been compared with in-game stills. One part is weaker than the rest: see-through hair on some newer characters rests on player reports alone. On its own that part would only be Emerging, the lowest of the three status levels.

Checked on: Amber, Xilonen, Clorinde, Navia, Zhongli, Wriothesley, Valeriy. Adult builds only.

Candidates taken in: C5. The painted marks of C17 are described here as shapes. What light does to them is not covered here; it belongs to the hair highlights doc, `aesthetics/hair-highlights.md`, which is being written at the same time.

How to read the tags: "viewer A" and "viewer B" are the two model viewers behind our sheets, described in [references/viewers.md](../references/viewers.md); "axis 4" is the hair section of a character doc; C numbers are entries in [_candidates.md](_candidates.md). Left and right are the character's own. Colour values are viewer readings. In-game colours read darker and more saturated on the one character checked.

## Production brief: Blender

1. Copy the scalp faces of the head, enlarge them slightly and smooth them into one cap, with a parting where the locks separate.
2. Give the head one main outline, such as hanging, swept up into points or lying flat, and break it with a short tuft or one stray lock where the style allows.
3. Build each lock from a curve that has a flat, closed profile as its bevel object, scale the end points down with Alt+S until the tip is a sharp point, and convert it to a mesh.
4. Lay a few pointed locks over the forehead, large and flat or long and thin, about four to seven where the hair hangs forward, and let one of them fall between the eyes, over one eye or across the nose.
5. Split loose hair at the sides and back into about eight to twelve thick locks with tips that flick outward or hook round, and on long hair leave the mass above them undivided.
6. Give a tail, a braid or a ringlet its own geometry: a few long tapered clumps for a tail, crossed strands for a braid, and a wide ribbon wound into an open spiral with a pointed end for a ringlet.
7. Unwrap every lock as a straight strip running the same way, then paint a few thin lines on the base-colour texture, darker than the lock, along its length and where two locks meet, and leave out single hairs.
8. Give the hair one flat base colour, and vary it only in large steps: from root to tip, with the tip more saturated (`#4F3F3F` to `#634C44` for a slight shift, `#534C4A` through `#866044` to `#E39847` for a strong one), or by painting whole locks in a second tone (`#4C5E7F` beside `#464A60`).
9. End every lock in a hard, fully opaque point, and keep the fringe as its own object, because eyes and brows are reported to show through it on some newer characters.
10. Paint pale highlight marks, if any, as short shapes with jagged ends in one row round the crown or across the fringe, and put them on a separate image instead of the base-colour texture.

Sources for this brief:
- Cap copied from the head, curve with a bevel object, converting before joining: [CG Cookie, "How to Model Hair in Blender"](https://blog.cgcookie.com/posts/how-to-model-hair-in-blender/). A general tutorial; it says nothing about Genshin.
- Alt+S on the end points for pointed tips: [Roblox developer forum, "How to make Hair in Blender"](https://devforum.roblox.com/t/how-to-make-hair-in-blender/480098). A general tutorial; it says nothing about Genshin.
- Each lock unwrapped on its own, all in the same direction: [80 Level, "How To Create Dynamic Wuthering Waves-Style Hair In Blender"](https://80.lv/articles/how-to-create-dynamic-wuthering-waves-style-hair-in-blender). About another game's look; used here for the unwrapping only.
- Painting lines and colour on the texture: [Blender Manual, Texture Paint introduction](https://docs.blender.org/manual/en/latest/sculpt_paint/texture_paint/introduction.html).
- Highlight marks, rule 10: [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), where the marks are part of the character's texture and also limit a highlight. The separate image is our own choice, because our two viewers disagree on whether the marks belong to the base colour.
- Crossed strands for a braid and a wound ribbon for a ringlet, rule 6, and the straight strips in rule 7 are plain modelling advice. No source says how the game's artists do it.

## Production brief: Three.js / WebGPU

1. Render the cap and the locks as opaque meshes with `transparent = false` and `alphaTest = 0`, and do not use flat hair cards with see-through strand textures.
2. Give the hair its own textures, separate from skin and clothing, and use one material for closed locks and a second for open ribbons.
3. Set `colorSpace = SRGBColorSpace` on the hair's base-colour texture so the painted tones display as authored.
4. Take strand lines, root-to-tip colour and second-tone locks from the base-colour map, and do not generate any of them in the shader or with an edge-detection pass.
5. Set `anisotropy` on that texture above its default, so the thin strand lines stay clear on locks seen at a shallow angle.
6. Set `side = DoubleSide` on the material for ringlets and other open ribbons whose inside can be seen, and keep `FrontSide` on the one for closed locks.
7. Keep the fringe as its own mesh, and only for a look like Skirk's, from version 5.7, make an exception to rule 1 and give it a material of its own with `transparent = true` and an `opacity` slightly below 1.
8. Keep pale highlight marks in a separate texture, ready for whatever draws the highlight, and do not add them to the base-colour map.

Sources for this brief:
- Opacity, alpha test and sides: [three.js docs, Material](https://threejs.org/docs/pages/Material.html).
- Colour space and anisotropy: [three.js docs, Texture](https://threejs.org/docs/pages/Texture.html) and [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html).
- Separate hair textures, the reason for rule 2: [ShaderJoy on Juejin](https://juejin.cn/post/7207631397094948920) and [yuilu](https://yuilu.github.io/posts/44076.html), both rebuilds of the game's look, in Chinese.
- See-through fringe, rule 7: a player report on the [Japanese Genshin wiki, Skirk](https://wikiwiki.jp/genshinwiki/%E3%82%B9%E3%82%AB%E3%83%BC%E3%82%AF). How the game draws it is unknown. Plain `opacity` is a stand-in: it also lets overlapping locks and the forehead show through.
- Highlight marks, rule 8: [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), where the marks are part of the character's texture and also limit a highlight. The separate texture is our own choice, because our two viewers disagree on whether the marks belong to the base colour. Drawing the highlight is not covered here.

## What holds

Finding: Hair is a smooth cap with a small number of distinct locks on it, each ending in a sharp, opaque point. No single hairs are modelled on any of the seven: thin darker lines along the locks stand in for them. [doc: amber, axis 4] [doc: xilonen, axis 4] [doc: clorinde, axis 4] [doc: navia, axis 4] [doc: zhongli, axis 4] [doc: wriothesley, axis 4] [doc: valeriy, axis 4] The layout of Amber's locks matches the game from the front and from behind. [shot: ingame-front, ingame-back] [viewer: Amber A Front, Amber A Back]

Per character:
- Amber: long and hanging. Five to seven flat fringe locks, the central one forked and ending between the eyes. One mass to the shoulder blades, then eight to ten thick locks down to the belt, the outer ones flicking outward. A slight darker-to-lighter shift from crown to tip. [doc: amber, axes 1 and 4]
- Xilonen: wavy, to the top of the shoulder blades. Four or five swept fringe locks and ten to twelve curled clumps with hooked tips. Two braids round the back of the head and one thin turquoise and pink braid to the waist. [doc: xilonen, axes 1 and 4] The braids read as modelled, not painted. [inferred] Three colours from root to tip. [doc: xilonen, axis 4]
- Clorinde: four to six long, thin front locks to the collarbone, tips turned outward, and one that crosses the face. One long tapered tail of a few clumps to the hem of the skirt. One lock in a lighter blue. [doc: clorinde, axis 4]
- Navia: five or six large flat fringe locks and one long mass to the waist, ending in four large ringlets built as spiral ribbons with a hollow centre. One curled strand in front of each shoulder. One colour throughout. [doc: navia, axis 4]
- Zhongli: short, layered locks, a forked tuft at the crown, and one long thin tail from the nape to about hip level. Dark at the root, orange at the tip. [doc: zhongli, axis 4]
- Wriothesley: thick locks swept up and back, short at the sides, with two upright tufts at the back of the crown and one long lock over the left eye. Several whole locks in a lighter grey. [doc: wriothesley, axis 4]
- Valeriy: thin locks that lie close to the head, parted near the centre, short at the back. One colour as far as can be made out. [doc: valeriy, axis 4]

Range:
- Outline: hanging on Amber, Xilonen, Clorinde, Navia and Zhongli, swept up on Wriothesley, flat on Valeriy. [doc: amber, axis 4] [doc: xilonen, axis 4] [doc: clorinde, axis 4] [doc: navia, axis 4] [doc: zhongli, axis 4] [doc: wriothesley, axis 4] [doc: valeriy, axis 4]
- Number of locks, where counted: four to seven in the fringe on Amber, Xilonen and Navia, and four to six front locks beside the face on Clorinde; eight to ten at Amber's back, and ten to twelve round Xilonen's sides and back. [doc: amber, axis 4] [doc: xilonen, axis 4] [doc: clorinde, axis 4] [doc: navia, axis 4]
- Width of the locks: from thick on Amber, Xilonen and Wriothesley to thin on Clorinde and Valeriy. [doc: amber, axis 4] [doc: xilonen, axis 4] [doc: wriothesley, axis 4] [doc: clorinde, axis 4] [doc: valeriy, axis 4]
- Fringe and face: on six of the seven, at least one lock falls between the eyes, over an eye or across the nose. Xilonen's largest lock only points toward one eye. [doc: amber, axis 4] [doc: xilonen, axis 4] [doc: clorinde, axis 4] [doc: navia, axis 4] [doc: zhongli, axis 4] [doc: wriothesley, axis 4] [doc: valeriy, axis 4]
- Tips: they turn outward on Amber's outer back locks, Clorinde's front locks and Zhongli's side locks, and hook round on Xilonen. On Valeriy none flicks out far. [doc: amber, axis 4] [doc: clorinde, axis 4] [doc: zhongli, axis 4] [doc: xilonen, axis 4] [doc: valeriy, axis 4]
- Tufts at the crown: one on Xilonen and one forked tuft on Zhongli, two on Wriothesley. Amber has two small ones sticking out at ear level instead. [doc: xilonen, axis 4] [doc: zhongli, axis 4] [doc: wriothesley, axis 4] [doc: amber, axis 1]
- Length: the shortest hair ends at the nape, on Wriothesley and Valeriy; the longest ends at about the boot tops, on Navia. [doc: wriothesley, axis 4] [doc: valeriy, axis 4] [doc: navia, axis 4]
- Ties: tails and gathered back hair meet a visible fastening, a ribbon bow on Clorinde and Navia and a gem clasp on Zhongli. [doc: clorinde, axis 4] [doc: navia, axis 4] [doc: zhongli, axis 4]
- Colour, three ways. The numbers are hue, saturation and value, worked out from the hex readings in the character docs.
  - One colour: Navia, about `#D9C196` (39°, 31%, 85%), and Valeriy, about `#737683` (229°, 12%, 51%). [doc: navia, axis 4] [doc: valeriy, axis 4]
  - A second tone on whole locks: Clorinde, `#464A60` with one lock in `#4C5E7F`, which is more saturated (27% to 40%) and lighter (38% to 50%); Wriothesley, `#39393D` with several lighter grey locks that were not sampled. [doc: clorinde, axis 4] [doc: wriothesley, axes 4 and 10]
  - A change from root to tip: see the table. On all three the lower end is more saturated than the root, and the hue stays between red and yellow. Brightness follows no shared rule: it rises on Amber and Zhongli and ends lower than it began on Xilonen. [doc: amber, axis 4] [doc: xilonen, axis 4] [doc: zhongli, axis 4]

| Character | Root | Middle | Lower lengths or tip |
|---|---|---|---|
| Amber | `#4F3F3F` (0°, 20%, 31%) | Not sampled | `#634C44` (15°, 31%, 39%) |
| Xilonen | `#CAC3B5` (40°, 10%, 79%) | `#DBC285` (43°, 39%, 86%) | `#A86929` (30°, 76%, 66%) |
| Zhongli, tail | `#534C4A` (13°, 11%, 33%) | `#866044` (25°, 49%, 53%) | `#E39847` (31°, 69%, 89%) |

- Fur: where it was looked at closely it is built the same way, from a few large pointed shapes and no fine fur: Xilonen's ears and tail and Wriothesley's collar. [doc: xilonen, axis 4] [doc: wriothesley, axis 4]

Pale marks, as shapes only. A viewer is not evidence for the game's highlight, so this table says what each viewer draws and nothing more.

| Character | phoshco sheet (A) | Games Fashion Archive captures (B) |
|---|---|---|
| Amber | No hard-edged marks; a soft pale band across the back of the head, read as the viewer's own lighting | No hard-edged marks |
| Xilonen | Not recorded | A yellow triangle over a pale diamond on the right of the fringe, and a row of five at the back of the head. They may be ornaments |
| Clorinde | A row of crisp white jagged marks round the crown and a few low on the tail; a thin pale broken line on one front strand | No marks on crown or tail; the same thin line |
| Navia | White marks with jagged ends on the fringe and the ringlets | Marks in the same places, a paler blonde with softer edges |
| Zhongli | A ring of crisp white jagged marks round the crown | None |
| Wriothesley | One crisp white jagged mark on the fringe | None |
| Valeriy | A row of crisp white jagged marks across the fringe, at one height | No captures |

[doc: amber, axis 4] [doc: xilonen, axis 4] [doc: clorinde, axis 4] [doc: navia, axis 4] [doc: zhongli, axis 4] [doc: wriothesley, axis 4] [doc: valeriy, axis 4] That neither viewer shows hard-edged marks on Amber is recorded under C17 in [_candidates.md](_candidates.md).

Exceptions:
- None of the seven breaks the finding on the cap, the pointed locks and the strand lines. Navia's ringlets and Xilonen's braids are other shapes than a lock, but they carry the same painted lines, and the ringlets end in points too. [doc: navia, axes 4 and 6] [doc: xilonen, axes 4 and 6]
- The top of the cap is hidden by a hat on Clorinde and Navia. [doc: clorinde, axis 4] [doc: navia, axis 4]
- **Newer characters may differ.** Players report see-through hair from version 5.7:
  - The Japanese player wiki calls Skirk and Dahlia, released together, the first characters whose hair is drawn see-through. Up close, eyes and eyebrows show through it. [community: S7] Both came in version 5.7. [community: S8]
  - A player answering a question in August 2026 says hair looked heavy, like something worn on the head, until Skirk added see-through hair. [community: S9]
  - Two articles from 2026 describe a similar change over the years: large, simple fringes early on, then finer strands and light, transparent fringes. [community: S10, S11] Neither gives a source or a start date. One names Skirk as an early example of the transparent fringe and adds that hair ends became softer. [community: S10]
  - Two player articles from July 2025 praise the fine strands in the fringe of Ineffa, from version 5.8. One compares Kamisato Ayaka's older fringe to steel. [community: S12] They do not mention see-through hair.
- Of our seven characters only Valeriy, from version 7.2, is newer than that. [community: S13] The other six are older. [report: 2026-12-26-character-rendering] Five of their docs give a debut between versions 1.1 and 5.1; Amber's gives none. Valeriy's single sheet shows crisp locks with no fade at the tips. [doc: valeriy, axis 4] Whether his fringe is see-through in-game is unverified, and a viewer may not reproduce it.

## How it is made

The developer says: no statement about hair was found. One press report of miHoYo's 2021 talk touches on modelling in general. It says that a character's 3D model gets a reasonable density of polygons, so that it feels the same in-game as in the concept art, and follows shared standards for topology and textures. [official: S1]

Recreations and breakdowns do:
- On the painting: one author lists the hand-painted shadows found in the game's textures and counts among them those that make up "that signature anime hair shading effect". The same author says the textures hold painted shine marks. [breakdown: S2] The author worked with a model and textures of Noelle that belong to miHoYo and are free to download on Bilibili. This supports painted lines and marks on the hair; it does not describe strand lines one by one.
- On the textures: hair has its own set, apart from the body. One rebuild lists a base colour, a light map and a shadow strip for hair [breakdown: S3]; another says body and hair each have their own light map and shadow strip. [breakdown: S4] In a frame captured from the mobile build, hair shares a texture with the eyes, apart from body, clothing and face. [breakdown: S5]
- On the mesh: the same capture counts 16,000 to 20,000 triangles for a whole main character. It gives no number for the hair. [breakdown: S5]
- On modelling locks in Blender, two general methods were found, and none of the authors mentions Genshin. One gives a curve a closed profile and scales its ends to a point. The other models the hair flat and wraps it onto the head with modifiers. [breakdown: S6] The Blender brief uses the first.
- That the locks are solid pieces on a cap, and that strand lines, colour changes and second-tone locks sit in the base-colour texture, is our own reading of the viewer sheets. [inferred]

Disagreements:
- **Solid locks or thin sheets.** Our character docs read the locks as solid. [inferred] One player article calls early fringes "sheet-style" ("片式刘海"). [community: S11] That may describe the look and not the mesh. A wireframe view, or an in-game close-up from below the fringe, would settle it.
- **Where the pale marks are stored.** One author says they are painted into the character's texture. [breakdown: S2] But on Clorinde, Zhongli and Wriothesley one viewer draws them and the other does not, which would be odd if they were part of the base colour. [doc: clorinde, axis 4] [doc: zhongli, axis 4] [doc: wriothesley, axis 4] On Navia both draw them. [doc: navia, axis 4] The brief therefore keeps them on a separate image. The hair highlights doc takes this up.
- **What changed, and when.** The sources that name a character for see-through hair all name Skirk. [community: S7, S9, S10] That is version 5.7. [community: S8] Finer strands are a separate point: one article sees them in late Natlan and version 7.0 characters [community: S10], others praise them on Ineffa in 5.8. [community: S12] In-game close-ups of one character from before 5.7, one from 5.7 or 5.8 and one from 7.0 or later would show both.

## Sources

- S1. [Famitsu report (in Japanese) of miHoYo's GDC 2021 talk "'Genshin Impact': Crafting an Anime Style Open World", given by Haoyu Cai](https://www.famitsu.com/news/202107/23228135.html). A press report of the talk. Silent on hair.
- S2. [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader). A recreation in Blender, mixed with statements about the game. Same text as the [ArtStation page](https://bjayers.artstation.com/blog/category/5) cited in the character docs.
- S3. [ShaderJoy on Juejin](https://juejin.cn/post/7207631397094948920). A rebuild, in Chinese.
- S4. [yuilu, recreation of Genshin character rendering](https://yuilu.github.io/posts/44076.html). A rebuild, in Chinese.
- S5. [Pavel Kornev on Habr, frame capture of the mobile build](https://habr.com/en/articles/874866). In Russian. The PC build may differ.
- S6. Curve method: [CG Cookie, "How to Model Hair in Blender"](https://blog.cgcookie.com/posts/how-to-model-hair-in-blender/) and [Roblox developer forum, "How to make Hair in Blender"](https://devforum.roblox.com/t/how-to-make-hair-in-blender/480098). Flat method: [aVersionOfReality on BlenderNation, "Flat Modeling Anime Hair"](https://www.blendernation.com/2020/02/01/flat-modeling-anime-hair/). None mentions Genshin.
- S7. [Japanese Genshin wiki, Skirk](https://wikiwiki.jp/genshinwiki/%E3%82%B9%E3%82%AB%E3%83%BC%E3%82%AF). Written by players, in Japanese. The page gives no source for the claim.
- S8. [Game*Spark, characters added in version 5.7](https://www.gamespark.jp/article/2025/06/06/153533.html). In Japanese.
- S9. [Yahoo Chiebukuro, question on when the game's graphics improved](https://detail.chiebukuro.yahoo.co.jp/qa/question_detail/q10330555270). Players' answers, August 2026, in Japanese.
- S10. [TopUpList, "Genshin Impact Character Models Then vs Now"](https://topuplist.com/blogs/detail/genshin-impact-character-model-evolution-version-1-0-to-7-0). August 2026. A shop's blog; it does not say how it knows.
- S11. [Tencent News, player article on models from 1.0 to 7.0](https://news.qq.com/rain/a/20260909A0FI4400?id=20260909A0FI4400&path=a&app=news&suid=&redirect_pc=1). September 2026, in Chinese. Names no characters for the hair.
- S12. 17173, player articles on Ineffa's fringe: [23 July 2025](https://news.17173.com/content/07232025/084214363.shtml) and [24 July 2025](https://news.17173.com/content/07242025/120308677.shtml). In Chinese.
- S13. [GenshinBuilds, Valeriy](https://genshin-builds.com/en/character/valeriy). Gives version 7.2. Opened for his character doc.
- Character docs: [amber.md](../characters/amber.md), [xilonen.md](../characters/xilonen.md), [clorinde.md](../characters/clorinde.md), [navia.md](../characters/navia.md), [zhongli.md](../characters/zhongli.md), [wriothesley.md](../characters/wriothesley.md), [valeriy.md](../characters/valeriy.md).
- Research report: [How Genshin Impact Renders Its Characters](../references/reports/2026-12-26-character-rendering.md).
- Viewer limits: [references/viewers.md](../references/viewers.md).

Pages were read as extracted text, so pictures and videos in them were not seen. Translations are ours. Tool documentation is listed under each brief.

## Open questions

1. Is the fringe see-through in-game on Skirk, on every character since, and on Valeriy? In-game face close-ups of Skirk, Valeriy and one or two others from 5.7 or later would settle it.
2. Are the locks closed solids or thin sheets? See Disagreements.
3. How dark are the strand lines against the lock, and how wide? No line has been sampled. A sharp close-up of one lock would give both.
4. Do the strand lines stay visible in-game at normal camera distance, and in shade? No in-game shot is close enough yet.
5. Are the small marks on Xilonen's hair ornaments or painted highlights? A close-up from two angles would show whether they move.
6. How common is each way of colouring across the game? Seven characters are too few to say.
7. How many triangles does the hair take? No source gives a number.
