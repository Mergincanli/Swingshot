# Coats, sleeves and gloves (Genshin Impact)

Status: Established. The findings are on the shape side: how the upper garments are built and what is painted on them, seen up close in viewer captures of twelve characters. None of these garments has been checked in an in-game shot for this doc.

Checked on: Hu Tao, Zhongli, Jean, Diluc, Tartaglia, Furina, Wriothesley, Arataki Itto, Arlecchino (coats and jackets); Jean, Wriothesley, Clorinde, Keqing, Zhongli, Tartaglia, Diluc, Arlecchino (gloves and hands); Yelan (jacket).

Candidates taken in: C22.

This doc covers coats, jackets, capes, sleeves, cuffs and gloves. How edges are marked and where ornament gathers over the whole figure is in [Ornament and garment edges](ornament-and-garment-edges.md). The legs below are in [Trousers, shorts and skirts](trousers-shorts-and-skirts.md).

The captures behind this doc are listed under "Study captures" in [references/shots.md](../references/shots.md). Their two-tone light and their outlines were added for the study and are not evidence. Only the cut, the colours and what is painted on the surface are used here.

## Production brief: Blender

1. Fit the coat closely down to the waist, make the waist its narrowest point, and open everything below it into separate hanging panels.
2. Gather the fastenings (clasps, bow, brooch, chains) at that narrowest point, in front, at the back, or both.
3. Model each panel below the waist as one plain, slightly curved sheet without modelled folds, and end each in its own point at its own height.
4. Give the coat a second, inner layer of faces with its own colour and its own drawing, and paint a darker area with an edge at the top of it, where the body would block the light.
5. Paint folds as two or three long curved wedges that start at a clasp, a shoulder or the waist, and use them mostly on light cloth.
6. Keep the sleeve narrow and end it in a stiff cuff that opens like a funnel, clearly wider than the arm, with another colour inside.
7. Show a bent elbow with two small bumps in the outline and a few thin marks.
8. Widen the shoulders with a separate piece, such as plates, a short cape, a fur collar or pointed wings.
9. Build fur as large pointed clumps with a dark edge each, not as hair.
10. Keep the fingers of a glove smooth, with at most a short dash at each knuckle, and put all detail in one place: the cuff, a ring over the wrist, or one plate on the back of the hand.

