# Shadow colour and self-shadowing (Genshin Impact)

Status: Emerging. The sources disagree on whether a character casts shadows on itself and whether it can stand half in shade. The part about shadow colour is firmer: on its own it would be Sourced.

Checked on: Amber, in two in-game stills. No other character has an in-game shot, and the model viewers use their own light. [viewer: Amber A Front, B front]

Candidates taken in: C9, C10.

This doc covers the colour of the shaded side of a character, the edge between light and shade, and the shadows that fall on a character. The shadow on the face follows its own rules, see [Face shading](face-shading.md). Darker shapes painted into the base colour are in [Painted lines and fold shapes](painted-lines-and-fold-shapes.md).

## Production brief: Blender

1. Give each material one lit colour and one shadow colour. Turn a Diffuse shader into plain colour with a Shader To RGB node, and split it with a Color Ramp set to Constant. This works in EEVEE only.
2. Pick the shadow colour by hand. Shift its hue as well as its brightness, and never make it by darkening the lit colour with grey or black.
3. Keep the edge between the two almost hard, with only a trace of softness.
4. On body skin and hair, add a faint yellow band on the lit side of the edge and a faint red band on the shadow side. Leave the face without them.
5. Paint a greyscale mask that adds to the shading before the split: black stays in shadow, white stays lit, and mid grey follows the light.
6. Prepare two sets of shadow colours, a warm set for day and a cool set for night, and blend between them with one control for the whole figure.
7. Keep the figure from casting shadows on itself: give it a sun of its own, and use Shadow Linking to take the figure out of the objects that block that sun.
8. Add one control that puts the whole figure in shade at once. In shade, show only the shadow colours, with no lit side left.
9. Let the brightness of both colours follow the surroundings a little, but keep the figure easy to read in dark places.

