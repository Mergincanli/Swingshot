# Outlines (Genshin Impact)

Status: Sourced. The method and the colour per material rest on breakdowns. In-game, the line has been seen on one character only.

Checked on: Amber, in two in-game stills. No other character has an in-game shot, and neither model viewer draws outlines. [viewer: Amber A Front, B front]

Candidates taken in: C11.

This doc covers the line the game draws around a character. Seams, creases and other lines painted on the surface are in [Painted lines and fold shapes](painted-lines-and-fold-shapes.md). The light strip just inside the line is in [Rim light](rim-light.md).

## Production brief: Blender

1. Add a Solidify modifier as the last modifier on the body, clothing and hair meshes, with a negative Thickness, Flip Normals on, and Material Offset set to 1.
2. Place an outline material in the slot directly after each base material, built from a single Emission shader, with Backface Culling on and its shadow turned off.
3. Give each outline material a darker tone of the surface it borders, at about three quarters of that surface's brightness and close to its hue.
4. Raise the saturation of the line on skin, so it reads as warm brown and not as grey, and never set any line to pure black.
5. Set the Thickness so the line is about 0.3% of the figure's height when the full figure fills most of the frame.
6. Raise the Thickness as the camera moves back, so the line keeps about the same width on screen, and let it thin out once the figure is small in the frame.
7. Assign a Vertex Group to the modifier with a weight of 1 everywhere, and lower the weight only where the line must get thinner, such as on the face.
8. Let this line draw only the silhouette and the edges where one part overlaps another, and add no seams or creases with it.

Sources for this brief:
- Rules 1 and 2, the full set-up: [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), section on outlines. Written for a 2021 version of Blender, where the material's shadow mode was set to None
- Rules 1 and 5 to 7, the modifier's options: [Blender Manual, Solidify Modifier](https://www.blender.org/manual/en/modeling/modifiers/generate/solidify.html)

## Production brief: Three.js / WebGPU

1. Draw every character mesh a second time with the same geometry and skeleton and a material whose `side` is `BackSide`.
2. In that material's `positionNode`, move each vertex outward along its normal by the line width.
3. Store a second set of normals, averaged across hard edges, as a geometry attribute and use it for this push, so the line does not split at corners.
4. Multiply the width by a value stored per vertex, so parts of the model can carry a thinner line.
5. Scale the width with the distance to the camera, so the line keeps about the same thickness on screen up to a middle distance and gets thinner beyond it.
6. Set the line's colour per material through `colorNode` in an unlit `MeshBasicNodeMaterial`, as a darker tone of the surface at about three quarters of its brightness, never black.
7. Leave `castShadow` and `receiveShadow` off on the outline meshes.
8. Do not find the outline with an edge-detection pass over the finished image.

