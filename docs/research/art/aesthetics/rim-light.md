# Rim light (Genshin Impact)

Status: Sourced. The shape of the rim and the way it is found rest on breakdowns. On which side it shows, and in which light, is not settled.

Checked on: Amber, in one in-game still, on the boots only. No other character has an in-game shot, and the model viewers use their own light. [viewer: Amber A Front, B front]

Candidates taken in: C12.

This doc covers the light strip along the edge of a character. The dark line just outside it is in [Outlines](outlines.md).

## Production brief: Blender

1. Do not make the rim with a Fresnel or Layer Weight node, because those follow the curve of the surface and change width.
2. Build it in the compositor. Render with a transparent film, so the Alpha of the render is a clean cut-out of the figure.
3. Blur that Alpha sideways, and only slightly up and down, so the rim follows the left and right edges.
4. Turn the blurred Alpha into a strip with a Color Ramp: a band of even width that sits just inside the edge of the figure.
5. Make a second mask with another Color Ramp that ends where the dark outline begins, and multiply the two, so the strip never covers the line.
6. Lay the strip over the render with a Mix node set to Color Dodge, so each surface gets a brighter version of its own colour. Tint it with the colour of the light.
7. Separate the strip into left and right edges with a mask, and give the edge that faces the light more strength than the opposite one.
8. Keep the strip narrow and equally wide on cloth, hair, skin and metal.

