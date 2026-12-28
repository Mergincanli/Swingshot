# Face construction (Genshin Impact)

Status: Established for the visible shape: seven characters, six of them in two viewers and one in a single viewer. How the head is split into parts is only Sourced: it rests mainly on one breakdown of one model. One character's face has been seen in-game.

Checked on: Amber, Xilonen, Clorinde, Navia, Zhongli, Wriothesley, Valeriy. Eye line and mouth line also on thirteen others, named under Range. Child builds are out of scope.

Candidates taken in: C3, geometry side only.

This doc covers the surface of the face, nose, mouth, jaw, brows, ears, painted face marks, and where the eyes sit. The eye itself is in [Eyes](eyes.md), the hair in [Hair construction](hair-construction.md), and outlines in [Outlines](outlines.md). The way light falls on the face, which is the shading side of C3, is in [Face shading](face-shading.md).

## Production brief: Blender

These rules cover shape and paint. They hold no rule for shading.

1. Block out the head in orthographic front and side views, with the eye line 59% to 69% and the mouth line 86% to 89% of the way down from the top of the hair to the chin and the eyes 0.75 to 1.3 eye-widths apart.
2. Model half the face with a Mirror modifier as one smooth, rounded surface that runs into a small pointed chin, with no jaw corner, no line along the nose bridge and no nostrils.
3. Keep an adult woman's face short, with full cheeks, and make an adult man's face longer and narrower.
4. Pull the nose out as one small point that shows clearly only in profile.
5. Raise the lips barely off the surface, and give the nose tip and the lips the finest mesh on the head.
6. Paint a short mouth line, a small pale dot on the nose tip, any soft pink tint at the outer eye corners and, on women, a muted pink lip colour of about `#CEB0AD` on the base-colour texture in Texture Paint.
7. Give the ears a simple outer shape with no modelled inside.
8. Build each brow as its own thin strip, hold it just off the skin with the Offset of a Shrinkwrap modifier, and colour it close to the hair or in a dark tone.
9. Make the neck a separate mesh that meets the face at a hard edge under the jaw, and paint it slightly darker than the face.
10. Make mouth shapes, blinks and brow movement as Shape Keys.