Sources for this brief:
- Rules 1 to 4, the method: [yuilu, recreation of Genshin character rendering](https://yuilu.github.io/posts/44076.html) and [KallkaGo, outline and rim light, a recreation in three.js](https://juejin.cn/post/7551614404133126190), both in Chinese
- Rule 1: [three.js docs, Material](https://threejs.org/docs/pages/Material.html), property `side`, and [SkinnedMesh](https://threejs.org/docs/pages/SkinnedMesh.html) for sharing a skeleton
- Rules 2 to 5: [three.js, TSL reference](https://threejs.org/docs/TSL.html), for `positionNode`, `positionLocal`, `normalLocal`, `attribute` and `positionView`
- Rule 6: [three.js docs, MeshBasicNodeMaterial](https://threejs.org/docs/pages/MeshBasicNodeMaterial.html)
- Rule 7: [three.js docs, Object3D](https://threejs.org/docs/pages/Object3D.html)

## What holds

Finding: A thin line surrounds the character and separates parts that overlap. Its colour follows the material it borders and is not black. [doc: amber, axis 6] A breakdown says the same for the whole game: all characters have "a thin, dark outline", and some materials tint it slightly to match. [breakdown: S1]

Per character:
- Amber, daylight: the line runs around the whole silhouette and between overlapping parts. It is about 2 px wide on a figure at least 724 px tall. [shot: Amber ingame-front] [doc: amber, axis 6]
- Amber, dim light: a dark brown line separates the thigh from the grass and is darker than both. [shot: Amber ingame-back] [doc: amber, axis 6]
- Xilonen, Clorinde, Navia, Zhongli, Wriothesley, Valeriy: not observable. In-game shots at two distances would resolve it.

Colour, sampled from Amber's stills [doc: amber, axes 6 and 10]:

| Where | Surface in-game | Line | Change |
|---|---|---|---|
| Hair, daylight | `#5A2D3A`: hue 343°, saturation 50%, value 35% | `#462638`: hue 326°, saturation 46%, value 27% | Value times 0.8, hue a little cooler |
| Skin at the jaw, daylight | `#F5CCB0`: hue 24°, saturation 28%, value 96% | `#B2785E`: hue 19°, saturation 47%, value 70% | Value times 0.7, clearly more saturated |
| Thigh, dim light | not sampled | `#533E20`: hue 35°, saturation 61%, value 33% | |

The change column is worked out from the samples. [inferred] The stills have an unknown version, platform and preset, so these are readings and not targets.

Range:
- Width: about 0.3% of figure height, in one still. [doc: amber, axis 6]
- Colours per character: up to five, one per material. [breakdown: G1]
- Image settings change the line. At a render resolution of 0.6 it gets thicker and the line of the eyelid breaks up. The "character dynamic resolution" setting makes outlines smoother. [community: S2]
- Objects: one viewer of early footage found outlines on characters only, not on props. The footage is probably from before release. [breakdown: S3]

Exceptions: none found. One character is too few to call the range a rule.

## How it is made

The developer says: nothing was found about outlines on Genshin's characters. Five press reports of miHoYo's 2021 talk were read for this; the two cited here are silent on it. [official: S4, S5] As background only, from miHoYo's other work: a 2018 talk draws character outlines with a back-facing copy of the model, stores the width per vertex, and corrects it for distance. It keeps image-based outlines for scenery. [official: S6, not about Genshin]

Recreations do:
- First, what is not a recreation. A frame capture of the mobile build shows a slightly swollen copy of the character drawn for the ink outline. [breakdown: S7] It is the only direct look at the game's own steps.
- A public project that works from the game's material settings has five outline colours, a width stored per vertex, an optional width texture, and a width channel for the face. It scales the width at three distances and for the field of view. [breakdown: G1]
- With that project's default values, the width on screen drops by about a quarter between half a unit and six units from the camera, and falls in proportion to distance after that. [inferred] They are the project's defaults, not confirmed game values.
- In that project the line can also mix in a darkened version of the texture under it. [breakdown: G1]
- Inner lines: the same project lists a texture of detail lines that get thicker or thinner with the distance to the camera. [breakdown: G1] This is separate from the outline. Whether it draws the painted seams described in [Painted lines and fold shapes](painted-lines-and-fold-shapes.md) is unverified.
- Four recreations push out a back-facing copy of the model. [breakdown: S1, S8, S9, S10] Three keep the width in the vertex colour's alpha channel. [breakdown: S8, S9, S10] Each handles distance in its own way.
- One recreation finds edges in the finished image from depth and normals, and suppresses them on the face. [breakdown: S11] It does not say the game does this.

Disagreements: only one recreation uses edge detection, and it presents this as its own choice. The capture and the author who describes the game both point to a swollen copy. The capture is of the mobile build; that PC and console do the same is unverified. A close-up of a concave fold on PC would settle it, because a swollen copy leaves such a fold without a line while edge detection draws one. [inferred]

## Sources

- S1. [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), 2021. A recreation in Blender, with statements about the game from watching it.
- S2. [genlab, graphics settings](https://genlab.moe/genshin/graphic-setting/), 2025, in Japanese.
- S3. [liangz0707, guesses about how Genshin is made](https://liangz0707.github.io/whoimi/blogs/GameAnalysis/%E7%B1%B3%E5%93%88%E6%B8%B8%E5%8E%9F%E7%A5%9E%E7%BB%86%E8%8A%82%E5%AE%9E%E7%8E%B0%E7%8C%9C%E6%B5%8B.html), in Chinese. From low-resolution video.
- S4. [Famitsu, report of miHoYo's GDC 2021 talk](https://www.famitsu.com/news/202107/23228135.html), in Japanese. Silent on character outlines.
- S5. [GameLook, report of the same talk](http://www.gamelook.com.cn/2021/07/448744/), in Chinese. Mentions line treatment for trees only.
- S6. [miHoYo, Unite Tokyo 2018 slides](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd), slides 40 to 42. The title names Honkai Impact 3rd. Background only.
- S7. [Pavel Kornev on Habr, frame capture of the mobile build](https://habr.com/en/articles/874866), 2025, in Russian.
- S8. [ShaderJoy on Juejin](https://juejin.cn/post/7207631397094948920), in Chinese. A recreation.
- S9. [yuilu](https://yuilu.github.io/posts/44076.html), in Chinese. A recreation.
- S10. [KallkaGo on Juejin, outline and rim light](https://juejin.cn/post/7551614404133126190), in Chinese. A recreation in three.js.
- S11. [Adrian Mendez, "Genshin Impact Character Shader Breakdown"](https://adrianmendez.artstation.com/projects/wJZ4Gg). A recreation in Unity.
- G1. HoyoToon, [guide to its Genshin shader](https://github.com/Melioli/HoyoToon/wiki/Using-the-Genshin-Shader) and [source code](https://github.com/Melioli/HoyoToon). A fan project whose settings come from files taken out of the game. Facts only, in our own words; nothing was copied.
- Character doc: [amber.md](../characters/amber.md).
- Report: [2026-12-26-character-rendering.md](../references/reports/2026-12-26-character-rendering.md), section 6.

Tool documentation is listed under each brief.

## Open questions

1. Does the line keep its width on screen as the camera moves back? The same pose close and far, at the same settings, would show it.
2. Do the other six characters follow the same colour rule? One sharp in-game close-up each, with skin, hair, cloth and metal in frame, would settle it and could lift this doc to Established.
3. Where on the body does the line get thinner or vanish? A face close-up and a full figure at high render resolution would show it.
4. Do weapons and other props carry the line? One shot with a weapon in hand would show it.
5. Does the line get darker in shade and at night? One pose in sun, shade and at night would show it.
