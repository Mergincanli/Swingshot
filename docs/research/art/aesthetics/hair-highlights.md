# Hair highlights (Genshin Impact)

Status: Sourced, thinly. One author describes the game's hair marks and one project shows a matching method. Nobody describes how the marks move, and none has been seen in our own in-game stills.

Checked on: no character in-game. Amber's two stills show no readable highlight on the hair. The model viewers disagree with each other, and a viewer is not evidence for highlights. [doc: amber, axis 4]

Candidates taken in: C17, the rendering half.

This doc covers how the shine on hair lights up. The shape of the hair, its clumps and strand lines are a separate topic. The colour bands at a shadow edge on hair are in [Shadow colour and self-shadowing](shadow-colour-and-self-shadowing.md).

## Production brief: Blender

1. Paint the shine as flat marks with crisp edges on a greyscale mask, on the hair's UV layout. Keep them out of the base-colour texture.
2. Paint the heart of each mark brightest and its ends darker, so the mark can grow from the middle outward.
3. Load the mask in an Image Texture node with its colour space set to Non-Color.
4. Make a live highlight with a Glossy shader of medium roughness, and turn it into plain values with a Shader To RGB node. This works in EEVEE only.
5. Add the mask to those values and cut the sum with a hard step, so a mark lights up only where the painted shape and the live highlight meet.
6. Leave the marks where they are painted. When the light or the camera moves, let them appear, grow and go out in place, and do not let them slide along the hair.
7. Colour the marks as a pale tint and add them on top of the hair colour, with one strength for the whole head.
8. Add no soft sheen, no gradient ring and no fine strand-by-strand shine.

