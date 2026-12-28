# Trousers, shorts and skirts (Genshin Impact)

Status: Established. The findings are on the shape side: the cut of the garment and what is painted on it, seen up close in viewer captures of sixteen characters. None of these garments has been checked in an in-game shot for this doc.

Checked on: Jean, Zhongli, Tartaglia, Arlecchino, Mavuika, Yelan, Arataki Itto, Xiao, Diluc, Alhaitham, Dehya (trousers and leggings); Hu Tao, Furina, Keqing, Kazuha, Clorinde (shorts and skirts). Child builds are out of scope.

Candidates taken in: C19, C20, C23, C24.

This doc covers what is worn between the waist and the ankle. Footwear is in [Boots and shoes](boots-and-shoes.md), and what hangs over the legs in [Coats, sleeves and gloves](coats-sleeves-and-gloves.md). The general rules for painted lines are in [Painted lines and fold shapes](painted-lines-and-fold-shapes.md). The length of the legs is in [Body build](body-build.md).

The captures behind this doc are listed under "Study captures" in [references/shots.md](../references/shots.md). They show single garments, front, side and back. Their two-tone light and their outlines were added for the study and are not evidence. Only the cut, the colours and what is painted on the surface are used here.

## Production brief: Blender

1. Model a tight leg as one smooth column that takes about half the hip width at the top, 26 to 29% of it at the knee on a woman and 34 to 37% on a man in slim trousers, and 14 to 20% and 26 to 31% just above the ankle.
2. Widen a baggy leg steadily from the hip, put its widest point 75 to 85% of the way down, and close it into the cuff in a few short straight segments.
3. Cut bunched cloth into the outline as two or three small angular steps at the knee and just above the hem of slim trousers, and leave skin-tight leggings without them.
4. Paint folds on the base-colour texture as flat wedges one step darker than the cloth, two to four at a knee and one or two on each side of the crotch, each starting at a seam or at the outline and ending in a point, and leave the thigh and the shin empty.
5. Paint one thin line down the front of each leg, as a pressed crease, a seam or a pair of stripes, from the belt or the thigh to the hem.
6. Paint the shadow of every layer that hangs over the leg (coat, belt, sash, boot top) as one flat darker shape with a clean edge that follows the cut of that layer.
7. Paint one slow change of colour from top to bottom instead of extra folds, darker at the hip or at the ankle.
8. Set ornament on the outer side of the leg as a column of repeated shapes, the largest at the hip, each one smaller than the one above, ending in a point near the knee.
9. Slope, split or border the hem of shorts and skirts instead of cutting it straight, and keep any pattern in the lowest quarter or along the edge.
10. Model a pleat as a narrow blade that starts in a point and opens to the hem, and give its inside a brighter colour than the cloth around it.

