# Boots and shoes (Genshin Impact)

Status: Established. The findings are on the shape side: how footwear is built and what is painted on it, seen up close in viewer captures of sixteen characters. No footwear has been checked in an in-game shot for this doc.

Checked on: Jean, Wriothesley, Eula, Dehya, Clorinde, Arlecchino, Tartaglia, Diluc (boots); Keqing, Furina, Hu Tao, Zhongli (shoes); Yelan, Mavuika, Alhaitham, Kazuha (seen with the legwear).

Candidates taken in: C21, C26.

This doc covers everything from the boot top to the sole. The legs above are in [Trousers, shorts and skirts](trousers-shorts-and-skirts.md), the colour of the metal in [Palette and metal colour](palette-and-metal-colour.md).

The captures behind this doc are listed under "Study captures" in [references/shots.md](../references/shots.md). Their two-tone light and their outlines were added for the study and are not evidence. Only the shape, the colours and what is painted on the surface are used here.

## Production brief: Blender

1. Build a boot from three stacked parts with a visible seam between them: a wide top, a plain shaft and a foot with its own sole.
2. Make the top wider than the leg below it, as a turned cuff about one and a half times the calf, a funnel, a flared plate or a knee guard that rises to a point.
3. Leave the shaft plain, with at most one long line or a pair of grooves from knee to ankle.
4. Show the ankle with two or three small bumps in the outline and at most two short painted creases beside them.
5. Give the foot either a low block heel under a thick dark sole that sticks out all round like a rim, or a narrow high heel with a pointed toe, and cut the point off in a short straight edge.
6. Repeat one accent colour or metal on toe cap, sole edge and heel, so that the three read as one set.
7. Paint one or two pale shapes with hard edges on the toe and the instep of leather, and none on cloth or matt parts.
8. Paint a dark band under every cuff, strap and bow on the surface below it.
9. Build buckles, studs and toe plates from a few flat faces and paint each face in one tone.
10. Put a bright colour where it shows only from behind or below, such as the inside of the heel, the arch or the sole.