Sources for this brief:
- Inner layer with its own material: [Blender Manual, Solidify Modifier](https://www.blender.org/manual/en/modeling/modifiers/generate/solidify.html), its Thickness and Material Offset settings
- Texture Paint: [Blender Manual, Texture Paint introduction](https://docs.blender.org/manual/en/latest/sculpt_paint/texture_paint/introduction.html)
- Building the pair of sleeves and gloves: [Blender Manual, Mirror Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/mirror.html)

## Production brief: Three.js / WebGPU

The garments and their textures are authored elsewhere; these rules cover what the runtime must keep intact.

1. Render the lining as its own inner layer of faces with its own part of the map, not as the back side of the outer cloth, because it carries another colour and another drawing.
2. Set `colorSpace = SRGBColorSpace` on every base-colour map, so that tone-on-tone patterns stay one step from their cloth.
3. Take the shadow at the top of the lining and the folds from the base-colour map, and leave `receiveShadow` at `false` on the lining, so that the same shadow is not drawn twice.
4. Keep every panel below the waist as separate geometry with its own end, and do not merge the panels into one skirt when you reduce the mesh.
5. Keep cuffs, shoulder pieces, fur clumps and panel points in every level of an `LOD`, because they make the outline.
6. Keep metal plates and rings flat-faced: do not call `computeVertexNormals()` on indexed geometry that is meant to look faceted.
7. Load left and right coat halves and gloves as authored, and do not mirror one from the other, because linings, tails and gloves can differ.

Sources for this brief:
- Material sides: [three.js docs, Material](https://threejs.org/docs/pages/Material.html)
- Texture colour space: [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html) and [three.js docs, Texture](https://threejs.org/docs/pages/Texture.html)
- `receiveShadow`: [three.js docs, Object3D](https://threejs.org/docs/pages/Object3D.html). Rule 3 also rests on a frame capture that found characters receiving no cast shadows: [Pavel Kornev on Habr](https://habr.com/en/articles/874866)
- Detail by distance: [three.js docs, LOD](https://threejs.org/docs/pages/LOD.html)
- Averaged normals: [three.js docs, BufferGeometry](https://threejs.org/docs/pages/BufferGeometry.html)

## What holds

Finding:
- **Tight above, open below.** A coat follows the body to the waist and hangs in separate panels from there. The waist is the narrowest point and carries the fastenings.
- **Every panel ends by itself.** Tails and corners stop at different heights, most of them in a point.
- **The lining is a second design.** It has its own colour, often its own pattern, and on several coats a painted shadow.
- **Cuffs are wider than the arm.** They are stiff and open like a funnel, or are replaced by a gauntlet, a ruffle or a hard ornament.
- **Gloves stay simple.** Fingers have no folds, and the detail sits in one place.

The evidence is in the tables and ranges below. All of it comes from the captures of coats and gloves of the character named. [viewer: study coat] [viewer: study glove]

Per character, coats and jackets:

| Character | Upper part and waist | Below the waist | Lining | Sleeve and cuff | Pattern and folds |
|---|---|---|---|---|---|
| Hu Tao | brooch, two knots, a flower and two cords in one centre line; cream bow at the back | front ends in a point; two long tails, each weighted with a square gold plate and a tassel | dark, with a cream and red butterfly brighter than the outside | flares to a plain stiff cuff, more than twice as wide as the sleeve at the shoulder | scrolls that start at the waist and fade out upward; a different flower on each tail |
| Zhongli | grey hard shoulder plates; two pairs of clasps at the waist | six panels: brown and mahogany in front, indigo behind, each with its own point | front panels: not settled, see [viewers.md](../references/viewers.md); a dark key pattern shows between them | brown turning orange toward the wrist; funnel cuff, black outside, indigo inside | gold flame that grows out of the side seam into scales; no folds on the panels |
| Jean | white corset front between two dark bands; lower edge in a point; laced back | two long tails with one even gold edge | lighter blue than the navy outside, with rays from the top; darker at the top | short cape over puffed white sleeves; flared copper gauntlet | copper bars spreading from the back split; two or three broad faint wedges |
| Diluc | stand collar with wings; lace cape with a fringe of separate strips; two chains pull the back in | open front, tall split behind; hem of large fur clumps | flat rust red, darker at the side | narrow; funnel cuff, widest toward the elbow | double seams that draw large diamonds |
| Tartaglia | front closes on a slant from shoulder to hip; dark yoke; large deep-red collar | tails end in points with a hanging diamond; stiff wings stand off the hips | pale at the front; tail turns red at its end | grey, pushed up; deep turned cuff with red inside | long curved wedges from the clasps on the white front |
| Furina | short jacket; large bow with a stone, set to one side of the waist | short in front; at the back overlapping layers, each longer than the last, all swept to one side | flat dark violet with a few darker wedges | gold cuff with curled points, frill below | a bright line inside every scalloped hem; one gold motif repeated |
| Wriothesley | coat worn over the shoulders, sleeves empty; fur collar; chain from shoulder to shoulder | six separate panels at the back, corners in long points | dark red, quilted, with a stud on every crossing; a large curved shadow at the top | stiff ring with metal pins, open on one side | two or three long thin wedges from the shoulder; pale dashed stitches |
| Arataki Itto | worn open; collar and shoulders stretched into points | wide, with long pointed corners and two long openings | ochre with crossed strips, as finished as the outside | straight, wide and open, red at the back | large mirrored red motif with a gold line; triangles in nearly the same black |
| Arlecchino | jacket ends above the waist in torn points | none | one flat red that shows wherever the edge turns | narrow with a double bump at the elbow; black petals and a black and red ruffle; two long strips from each wrist | long grey bands along the sleeve, none across it |

Per character, gloves and hands:

| Character | Fingers | Where the detail sits |
|---|---|---|
| Jean | one copper diamond per knuckle | flared copper cuff; separate ring over the wrist; brighter blue strip inside the lower edges; grey palm |
| Wriothesley | one brass band on every finger | eight-sided brass parts; forearm plate that spreads out behind; blue light in three small places |
| Clorinde | plain, one thumb seam | stiff white cuff about three times as wide as the wrist, with three equal clasps; one folded gold bird |
| Keqing | plain, one thumb seam that swells and thins | frilled cuff with a scalloped double line and one gold button; dark violet at the wrist, mauve on the hand |
| Zhongli | no seam and no fold | one square plate round a yellow stone; one ring |
| Tartaglia | plain | low pyramid plate and a hollow piece at the wrist; the back of the hand is empty |
| Diluc | short dark dashes at the knuckles | red inset pointing at the hand; red palm; double line round the hand |
| Arlecchino | long pointed tips, one nail in red | one grey line down the arm and the first finger; gold rings |

Range:
- **Waist as the gathering point:** Hu Tao, Zhongli, Jean, Diluc, Tartaglia, Furina and Wriothesley. Itto's coat hangs open, and Arlecchino's jacket ends above the waist. [viewer: study coat]
- **Points at the ends:** eight of nine. Diluc's hem is a row of fur clumps instead. [viewer: study coat]
- **Lining in another colour:** eight of nine. On Zhongli the two viewers disagree about the front panels. [viewer: study coat] A painted shadow on the lining was seen on Jean, Diluc and Wriothesley. [viewer: study coat]
- **What widens the shoulders:** plates on Zhongli, a short cape on Diluc and Jean, fur on Wriothesley, wings on Itto, large fur on Yelan's open jacket. Hu Tao, Tartaglia, Furina and Arlecchino have little or nothing there. [viewer: study coat]
- **Worn, not put on.** Wriothesley's coat and Yelan's jacket lie over the shoulders with the arms outside the sleeves, which makes a wide outline over a slim body. [viewer: study coat] [viewer: study figure]
- **Folds on light cloth.** The clearest wedges are on Tartaglia's white front, `#EBE9EA` with `#DBCECF`. On dark coats folds are rare or nearly invisible. [viewer: Tartaglia study close-up]
- **Fur** is built from large leaf-shaped or pointed clumps, each with its own dark edge, on Diluc, Wriothesley and Yelan. [viewer: study coat]
- **Quiet patterns** stay one tone from the cloth: Zhongli's key pattern, Itto's triangles, Wriothesley's red panel. They are visible close up only. [viewer: study coat]
- **Two halves that differ:** Hu Tao's tails carry different flowers, Furina's train sweeps to one side, Tartaglia closes on a slant. [viewer: study coat]

Exceptions:
- Arlecchino's short jacket has no panels below the waist. Her coat tails belong to another piece.
- Itto's sleeves are wide and straight and have no cuff.
- Jean's short cape hides the shoulder line, and her cuffs belong to the glove.

## How it is made

The developer says:
- In a video on the making of Furina, reported by Siliconera, her formal coat and frills are said to stress a noble air. [official: S1]
- In the official article on Xiao, flowing parts of the outfit were strictly limited, because they could clip once the model was in 3D. [official: S2] Stiff cuffs and plain panels fit that limit, but the article does not name them. [inferred]
- Nothing was found from the developer on linings, cuffs or gloves.

Recreations and breakdowns do:
- One recreation says hand-painted shadows sit in the character textures at seams and folds of clothing and under the arms and the neck. [breakdown: S3]
- A frame capture of the mobile build finds the body and almost all clothing on one texture sheet and the remaining clothing on a second. [breakdown: S4] Whether the lining is part of either is not said.

Disagreements: none on this topic. How the lining is drawn is open: as a second layer of faces, or as the back of the same faces with another part of the texture. A wireframe of one released model would show it.

## Sources

- S1. [Siliconera, "Genshin Impact Video Shows the Making of Furina"](https://www.siliconera.com/genshin-impact-video-shows-the-making-of-furina/), 29 November 2023. A press report that paraphrases the developer's video.
- S2. [HoYoLAB, official article on the design of Xiao](https://www.hoyolab.com/article/180703), 5 February 2021.
- S3. [bjayers on ArtStation, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.artstation.com/blog/category/5). A recreation in Blender, mixed with statements about the game.
- S4. [Pavel Kornev on Habr, frame capture of the mobile build](https://habr.com/en/articles/874866), 20 January 2025, in Russian.
- Captures: "Study captures" in [references/shots.md](../references/shots.md). Viewer limits: [references/viewers.md](../references/viewers.md).

Tool documentation is listed under each brief.

## Open questions

1. How do the panels move? The captures show the bind pose only. A short clip of Zhongli or Wriothesley walking and stopping would show whether each panel swings by itself.
2. Which colour is the inside of Zhongli's front panels? An in-game shot from behind at three-quarter angle would settle it.
3. Does the painted shadow on the lining stay visible in-game when the coat opens? A shot of Jean or Wriothesley from behind, in sun, would show it.
4. How thick is the edge of a coat? It was not measured.
