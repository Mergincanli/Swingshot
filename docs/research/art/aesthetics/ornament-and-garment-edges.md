# Ornament and garment edges (Genshin Impact)

Status: Established. The finding is on the shape side and holds for seven of seven characters on viewer sheets. Only Amber's ornament has also been seen in-game.

Checked on: Amber, Xilonen, Clorinde, Navia, Zhongli, Wriothesley, Valeriy. Valeriy was seen in one viewer only. Single points under Range were also checked on others, named there. Child builds are out of scope.

Candidates taken in: C7, C13, C14.

This doc covers how garment pieces end, where ornament sits and what is left plain, and what sits on one side only. Lines and folds painted on the surface are in [painted-lines-and-fold-shapes.md](painted-lines-and-fold-shapes.md). Single garments are in [Trousers, shorts and skirts](trousers-shorts-and-skirts.md), [Boots and shoes](boots-and-shoes.md) and [Coats, sleeves and gloves](coats-sleeves-and-gloves.md). The colour of gold and silver and the palette are in [Palette and metal colour](palette-and-metal-colour.md). Outlines, rim light and shading have their own docs: [Outlines](outlines.md), [Rim light](rim-light.md) and [Shadow colour and self-shadowing](shadow-colour-and-self-shadowing.md).

All colour numbers are viewer readings. Neither viewer is a reference for brightness, as recorded in [references/viewers.md](../references/viewers.md). Use the numbers as gaps between two tones, not as exact targets.

## Production brief: Blender

1. Build the costume from separate garment pieces, and close every open end (neck, sleeve, lapel, hem, slit, boot top) with an edge that differs clearly from the cloth it closes.
2. Choose two to five edge types per character from this list and repeat them over the whole outfit: a metal band or piping, a line of piping in another cloth colour, a turned-back cuff, a lining in another colour, a row of hanging pieces, or an irregular edge such as fringe, fur, spikes or lace.
3. Set edge and cloth about 15 to 65 points of value apart (viewer readings, 0 to 100 scale); where their values are close, set them at least 20 points of saturation apart instead.
4. Cut the larger hems, cuffs and boot tops into points, scallops or notches rather than straight lines.
5. Model wide trims, turned-back cuffs, studs, tassels and pendants as geometry, and draw flat borders, lace patterns and ruffle shapes onto the base-colour texture in Texture Paint.
6. Cut lace holes with the image texture's alpha channel: link its Alpha output to the Principled BSDF's Alpha input, through a Math node set to Greater Than in Blender 4.2 and later, or with the Alpha Clip blend mode in 4.1 and earlier.
7. Gather ornament into five to eleven clusters, first at the neck and chest, the waist or hips, and the feet, then at the head, shoulders, wrists and knees.
8. Leave the lengths between clusters plain (sleeves, trousers or skirt, the body of a coat, hair), with one flat colour and at most a seam, a stitch line or one faint regular pattern.
9. Pick one to three small motifs, such as a rhombus, a stud or a bow, repeat them at several sizes from collar to shoes, and build them from simple faceted shapes with two to four flat tones per piece, one tone per facet.
10. Model the body and the paired garments with a Mirror modifier, then add at least three one-sided items as separate, unmirrored objects, with some on the left and some on the right.