Sources for this brief:
- Orthographic view: [Blender Manual, Perspective/Orthographic](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/projections.html)
- Mirror modifier: [Blender Manual, Mirror Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/mirror.html)
- Texture Paint: [Blender Manual, Texture Paint introduction](https://docs.blender.org/manual/en/latest/sculpt_paint/texture_paint/introduction.html)
- Shrinkwrap modifier and its Offset: [Blender Manual, Shrinkwrap Modifier](https://www.blender.org/manual/en/modeling/modifiers/deform/shrinkwrap.html)
- Shape Keys: [Blender Manual, Shape Keys introduction](https://www.blender.org/manual/en/animation/shape_keys/introduction.html)
- Rules 5, 7, 8, 9 and 10 follow how a model released by miHoYo is built, as described by [点P空間](https://blog.tenp-kukan.com/10741/).

## Production brief: Three.js / WebGPU

These rules cover what the runtime must keep intact. They hold no rule for shading. The model and its textures are made elsewhere.

1. Judge the face through an `OrthographicCamera` from the front and the side, because perspective cameras changed the head measurements of one and the same model by up to 17%.
2. Set `colorSpace = SRGBColorSpace` on the face's base-colour texture so the painted mouth, lip colour, nose dot and tints display as authored.
3. Keep `flatShading` at `false` on the face material and add no `normalMap` with nostrils, a nose bridge, lip folds or pores.
4. Take the mouth line, lip colour, nose dot and tints from the base-colour map, and add no edge-detection lines for them.
5. Load each brow as its own mesh and set `polygonOffset = true` on its material, with negative `polygonOffsetFactor` and `polygonOffsetUnits`, so the strip does not flicker against the skin just behind it.
6. Drive mouth shapes, blinks and brow movement through `morphTargetInfluences`.
7. Load the face and the neck as separate meshes, so the neck can carry a darker tone up to a hard edge under the jaw.

Sources for this brief:
- Orthographic camera: [three.js docs, OrthographicCamera](https://threejs.org/docs/pages/OrthographicCamera.html)
- Texture colour space: [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html)
- `flatShading` and `normalMap`: [three.js docs, MeshStandardMaterial](https://threejs.org/docs/pages/MeshStandardMaterial.html)
- `polygonOffset` and its two values: [three.js docs, Material](https://threejs.org/docs/pages/Material.html)
- `morphTargetInfluences`: [three.js docs, Mesh](https://threejs.org/docs/pages/Mesh.html)
- Rules 5, 6 and 7 follow how a model released by miHoYo is built, as described by [点P空間](https://blog.tenp-kukan.com/10741/).

## What holds

Finding: The face reads as one smooth surface with almost nothing modelled on it. The nose is a small point with no bridge line and no nostrils, the lips are barely raised, the chin is pointed and the jaw shows no angle. This holds on all seven characters. [doc: amber, axis 2] [doc: xilonen, axis 2] [doc: clorinde, axis 2] [doc: navia, axis 2] [doc: zhongli, axis 2] [doc: wriothesley, axis 2] [doc: valeriy, axis 2] What tells one face from another is its length, the brows, the lip colour, the spacing of the eyes and a few painted marks. [inferred]

Per character:
- Amber: a small pointed chin and full cheeks; the nose is visible in profile; the ears are small, simple and mostly hidden by hair. [doc: amber, axis 2] In-game, in daylight, the face is one flat tone with one small highlight dot on the nose and a short mouth line; the lip and nose volume that one viewer shows is not there. [shot: ingame-front] [doc: amber, axis 2]
- Xilonen: a small pointed chin; lips slightly raised and painted; a pale dot on the nose tip in both viewers. She has animal ears, and no human ears are visible. [doc: xilonen, axis 2]
- Clorinde: a small pointed chin; a pale pink mouth line; a pale dot on the nose tip in one viewer; ears visible beside the front locks. [doc: clorinde, axis 2]
- Navia: a small pointed chin and full cheeks; small pink lips; a pale dot on the nose tip in one viewer; a soft pink tint round the outer corner of each eye; ears visible. [doc: navia, axis 2]
- Zhongli: a longer, narrower face with a pointed chin; no lip colour; ears visible beside the side locks. [doc: zhongli, axis 2]
- Wriothesley: a long face with a pointed chin; no lip colour; a short red-brown mark under the right eye and thin lines on the throat, all drawn on; ears visible. [doc: wriothesley, axis 2]
- Valeriy: a long, narrow face with a pointed chin; no lip colour; ears covered by the side locks. One viewer only. [doc: valeriy, axis 2]

Range:

| Character | Eye line, from hair top to chin | Gap between the eyes, in eye-widths | Brows | Lip colour |
|---|---|---|---|---|
| Amber | 60–65% | about 1.0 | thin, short, dark | none recorded |
| Xilonen | about 67% | about 0.75 | short, tapered, pale khaki close to the hair | dusky rose, darker on the upper lip |
| Clorinde | hidden by the hat | about 1.3 | thin, arched, dark blue like the hair | pale pink line |
| Navia | hidden by the hat | about 0.9 | short, thin, khaki darker than the hair | pink, about `#CEB0AD` |
| Zhongli | about 62% | about 1.2 | thick, straight, dark, sloping down to the nose | none |
| Wriothesley | about 63% | about 1.0 | thick, dark, angled | none |
| Valeriy | about 59% | about 0.8 | thin, dark, sloping down to the nose | none |

All values in the table: axis 2 of each character's doc. [doc: amber, axis 2] [doc: xilonen, axis 2] [doc: clorinde, axis 2] [doc: navia, axis 2] [doc: zhongli, axis 2] [doc: wriothesley, axis 2] [doc: valeriy, axis 2]

- The eye line is measured from the top of the hair, not of the skull, so tall hair pushes the number up. [inferred]
- Eye line on the study captures, in percent from hair top to chin: Keqing 66, Jean 65, Eula 64, Yelan 64, Arlecchino 64, Mavuika 64, Dehya 64, Kazuha 66, Xiao 69, Tartaglia 61, Diluc 65, Alhaitham 62, Wriothesley 63, Arataki Itto 64, Zhongli 59. Zhongli read about 62% on the smaller sheet. [viewer: study figure] [doc: zhongli, axis 2]
- The mouth line sits at 86 to 89% on all fifteen of them. [viewer: study figure] It varies less than the eye line does.
- Seen up close on Hu Tao, Jean, Arlecchino, Yelan, Wriothesley and Zhongli, the mouth is one line, with some colour under it on Arlecchino and Yelan, and no line is drawn for the nose from the front. [viewer: study head] Some of them show a small light spot at the tip; whether it is painted or comes from the viewer's light is unverified.
- Eye size: on three women, each eye with its lash wings takes about a third of the face width. [doc: amber, axis 2] [doc: xilonen, axis 2] [doc: navia, axis 2] With the gaps above, both eyes and the space between them fill about 90% to 100% of the face from the front. [inferred] It was not measured on the other four.
- Women and men: the three men have longer faces than the four women and no lip colour. [doc: zhongli, axis 2] [doc: wriothesley, axis 2] [doc: valeriy, axis 2] The gap between the eyes does not separate the two groups, and neither does brow thickness, because Valeriy's brows are thin. [inferred]
- Lip colour is muted. Navia's reading works out at about 16% saturation and 81% value. [doc: navia, axis 2]
- Pink tint near the eyes: faint under each eye on Amber, soft round the outer corner on Navia. [doc: amber, axis 2] [doc: navia, axis 2] None is recorded on the other five; the red-orange mark on Zhongli's lower lids is in [Eyes](eyes.md).
- Nose dot: recorded on all four women, on Amber only in-game. [doc: amber, axis 2] [doc: xilonen, axis 2] [doc: clorinde, axis 2] [doc: navia, axis 2] None is recorded on the men, whose heads are 62 to 84 px tall in the view used, against 98 and 102 px for Amber and Xilonen. [doc: zhongli, axis 1] [doc: wriothesley, axis 1] [doc: valeriy, axis 1] [doc: amber, axis 1] [doc: xilonen, axis 1]
- Face colour, viewer readings (Xilonen was sampled on the body only): Amber `#FFEDD7`, Clorinde `#E5D7CB`, Navia `#E7DBD0`, Zhongli `#F3E3D0`, Wriothesley `#E2CABF`, and Valeriy `#ECD5CF` from the other viewer. [doc: amber, axis 5] [doc: clorinde, axis 5] [doc: navia, axis 5] [doc: zhongli, axis 5] [doc: wriothesley, axis 5] [doc: valeriy, axis 5] In-game, in daylight, Amber's face reads about `#F5CCB0` and her neck about `#F5BFA1`, with a hard edge between them under the jaw. [shot: ingame-front] [doc: amber, axis 5] Neither viewer is a reference for brightness, as recorded in [viewers.md](../references/viewers.md).

Exceptions:
- None of the seven breaks the finding. [doc: amber, axis 2] [doc: xilonen, axis 2] [doc: clorinde, axis 2] [doc: navia, axis 2] [doc: zhongli, axis 2] [doc: wriothesley, axis 2] [doc: valeriy, axis 2]
- Xilonen's lips are the most raised, though still slight. [doc: xilonen, axis 2]
- Xilonen is the only one with animal ears. [doc: xilonen, axis 2]
- The views are small. The iris is 35 px wide on Amber and 12 to 20 px on the others, so relief finer than that cannot be ruled out. [doc: amber, axis 3] [doc: valeriy, axis 3] [doc: navia, axis 3]

## How it is made

The developer says:
- On the shape of the face: nothing was found. The talk reports speak only about its shadow. [official: S1, S2]
- The model and its textures must fully reproduce the concept art. [official: S2]
- From version 7.0, new characters are to have better visual quality. The notice does not mention faces. [official: S3] Valeriy, from version 7.2, is the only character here from after that change, and his face fits the same description. [doc: valeriy, axis 2]
- On other work, not Genshin: in 2018 miHoYo said it makes facial expressions with blend shapes, and treats eyes, mouth and brows as separate parts. [official: S4] This is background only.

Recreations do:
- miHoYo has given away models of the game's characters for fan use since October 2020. [community: S5] S6, S7 and S8 below describe such models, not the running game.
- One breakdown describes a released model part by part, without naming the character. [breakdown: S6]
  - The mesh is finest at the nose tip and round the lips.
  - The brows float slightly off the skin.
  - The area round the eyes is a mesh of its own.
  - The head and the neck are separate meshes. The author guesses that this serves the shadow under the face.
  - A cast shadow is painted on the skin of the neck.
  - The inside of the ear is not modelled. Teeth and tongue are simple.
  - Mouth shapes, blinks and fine expressions are morphs. There are no bones for the mouth.
  - A blush shape is hidden inside the head, and a morph brings it out.
- One author lit a released model of Mona from its own surface and got messy shadows, because the unevenness of the face showed. They fixed it by borrowing the surface directions of a simple face with no relief at the eyes and mouth. [breakdown: S7] So the face does carry relief round the eyes and mouth, even though it reads as smooth. [inferred]
- A fan guide says the released models come with movement for the mouth, eyes and brows. [community: S8]
- A frame capture of the mobile version found two face entries among the character's grouped textures: one for the lower face and forehead, one for the upper face. [breakdown: S9] The article also describes pulling models and textures out of the game; only its written facts are used here.
- One recreation says shadows are painted into the textures under the neck of some characters. [breakdown: S10]

Disagreements:
- **Brows: painted or separate.** The seven character docs took the brows to be painted on the face texture and their Blender briefs said to paint them, until 2026-12-26, when those briefs were changed to follow S6. S6 found them floating off the skin. On Navia both viewers draw the brow strokes on top of the fringe locks that cross them [doc: navia, axis 2], which paint on the skin behind the hair could not do. [inferred] The briefs above follow S6. A wireframe or a close side view of two more models would settle it.
- **Smooth or not.** The viewers show little relief, while S6 and S7 point to fine modelling at the nose tip, lips and eyes. Both can be true if the relief is low. An unlit grey view of one released model from the front and the side would settle it.
- **Released model or game model.** The authors of S6 and S7 each suspect that the game's own model or data differs from the released one. In-game close-ups from the side would settle it for the visible shape, not for the parts.
- **Brows behind hair.** A player wiki says Skirk and Dahlia are the first characters whose hair is see-through, and that up close their eyes and brows show through it. [community: S11] Both arrived in version 5.7. [official: S12] The version Luna V notes fix a fault on Nefer "where her bangs overlap with her eyebrows and eyelashes", so the game treats that overlap as a special case on at least one more character. [official: S13] For older characters no source was found that says whether the game draws brows over the hair.
- **Blush.** S6 found it as a hidden shape in a released model. The research report notes, from a project that works from the game's own settings, that blush is a mask on the face. [report: character rendering, section 2] That project's page could not be reopened for this doc.
- **Nose dot.** It shows under both viewers on Xilonen [doc: xilonen, axis 2], which suggests paint. [inferred] The version 5.7 notes fix a "nose highlight" on Escoffier. [official: S12] Whether the dot is paint, a light effect or both is an open question in [Face shading](face-shading.md).

## Sources

- S1. [Famitsu report (in Japanese) of miHoYo's GDC 2021 talk "'Genshin Impact': Crafting an Anime Style Open World"](https://www.famitsu.com/news/202107/23228135.html). Silent on the nose, mouth, brows and head shape.
- S2. [4Gamer report (in Japanese) of the same talk](https://www.4gamer.net/games/486/G048621/20210724002/). Models must match the concept art; the face shadow. Silent on face shape.
- S3. [AUTOMATON, official notice for version 7.0 (in Japanese)](https://automaton-media.com/articles/newsjp/20260709-454122/).
- S4. [GameRes, write-up of a 2018 miHoYo talk (in Chinese)](https://www.gameres.com/807345.html). About the studio's other work.
- S5. [Game*Spark, on the free character models (in Japanese)](https://www.gamespark.jp/article/2020/10/08/102819.html), 2020-10-08. The models belong to miHoYo; passing them on and commercial use are forbidden.
- S6. [点P空間, a look at the structure of an MMD model in Blender (in Japanese)](https://blog.tenp-kukan.com/10741/), 2026-11-24. Says the model is the one miHoYo released in October 2020. Does not name the character.
- S7. [Yuzu on Qiita (in Japanese)](https://qiita.com/Yuzu_Unity/items/d9379bd91445693c41a7), 2021-05-02. Uses Mona's model from miHoYo's own page.
- S8. [Active Motion Pictures, Genshin Impact in Blender](https://activemotionpictures.blogspot.com/2021/07/genshin-impact-in-blender-models-and.html), July 2021.
- S9. [Pavel Kornev on Habr, frame capture of the mobile version (in Russian)](https://habr.com/en/articles/874866). Run on an Android emulator; no game version given.
- S10. [bjayers on ArtStation, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.artstation.com/blog/category/5).
- S11. [Genshin player wiki on wikiwiki.jp, Skirk (in Japanese)](https://wikiwiki.jp/genshinwiki/%E3%82%B9%E3%82%AB%E3%83%BC%E3%82%AF).
- S12. [Sportskeeda, version 5.7 patch notes](https://www.sportskeeda.com/esports/genshin-impact-5-7-patch-notes-new-characters-events).
- S13. [Icy Veins, version Luna V patch notes](https://www.icy-veins.com/genshin-impact/news/genshin-impact-luna-v-released-patch-notes/), February 2026.
- Character docs: [amber.md](../characters/amber.md), [xilonen.md](../characters/xilonen.md), [clorinde.md](../characters/clorinde.md), [navia.md](../characters/navia.md), [zhongli.md](../characters/zhongli.md), [wriothesley.md](../characters/wriothesley.md), [valeriy.md](../characters/valeriy.md).
- Captures of the other characters: "Study captures" in [references/shots.md](../references/shots.md).
- Viewer limits: [viewers.md](../references/viewers.md).

Pages were read as extracted text, so pictures in them were not seen. Translations are ours. Tool documentation is listed under each brief.

## Open questions

1. Are the brows separate strips on every character? A wireframe view of two or three released models would show it.
2. Does the face look as smooth in-game on the other six as on Amber? A face close-up of each, from the front and exactly from the side, in flat light, would settle it.
3. Does the game draw the brows over the fringe on characters older than version 5.7? A close-up of Navia with a lock crossing a brow would show it.
4. How far down the head do the eyes sit under Clorinde's and Navia's hats? A viewer capture with the hat hidden would give the number.
5. Is the eye-to-face width of about a third the same on the men and on Clorinde? It can be measured on the viewer sheets already used.
6. Do men have the nose dot and women always a lip colour? Larger views of the three men and of Amber would show it.
7. Which model does the phoshco viewer show, the released one or the game's? A [similar viewer](https://genshinmodelviewer.com/) credits "Phoshco/gi" for its models and says they come from official releases and fan archives. [community] If the phoshco viewer uses the same files, our sheets show released models too.
