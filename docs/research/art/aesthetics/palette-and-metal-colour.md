# Palette and metal colour (Genshin Impact)

Status: Established. The findings are on the shape side: the colours painted into the textures, read from viewer sheets. Some hold for more characters than others: no pure black on seven of seven, khaki gold on six, and the palette structure on three in full and three in part. Only Amber's colours have been seen in-game.

Checked on: Amber, Xilonen, Clorinde, Navia, Zhongli, Wriothesley, Valeriy. Main readings also for fifteen others, in the last table under "Per character".

Candidates taken in: C6, C8, C16.

This doc covers which colours a character carries, how much of each, and how metal is coloured. Other colours have their own docs: shadow colours are in [Shadow colour and self-shadowing](shadow-colour-and-self-shadowing.md), hair gradients in [Hair construction](hair-construction.md), eye colours in [Eyes](eyes.md), and darker shapes painted at folds in [Painted lines and fold shapes](painted-lines-and-fold-shapes.md).

How to read the numbers:
- Every colour is a viewer reading unless it is tagged as a shot. Valeriy, Xilonen's coat and chest gem, and Navia's iris and lashes were read in viewer A; everything else in viewer B. Neither viewer is a reference for brightness, as recorded in [references/viewers.md](../references/viewers.md).
- Saturation and value are the S and V of HSV, in percent. Hue is in degrees. Hues were calculated for this doc from the hex readings in the character docs.
- Area is the share of the figure in bind pose, front view / back view.

## Production brief: Blender

The numbers are viewer readings, not game values. In the one in-game check so far, cloth, hair and skin were darker and more saturated than the readings, so use the numbers as a starting point.

1. Set the view transform to Standard before you pick or judge a colour, because AgX, the default in new files, applies a tone curve that changes the colours you painted.
2. Give each material region one main base colour, typed as a hex code in the colour picker, and check it in Solid mode with Lighting set to Flat and Color set to Texture.
3. Give a third to a half of the front view to a dark base at 14–41% value and mostly under 31% saturation, and keep its darks neutral or lean them toward the palette, red to brown for a warm one and blue for a cool one.
4. Add one colour family over 10–33% of the front view, keep its hues within about 20° of each other, and set it at 38–63% saturation for a clear colour or 22–38% for a muted one.
5. Put part of that colour on linings, coat tails or a cape, so that the front and back views carry different amounts of it.
6. Use saturation above 63% only on gems and other small pieces.
7. Paint white cloth at 78–94% value with at most 5% saturation, and the darkest cloth at 14–27% value, neutral or slightly tinted, and never use pure white or pure black.
8. Paint gold as a greyed khaki at hue 30–45°, 20–40% saturation and 48–86% value, for example `#BFAB86`, or as a paler and greyer tone such as `#B0AE9C`, and make large yellow cloth and amber gems on the same character clearly more saturated than the metal.
9. Paint each metal piece in two to four flat tones, one per facet, and paint silver the same way in greys under 10% saturation.
10. Make the shine on metal by multiplying a matcap-style lookup by the painted tone and adding the result on top of that tone, so that the highlight keeps the hue of the gold.