Sources for this brief:
- Texture Paint: [Blender Manual, Texture Paint introduction](https://docs.blender.org/manual/en/latest/sculpt_paint/texture_paint/introduction.html)
- Mirror modifier: [Blender Manual, Mirror Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/mirror.html)
- Alpha cut-out, Blender 4.0 and 4.1: [KatsBits, "Eevee, Transparency & Blender 4.x+"](https://www.katsbits.com/codex/eevee-transparency/)
- Alpha cut-out, Blender 4.2 and later: [Blender 4.2 release notes, EEVEE migration](https://developer.blender.org/docs/release_notes/4.2/eevee_migration/)
- Rule 6 rests on a recreation's method for cut-out ornament: [himoqiuhan](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html)

## Production brief: Three.js / WebGPU

The model and textures are authored elsewhere; these rules cover what the runtime must keep intact.

1. Set `colorSpace = SRGBColorSpace` on every base-colour texture, so that the gap between each edge and its cloth displays as authored.
2. Take trims, studs and tassels from the mesh and flat borders, lace patterns and ruffles from the base-colour map, and add no ornament in the shader or as decals.
3. Cut lace holes and other see-through edges with the base-colour map's alpha channel and an `alphaTest` threshold, and leave `transparent` at `false`.
4. Turn on `alphaToCoverage` for those cut-out materials when the renderer was created with `antialias: true`, so that the cut edges are smoothed.
5. Give a coat, cape or skirt whose lining has its own colour or pattern a second, inner layer of faces with its own part of the map, and use `side = DoubleSide` only where both faces look the same.
6. Load both halves of the character as authored, and never build one half by mirroring the other, because all seven characters checked carry at least three things on one side only.
7. If you switch detail by distance with `LOD`, drop small metal ornament first and keep trim bands and colour blocks to the last level.

Sources for this brief:
- Texture colour space: [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html) and [three.js docs, Texture](https://threejs.org/docs/pages/Texture.html)
- Alpha test, alpha to coverage and material sides: [three.js docs, Material](https://threejs.org/docs/pages/Material.html)
- Detail by distance: [three.js docs, LOD](https://threejs.org/docs/pages/LOD.html)
- Rule 3 rests on a recreation's method for cut-out ornament: [himoqiuhan](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html)

## What holds

Finding:
- **Edges.** On all seven characters every garment piece ends in something that contrasts with it: a trim, a hard colour change, a hanging piece or an irregular edge. [doc: amber, axis 7] [doc: xilonen, axis 7] [doc: clorinde, axis 7] [doc: navia, axis 7] [doc: zhongli, axis 7] [doc: wriothesley, axis 7] [doc: valeriy, axis 7]
- **Clusters.** Ornament sits in five to eleven separate groups, with large plain areas of cloth, hair or skin between them. [doc: amber, axis 8] [doc: xilonen, axis 8] [doc: clorinde, axis 8] [doc: navia, axis 8] [doc: zhongli, axis 8] [doc: wriothesley, axis 8] [doc: valeriy, axis 8]
- **One side only.** The body and most garments are mirror-symmetric. Three to more than a dozen items sit on one side only, and each character has some on the left and some on the right. [doc: amber, axis 8] [doc: xilonen, axis 8] [doc: clorinde, axis 8] [doc: navia, axis 8] [doc: zhongli, axis 8] [doc: wriothesley, axis 8] [doc: valeriy, axis 8]
- **How the three fit together.** Clusters sit mostly where one garment meets the next: neck, waist, wrist, knee and ankle. The edges and the ornament therefore share the same places, and the lengths between them stay quiet. [inferred]

Per character:

| Character | How pieces end | Clusters | On one side only |
|---|---|---|---|
| Amber | Gold bands at cuffs, boot tops and hood; a lighter line inside the shorts hem; red ribbing at the glove cuff. [doc: amber, axis 7] | 5: head, neck and chest, belt line, boot tops, toes | 4. Right: a cross on the bow, a thigh strap, a tall case. Left: a pouch with a gem and a tassel |
| Xilonen | Frayed white fringe on the shorts, printed cuff, gold plates on the leg wraps, pendants at the points of the coat. [doc: xilonen, axis 7] | 5: head, neck and chest, wrists and hands, belt line and shorts, shins and feet | More than 12. Right: a sleeve, a braid, a thigh strap. Left: bangles, an ear ornament, thigh marks |
| Clorinde | Gold border and tassels on the banner, white cuffs with a gold band, dark knot shapes over a brighter lining, a blue lining in the skirt slit. [doc: clorinde, axis 7] | 7: hat, neck to shoulders, cuffs, corset and skirt front, garters, boots, banner end | 7. Left: a drape, a banner, a lighter lock, a lining. Right: a cord with a tassel and crystal, a garter strap. One lock crosses the face |
| Navia | Gold piping, gold bands, cream bands, lace hems, painted ruffles, gold arches at the boot tops. [doc: navia, axis 7] | 7: hat, neck, shoulders, bodice and hips, boot tops, ankles, back of the waist | 4 groups that differ between the sides: hat trim, a glove on the right hand, forearm ornaments, shoulder ornaments |
| Zhongli | Pale scroll trim on the lapels, tan piping, gold ornament on the cuffs, tassels at the front points of the coat. [doc: zhongli, axis 7] | 7: collar, lapels and shoulders, chest fastening, cuffs, front panels, shins and shoes, back emblem and waist | 3. Right: a chest pin. Left: an earring. One lock crosses the face |
| Wriothesley | Spikes with a red line at the sleeves, red piping and studded cuffs on the coat, a red stripe and a silver toe plate on the boots, a fur collar. [doc: wriothesley, axis 7] | 11, the most: among them neck, chest emblem, sleeve ends, belt, hands, coat cuffs, knees, boots | 8. Right: a chest emblem with a chain, a thigh strap, ear studs. Left: a hip weight, a wrist chain, a shoulder gem |
| Valeriy | Pale gold piping on every piece; dark fur or feather shapes at the cape, mantle and boot tops. [doc: valeriy, axis 7] | 8: collar, chest, armour arm, belt, right cuff, knees, shoes, back | Almost everything worn over the coat. Left: an armour arm, a pouch, cords. Right: a half-cape, a chest ornament, thigh clasps |

The last two columns come from axis 8 of each character's doc. The counts of one-sided items are those recorded under C13 in [_candidates.md](_candidates.md). Amber's in-game stills match the viewer sheets on ornament placement and asymmetry, front and back. [shot: ingame-front, ingame-back] That check is recorded in [references/viewers.md](../references/viewers.md).

Range, edges:
- **Kinds of edge,** and who has them:
  - Metal bands, piping, borders, plates or ornaments: all seven. On Wriothesley the metal is silver and comes as studs and a toe plate; on the other six it is gold. [doc: amber, axis 7] [doc: xilonen, axis 7] [doc: clorinde, axis 7] [doc: navia, axis 7] [doc: zhongli, axis 7] [doc: wriothesley, axis 7] [doc: valeriy, axis 7]
  - Turned-back, flared or oversized cuffs: Amber, Xilonen, Clorinde, Zhongli, Wriothesley and Valeriy. [doc: amber, axis 7] [doc: xilonen, axis 7] [doc: clorinde, axis 7] [doc: zhongli, axis 7] [doc: wriothesley, axis 7] [doc: valeriy, axis 7]
  - Linings in another colour: Amber, Xilonen, Clorinde, Wriothesley and Valeriy. [doc: amber, axis 7] [doc: xilonen, axis 7] [doc: clorinde, axis 7] [doc: wriothesley, axis 7] [doc: valeriy, axis 7] On Zhongli the two viewers disagree about the lining, so he is not counted. [doc: zhongli, axis 7]
  - Tassels, drops or pendants along an edge: Xilonen, Clorinde and Zhongli. [doc: xilonen, axis 7] [doc: clorinde, axis 7] [doc: zhongli, axis 7]
  - Fur or feather shapes: Wriothesley and Valeriy. [doc: wriothesley, axis 7] [doc: valeriy, axis 7]
  - Fringe, rips or torn cloth: Xilonen and Wriothesley. [doc: xilonen, axis 7] [doc: wriothesley, axis 7] Lace with cut-out holes: Navia. [doc: navia, axis 7]
- **Edge outline.** On six of the seven, some edges are cut into points, scallops or notches instead of running straight: Amber's scalloped boot tops, the pointed coat tails on Xilonen and Zhongli, Clorinde's cape and two-tailed banner, Navia's skirt tails and boot-top arches, Wriothesley's spiked sleeves. [doc: amber, axis 7] [doc: xilonen, axis 7] [doc: clorinde, axis 7] [doc: navia, axis 7] [doc: zhongli, axis 7] [doc: wriothesley, axis 7] Nothing like it is recorded for Valeriy's hems.
- **Strength of the contrast.** Of the 17 edges whose two colours were both sampled, 13 differ by about 15 points of value or more. The other four are close in value and differ by 21 to 43 points of saturation. The gaps are our arithmetic on the colours in axis 10 of each doc.

| Edge | Cloth | Edge colour | Value gap | Saturation gap |
|---|---|---|---|---|
| Amber, red sleeve to gold band | `#A63F3F` | `#BFAB86` | 10 | 32 |
| Amber, gold band to brown cuff | `#694B4B` | `#BFAB86` | 34 | 1 |
| Amber, white boot to gold trim | `#E5E2DF` | `#BFAB86` | 15 | 27 |
| Xilonen, teal shorts to white fringe | `#3B5358` | `#C1C8CC` | 45 | 28 |
| Xilonen, black sleeve to printed cuff | `#363431` | `#A9773B` | 45 | 56 |
| Clorinde, charcoal sleeve to white cuff | `#3C3C46` | `#E7E7EB` | 65 | 13 |
| Clorinde, blue-violet banner to gold tassels | `#434379` | `#837464` | 4 | 21 |
| Clorinde, charcoal skirt to blue lining | `#40414D` | `#35468F` | 26 | 46 |
| Navia, brown-black boot to gold top | `#443F39` | `#A48B6B` | 38 | 19 |
| Navia, yellow skirt to cream band | `#EFBC69` | `#ECE5CD` | 1 | 43 |
| Zhongli, brown coat to tan piping | `#4E3D38` | `#76634D` | 16 | 7 |
| Zhongli, slate cuff to gold ornament | `#4C495D` | `#DBCBA1` | 49 | 5 |
| Wriothesley, navy boot to red stripe | `#383B45` | `#723542` | 18 | 35 |
| Wriothesley, grey coat to red lining | `#444347` | `#4D3037` | 2 | 32 |
| Valeriy, dark coat to gold piping | `#2C3B4E` | `#B0AE9C` | 38 | 32 |
| Valeriy, cream cape to dark fur hem | `#CCC8C7` | `#3C3C3E` | 56 | 1 |
| Valeriy, cream cape to lilac lining | `#CCC8C7` | `#717094` | 22 | 22 |

Range, clusters:
- **Where.** The neck or chest and the feet or lower legs carry a cluster on all seven. The waist or hips do too, on Zhongli only at the back. The head, the shoulders, the wrists and the knees or boot tops carry one on most but not all. [doc: amber, axis 8] [doc: xilonen, axis 8] [doc: clorinde, axis 8] [doc: navia, axis 8] [doc: zhongli, axis 8] [doc: wriothesley, axis 8] [doc: valeriy, axis 8]
- **What stays plain.** Mostly sleeves, trousers, skirts or shorts, the body of a coat and the length of the hair. On Xilonen it is bare skin. [doc: amber, axis 8] [doc: xilonen, axis 8] [doc: clorinde, axis 8] [doc: navia, axis 8] [doc: zhongli, axis 8] [doc: wriothesley, axis 8] [doc: valeriy, axis 8]
- **How plain.** Not always empty. Amber's sleeves carry one stitch line, Clorinde's short cape a faint scroll pattern, Wriothesley's lining a regular quilted lattice. [doc: amber, axis 8] [doc: clorinde, axis 8] [doc: wriothesley, axis 8]
- **Share of gold.** Where it could be counted by itself: Amber 8% of the front view and 4% of the back, Clorinde 8% and 16%, Valeriy 11% and 16%. [doc: amber, axis 10] [doc: clorinde, axis 10] [doc: valeriy, axis 10]
- **Repeated motifs.** Six of the seven repeat one to three small shapes at several sizes: pyramid studs, diamonds and zigzags on Xilonen; a diamond or star and a three-lobed flower on Clorinde; bows, blue gems and lattice work on Navia; a rhombus and a square fret on Zhongli; chain links, diamond studs and spikes on Wriothesley; a long rhombus on Valeriy. [doc: xilonen, axis 8] [doc: clorinde, axis 8] [doc: navia, axis 8] [doc: zhongli, axis 8] [doc: wriothesley, axis 8] [doc: valeriy, axis 8] A diamond or rhombus is among them on five. No repeated motif is recorded for Amber.
- **Facets.** Metal ornament carries two to four flat tones per piece, one per facet, on all seven. [doc: amber, axes 8 and 9] [doc: xilonen, axis 8] [doc: clorinde, axis 8] [doc: navia, axis 8] [doc: zhongli, axis 8] [doc: wriothesley, axis 8] [doc: valeriy, axis 8]
- **Ornament that shrinks on the way down.** On five of the eleven characters in trousers or leggings that were studied up close, a row of ornament or one long inlay runs down the outer side of the leg and gets smaller toward the knee or the ankle: Jean, Arlecchino, Yelan, Alhaitham and Mavuika. [viewer: study legwear]
- **Bright colour kept inside openings.** Pleats, slits, linings, heels and soles often carry a stronger colour than the cloth round them, so it shows only where something opens. It was seen on Itto, Keqing, Kazuha and Clorinde in the legwear [viewer: study legwear], on Eula, Furina, Yelan and Zhongli in the footwear [viewer: study footwear], on Hu Tao, Diluc, Wriothesley and Arlecchino in the coat linings, and on Tartaglia inside the cuffs. [viewer: study coat]
- **At a distance.** On Amber in-game, at about 430 px tall, the red bands and white legs still separate clearly and the gold detail no longer reads. [shot: ingame-back] [doc: amber, axis 12] No other character has been seen at a distance.

Range, one side only:
- **What.** Not only accessories. Xilonen has a single sleeve, Navia a single glove, Wriothesley two different forearm wraps, Valeriy an armour arm on one side and a half-cape on the other. [doc: xilonen, axis 8] [doc: navia, axis 8] [doc: wriothesley, axis 8] [doc: valeriy, axis 8]
- **Where.** A strap or clasp on one thigh recurs on five characters, each time on the right: Amber, Xilonen, Clorinde, Wriothesley and Valeriy. [doc: amber, axis 8] [doc: xilonen, axis 8] [doc: clorinde, axis 8] [doc: wriothesley, axis 8] [doc: valeriy, axis 8] Four more characters carry a strap round one thigh: Mavuika, Diluc and Xiao on the right, Tartaglia on the left. [viewer: study legwear] [viewer: study figure] That makes eight of nine on the right. Straps on both legs, as on Dehya, are not counted. An item at one hip or side of the waist recurs on the first five. [doc: amber, axis 8] [doc: xilonen, axis 8] [doc: clorinde, axis 8] [doc: wriothesley, axis 8] [doc: valeriy, axis 8]
- **Effect on the outline.** From none on Zhongli, whose pin and earring sit inside the figure, to a different outline on each side: Clorinde below the waist, Valeriy at the shoulders and arms. [doc: zhongli, axis 8] [doc: clorinde, axis 1] [doc: valeriy, axis 1]

Exceptions:
- None of the seven breaks any of the three findings.
- No edge is frayed or faded on Amber, Clorinde and Zhongli. [doc: amber, axis 7] [doc: clorinde, axis 7] [doc: zhongli, axis 7] Xilonen's fringe and rips and the torn wraps on Wriothesley's forearms are irregular edges, not clean ones. [doc: xilonen, axis 7] [doc: wriothesley, axis 7] Xilonen's fringe still contrasts with its cloth. For the torn wraps no edge contrast is recorded.
- Valeriy is at the limit of the third finding: body, coat, trousers and boots are symmetric, but almost everything worn over them is not. [doc: valeriy, axis 8]

## How it is made

The developer says:
- In the official article on the design of Xiao, a character not dissected here, the art team says his legs, wrists and shoulders carry jade ornaments and small objects with simple motifs, and that his streamers and waist cloths carry a cloud motif. [official: S1] That fits ornament at the joints and a motif used on hanging edges. It is one character.
- The same article says there were strict limits on flowing parts of the outfit, because they could clip once the model was in 3D. [official: S1]
- Nothing was found from the developer on trims, on where detail is placed or left out, or on why items sit on one side. Searches in English, Chinese, Japanese and Korean gave no such statement.

Recreations and breakdowns do:
- **Triangles and textures.** A frame capture of the mobile build counts 16,000 to 20,000 triangles for a main character, and finds the body and most of the clothing in one texture sheet and the rest of the clothing in another. [breakdown: S2] The game version is not stated.
- **Modelled or drawn.** From the viewers, our own reading is this. Large trims, turned-back cuffs, plates, studs, spikes, bows, clasps, gems, chains, tassels and pendants are simple faceted geometry. Lace patterns, ruffles, scrolls and some borders are drawn flat. [inferred] Amber's cuff band is raised, and the cuff's outline is visibly made of straight segments. [doc: amber, axis 7] The gold border on Clorinde's banner is drawn on the surface, while its tassels hang free. [doc: clorinde, axes 6 and 7] On Amber small ornament is painted or in low relief. [inferred]
- **Cut-outs.** One recreation reports that the texture for the petals on a hat, in an outfit the author calls the Kamisato skin (神里皮肤), holds a cut-out mask in its alpha channel, and it clips the petals with that mask to get smooth shapes from few vertices. [breakdown: S3]
- **Glow.** The same author says that a texture that includes a character's Vision usually holds a mask for a flickering glow. [breakdown: S3] On Amber, Xilonen and Wriothesley one round gem in a metal frame carries a symbol, at the left hip, on the chest and on the back of the left shoulder. [doc: amber, axis 8] [doc: xilonen, axis 8] [doc: wriothesley, axis 8] That these gems are the Vision, and that they glow in-game, is our reading. [inferred]

Disagreements:
- None on the three findings.
- One open point on lace. Two sources say the alpha channel of a character's base-colour texture is normally a glow mask [breakdown: S3, S4], and one of them names a case where it is a cut-out mask instead. [breakdown: S3] One channel cannot easily do both jobs in the same sheet, so the holes in Navia's lace may be cut with a separate texture, or modelled. [inferred] A close-up of a lace hem would show whether the hole edges are smooth or made of straight segments.

## Sources

- S1. [HoYoLAB, official article on the design of Xiao, English](https://www.hoyolab.com/article/180703), and the [Chinese original on Bilibili](https://www.bilibili.com/read/cv9657877/), 5 February 2021. By members of the art and animation teams. Covers his outfit, ornaments and the limit on flowing parts. Silent on trims, plain areas and one-sided items.
- S2. [Pavel Kornev on Habr, frame capture of the mobile build](https://habr.com/en/articles/874866), 20 January 2025, in Russian. Triangle counts and texture sheets of characters. The author also took models and textures out of the game; only the facts are used here.
- S3. [himoqiuhan, recreation of Genshin character rendering](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html), 7 December 2023, in Chinese. What the alpha channel of character textures holds; clipping of petals.
- S4. [ShaderJoy on Juejin](https://juejin.cn/post/7207631397094948920), 7 March 2023, in Chinese. A repost of a Zhihu article; the alpha channel as a glow mask.
- [Famitsu report of miHoYo's GDC 2021 talk](https://www.famitsu.com/news/202107/23228135.html), [bjayers](https://bjayers.artstation.com/blog/category/5) and [Adrian Mendez](https://adrianmendez.artstation.com/projects/wJZ4Gg) were read again for this topic. All three are silent on trims, clusters and one-sided items. The last two describe the shine on metal, which is in [Palette and metal colour](palette-and-metal-colour.md).
- Character docs: [amber.md](../characters/amber.md), [xilonen.md](../characters/xilonen.md), [clorinde.md](../characters/clorinde.md), [navia.md](../characters/navia.md), [zhongli.md](../characters/zhongli.md), [wriothesley.md](../characters/wriothesley.md), [valeriy.md](../characters/valeriy.md).
- Captures of the other characters named: "Study captures" in [references/shots.md](../references/shots.md).
- Viewer limits: [references/viewers.md](../references/viewers.md).

Tool documentation is listed under each brief.

## Open questions

1. How wide are the trims? No doc measures a band or a line of piping against the figure. The outfit-only captures from the Games Fashion Archive viewer are large enough to measure.
2. Which trims, scrolls and emblems are raised, and which are painted? A close-up at a raking angle would show it. This is open on all seven.
3. Are lace holes, fringe, fur bands and torn cloth modelled, or cut out with the texture's alpha channel? Close-ups of Navia's lace hem, Xilonen's shorts, Valeriy's cape hem and Wriothesley's forearm would settle it.
4. Do linings use their own part of the texture, and which colour is the inside of Zhongli's coat? No source opened covers the back faces of cloth. In-game shots of an open coat from behind would answer the second part.
5. Does small ornament disappear at a distance on the other six as it does on Amber? In-game shots with the figure small in frame would show it.
6. Is the right thigh a habit or chance? Eight of the nine characters with a strap round one thigh wear it on the right, and Tartaglia on the left. That points to a habit. Nothing from the developer explains it.
7. Do new characters since version 7.0 follow the same pattern? Only Valeriy is that recent. He fits all three findings and is the most one-sided.