Sources for this brief:
- Texture Paint: [Blender Manual, Texture Paint introduction](https://docs.blender.org/manual/en/latest/sculpt_paint/texture_paint/introduction.html)
- Building the pair: [Blender Manual, Mirror Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/mirror.html)
- Judging the outline from front and side: [Blender Manual, Perspective/Orthographic](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/projections.html)

## Production brief: Three.js / WebGPU

The footwear and its textures are authored elsewhere; these rules cover what the runtime must keep intact.

1. Set `colorSpace = SRGBColorSpace` on the base-colour map, so that the pale shapes on leather keep their hard contrast.
2. Take the shine on leather from the base-colour map, and do not add a second one with a low `roughness` or an environment map.
3. Keep the faces of buckles, studs and toe plates flat: do not call `computeVertexNormals()` on indexed geometry that is meant to look faceted, because it averages the normals of faces that share a vertex.
4. Give the inside of open boot tops and turned cuffs their own inner faces, and use `side = DoubleSide` only where both faces look the same.
5. Keep straps that stick out behind the calf, heel ornaments and the rim of the sole in every level of an `LOD`, because they shape the outline.
6. Place the figure on the ground by the lowest point of the sole with `Box3.setFromObject()`, not by the ankle, because soles run from thin to as thick as the foot.
7. Check the pair once from front and side through an `OrthographicCamera`: top, shaft and foot must separate by outline or by tone alone.

Sources for this brief:
- Texture colour space: [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html) and [three.js docs, Texture](https://threejs.org/docs/pages/Texture.html)
- `roughness` and `envMap`: [three.js docs, MeshStandardMaterial](https://threejs.org/docs/pages/MeshStandardMaterial.html)
- Averaged normals: [three.js docs, BufferGeometry](https://threejs.org/docs/pages/BufferGeometry.html)
- Material sides: [three.js docs, Material](https://threejs.org/docs/pages/Material.html)
- Detail by distance: [three.js docs, LOD](https://threejs.org/docs/pages/LOD.html)
- Measuring: [three.js docs, Box3](https://threejs.org/docs/pages/Box3.html) and [OrthographicCamera](https://threejs.org/docs/pages/OrthographicCamera.html)

## What holds

Finding:
- **Stacked parts.** A boot is a wide top, a quiet shaft and a foot with a strong shape. The parts meet at a hard seam and often change material there.
- **The top is wider than the leg.** This holds on six of eight boots and makes the shin look slim. [inferred for the effect]
- **Toe, sole and heel belong together.** One metal or accent colour runs through at least two of the three on seven characters.
- **Shine is a painted shape.** Leather carries one or two pale shapes on the toe or the instep. Matt cloth next to it carries none.

The evidence is in the tables and ranges below. All of it comes from the footwear captures of the character named, and for Yelan, Mavuika, Alhaitham and Kazuha from the legwear captures. [viewer: study footwear] [viewer: study legwear]

Per character, boots:

| Character | Top | Shaft | Ankle | Foot, sole and heel |
|---|---|---|---|---|
| Jean | copper knee plate that rises above the knee to a point | white shell in front, lavender-grey material behind, a small bow and lacing at the back | two short thin lines | copper toe cap that runs on as a thin line along the sole; dark narrow heel with a gold inner face |
| Wriothesley | carved thigh plate with a pale metal border, then a plain dark cloth sleeve | two long grooves with a light line beside them; three straps whose ends stick out behind the calf | covered by a slanted buckle strap | thick block sole with cut-outs; metal plates at toe and heel |
| Eula | wrapped top with a point on one side, a brighter blue layer with a lace edge below it | smooth, slate at the thigh to near-black at the ankle; one light stripe from the diamond to the toe | plain | silver toe plates in two layers; bright blue arch under the foot |
| Dehya | folded cuff about 1.5 times the calf; gold knee plate with an open middle | plain, one thin gold-brown line | separate collar with eyelets that stands off the leg | toe, sole and heel are one gold piece, curled up at the toe |
| Clorinde | white turned cuff, wider at its lower edge; gold bird above its rim | white, two gold eight-sided buttons on the outer side | soft shade only | curled gold edge between white shaft and dark foot; gold heel and sole line; sharp toe cut off straight |
| Arlecchino | straight laced shaft of matt black cloth | no light on it at all; lacing painted flat | bundle of long thin wedges | shiny foot with pale violet shapes; gold toe point; gold claw round the heel with a red stone |
| Tartaglia | open shaft, the outer half much higher than the inner | plain; two straps on the inner side; a hanging chain; copper studs | two or three bumps in the outline, two pointed creases | thick dark sole that sticks out like a rim; block heel; one copper V on the instep |
| Diluc | funnel of overlapping flaps, much wider than the ankle, with a brown thorned edge | four closures in a row; a red stone on the outer side only | hidden by the closures | second leather with a scalloped edge on the toe; low square heel |

Per character, shoes and other footwear:

| Character | Kind | What stands out |
|---|---|---|
| Keqing | pump | gold leaves climbing above the heel; a flap folded over the foot; one pearl; toe cut off in a short straight edge |
| Furina | heeled loafer | bow with a dark halo painted behind it; one soft violet patch on the toe; bright blue inside the heel |
| Hu Tao | loafer with a low block heel | metal bit with four or five flat faces; one raised line parallel to the sole; two faint marks across the instep |
| Zhongli | flat slip-on | terracotta sole, the only colour on a black shoe; pale line that ends in a square spiral |
| Yelan | heeled shoe joined to the legging | pale violet toe cap with one large light shape; gold rim with a dark halo round it; bright blue behind the heel |
| Mavuika | ankle shoe on a platform | flared collar; copper fin that stands off the ankle; orange zigzag on a red platform |
| Alhaitham | matt black boot under a turned trouser cuff | three bumps at the ankle and almost no line; one gold sole from heel to a curled toe |
| Kazuha | split-toed sock on a platform sandal | plain black shin guard tied with rope; sole about as high as the foot |

Range:
- **Wider than the leg:** Jean, Wriothesley, Dehya, Clorinde, Tartaglia and Diluc. Not on Eula, whose boot fits the thigh, or on Arlecchino, whose shaft is straight. [viewer: study footwear]
- **Heels.** Nine of the ten women wear a heel or a platform; Hu Tao wears a low block. None of the six men wears a narrow high heel: they have block heels, thick soles or flat shoes. Wriothesley, Tartaglia and Kazuha have the thickest soles. [viewer: study footwear] [viewer: study legwear]
- **Shared accent at toe, sole or heel:** copper on Jean, gold on Dehya, Clorinde, Arlecchino and Alhaitham, silver on Eula and Wriothesley. [viewer: study footwear] [viewer: study legwear]
- **Painted shine:** hard-edged pale shapes on Arlecchino's foot, Yelan's toe cap and Wriothesley's toe; a soft patch on Furina, Hu Tao and Zhongli. [viewer: study footwear] [viewer: study close-up] It shows in both viewers on Arlecchino, `#5D5C70` on `#454650` in the phoshco viewer, so it is taken as painted. [viewer: Arlecchino study close-up] For the others only one viewer was compared, and the viewer's own light may add to it.
- **Hidden bright colour:** blue under Eula's foot and inside Furina's and Yelan's heels, terracotta under Zhongli's shoe, gold inside Jean's heel. [viewer: study footwear]
- **Asymmetry inside one boot.** Fastenings and stones sit on one side of the boot: the outer side on Diluc and Clorinde, the inner side for Tartaglia's straps. The pair stays mirrored. [viewer: study footwear]

Exceptions:
- Eula's boot has no ankle mark and no wide top. It is one smooth surface from thigh to toe, and the light stripe does the work.
- Zhongli's and Hu Tao's shoes are plain by comparison, with one ornament each.

## How it is made

The developer says: nothing was found on footwear.

Recreations and breakdowns do:
- One recreation says that some non-metal materials in the game also carry a specular highlight, with adjustable roughness, and names Xiao's shirt. [breakdown: S1] So the game may add a moving highlight on top of the painted one on leather. [inferred]
- A frame capture of the mobile build puts the body and almost all clothing on one texture sheet. [breakdown: S2] Boots would then share it with the rest of the outfit. [inferred]

Disagreements: none between sources. The open point is whether the pale shapes on leather are painted only, or also mark where the game's own highlight appears.

## Sources

- S1. [bjayers on ArtStation, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.artstation.com/blog/category/5). A recreation in Blender, mixed with statements about the game.
- S2. [Pavel Kornev on Habr, frame capture of the mobile build](https://habr.com/en/articles/874866), 20 January 2025, in Russian.
- Captures: "Study captures" in [references/shots.md](../references/shots.md). Viewer limits: [references/viewers.md](../references/viewers.md).

Tool documentation is listed under each brief.

## Open questions

1. Does leather shine in-game beyond what is painted? Arlecchino's or Yelan's shoes in sunlight, from two camera angles, would show whether the pale shape moves.
2. How high are heels and soles against the figure? They were not measured. The side views of the study captures are large enough.
3. Do straps and fins behind the calf move? The captures show the bind pose only.
4. Do characters released before version 2.0 have simpler footwear than later ones? The sixteen here were not sorted by release.