Sources for this brief:
- Texture Paint: [Blender Manual, Texture Paint introduction](https://docs.blender.org/manual/en/latest/sculpt_paint/texture_paint/introduction.html)
- Judging the outline from the front: [Blender Manual, Perspective/Orthographic](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/projections.html)
- Shadows painted into the texture, a recreation's observation: [bjayers, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.artstation.com/blog/category/5)

## Production brief: Three.js / WebGPU

The garments and their textures are authored elsewhere; these rules cover what the runtime must keep intact.

1. Set `colorSpace = SRGBColorSpace` on the base-colour map, so that folds one step darker than the cloth stay one step darker.
2. Take every fold, crease and seam from the base-colour map, and add no normal map, wrinkle map or edge-detection lines for them.
3. Give trousers worn under a coat a second base-colour map without the coat's painted shadow if the coat can be taken off, and swap the two together with the coat.
4. Leave `receiveShadow` at `false` on legwear that already carries a painted shadow, so that the same shadow is not drawn twice.
5. Keep the small steps in the outline at knee and hem in every level of an `LOD`, because no painted line repeats them.
6. Render open pleats, skirt panels and wide hems with a second layer of inner faces that has its own part of the map, and use `side = DoubleSide` only where both faces look the same.
7. Check each garment once from the front through an `OrthographicCamera` with `MeshBasicMaterial`: the thigh reads as an empty area, and the knee as a step in the outline with at most four dark wedges.

Sources for this brief:
- Texture colour space: [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html) and [three.js docs, Texture](https://threejs.org/docs/pages/Texture.html)
- `receiveShadow`: [three.js docs, Object3D](https://threejs.org/docs/pages/Object3D.html). Rule 4 also rests on a frame capture that found characters receiving no cast shadows: [Pavel Kornev on Habr](https://habr.com/en/articles/874866)
- Detail by distance: [three.js docs, LOD](https://threejs.org/docs/pages/LOD.html)
- Material sides: [three.js docs, Material](https://threejs.org/docs/pages/Material.html)
- Flat check: [three.js docs, OrthographicCamera](https://threejs.org/docs/pages/OrthographicCamera.html) and [MeshBasicMaterial](https://threejs.org/docs/pages/MeshBasicMaterial.html)

## What holds

Finding:
- **Smooth columns, busy ends.** A leg is a plain shape. Detail sits at the hip and from the knee down, and the thigh is mostly empty from the front.
- **Few folds.** A knee carries two to four painted wedges or none, and the crotch one or two on each side. No garment checked has folds along the thigh.
- **The outline does the bunching.** Extra cloth is shown by small steps cut into the outline, not by lines inside it.
- **Overlaps are painted.** The layer above leaves a darker shape with a clean edge on the garment below. It stays there when the upper layer is hidden.
- **Something bright is tucked away.** Pleats and slits open on a colour stronger than the cloth around them.

The evidence for each is in the tables and the ranges below. All of them come from the legwear captures of the character named. [viewer: study legwear]

Per character, trousers and leggings:

| Character | Cut | Folds | Line down the leg | Painted overlap shadow or colour change | Ornament |
|---|---|---|---|---|---|
| Jean | skin-tight, white | two soft lines in a V at the groin; two dark slits at each knee, front and back | centre seam at the fly only | shadow of coat and belt, one step darker with a slanted edge; one light patch left open in it | four copper diamonds down the outer side, each smaller than the one above, with lavender echo lines |
| Zhongli | slim, straight, slightly wider at the hem | a small fan on each side of the fly; three or four diagonal wedges at the knee; darker triangles above the hem | two black bands from the belt, then a pressed crease from their diamond tips to the hem | plum at the thigh, near-black at the shin | gold double line round the outer shin between two diamonds |
| Tartaglia | slim | wedges from the side seam at the knee, stopping half way; the front of the knee is clean | a seam band that opens into diamonds and closes again | shadow of the coat at the hip, shadow of the boot top at the shin | white leaf-shaped insets at the side; one thigh strap |
| Arlecchino | high waist, tight, crossed petal hem | none on the thigh; faint arcs at the knee | pressed crease, front and back | soft change, darker at the sides of the hip | red windows down the outer side, smaller on the way down |
| Mavuika | skin-tight suit | two thin leaves at each knee, a small star of creases behind it | none in front; one stripe down the back from yellow to dark red | broad lighter band down the middle of the thigh, without an edge | white lacing panel that narrows to a point above the knee; one thigh strap |
| Yelan | skin-tight leggings | none | two pale stripes from the thigh band to the ankle, fading out before the shoe | darker toward the ankle | on one leg a gold plaque, a narrowing inlay and three studs; on the other a zip |
| Arataki Itto | baggy, gathered into a cuff | one pointed crease on each side of the fly | long dark seam down the middle of each leg | shade painted above the cuff | red diamond where a pleat opens near the hem |
| Xiao | baggy, gathered into a short cuff | none on the leg | side seam only | dark navy at the hip, lighter blue at the shin; shadow under the sash with a curved edge | gold flame on both sides of the side seam, low on the leg |
| Diluc | slim | none that stands out | two front seams that open into diamonds and close | darker under the coat, with a lighter gap where the coat hangs open | one thigh strap with rings, painted flat |
| Alhaitham | tight, turned cuff below the knee | short dark marks at the knee | none in front | shadow of the hip wrap with a torn lower edge | bright green inlay down the outer side, ending in a point above the knee; fan-shaped knee guard |
| Dehya | torn leggings under crossed straps, tall boots | none | thin gold-brown line from the knee plate to the ankle | dark band under every strap | two belts slung in opposite directions; gold knee plate |

Per character, shorts and skirts:

| Character | Garment | Hem | What is painted | Where it opens |
|---|---|---|---|---|
| Hu Tao | high-waisted shorts under a coat | slopes down toward the inner leg | side stripe: flat brown where the coat covers it, cream with hard lighter patches below; two faint curves from the crotch | nowhere |
| Furina | high-waisted shorts with a front flap | slightly longer on the outer side | shadow of the coat over the upper part, with a curved edge; one soft dark patch at the crotch | narrow dark pleat on each side, from the pocket line to the hem |
| Keqing | bell skirt of separate panels | thick cream border with a key pattern; zigzag ruffle below; one feather crosses the edge | dark violet at the waist, dusty mauve at the hem | front opening on a blue-violet pleat, brighter than everything around it |
| Kazuha | wide knee-length pleated trousers | straight, with water lines and leaves in the lowest quarter only | brown turning red toward the hem; one short soft shade at the crotch | two long red blades from mid-thigh to hem |
| Clorinde | narrow skirt, widest at the lower third | slits on both sides | two wide soft crease lines at the hip; a vine pattern one step from the cloth | a slit with a bright blue pleat inside |

Range:
- **Width of one leg against the hips,** measured on the front captures. The first number is just below the crotch.
  - Skin-tight or tight, women: Mavuika 48, 28 at the knee, 18% at the ankle; Yelan 49, 28, 14%; Arlecchino 46, 28%, then wider again at the petal hem.
  - Slim trousers, men: Zhongli 49, 36, 31%; Tartaglia 48, 35, 26%; Diluc 48, 36, 31%. [viewer: study legwear]
- **Tight or baggy, little between.** Nine of the eleven pairs of trousers follow the leg. The two baggy pairs, Itto's and Xiao's, keep widening to about four-fifths of the way down and close within a short distance. [viewer: study legwear]
- **Steps in the outline** at the knee: Zhongli, Tartaglia, Arlecchino, Diluc and Alhaitham. At the hem or cuff: Zhongli, Itto and Xiao. Jean, Mavuika and Yelan, in skin-tight cloth, have none. [viewer: study legwear]
- **A line down the front** on seven of eleven: Zhongli, Tartaglia, Arlecchino, Yelan, Itto, Diluc and, below the knee, Dehya. [viewer: study legwear]
- **Painted overlap shadows** on nine of sixteen: Jean, Tartaglia, Diluc, Alhaitham, Xiao, Dehya, Itto, Furina, and Hu Tao, whose side stripe loses its shine exactly where the coat covers it. [viewer: study legwear]
- **Ornament that shrinks down the outer leg** on five of eleven: Jean, Arlecchino, Yelan, Alhaitham and Mavuika. [viewer: study legwear] It moves the eye down the leg and makes the leg look longer. [inferred]
- **Hidden bright colour** on Itto, Keqing, Kazuha and Clorinde. Arlecchino shows red cloth behind the hem. [viewer: study legwear]
- **One leg only.** A strap round one thigh only sits on the right leg of Mavuika, Diluc and Xiao, who has two bands there, and on the left leg of Tartaglia. The count over all characters is in [Ornament and garment edges](ornament-and-garment-edges.md). [viewer: study legwear]
- **See-through cloth.** On Yelan's side panel the brown is lighter in the middle and darker toward the edges, with thin crossing lines on top. [viewer: Yelan study legwear]

Exceptions:
- Jean has painted knee slits but no step in the outline; Arlecchino and Alhaitham have the step and almost no wedge. A knee can be shown by either.
- Dehya's legs carry straps, torn edges and a folded cuff, so her thigh is the one busy thigh in the set.
- Furina's pleats are dark, not bright.

## How it is made

The developer says:
- In a video on the making of Furina, reported by Siliconera, her shorts are said to allow for mobility and to show a more playful side, against a formal coat. [official: S1] That is about meaning, not about construction.
- In the official article on Xiao, his clothes are described as close-fitting, and flowing parts were strictly limited because they could clip once the model was in 3D. [official: S2] The tight cut of most legwear here fits that limit. [inferred]
- Nothing was found from the developer on folds, painted shadows or trousers.

Recreations and breakdowns do:
- One recreation says hand-painted shadows sit in the character textures at seams and folds of clothing and are not made in real time. [breakdown: S3]
- A frame capture of the mobile build finds that characters receive no cast shadows and that the whole figure is dimmed when it stands in shade. [breakdown: S4] If so, a coat could not throw a moving shadow on the trousers, and painting it would be the only way to show one. [inferred]

Disagreements:
- Whether characters receive shadows at all is disputed between sources. That is covered in [Shadow colour and self-shadowing](shadow-colour-and-self-shadowing.md). It decides whether the painted overlap shadow is the only one on screen.

## Sources

- S1. [Siliconera, "Genshin Impact Video Shows the Making of Furina"](https://www.siliconera.com/genshin-impact-video-shows-the-making-of-furina/), 29 November 2023. A press report that paraphrases the developer's video.
- S2. [HoYoLAB, official article on the design of Xiao](https://www.hoyolab.com/article/180703), 5 February 2021.
- S3. [bjayers on ArtStation, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.artstation.com/blog/category/5). A recreation in Blender, mixed with statements about the game.
- S4. [Pavel Kornev on Habr, frame capture of the mobile build](https://habr.com/en/articles/874866), 20 January 2025, in Russian.
- Captures: "Study captures" in [references/shots.md](../references/shots.md). Viewer limits: [references/viewers.md](../references/viewers.md).

Tool documentation is listed under each brief.

## Open questions

1. Do the painted overlap shadows show in-game, and does the game add a second one? A shot of Jean or Tartaglia from the front, in sun and in shade, would show it.
2. What happens to a painted shadow when the coat swings away? A shot in a run or a jump would show it.
3. Do the steps in the outline survive when the knee bends? The captures show the bind pose only. A sitting or crouching pose would settle it.
4. Is the cloth of loose trousers moved by bones of its own? No source opened says so.