Sources for this brief:
- Rules 1 and 5, marks used as a mask for a live highlight: [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), section on hair
- Rule 3: [Blender Manual, Image Texture Node](https://www.blender.org/manual/en/render/shader_nodes/textures/image.html)
- Rule 4: [Blender Manual, Glossy BSDF](https://www.blender.org/manual/en/render/shader_nodes/shader/glossy.html) and [Shader To RGB](https://www.blender.org/manual/en/render/shader_nodes/converter/shader_to_rgb.html)
- Rule 5, the hard step: [gskinner blog, "Blender: Shader to RGB Node"](https://blog.gskinner.com/archives/2020/05/shader-rgb-node.html), Color Ramp set to Constant

Rule 6 follows from the method and has not been watched in the game. What the marks do in shade is unknown, so no rule covers it.

## Production brief: Three.js / WebGPU

1. Use a mask texture with two channels for the hair: one for the shape of each shine mark, one for its strength. Set `colorSpace` to `NoColorSpace`.
2. Compute the direction halfway between the light and the camera, take its dot product with `normalWorld`, and raise it to a power of about 10 for a broad highlight.
3. Show the highlight only where that value is higher than one minus the painted shape value. Use a hard `step`, or a very narrow `smoothstep`.
4. Multiply what is left by the strength channel, a pale highlight colour and the colour of the light, and add it to the shaded hair.
5. Sample the mask with the plain texture coordinates of the hair, with no offset from light or camera, so the marks stay in place.
6. Do not use an anisotropic hair material, a shifted strand highlight or a noise texture.
7. Keep one power and one strength per material as uniforms, so cloth and hair can share the same code.

Sources for this brief:
- Rules 1 to 4 and 7, the method: [KallkaGo, highlights and shadow colours, a recreation in three.js](https://juejin.cn/post/7384629198130151463), in Chinese
- Rule 1: [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html)
- Rules 2 to 5: [three.js, TSL reference](https://threejs.org/docs/TSL.html), for `normalWorld`, `positionViewDirection`, `dot`, `step`, `smoothstep` and `texture`
- Rule 2, the direction of the light: [three.js docs, DirectionalLight](https://threejs.org/docs/pages/DirectionalLight.html)

The power of 10 is the starting value of the settings project, not a confirmed value from the game. [breakdown: G1] What the marks do in shade is unknown, so no rule covers it.

## What holds

Finding: The shapes of the shine are painted. Each character's texture has its own "signature anime-like hair shine marks", and these also act as a mask for what looks like a highlight calculated live. [breakdown: S1] The author worked with a character model that miHoYo released for free, and says one has to look carefully to notice the live part.

Per character, in-game:
- Amber: not observable in either still. [doc: amber, axis 4]
- Xilonen, Clorinde, Navia, Zhongli, Wriothesley, Valeriy: not observable. A hair close-up from two camera heights, in sun and in shade, would resolve it.

What the model viewers show, recorded as a lead and not as evidence:

| Character | Viewer A | Viewer B |
|---|---|---|
| Amber | No hard marks | No hard marks |
| Xilonen | Not noted | Small flat marks on the fringe and in a row on the back; ornament or highlight is unverified |
| Clorinde | Crisp white jagged marks round the crown and low on the tail | None there |
| Navia | White marks with jagged ends on fringe and ringlets | The same places, a paler blonde with softer edges |
| Zhongli | Crisp white jagged marks in a ring round the crown | None |
| Wriothesley | One crisp white jagged mark on the fringe | None |
| Valeriy | Crisp white jagged marks in a row across the fringe | No second viewer |

[doc: amber, xilonen, clorinde, navia, zhongli, wriothesley and valeriy, axis 4]

A painted mask that one viewer draws as plain colour and the other uses or ignores would explain the difference. [inferred] It is not proven.

Range:
- Response to light and camera: the highlight depends on both. [breakdown: G1]
- Edge: cut hard. [breakdown: G1]
- Movement: with a mask that is fixed on the hair, the marks can appear, grow and go out, but cannot slide. [inferred, from S1 and G1] No source watched it.
- Shade: unverified. In the settings project the highlight on hair and cloth stays on in shade. [breakdown: G1] One recreation fades it there [breakdown: S2], and another shows it only where the hair is lit. [breakdown: S3]
- Colour: unverified in-game. Viewer A's marks are white and viewer B's marks on Navia are a paler blonde, which are viewer readings. [doc: navia, axis 4]

Exceptions: none known. Amber's lack of marks in both viewers may be one. An in-game close-up of her hair in sun would show it.

## How it is made

The developer says: nothing was found about hair highlights on Genshin's characters. Five press reports of miHoYo's 2021 talk were read for this, and none mentions them; one is cited here. [official: S4]

As background only, miHoYo has described two other ways of making a hair highlight:
- In 2018, for real-time films and future games: a highlight that slides along the strands as light and camera move, built from two layers with noise. [official: S5, not about Genshin]
- In a patent filed on 1 June 2020: a cartoon highlight whose position comes from the light, the view and the model's upward direction. It names no game. [official: S6, not about Genshin]

So the studio had described sliding highlights before Genshin came out. What is known about Genshin itself points to the simpler, painted kind. [breakdown: S1, G1]

The settings project says:
- No highlight made only for hair was found in the parts of the code that were read. Hair uses the same highlight as cloth. [breakdown: G1]
- One channel of the shading texture holds the strength of the highlight. Another holds the shape and cuts it with a hard edge. [breakdown: G1]
- The painted value also decides how early a mark lights up. With the project's starting values, a spot painted at 90% shows while the surface is within about 37 degrees of the ideal angle. A spot painted at 30% shows only within about 15 degrees. [inferred, from the code of G1] So a mark with a bright middle and darker ends grows from the middle.

Recreations do: several limit a standard light-and-camera highlight with the painted channels. [breakdown: S2, S7, S8, S9] One uses it on hair alone and cuts it into a small round dot. [breakdown: S8]

Disagreements:
- Painted or calculated shape: the studio's patent calculates it [official: S6, not about Genshin], while the settings project and one author have it painted. [breakdown: G1, S1] Only the last two are about Genshin.
- Which channel does what: one recreation reads the red channel as the range of the highlight [breakdown: S2], others as its strength. [breakdown: S7, S8, S9] The settings project agrees with the second reading. [breakdown: G1]
- Shade: the settings project keeps the highlight there and two recreations do not, see Range. [breakdown: G1, S2, S3]

## Sources

- S1. [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), 2021. A recreation, with statements about the game.
- S2. [yuilu](https://yuilu.github.io/posts/44076.html), in Chinese. A recreation.
- S3. [Adrian Mendez, "Genshin Impact Character Shader Breakdown"](https://adrianmendez.artstation.com/projects/wJZ4Gg). A recreation in Unity.
- S4. [Famitsu, report of miHoYo's GDC 2021 talk](https://www.famitsu.com/news/202107/23228135.html), in Japanese. Silent on hair.
- S5. [GameRes, write-up of a miHoYo talk of 2018](https://www.gameres.com/807345.html), in Chinese. Background only.
- S6. [Patent CN113763526B, hair highlights](https://patentimages.storage.googleapis.com/3f/a8/28/15c5555f7c32f0/CN113763526B.pdf), filed 2020, in Chinese. Background only.
- S7. [ShaderJoy on Juejin](https://juejin.cn/post/7207631397094948920), in Chinese. A recreation.
- S8. [himoqiuhan](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html), 2023, in Chinese. A recreation in Unity.
- S9. [KallkaGo on Juejin, highlights and shadow colours](https://juejin.cn/post/7384629198130151463), in Chinese. A recreation in three.js.
- G1. HoyoToon, [guide to its Genshin shader](https://github.com/Melioli/HoyoToon/wiki/Using-the-Genshin-Shader) and [source code](https://github.com/Melioli/HoyoToon). A fan project whose settings come from files taken out of the game. Facts only, in our own words; nothing was copied.
- Character docs: [amber.md](../characters/amber.md), [xilonen.md](../characters/xilonen.md), [clorinde.md](../characters/clorinde.md), [navia.md](../characters/navia.md), [zhongli.md](../characters/zhongli.md), [wriothesley.md](../characters/wriothesley.md), [valeriy.md](../characters/valeriy.md).
- Report: [2026-12-26-character-rendering.md](../references/reports/2026-12-26-character-rendering.md), section 3.

Tool documentation is listed under each brief.

## Open questions

1. Do the marks stay in place or slide? Hair in sun at eye height, from above, and after a quarter turn would show it. Clorinde and Zhongli suit this best, because viewer A draws the clearest marks on them.
2. What do the marks do in shade and at night? The same close-up in shade and at night would show it.
3. What colour are they in-game, and do they differ with the colour of the hair? A close-up of one dark and one blonde head in the same light would show it. Zhongli and Navia fit.
4. Does Amber have marks at all? A close-up of her hair in sun would show it.
5. Are the small flat marks on Xilonen's hair ornaments or shine? The close-up of question 1, taken of her, would show it.

Questions 1 and 2, answered on three characters, would lift this doc to Established.