Sources for this brief:
- Rules 2 to 6, the full set-up: [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), section on the rim light
- Rule 6: [Blender Manual, Mix Node](https://www.blender.org/manual/en/render/shader_nodes/color/mix.html), blend mode Color Dodge

This set-up draws the strip only along the outer edge of the figure. For an arm in front of the body, render the arm on its own layer and repeat rules 3 to 6.

## Production brief: Three.js / WebGPU

1. Do not use a Fresnel term, because its width follows the curve of the surface.
2. Render the characters in their own `pass( scene, camera )`, limited to them with `setLayers`, and read its colour and its depth with `getTextureNode`.
3. At every pixel of a character, read the depth again at two points on the same height: one a small step to the left, one the same step to the right. Take no step up or down.
4. Where one of those points lies clearly further away, the pixel belongs to the rim. Cut it with a narrow `smoothstep`, so the strip has an even width and a clean edge.
5. Scale the step with the size of the figure on screen, so the strip keeps its width relative to the figure.
6. Colour the strip with a strongly brightened version of the pixel's own colour, multiplied by the colour of the light.
7. Use one strength for the edge that faces the light and a second one for the opposite edge. Let the second fade as the light moves from the camera's side to behind the figure.
8. Leave the outline meshes out of this pass and draw them afterwards, so the strip ends just inside the dark line.

Sources for this brief:
- Rules 2 to 5, the method: [KallkaGo, outline and rim light, a recreation in three.js](https://juejin.cn/post/7551614404133126190) and [himoqiuhan, a recreation in Unity](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html), both in Chinese. The first also steps up and down; the game appears not to
- Rules 2 to 6: [three.js, TSL reference](https://threejs.org/docs/TSL.html), for `pass`, `getTextureNode`, `screenUV`, `smoothstep` and `uniform`, and [three.js docs, PassNode](https://threejs.org/docs/pages/PassNode.html)

## What holds

Finding: A light strip of even width runs along the edges of a character. It does not follow the shape of the surface, and it "looks more like an outline than a real rim light". [breakdown: S1] It is found by comparing depth on screen, not by the angle of the surface. [breakdown: G1, S2]

Per character:
- Amber, daylight: a lighter strip, about `#E6CFC6` against `#C0B5B4`, sits just inside the outline on the same side of both white boots. The other side was not sampled. [shot: Amber ingame-front] [doc: amber, axis 5]
- Diluc: the strip is on both sides of his outfit. [breakdown: S1]
- Xilonen, Clorinde, Navia, Zhongli, Wriothesley, Valeriy: not observable. A figure lit from one side, against a dark background, would resolve it.

Colour, from the one sample:

| | Boot | Strip | Change |
|---|---|---|---|
| Amber's white boots, daylight | `#C0B5B4` | `#E6CFC6` | |
| Hue | 5° | 17° | a little warmer |
| Saturation | 6% | 14% | up |
| Value | 75% | 90% | times 1.2 |

The numbers are worked out from the two samples in the character doc. [doc: amber, axis 5] A plain white strip would have lowered the saturation. Here it went up, which fits a strip tinted by warm light better than a white one. [inferred] It is one sample on one material.

Range:
- Direction: depth is compared to the left and right only. [breakdown: S2, G1] If that is right, level edges such as the top of the head and of the shoulders carry no strip. [inferred]
- Overlaps: a comparison of depth also finds the edge of an arm in front of the body, and not only the outer edge of the figure. [inferred]
- Width: even. [breakdown: S1] No width in pixels was measured. In recreations it stays the same relative to the figure at any distance. [breakdown: S3, S4]
- Shade, night and dark places: unverified. No source describes the rim there.
- Mobile: unverified. The only frame capture, of the mobile build, does not mention a rim. [breakdown: S5]

Exceptions: none found.

## How it is made

The developer says: nothing was found about a rim on Genshin's characters. Five press reports of miHoYo's 2021 talk were read for this; one mentions rim highlights, on clouds only. [official: S6] As background only: a 2018 talk about miHoYo's other work describes a rim made from the angle of the surface. [official: S7, not about Genshin] Every source that looked at Genshin says it is made differently there.

Observers and the settings project say:
- It comes from two depth readings at a fixed distance to the left and right, and its strength depends on the direction of the direct light. The author worked this out by eye and says they had no frame capture. [breakdown: S2]
- "Genshin Impact uses a screenspace effect for its main set of rim lights." [breakdown: G1]
- The settings project holds two versions, one after the game of version 1.5 and one after version 4.0 and later. [breakdown: G1] If that is right, the rim changed in between, and descriptions from 2020 and 2021 may be out of date.
- In the newer version the colour is the surface colour, brightened about five times and multiplied by the colour of the light. In the older one each material has its own rim colour. [breakdown: G1]

Recreations do: three compare depth on screen. [breakdown: S3, S4, S8] One uses the angle of the surface to save work, and says the game seems to use depth. [breakdown: S9] One finds the edge with an image filter, and stresses that the effect "is not a Fresnel". [breakdown: S10]

Disagreements:

| Point | One side | Other side |
|---|---|---|
| Which edges | Both, with no word on the light [breakdown: S1] | It depends on the direction of the light [breakdown: S2, G1] |
| Colour | White [breakdown: S10] | A brightened surface colour [breakdown: G1] |

The first point may be no real conflict. The newer version in the settings project has two strips with their own strengths. Worked through with its default values, the edge that faces the light always gets the full strip. The opposite edge gets nearly as much when the light comes from the camera's side, about a fifth of it when it comes straight from the side, and almost nothing when it comes from behind. [inferred, from the code of G1] An observer would then often see both edges lit. These are the project's formulas, not confirmed game behaviour.

## Sources

- S1. [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), 2021. A recreation, with statements about the game.
- S2. [flashyiyi on Sohu](https://www.sohu.com/a/425444242_667928), October 2020, in Chinese. Version 1.0, by watching.
- S3. [KallkaGo on Juejin, outline and rim light](https://juejin.cn/post/7551614404133126190), in Chinese. A recreation in three.js.
- S4. [himoqiuhan](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html), 2023, in Chinese. A recreation in Unity.
- S5. [Pavel Kornev on Habr, frame capture of the mobile build](https://habr.com/en/articles/874866), 2025, in Russian.
- S6. [Famitsu, report of miHoYo's GDC 2021 talk](https://www.famitsu.com/news/202107/23228135.html), in Japanese.
- S7. [GameRes, write-up of a miHoYo talk of 2018](https://www.gameres.com/807345.html), in Chinese. Background only.
- S8. [yuilu](https://yuilu.github.io/posts/44076.html), in Chinese. A recreation.
- S9. [ShaderJoy on Juejin](https://juejin.cn/post/7207631397094948920), in Chinese. A recreation.
- S10. [Adrian Mendez, "Genshin Impact Character Shader Breakdown"](https://adrianmendez.artstation.com/projects/wJZ4Gg). A recreation in Unity.
- G1. HoyoToon, [guide to its Genshin shader](https://github.com/Melioli/HoyoToon/wiki/Using-the-Genshin-Shader) and [source code](https://github.com/Melioli/HoyoToon). A fan project whose settings come from files taken out of the game. Facts only, in our own words; nothing was copied.
- Character doc: [amber.md](../characters/amber.md).
- Report: [2026-12-26-character-rendering.md](../references/reports/2026-12-26-character-rendering.md), section 7.

Tool documentation is listed under each brief.

## Open questions

1. On which edges does the strip show? A dark-clothed figure against a dark background, lit from one side, with both edges and the top of the head in frame, would show the sides, the top and the colour at once. Three characters would lift this doc to Established.
2. Does the strip stay in shade and at night? The same pose in sun, in shade and at night would show it.
3. Is the strip on dark cloth white, or a brighter version of the cloth? The dark-clothed figure of question 1 would show it. White boots are a weak test.
4. How wide is it, and does the width change with distance? One pose close and far at the same settings would show it.
5. Does the mobile build draw a rim at all? The shot of question 1, taken on a phone, would show it.
