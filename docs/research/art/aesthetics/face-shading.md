# Face shading (Genshin Impact)

Status: Sourced. The developer describes the method. Our own in-game stills show one face, in one light, so the way the shadow moves has not been seen yet.

Checked on: Amber, in one in-game still. No other character has an in-game shot, and the model viewers use their own light. [viewer: Amber A Face, B front]

Candidates taken in: C3, the rendering half.

This doc covers how light and shadow fall on the face. The shape of the face itself is in [Face construction](face-construction.md), and the eyes are in [Eyes](eyes.md). The shadow colours on the rest of the body, and shadows cast on the face by hair or a hat, are in [Shadow colour and self-shadowing](shadow-colour-and-self-shadowing.md).

## Production brief: Blender

1. Do not shade the face from its surface. Give it a material that mixes two flat colours, skin and skin in shadow, and let a painted map decide which one shows.
2. Paint black-and-white masks of the face shadow on the face's UV layout, one per light angle, from light in front to light behind. Do one side only, and use about nine angles for the half turn.
3. Draw each mask as a designed shape. On the shaded side keep the area under the eye lit, and on the lit side leave out any dark patch in that place.
4. Make sure the shadow only grows from one mask to the next, then merge the masks into one greyscale map that stores, for each point, the angle at which it goes dark.
5. Load that map in an Image Texture node with its colour space set to Non-Color.
6. Measure the angle between the direction the head faces and the direction of the light, seen from straight above, and feed it into the material with a driver.
7. Compare that angle with the map in a Map Range node set to Smooth Step over a very narrow range, so the edge is almost hard.
8. Flip the map left to right with a Mapping node when the light moves to the other side of the head.
9. Leave the face without the thin yellow and red bands that body skin and hair carry at the shadow edge.
10. Let the neck take the body's normal shading, so it can differ from the face with a clean edge under the jaw.