Sources for this brief:
- View transform: [Blender Manual, Color Management](https://www.blender.org/manual/en/render/color_management.html) and [Blender 4.0 release notes, Color Management](https://wiki.blender.org/release_notes/4.0/color_management/)
- Hex entry: [Blender Manual, Color Picker](https://docs.blender.org/manual/en/5.0/interface/controls/templates/color_picker.html)
- Painting on the texture: [Blender Manual, Texture Paint introduction](https://docs.blender.org/manual/en/latest/sculpt_paint/texture_paint/introduction.html)
- Flat lighting and texture colour in Solid mode: [Blender Manual, Viewport Shading](https://docs.blender.org/manual/en/5.2/editors/3dview/display/shading.html)
- Matcap-style metal, a recreation's method: [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.artstation.com/blog/category/5). Multiplying it by the base colour before adding it: [himoqiuhan](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html), a recreation in Unity

## Production brief: Three.js / WebGPU

The base-colour map is painted elsewhere; these rules keep its colours intact and say which maps to accept. The numbers are viewer readings, not game values. In the one in-game check so far, cloth, hair and skin were darker and more saturated than the readings.

1. Set `colorSpace = SRGBColorSpace` on every base-colour map, so that the painted tones display as authored.
2. Leave the renderer's `toneMapping` at `NoToneMapping`, its default, while you match colours, and do not switch to an ACES curve, which adds contrast and takes saturation away.
3. Show the model once with `MeshBasicMaterial`, which ignores lights, and check it against rules 5 to 7 before you add any shading.
4. Leave each material's `color` at white and take every colour from the map, because `color` multiplies the map.
5. Count pixels in an unlit front render in bind pose, and accept the map only if a dark base at 14–41% value covers about a third to a half of the figure and one colour family within about 20° of hue covers 10–33% of it.
6. Accept only white cloth at 78–94% value with at most 5% saturation, darkest cloth at 14–27% value, and saturation above 63% only on gems and other small pieces.
7. Accept gold only as a greyed khaki at hue 30–45°, 20–40% saturation and 48–86% value, for example `#BFAB86`, or as a paler and greyer tone such as `#B0AE9C`, and silver only as grey under 10% saturation, both painted in two to four flat tones per piece.
8. Do not make gold with `metalness` and an environment map; its colour is already in the base-colour map.
9. Give metal parts their own `MeshMatcapNodeMaterial`, or `MeshMatcapMaterial` in WebGL, with the painted map as `map` and a colourless HDR `matcap` in `LinearSRGBColorSpace` that is 1.0 in its plain areas and above 1.0 in its highlights, because the matcap multiplies the map and a value below 1.0 darkens the gold.

Sources for this brief:
- Texture colour space: [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html) and [three.js docs, Texture](https://threejs.org/docs/pages/Texture.html)
- Tone mapping: [three.js docs, Renderer](https://threejs.org/docs/pages/Renderer.html). What an ACES curve does to the colours: [Adrian Mendez, "Genshin Impact Character Shader Breakdown"](https://adrianmendez.artstation.com/projects/wJZ4Gg), a recreation that describes Unity's ACES setting
- Unlit check: [three.js docs, MeshBasicMaterial](https://threejs.org/docs/pages/MeshBasicMaterial.html)
- `metalness` and `envMap`: [three.js docs, MeshStandardMaterial](https://threejs.org/docs/pages/MeshStandardMaterial.html)
- Matcap materials: [three.js docs, MeshMatcapMaterial](https://threejs.org/docs/pages/MeshMatcapMaterial.html) and [MeshMatcapNodeMaterial](https://threejs.org/docs/pages/MeshMatcapNodeMaterial.html)
- Highlight multiplied by the base colour, a recreation's method: [himoqiuhan](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html)

## What holds

Finding:
- **Structure.** A palette is a few unequal roles, not many equal colours: a large dark base, one colour family, white or another light tone, and metal in small pieces. This holds in full on Amber, Clorinde and Navia, in part on Zhongli, Wriothesley and Valeriy, and breaks on Xilonen. [doc: amber, axis 10] [doc: clorinde, axis 10] [doc: navia, axis 10] [doc: zhongli, axis 10] [doc: wriothesley, axis 10] [doc: valeriy, axis 10] [doc: xilonen, axis 10]
- **No pure black, no pure white.** No cloth or hair reading on the seven is pure black, and no white cloth reads above 94% value. [doc: all seven, axis 10]
- **Gold is a greyed khaki, not yellow.** This holds on the six characters whose gold could be sampled. [doc: those six, axis 10] Silver is a near-neutral grey on the three characters where it was sampled. [doc: xilonen, wriothesley and valeriy, axis 10] Both are painted in two to four flat tones per piece, one per facet. [doc: all seven, axis 8 or 9]

Per character:

Areas, front / back, in percent. [doc: each character named, axis 10]

| Character | Dark base | Colour family | White or light | Gold | Other large areas |
|---|---|---|---|---|---|
| Amber | 42 / 57, browns with hair | 17 / 12, red | 19 / 17 | 8 / 4 | skin 7 / 4 |
| Clorinde | 33 / 29, charcoal, near-black, hair | 20 / 27, blue-violet | 16 / 10 | 8 / 16 | tights 18 / 16 |
| Navia | 42 / 27, near-black, brown-black, navy | 17 / 28, yellow | 11 / 6 | not counted separately: 19 / 35 together with pale hair and cream | skin about 5 at the front |
| Zhongli | 42 / 53, near-black, charcoal, darkest browns | 33 / 30, mid browns | 8 / 1, with pale grey | 10 / 8, with tan and, at the front, beige | saturated amber under 1 / 2 |
| Wriothesley | 46 / 74, near-black, dark grey, navy | 24 / 10, dark red | no white; light grey and silver 9 / 3 | almost none | mid grey 17 / 11 |
| Valeriy | 52 / 33, dark blue and near-black | 10 / 9, violet | 8 / 28, with silver | 11 / 16 | slate grey 8 / 5 |
| Xilonen, coat off | 12 / 15, dark neutrals; teal 9 / 8 | no single one | 23 at the front with pale hair; 10 at the back | 11 / 11, with other tans and browns | skin 35 / 36 |

Main readings. [doc: each character named, axis 10]

| Character | Darkest cloth reading | Hue of the darks | Colour family | White |
|---|---|---|---|---|
| Amber | `#34302F`, 20% value | red, hue 0–15° | red `#A63F3F`; 62–63% saturation, 62–65% value | `#EAE6E4`, slightly warm |
| Clorinde | `#333537`, 22% | blue, 200–240° | blue-violet `#514F90`, `#5356A0`; 38–48%, 47–65%; palest layer `#9FAADE` at 28% | `#E7E7EB`, neutral to slightly cool |
| Navia | `#343337`, 22% | three at once: neutral, warm and navy | yellow `#EFBC69`; 54–57%, 89–94% | `#EFEFED`, neutral |
| Zhongli | `#282727`, 16% | warm or neutral | brown `#4E3D38` to `#6F4A34`; 28–53%, 31–44% | `#EDE9E7`, small and neutral |
| Wriothesley | `#232323`, 14% | neutral or blue to violet, 225–280° | dark red `#6C3842`, `#4D3037`; 38–54%, 30–45% | none |
| Valeriy | `#36393A`, 23% | blue, 195–240° | violet `#717094`, `#63649F`; 22–38%, 58–66% | `#CCC8C7`, 80% |
| Xilonen | `#363431`, 21%; coat in viewer A `#342F2D`, 20% | close to neutral | several: teal, yellow, orange | `#DFE0DC`, neutral to slightly cool |

Metal. [doc: each character named, axes 8, 9 and 10]

| Character | Base readings | Hue | Saturation | Value | Flat tones per piece |
|---|---|---|---|---|---|
| Amber | gold `#BFAB86`, facets up to `#C6B58B` | 39–43° | 27–30% | 67–78% | 2–3 |
| Xilonen | gold `#AB9873`; silver `#7B7D7E` | 40° | 33%; silver 2% | 67%; silver 49% | 3–4 |
| Clorinde | gold `#837464`, `#938576`, `#7A6E62` | 30–31° | 20–24% | 48–58% | 2–3 |
| Navia | gold `#B79F7F`, `#D7B28A`, `#A48B6B`, `#B3916C` | 31–34° | 31–40% | 64–84% | 3–4 |
| Zhongli | gold `#DBCBA1`, `#CDBD9A`, `#A09679` | 41–45° | 24–26% | 63–86% | 2–3 |
| Valeriy | gold `#B0AE9C`, `#A19C8B`, `#BCB9A4`, `#B9B8A1` | 46–58° | 11–14% | 63–74% | 2–3 |
| Valeriy | silver `#A8AAAC`, `#B1B4B7`, `#ACAFB2`, `#AAB5BB` | near neutral | 2–9% | 67–73% | a few |
| Wriothesley | silver `#6F6D71`, `#6A666E`, `#8C8C8C`, `#838283` | near neutral | 0–7% | 43–55% | 3–4 |

Eighteen figures from the study captures, front view, below the chin. [viewer: study figure] They come from viewer B with even light, front view only. "Dark" is the share of the figure under 40% value and "light" the share above 75%, skin included. Each colour is followed by its share in percent. Skin and the smallest tones are left out, so a row does not add up to 100.

| Character | Dark / light | Main readings, largest first |
|---|---|---|
| Hu Tao | 50 / 20 | coat `#393132` 43, hair `#6B5356` 18, pattern `#887C6B` 5, hair tips `#6E4345` 5, gold `#BEAC91` 3, red `#883D35` 2 |
| Keqing | 34 / 29 | tights `#675451` 28, hair `#A8A9C1` 15, violet dress `#4E416C` 14, dark violet `#39334B` 11, ribbons `#879AD7` 9, gold `#C5AC90` 6, pleat `#807EE8` 4 |
| Jean | 19 / 37 | white `#DFDFDF` 26, navy `#3C435A` 18, white in shade `#B7B4B8` 14, copper `#B7967E` 10, blue lining `#5B7FA0` 7 |
| Eula | 44 / 32 | slate `#474B58` 45, white `#E3E5E5` 14, white in shade `#BABDC2` 11, hair and cape `#7FA9C4` 7, cream `#F1DFA9` 6, blue `#4C65A9` 5, gold `#B09E83` 3 |
| Yelan | 50 / 24 | violet navy `#3E3A50` 38, fur `#BFC7D2` 16, blue `#4348A5` 10, sheer brown `#5E515D` 10, glove `#83737F` 5, gold `#A79A89` 4 |
| Arlecchino | 60 / 7 | charcoal `#403E3E` 53, grey `#6D6D70` 9, dark red `#602526` 8, light grey `#A5A6AB` 8, jacket `#C2C6CD` 7, red lining `#7D2A2B` 6, bright red `#9D2828` 2 |
| Mavuika | 53 / 29 | suit `#3B3938` 50, orange hair `#D88D5D` 16, yellow hair `#DEB676` 10, bronze `#8B7860` 4, dark red `#60302D` 4, red orange `#AD5039` 3 |
| Dehya | 47 / 15 | leather `#3D3839` 43, gold `#B19874` 10, dark gold `#7E664F` 9, red scarf `#95343D` 8, bright red `#BD2C25` 5, orange `#D8815C` 3 |
| Clorinde | 42 / 10 | skirt `#45454E` 43, cape `#5557A1` 14, white `#CECDD2` 12, gold `#887A6B` 10, dark blue `#45457B` 8, tights `#796A70` 8, gem `#37A5C4` under 1 |
| Furina | 30 / 23 | navy `#313A61` 28, shorts `#3D4355` 19, royal blue `#3A4383` 11, bright blue `#5265AE` 8, metal `#8B8689` 5, pale blue `#7B9BBA` 2 |
| Zhongli | 74 / 4 | black `#2F2D2E` 43, brown `#5E483D` 19, dark brown `#463630` 16, gold `#948268` 7, warm brown `#6F4A37` 5, cream `#CDC3B4` 4, amber `#CAA134` under 1 |
| Diluc | 83 / 6 | black `#3F3D41` 75, brown lace `#584C45` 13, cream vest `#E2DAC7` 5, buckles `#927E6D` 3, red lining `#733B37` 1, hair `#BB5F3B` under 1 |
| Tartaglia | 36 / 7 | grey `#938D92` 24, boots `#433E41` 24, grey in shade `#736B6D` 17, light grey `#ABA6A9` 8, wine `#4F3436` 8, white `#E2E1E1` 7, red `#7A312C` 5 |
| Wriothesley | 76 / 1 | black `#3B3C42` 47, wine `#51323B` 26, grey `#64616B` 21, red `#693741` 3, silver `#8E8B8E` 2 |
| Alhaitham | 64 / 6 | green black `#3D4646` 49, lining `#877D69` 14, teal cape `#33575F` 10, gold `#C7B594` 8, light teal `#407175` 6, bright teal `#62C0CF` 1, neon green `#7BC148` under 1 |
| Arataki Itto | 57 / 16 | black `#403E3D` 42, trousers `#5D5B60` 20, ochre lining `#BD9B77` 7, dark ochre `#8C7157` 6, red `#793632` 3, violet `#684A7A` 3, copper `#C0773F` under 1 |
| Kazuha | 55 / 19 | coat `#393030` 31, brown trousers `#523C3A` 20, red `#BB392E` 9, shirt `#CBC1B9` 8, orange `#D16E4F` 6, dark red `#84302D` 6, pale orange `#DDA075` 6 |
| Xiao | 32 / 29 | dark violet `#39324B` 14, teal `#5FA0AF` 13, black `#423B40` 13, navy `#424567` 13, pink panel `#D2A9A6` 11, violet `#7D6BB0` 6, gold `#AD9375` 6 |

- The largest single reading is dark, at about 40% value or less, on sixteen of the eighteen. The other two are Jean, white, and Tartaglia, a mid grey level with his dark boots. [viewer: study figure]
- The strong colour is small. The most saturated reading covers 10% of the figure or less on sixteen of the eighteen; the other two are Furina's royal blue at 11% and Xiao's teal at 13%. [viewer: study figure]
- Gold stays the greyed khaki of the briefs on all nine whose gold was read: hue 31 to 39°, 18 to 34% saturation, 53 to 78% value. Yelan's is the greyest. Dehya's darker gold tone reads 29°, 37% and 49%. [viewer: study figure] Copper is a second metal: Jean's reads `#B7967E`, close to the gold, and Itto's `#C0773F`, far stronger at 67% saturation. [viewer: Jean study figure, Arataki Itto study figure]
- Clorinde, Zhongli and Wriothesley are in both sets. Their main readings agree within a few points; the shares differ, because the earlier counts include the head and group the colours by role. [viewer: study figure] [doc: clorinde, axis 10] [doc: zhongli, axis 10] [doc: wriothesley, axis 10]

Range:
- **Gold against yellow.** Four characters carry both metal and a yellow or amber cloth or gem. On all four the metal is greyer than the readings named here:
  - Navia: gold 31–40% saturation, yellow skirt 54–57%, at nearly the same hue. Only the pale yellow rose on her hat, at 36%, is as grey as the metal. [doc: navia, axis 10]
  - Xilonen: gold 33%, yellow coat `#E6C357` 62%. [doc: xilonen, axis 10]
  - Zhongli: gold 24–26%, amber gems and hair tip 69–75%. [doc: zhongli, axis 10]
  - Valeriy: gold 11–14%, yellow sash stripe `#F3D196` 38%. [doc: valeriy, axis 10]
- **Spread of the gold.** Within one character the gold readings span 10 to 23 points of value. They come from different pieces as well as from facets of one piece. [doc: amber, clorinde, navia, zhongli and valeriy, axis 10]
- **Where the strongest colour sits.** On five of the seven, the most saturated sampled reading is a small piece: gems on Clorinde (81%) and Zhongli (75%), the chest gem on Xilonen (82%), a mark in the iris on Navia (75%, viewer A) and the tip of a chain on Wriothesley (60%). On Amber it is the red jacket, at 62–63%, with the tassel tips close behind at 61%. On Valeriy it is the coat, at 44%, which is hard to see because the coat is dark (31% value). Xilonen also carries strong colour on large pieces: the hair tips at 76% and the coat at 62–76%, the coat in viewer A. [doc: all seven, axis 10]
- **Width of the colour family.** Within one character the family spans at most about 20° of hue: 0° on Amber, about 1° on Navia, 9° on Wriothesley, 5° on Valeriy, 13° on Zhongli and 19° on Clorinde. [doc: those six, axis 10]
- **Placement.** On four characters much of the colour family sits on linings, tails or hanging cloth: the drape and cape lining on Clorinde, the skirt tails on Navia, the coat lining on Wriothesley and the cape lining on Valeriy. On the first three its share changes by 7 to 14 points between front and back. [doc: clorinde, axis 10] [doc: navia, axis 10] [doc: wriothesley, axis 10] [doc: valeriy, axis 10]
- **Value steps between large blocks.** Amber runs white 90%, red 65%, brown 31–35%; Clorinde white 90%, violet 47–63%, charcoal 22–30%; Valeriy cape 80%, violet about 60%, coat 31–41%, boots 24%. [doc: amber, axis 12] [doc: clorinde, axis 12] [doc: valeriy, axis 12] Zhongli's blocks differ little, 16–44%, and pale edging separates them. [doc: zhongli, axis 12] On Xilonen hue does more of the separating. [doc: xilonen, axis 12]
- **Skin.** Six characters read 10–16% saturation at 89–100% value; Xilonen reads 32% at 88%. [doc: all seven, axis 10]
- **Amber in-game, in one daylight still.** Every part but the gold is more saturated than in viewer B. Every part has a lower value except the hair, which stays inside its range. Hues shift toward red. The gold keeps its saturation and nearly its value; only its hue moves, from about 39° to 30°. [shot: ingame-front] [doc: amber, axes 9 and 10] How the light fell in that still is unverified: the white suggests shade or a warm cast. [doc: amber, axis 10]

| Part | Viewer B | Daylight still |
|---|---|---|
| Red jacket | `#A63F3F`: 62% saturation, 65% value | `#902126`: 77%, 56% |
| Hair | `#4F3F3F` to `#634C44`: 20–31%, 31–39% | `#5A2D3A`: 50%, 35% |
| Corset | `#523F3F`: 23%, 32% | `#43262B`: 43%, 26% |
| White | `#E5E2DF`, `#EAE6E4`: 3%, 90–92% | `#C0B5B4`: 6%, 75% |
| Skin | `#FFEDD7`: 16%, 100% | `#F5CCB0`: 28%, 96% |
| Gold emblem | `#BFAB86`: 30%, 75% | `#B99C7F`: 31%, 73% |

Exceptions:
- Xilonen breaks the structure. Without her coat, skin is the largest area, and several saturated hues sit side by side. Her gold and her darks follow the pattern. [doc: xilonen, axis 10]
- Wriothesley has no white and almost no gold. Light grey and silver take their places. His one gold piece is too small to sample. [doc: wriothesley, axes 8 and 10]
- Zhongli's colour family is muted brown. His saturated amber takes at most about 2% of the area. [doc: zhongli, axis 10]
- Valeriy's gold is not a small accent. It runs as piping on every piece, covers 11% of the front and 16% of the back, and is the greyest of the six. [doc: valeriy, axis 10] Clorinde's also reaches 16% from behind. [doc: clorinde, axis 10]
- The earlier candidate C16 put the darkest values at 20–25%. That was too narrow: Zhongli reads 16–18% and Wriothesley 14% in viewer B, and viewer A reads Zhongli's lapels at about 8% (`#151314`). [doc: zhongli, axis 10] [doc: wriothesley, axis 10] Navia's lash band reads about 18% in viewer A. [doc: navia, axis 10]
- The second gold reading in Xilonen's table, `#BFA165` at 47% saturation, appears to come from the gold marks on her thigh, going by the order of that row, not from metal. [inferred] It is left out of the metal range here. [doc: xilonen, axes 5 and 10]

## How it is made

The developer says:
- Colour follows the idea of the character. On Xiao, the art team chose between colour versions. White and green on the upper body stand for the adepti and match his Anemo Vision, and darker colours on the lower body stand for a dark power inside him. [official: S1] This covers one character, and he is not one of the seven.
- The model and its textures must reproduce the concept drawing one to one. [official: S2] A second report of the same talk says the model should look in-game just as it does in the concept art. [official: S3]
- For the HDR version, the team did not use the ACES colour transform, because it does not suit the game's style. [official: S4] The talk does not mention characters at that point.
- S1 names black, blue and gold as the main colours of Xiao's mask, without saying how they are painted. [official: S1] Nothing in S1 to S4 says how metal is coloured on characters or whether black is kept out of the textures, and searches in English, Chinese and Japanese found no other developer source on either.

Recreations do:
- Metal, about the game: one author says it appears to use a form of matcap together with a real-time highlight. [breakdown: S5] Another says metal looks like a blend of the base texture and a matcap. [breakdown: S6]
- Metal, in their own rebuilds:
  - S5 generates a matcap from Blender nodes. [breakdown: S5]
  - S6 tints metal with a colour gradient, looked up from the surface, view and light directions. [breakdown: S6]
  - S7 and S8 read one channel of a metal texture by the direction the surface faces on screen, multiply the highlight by the base colour, and add the result to the shaded surface. S8 also multiplies in a highlight colour that the user sets. [breakdown: S7, S8] The hue of the gold then comes mainly from the painted texture. [inferred]
- Two of them mark the metal parts in a channel of the shading texture. [breakdown: S8, S9]
- A capture of the mobile build found bloom and colour correction applied over the finished image. [breakdown: S10] That is one reason why a colour sampled from a screenshot can differ from the texture. [inferred]
- Most material regions hold one main base colour, painted into the texture. This is our own inference: on the six characters seen in both viewers, the colours sampled in both agree on hue. [inferred] Some regions also carry gradients or darker painted shapes. [doc: amber, axes 9 and 10] [doc: navia, axis 10] [doc: xilonen, axis 10]

Analysis from outside: a 2023 bachelor thesis on Zhongli, Tartaglia, Yoimiya and Fischl, with proportions estimated by eye, reports the same pattern. Most of the four have low-saturation schemes, and the accent is typically the only colour with higher saturation. It describes Zhongli as low-value, low-saturation brown and black with saturated gold and orange accents. [community: S11] Our readings agree, with one difference: his saturated parts are the amber gems and the tip of the hair, while his gold metal reads at only 24–26%. [doc: zhongli, axis 10]

Disagreements:
- **Shape of the metal highlight.** S8 cuts it with a hard threshold; S7 scales it smoothly. [breakdown: S7, S8] A close-up of gold trim in direct sun would settle it.
- **Colour of the metal highlight.** S6 takes it from a gradient of chosen colours; S7 takes it from the base colour, and S8 from the base colour times a set tint. [breakdown: S6, S7, S8] Sampling the brightest and darkest tone of one gold piece in sun would settle it: if the base colour drives the highlight, both tones share one hue.

## Sources

- S1. [HoYoLAB, "Developer Insight #4: Character Stories (I), 'Vigilant Yaksha' Xiao", part 1](https://www.hoyolab.com/article/180703), posted by Genshin Impact Official. The art team's section covers colour versions, clothing and hair.
- S2. [Youxi Putao on Sohu, translation of the GDC 2021 talk](https://www.sohu.com/a/480331378_204824), in Chinese.
- S3. [Famitsu report of the same talk](https://www.famitsu.com/news/202107/23228135.html), in Japanese. Silent on metal and on character colour schemes.
- S4. [GameRes, transcript of Zhenzhong Yi's console rendering talk](https://www.gameres.com/876921.html), in Chinese.
- S5. [bjayers on ArtStation, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.artstation.com/blog/category/5). A recreation in Blender, mixed with statements about how the game behaves.
- S6. [Adrian Mendez, "Genshin Impact Character Shader Breakdown (Unity URP)"](https://adrianmendez.artstation.com/projects/wJZ4Gg). Mostly the author's own rebuild.
- S7. [himoqiuhan, recreation of Genshin character rendering](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html), in Chinese.
- S8. [yuilu, recreation of Genshin character rendering](https://yuilu.github.io/posts/44076.html), in Chinese.
- S9. [ShaderJoy on Juejin](https://juejin.cn/post/7207631397094948920), in Chinese. Names the metal texture and does not rebuild it.
- S10. [Pavel Kornev on Habr, frame capture of the mobile build](https://habr.com/en/articles/874866), in Russian.
- S11. [Chang Ge and Danyang Chen, bachelor thesis in Game Design, 2023](https://www.diva-portal.org/smash/get/diva2:1765373/FULLTEXT01.pdf). Uses in-game observation, screenshots and official artwork, and does not say which one the colour estimates come from.
- Character docs: [amber.md](../characters/amber.md), [xilonen.md](../characters/xilonen.md), [clorinde.md](../characters/clorinde.md), [navia.md](../characters/navia.md), [zhongli.md](../characters/zhongli.md), [wriothesley.md](../characters/wriothesley.md), [valeriy.md](../characters/valeriy.md).
- Captures of the other characters: "Study captures" in [references/shots.md](../references/shots.md).
- Viewer limits: [references/viewers.md](../references/viewers.md).

Tool documentation is listed under each brief.

## Open questions

1. How far do the in-game colours sit from the viewer readings on the other six? One daylight still each, with the figure in open sun, would show whether the gain in saturation holds beyond Amber.
2. Does gold keep its painted tone in-game while cloth gains saturation, as in the one still of Amber? A gold piece next to cloth, in sun and in shade, would settle it.
3. How dark do the darkest pieces go in-game? None of the near-black pieces has been sampled in a shot. Zhongli's lapels in daylight would test it, because the two viewers disagree on them (8% and 16% value).
4. Does the colour family follow the character's element beyond Xiao? The character docs do not record elements, so this was not checked.
5. Valeriy's coat is called dark blue-green in his doc, but its three readings calculate to hue 211–214°, which is blue. This doc calls it dark blue. A second viewer or an in-game shot would settle the name.
6. Does Xilonen fit the structure with her coat on? Her areas were counted without it.
7. HoyoToon's settings for metal would add evidence from the game's own data. Neither its guide nor its code could be read for this doc.