Sources for this brief:
- Rule 1: [Blender Manual, Shader To RGB](https://www.blender.org/manual/en/render/shader_nodes/converter/shader_to_rgb.html), and [gskinner blog, "Blender: Shader to RGB Node"](https://blog.gskinner.com/archives/2020/05/shader-rgb-node.html) for the ramp set to Constant
- Rules 4, 7 and 8, what the game shows: [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader)
- Rule 5: [Blender Manual, Image Texture Node](https://www.blender.org/manual/en/render/shader_nodes/textures/image.html)
- Rules 6 and 8, one control for many materials: [Blender Manual, Attribute Node](https://www.blender.org/manual/en/render/shader_nodes/input/attribute.html) and [Drivers](https://www.blender.org/manual/en/animation/drivers/introduction.html)
- Rule 7: [Blender Manual, Light Linking](https://docs.blender.org/manual/en/latest/render/lights/light_linking.html). The page names an EEVEE panel for light linking and does not say outright that the shadow part works in EEVEE, so test it first

## Production brief: Three.js / WebGPU

1. Write the body materials as node materials. Take the dot product of the surface direction and the sun's direction, and cut it into lit and shaded with a very narrow `smoothstep`.
2. Give every material its own shadow colours as uniforms: one for day, one for night. Shift their hue as well as their brightness, and `mix` between them with one time-of-day uniform.
3. On body skin and hair, add a faint yellow band just on the lit side of the edge and a faint red band just inside the shadow. Leave the face without them.
4. Sample a painted mask with `colorSpace = NoColorSpace` and add it to the dot product before the cut, so black stays in shadow, white stays lit, and mid grey follows the sun.
5. Set `castShadow = true` and `receiveShadow = false` on every mesh of the character, so it throws a shadow on the ground and none on itself.
6. Test once per frame whether anything stands between one point on the character and the sun, and pass the answer to all its materials as one uniform.
7. When that point is in shade, show the shadow colours on the whole figure and drop the lit side. Make the change quick; it is a switch and not a fade.
8. Multiply the final colour by the light around the character, and keep a lower limit so the figure stays readable in the dark.

Sources for this brief:
- Rules 1 to 4 and 8: [three.js, TSL reference](https://threejs.org/docs/TSL.html), for `normalWorld`, `dot`, `smoothstep`, `mix`, `uniform` and `texture`
- Rules 1 to 4, the method: [ShaderJoy](https://juejin.cn/post/7207631397094948920) and [KallkaGo, highlights and shadow colours, a recreation in three.js](https://juejin.cn/post/7384629198130151463), both in Chinese
- Rule 4: [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html)
- Rule 5: [three.js docs, Object3D](https://threejs.org/docs/pages/Object3D.html)
- Rule 6: [three.js docs, Raycaster](https://threejs.org/docs/pages/Raycaster.html) and [DirectionalLight](https://threejs.org/docs/pages/DirectionalLight.html)

## What holds

Finding, shadow colour: The shaded side has its own colour, which shifts in hue and is not just the lit colour made darker. [doc: amber, axis 10] It is set per character [breakdown: S1] and per material. [breakdown: G1] There is a warm set for day and a cool set for night. [breakdown: G1, S2] The surroundings and the artist's taste change it further. [official: S3, S4]

Finding, shadows on the character: In the versions of 2020 and 2021, and in the mobile build, a character cast no shadow on itself and went into shade as a whole. [breakdown: S1, S5, S6] Whether this still holds on PC and PS5 is open, see Disagreements.

Per character:
- Amber, dim light: the white boots split into two flat tones with a hard edge, lit about `#A4A5A4` and shadow about `#756B78`. [shot: Amber ingame-back] [doc: amber, axis 10]
- Amber, daylight: face and thigh each read as one flat tone, which fits the second finding but does not test it. [shot: Amber ingame-front] [doc: amber, axis 5]
- Noelle: on her hair, a faint yellow band sits on the lit side of the edge and a faint red band inside the shadow. [breakdown: S1]
- Mona and Ganyu: named as examples of characters whose hat brim or arm throws no shadow on them. [breakdown: S1]
- Eula: named as the example of tree shade that moves over the body. [official: S4]
- Xilonen, Clorinde, Navia, Zhongli, Wriothesley, Valeriy: not observable. The same pose in sun, in shade and at night would resolve it.

The one shadow edge we can sample:

| | Lit | Shadow | Change |
|---|---|---|---|
| Amber's white boots, dim light | `#A4A5A4` | `#756B78` | |
| Hue | none, neutral grey | 286°, purple | from neutral to purple |
| Saturation | 1% | 11% | up by 10 points |
| Value | 65% | 47% | times 0.73 |

The numbers are worked out from the two samples in the character doc. [doc: amber, axis 10] [inferred] They are one reading at one time of day.

Range:
- Materials: up to five per character, each with its own shadow colours. [breakdown: G1] One recreation reads the five as hard parts, soft cloth, metal, tights and skin. [breakdown: S2]
- Number of colours: it differs per character. Ganyu is said to have five for the body and four for the hair. [breakdown: S7]
- The edge: slightly soft, not razor hard. [breakdown: S8] On Amber's boots it reads as hard at the size of our still. [doc: amber, axis 10]
- The band along the edge: yellow and red on hair and body skin [breakdown: S1], described elsewhere as a thin extra band of another colour. [breakdown: S8, S5] The face does not have it. [breakdown: S1]
- Fixed places: a painted mask keeps some areas always lit or always shaded, and only the areas between react to the light. [breakdown: G1, S7] The painted shadows stay visible in dark places too. [breakdown: S5]
- Dark places: characters stay quite bright there, as if the light had a lower limit. [breakdown: S5] Seen in version 1.0. What version 4.0 changed is unverified.
- Shadow on the ground: at the lowest shadow quality only a round shadow remains under the feet. At every higher setting it follows the light. PC, version 2.4. [community: S9]

Exceptions:
- Shade under trees may be a special case. The developer describes it falling on a walking character. [official: S4, S10]
- The fringe may throw a faint shadow on the face, with one colour for day and one for night. [breakdown: G1] Whether the game shows this is unverified.

## How it is made

The developer says:
- The darkness of the shadows changes with the colour of the surroundings, and the artist's preference can be applied on top. [official: S3, S4]
- The step from light to shadow can be tuned by hand for each material and each strength of light. [official: S4]
- Characters and scenery are drawn separately, so a character keeps its look, and its shadow tones take the background into account. [official: S10, S11]
- When the light around a character changes, the character's brightness changes with it. [official: S4]
- For the PS5 version, character shading got a significant upgrade, with more detailed real-time shadows. [official: S12]
- On console, soft contact shade is calculated from simple capsules around the limbs and torso, because a character standing in shade seemed to float. [official: S13]
- As background only, from miHoYo's other work: shading made of lighter and darker values alone looks dirty in the shadows, so each layer gets its own colour. [official: S14, not about Genshin]

Recreations do: the shadow colours sit in a small colour strip with ten rows, five warm rows for day and five cool rows for night, one row per material. [breakdown: S2, S15] The settings project works the same way, and falls back to two plain colours per material when a character has no strip. [breakdown: G1] One green channel in the shading texture holds the painted mask. [breakdown: G1, S7]

Disagreements:

Does a character cast shadows on itself?

| Says no | Says yes, or points that way |
|---|---|
| "Characters have no self-shadow at all." Version 1.0, mostly on a phone. [breakdown: S5] | More detailed real-time shadows on characters on PS5, October 2021. [official: S12] It does not say self-shadow. |
| "In almost all cases" a model and its accessories cast none on itself. June 2021. [breakdown: S1] | Changing PC settings from low to high changed the shadows on a character's face. Screenshots from before release. [community: S16] |
| Shadows are not applied to characters. Mobile build, published January 2025. [breakdown: S6] | A step that draws the fringe's shadow on the face. [breakdown: G1] |

Can a character stand half in shade?

| Says no, the whole figure switches | Says yes, or points that way |
|---|---|
| "Even when standing on the edge of a shadow, it is not partially cast on the character." [breakdown: S1] | Dappled tree shade moves over Eula's body. [official: S4] |
| In shade the lit result is dropped at once, so lit and unlit sides look the same. [breakdown: S5] | Special shading lets a tree's shadow fall on a walking character. [official: S10] |
| The whole character gets darker on entering a shadow. Mobile build. [breakdown: S6] | |
| The light jumps at a shadow's edge, with a visible delay when moving fast. PC, October 2020. [breakdown: S17] | |

Both columns can be true if trees are a special case and buildings are not. [inferred] Nobody has said so. The briefs follow the left column, because it has more independent observers and the only frame capture.

## Sources

- S1. [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), 2021. A recreation, with statements about the game.
- S2. [ShaderJoy on Juejin](https://juejin.cn/post/7207631397094948920), in Chinese. A recreation.
- S3. [Famitsu, report of miHoYo's GDC 2021 talk](https://www.famitsu.com/news/202107/23228135.html), in Japanese.
- S4. [Youxi Putao on Sohu, translation of the same talk](https://www.sohu.com/a/480331378_204824), in Chinese.
- S5. [flashyiyi on Sohu](https://www.sohu.com/a/425444242_667928), October 2020, in Chinese. Version 1.0, by watching.
- S6. [Pavel Kornev on Habr, frame capture of the mobile build](https://habr.com/en/articles/874866), 2025, in Russian.
- S7. [yuilu](https://yuilu.github.io/posts/44076.html), in Chinese. A recreation.
- S8. [Adrian Mendez, "Genshin Impact Character Shader Breakdown"](https://adrianmendez.artstation.com/projects/wJZ4Gg). A recreation in Unity.
- S9. [sttty, PC graphics settings for version 2.4](https://sttty1022.com/blog/genshin_graphic_2_4/), in Japanese.
- S10. [4Gamer, report of the GDC 2021 talk](https://www.4gamer.net/games/486/G048621/20210724002/), in Japanese.
- S11. [GameLook, report of the same talk](http://www.gamelook.com.cn/2021/07/448744/), in Chinese.
- S12. [GamesRadar, the miHoYo team on the PS5 version](https://www.gamesradar.com/genshin-impact-on-ps5-was-built-almost-entirely-from-the-ground-up/), 2021.
- S13. [miHoYo, console rendering talk, slides by Zhenzhong Yi](https://image.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi).
- S14. [GameRes, write-up of a miHoYo talk of 2018](https://www.gameres.com/807345.html), in Chinese. Background only.
- S15. [KallkaGo on Juejin, highlights and shadow colours](https://juejin.cn/post/7384629198130151463), in Chinese. A recreation in three.js.
- S16. [HoYoLAB, comparison of low and high PC settings](https://www.hoyolab.com/article/15008).
- S17. [2401DEM on Sohu](https://www.sohu.com/a/425988362_667928), 2020, in Chinese.
- G1. HoyoToon, [guide to its Genshin shader](https://github.com/Melioli/HoyoToon/wiki/Using-the-Genshin-Shader) and [source code](https://github.com/Melioli/HoyoToon). A fan project whose settings come from files taken out of the game. Facts only, in our own words; nothing was copied.
- Character doc: [amber.md](../characters/amber.md).
- Report: [2026-12-26-character-rendering.md](../references/reports/2026-12-26-character-rendering.md), sections 4 and 5.

Tool documentation is listed under each brief. S3, S4, S10 and S11 are press reports of one talk, not the talk itself, and they describe its tree demonstration in different ways.

## Open questions

1. Does an arm or a hat brim throw a shadow on the body today? Clorinde or Navia with the sun above the hat brim, on PC or console, would show it. The same shot on mobile would show whether platforms differ.
2. Can a figure be half in shade? Two short clips would settle it: one standing across the straight shadow edge of a building, and one walking slowly under a tree. The recording of the developer's talk may settle the tree part: [GDC on YouTube](https://www.youtube.com/watch?v=-JFyAdI_rO8), found but not watched.
3. What are the shadow colours of skin, hair, cloth and metal, by day and at night? One pose in sun, in shade and at night, close enough to sample both sides of an edge, on three characters. This would settle the colour half of this doc.
4. Does Valeriy follow the same rules? He came in version 7.2, and the visuals of new characters changed in 7.0. The same three shots of him would show it.
5. How does the figure look in a dark cave since version 4.0? One shot would show whether the lower limit on brightness is still there.