Sources for this brief:
- Rules 2 and 4, painting and merging the masks: [Anime Shading Plus, face shadow map workflow](https://erichu33.github.io/ASPDocs/en/articles/face-shadow-map-creation-and-baking-workflow.html), and [Sydian Andrew Chen, stylized facial shadow workflow](https://sydianandrewchen.github.io/projects/3-stylized-facial-shadow-workflow). Both describe the general method, not Genshin's own files
- Rules 1 and 9: [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), section on the face
- Rule 3: [Yuzu on Qiita, a study of Genshin's face shadow](https://qiita.com/Yuzu_Unity/items/d9379bd91445693c41a7), in Japanese
- Rule 5: [Blender Manual, Image Texture Node](https://www.blender.org/manual/en/render/shader_nodes/textures/image.html)
- Rule 6: [Blender Manual, Drivers](https://www.blender.org/manual/en/animation/drivers/introduction.html), and [Polycount forum, light direction in the shader editor](https://forums.polycount.com/t/solved-blender-2-8-shader-editor-is-there-a-light-direction-input-node/158948)
- Rules 7 and 8: [Blender Manual, Map Range Node](https://www.blender.org/manual/en/render/shader_nodes/converter/map_range.html) and [Mapping Node](https://www.blender.org/manual/en/render/shader_nodes/vector/mapping.html)

## Production brief: Three.js / WebGPU

1. Give the face its own `MeshBasicNodeMaterial`, so none of the scene's lights shade it from the surface.
2. Use one greyscale map for the shadow, painted for light from one side only, where each point stores the angle at which it goes dark. Set its `colorSpace` to `NoColorSpace`.
3. Attach an empty `Object3D` to the head bone, pointing out of the face, and read its world direction every frame.
4. Take the sun's direction from the `DirectionalLight`'s position and target, drop the height from both directions, and pass two uniforms to the material: the angle between them, and which side the sun is on.
5. Mirror the map's horizontal texture coordinate when the sun is on the other side.
6. In `colorNode`, compare the angle with the map through a narrow `smoothstep`, and `mix` between the lit skin colour and the shadow skin colour.
7. Let the comparison cover the full half turn, so the face is fully lit with the sun in front and fully in shadow with the sun straight behind.
8. Multiply the result by the light's colour and brightness, so the face keeps pace with the rest of the body.
9. Add no colour band at the shadow edge on the face, and no shadow map from the face onto itself.

Sources for this brief:
- Rules 2 and 5 to 7, the method: [yuilu, recreation of Genshin character rendering](https://yuilu.github.io/posts/44076.html) and [himoqiuhan, a recreation in Unity](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html), both in Chinese
- Rules 1, 5, 6 and 8: [three.js docs, MeshBasicNodeMaterial](https://threejs.org/docs/pages/MeshBasicNodeMaterial.html) and [three.js, TSL reference](https://threejs.org/docs/TSL.html), for `uniform`, `texture`, `smoothstep` and `mix`
- Rule 2: [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html)
- Rules 3 and 9: [three.js docs, Object3D](https://threejs.org/docs/pages/Object3D.html), for `getWorldDirection`, `castShadow` and `receiveShadow`
- Rule 4: [three.js docs, DirectionalLight](https://threejs.org/docs/pages/DirectionalLight.html)

## What holds

Finding: The shadow on the face is a designed shape and not the result of light falling on the model. Artists set it by hand for light from the front, from the left and right, and from behind. [official: S1, S2] They control its shape for any direction of the light. [official: S3]

Per character:
- Amber, daylight: the face is one flat tone, about `#F5CCB0`, with a single small highlight dot on the nose. The neck is slightly darker, about `#F5BFA1`, and meets the face at a hard edge under the jaw. [shot: Amber ingame-front] [doc: amber, axes 2 and 5] No shadow shape shows on the face in this still. [doc: amber, axis 2]
- Raiden Shogun: a fix in version 2.5 names "the shadow effect on the Raiden Shogun's face". [official: S4]
- Escoffier: a fix in version 5.7 says her nose highlight could display wrongly "under shadowed lighting conditions". [official: S5]
- Xilonen, Clorinde, Navia, Zhongli, Wriothesley, Valeriy: not observable. A face close-up lit from the front, both sides and behind would resolve it.

What the face looks like in different light:

| Light | Face | From |
|---|---|---|
| In front | Fully lit | A recreation [breakdown: S10]. The direction of the sun in Amber's still is unknown, so it is no test |
| From one side | The side away from the light is in shadow, but the area under that eye stays lit. The lit side gets no dark patch under its eye | One author watching the game, partly read from the method they built to match it [breakdown: S8] [inferred] |
| From the other side | The same shape, mirrored | Watching [breakdown: S9] |
| Behind | Fully in shadow | Read from the code of the settings project and two recreations [breakdown: G1, S6, S10] [inferred] |
| High or low sun | Unverified. The settings project and three recreations leave out the light's height | [breakdown: G1, S6, S7, S10] |

Range:
- The edge: almost hard, with a setting that can soften it. [breakdown: G1]
- Colour at the edge: the thin yellow and red bands seen on body skin and hair are missing on the face. [breakdown: S9]
- Colour of the shadow on a face: not observable yet. The slightly darker neck, `#F5BFA1` against `#F5CCB0`, is the closest reading. Its hue is about 21° against 24° and its saturation 34% against 28%, at the same brightness. Whether the neck is in shadow there or simply painted darker is unverified. [doc: amber, axis 5] [Face construction](face-construction.md) records two authors who found shadows painted under the neck: one on a released model, one on some characters.
- Dark places: before version 4.0, faces stayed clearly lit even in pitch darkness. [community: S11] Whether that changed later is unverified.

Exceptions: none found.

## How it is made

The developer says:
- Ordinary shading gave no good result on the face, so the team made its own shadow mask that works from the light's direction. [official: S12]
- The mask is set by hand for light from the front, left and right, and behind, so that the expression reads well in every situation. [official: S1, S2]
- As background only: in a 2018 talk on its other work, miHoYo described a simpler method, a mask on the model that weakens the shading of the face. It mentioned no mask that changes with the light. [official: S13, not about Genshin]

Observers and the settings project say:
- The effect does not come from bent surface directions. A light map shifts and mirrors as the light turns. [breakdown: S9]
- The face has its own shadow texture, separate from the shading textures of the body. [breakdown: G1]
- Only the horizontal direction of the light counts, compared with the direction the head faces. [breakdown: G1]
- Blush is stored as a mask on the face. From about version 3.0, certain faces also have a separate mask for a tinted nose. [breakdown: G1]

Recreations do: three of them store the shadow in one map as a threshold per point, compare it with the horizontal light angle, and flip it for the other side. [breakdown: S6, S7, S10] A fourth uses two channels of one texture, one for each half of the turn. [breakdown: S14]

Disagreements: none on the method. The sources differ on what happens once the light passes the ears:
- Two recreations put the whole face in shadow as soon as the light is behind the line of the ears. [breakdown: S6, S10]
- The settings project and one recreation let the shadow grow over the full half turn, so some of the face can stay lit until the light is straight behind. [breakdown: G1, S7]
- The developer names light from behind as one of the cases that artists set by hand, which fits the second reading better. [official: S1, S2] [inferred]

## Sources

- S1. [4Gamer, report of miHoYo's GDC 2021 talk](https://www.4gamer.net/games/486/G048621/20210724002/), in Japanese.
- S2. [GameLook, report of the same talk](http://www.gamelook.com.cn/2021/07/448744/), in Chinese.
- S3. [Youxi Putao on Sohu, translation of the same talk](https://www.sohu.com/a/480331378_204824), in Chinese.
- S4. [Gematsu, version 2.5 patch notes](https://www.gematsu.com/2022/02/genshin-impact-version-2-5-update-now-available), 2022.
- S5. [Sportskeeda, version 5.7 patch notes](https://www.sportskeeda.com/esports/genshin-impact-5-7-patch-notes-new-characters-events), 2025.
- S6. [ShaderJoy on Juejin](https://juejin.cn/post/7207631397094948920), in Chinese. A recreation.
- S7. [himoqiuhan](https://himoqiuhan.github.io/2023/12/07/Projects-GenshinLikeRenderingInURP2-Avatar/index.html), 2023, in Chinese. A recreation.
- S8. [Yuzu on Qiita, a study of Genshin's face shadow](https://qiita.com/Yuzu_Unity/items/d9379bd91445693c41a7), 2021, in Japanese.
- S9. [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.com/blog/9oOD/blender-npr-recreating-the-genshin-impact-shader), 2021. A recreation, with statements about the game.
- S10. [yuilu](https://yuilu.github.io/posts/44076.html), in Chinese. A recreation.
- S11. [Tencent News, global illumination in version 4.0](https://news.qq.com/rain/a/20230906A01H1J00), 2023, in Chinese.
- S12. [Famitsu, report of the GDC 2021 talk](https://www.famitsu.com/news/202107/23228135.html), in Japanese.
- S13. [miHoYo, Unite Tokyo 2018 slides](https://docswell.com/s/UnityJapan/KWLQP5-unite-tokyo-20183rd). Background only.
- S14. [Adrian Mendez, "Genshin Impact Character Shader Breakdown"](https://adrianmendez.artstation.com/projects/wJZ4Gg). A recreation in Unity.
- G1. HoyoToon, [guide to its Genshin shader](https://github.com/Melioli/HoyoToon/wiki/Using-the-Genshin-Shader) and [source code](https://github.com/Melioli/HoyoToon). A fan project whose settings come from files taken out of the game. Facts only, in our own words; nothing was copied.
- Character doc: [amber.md](../characters/amber.md).
- Report: [2026-12-26-character-rendering.md](../references/reports/2026-12-26-character-rendering.md), section 2.

Tool documentation is listed under each brief. The official sources are press reports of one talk, not the talk itself.

## Open questions

1. What shape does the shadow take, does the lit patch under the eye appear on the shaded side, and does any light remain once the sun is behind the ears? One face close-up lit from the front, left, right, behind at an angle and straight behind would show it. Three characters would lift this doc to Established.
2. Does a high sun change the shape? The same side light at noon and late in the day would show it.
3. What colour is the shadow on the face, and does it match the shadow on the neck? The side-lit close-up would give both.
4. Do the men's longer, narrower faces use the same shadow shapes as the women's? Zhongli or Wriothesley under the same side light would show it.
5. Does the small highlight on the nose stay in place when the light turns, and does it go out in shade? The same close-ups would show it.
