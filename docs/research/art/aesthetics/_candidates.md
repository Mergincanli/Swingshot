# Game-wide candidates

Findings that may hold for the whole game, each with its status per character. This is the only place the list lives: character docs name the candidate IDs they support or break and link here.

A candidate is promoted to its own doc in this folder, with the art-style-aesthetics-synthesis skill, when it holds for three or more characters or when an official or breakdown source states it.

One `## ID. Statement` section per candidate, with these fields:

- Side: shape (the model and its textures) or rendering (what the game's renderer adds)
- Outcome: open; promoted, with a link to the doc; or dropped, with the reason
- Holds for: how many of the characters checked
- One line per character: Holds, Breaks or Not observable, a qualifier where needed, and the evidence tag. From C19 on, checked on the study captures, characters with the same outcome share a line

IDs are never reused or renumbered.

Characters checked so far: Amber, Xilonen, Clorinde, Navia, Zhongli, Wriothesley, Valeriy for C1 to C18. The eighteen characters of the study captures, listed in [references/shots.md](../references/shots.md), for C19 to C26; Amber, Xilonen, Navia and Valeriy are not checked for those. In each character's line, `[viewer: ...]` and `[shot: ...]` use that character doc's own view and shot names, and `[doc: name, axis]` says where in the doc the evidence sits.

## C1. Stitches, seams, creases and trim edges are painted into the base-colour texture

- Side: shape
- Outcome: promoted to [painted-lines-and-fold-shapes.md](painted-lines-and-fold-shapes.md)
- Holds for: 7 of 7
- Amber: Holds. [viewer: B outfit front, B outfit back] [doc: amber, axis 6]
- Xilonen: Holds. [viewer: B front, B back] [doc: xilonen, axis 6]
- Clorinde: Holds. Blouse, sleeve and glove seams, pleat stripes and cloth patterns. [viewer: B outfit front, B back] [doc: clorinde, axis 6]
- Navia: Holds. Boot lacing, pleat lines, lace patterns and embroidery scrolls. [viewer: B front, B back, A Footwear] [doc: navia, axis 6]
- Zhongli: Holds. Trouser crease lines, panel seams, forearm swirls, and scale, meander and fret patterns. [viewer: B front, B back] [doc: zhongli, axis 6]
- Wriothesley: Holds. Seams, pale dashed stitches on the coat, quilting lines on the lining and panel lines on the boots. [viewer: B front, B back] [doc: wriothesley, axis 6]
- Valeriy: Holds. Lattice lines on the cape's lining, line art on its outside, panel lines on the boots and coat seams. [viewer: A Front, A Back] [doc: valeriy, axis 6]

## C2. Textures hold hand-painted darker shapes at folds and overhangs

- Side: shape
- Outcome: promoted to [painted-lines-and-fold-shapes.md](painted-lines-and-fold-shapes.md)
- Holds for: 4 of 7
- Amber: Holds. The same darker fold shapes show under both viewers' lighting. [viewer: B outfit front] [doc: amber, axes 7 and 10] A recreation states that hand-painted shadows are baked into the character textures. [breakdown: [bjayers](https://bjayers.artstation.com/blog/category/5)]
- Xilonen: Not observable. No clear fold shapes at the size of the views. [viewer: B front] [doc: xilonen, axis 7]
- Clorinde: Holds. Small fold shapes beside the blouse buttons and a fold line on each boot cuff show under both viewers' lighting. [viewer: B outfit front, A Face, B front] [doc: clorinde, axes 6 and 7]
- Navia: Holds. Rows of rounded ruffle shapes in a darker yellow along the skirt tails show under both viewers' lighting. [viewer: B back, A Back] [doc: navia, axes 6 and 10]
- Zhongli: Not observable. No fold shapes can be made out at the size of the views. [viewer: B front] [doc: zhongli, axis 6]
- Wriothesley: Holds. Soft darker shapes under the chest on the waistcoat show under both viewers' lighting. [viewer: A Face, B front] [doc: wriothesley, axis 6]
- Valeriy: Not observable. With one viewer, a painted shape cannot be told from the viewer's own shading. [viewer: A Front] [doc: valeriy, axis 6]

## C3. The face is nearly featureless geometry, shaded by a light-direction mask

- Side: shape for the geometry, rendering for the mask
- Outcome: promoted. Geometry in [face-construction.md](face-construction.md), mask in [face-shading.md](face-shading.md)
- Holds for: 7 of 7 for the geometry; 0 of 7 for the mask
- Amber: Holds for the geometry. [viewer: A Face] [doc: amber, axis 2] The mask is Not observable; the developer describes it. [official: [Famitsu's report of the GDC 2021 talk](https://www.famitsu.com/news/202107/23228135.html)]
- Xilonen: Holds for the geometry, with slightly raised lips. [viewer: A Face] [doc: xilonen, axis 2] The mask is Not observable.
- Clorinde: Holds for the geometry. [viewer: A Face, B side] [doc: clorinde, axis 2] The mask is Not observable.
- Navia: Holds for the geometry. [viewer: A Face, B side] [doc: navia, axis 2] The mask is Not observable.
- Zhongli: Holds for the geometry; the face is longer and narrower. [viewer: A Face, B side] [doc: zhongli, axis 2] The mask is Not observable.
- Wriothesley: Holds for the geometry; the face is long. [viewer: A Face, B side] [doc: wriothesley, axis 2] The mask is Not observable.
- Valeriy: Holds for the geometry; the face is long and narrow. [viewer: A Face, A Side] [doc: valeriy, axis 2] The mask is Not observable.

## C4. Eye highlights are painted and placed the same way in both eyes

- Side: shape
- Outcome: promoted to [eyes.md](eyes.md). The placement holds. "Painted" is disputed: two sources that opened the models found the highlights as separate geometry
- Holds for: 4 of 7
- Amber: Holds. Two highlights per iris, on the same side in both eyes. [viewer: A Face, A 1/4 Face, A 3/4 Face] [doc: amber, axis 3]
- Xilonen: Holds. One highlight per iris, at the top centre of both. [viewer: A Face, A 1/4 Face, A 3/4 Face] [doc: xilonen, axis 3]
- Clorinde: Holds. One white crescent at the bottom centre of both irises. [viewer: A Face, A 1/4 Face, A 3/4 Face, B front] [doc: clorinde, axis 3]
- Navia: Holds. Two highlights per iris, a white star and a cyan oval, on the same sides in both eyes. [viewer: A Face, A 1/4 Face, A 3/4 Face, B front] [doc: navia, axis 3]
- Zhongli: Not observable. No separate highlight can be made out at an iris width of about 14 px; the brightest patch sits at the bottom centre of both irises. [viewer: A Face, A 1/4 Face, A 3/4 Face, B front] [doc: zhongli, axis 3]
- Wriothesley: Not observable. No separate highlight can be made out at an iris width of about 13 px; a pale crescent sits along the lower rim of both irises. [viewer: A Face, B front] [doc: wriothesley, axis 3]
- Valeriy: Not observable. No separate highlight can be made out at an iris width of about 12 px; a pale crescent sits along the lower rim of both irises. [viewer: A Face] [doc: valeriy, axis 3]

## C5. Hair is a cap plus thick pointed clumps with painted strand lines and gradient

- Side: shape
- Outcome: promoted to [hair-construction.md](hair-construction.md)
- Holds for: 7 of 7 for the cap, the clumps and the strand lines; 3 of 7 for the gradient
- Amber: Holds. Straight locks and a slight crown-to-tip shift. [viewer: B back] [doc: amber, axis 4]
- Xilonen: Holds. Curled clumps, braids modelled as geometry and a three-stop gradient. [viewer: B back] [doc: xilonen, axis 4]
- Clorinde: Holds for the cap, the clumps and the strand lines: long thin locks and one tail. No root-to-tip gradient; one lock is a lighter blue. [viewer: B front, B back] [doc: clorinde, axis 4]
- Navia: Holds for the cap, the clumps and the strand lines: large fringe locks, and ringlets modelled as spiral ribbons. No root-to-tip gradient. [viewer: B front, B back] [doc: navia, axis 4]
- Zhongli: Holds, gradient included: layered locks and one long tail, dark at the root and orange at the tip. [viewer: B front, B back] [doc: zhongli, axis 4]
- Wriothesley: Holds for the cap, the clumps and the strand lines: locks swept up into points. No root-to-tip gradient; whole locks are a lighter grey. [viewer: A Face, B back] [doc: wriothesley, axis 4]
- Valeriy: Holds for the cap, the clumps and the strand lines: thin locks close to the head. No root-to-tip gradient can be made out. [viewer: A Face, A Back of Head] [doc: valeriy, axis 4]

## C6. Gold metal is a desaturated khaki with flat facets

- Side: shape
- Outcome: promoted to [palette-and-metal-colour.md](palette-and-metal-colour.md)
- Holds for: 6 of 7
- Amber: Holds. About `#BFAB86`. [viewer: B outfit front] [doc: amber, axes 8 and 10]
- Xilonen: Holds. About `#AB9873`. [viewer: B front] [doc: xilonen, axes 8 and 10]
- Clorinde: Holds. About `#837464`, darker and greyer. [viewer: B front, B back] [doc: clorinde, axes 8 and 10]
- Navia: Holds. About `#B79F7F`. [viewer: B front] [doc: navia, axes 8 and 10]
- Zhongli: Holds. About `#DBCBA1` and `#CDBD9A`. [viewer: B front] [doc: zhongli, axes 8 and 10]
- Wriothesley: Not observable. His metal is silver; the only gold piece, a gem frame, is too small to sample. [viewer: B front, B back] [doc: wriothesley, axis 8]
- Valeriy: Holds. About `#B0AE9C` and `#BCB9A4`, the palest and greyest so far. [viewer: A Front] [doc: valeriy, axes 8 and 10]

## C7. Every garment edge is marked by contrast

- Side: shape
- Outcome: promoted to [ornament-and-garment-edges.md](ornament-and-garment-edges.md)
- Holds for: 7 of 7
- Amber: Holds, as trim bands and hard colour changes. [viewer: B outfit front, B outfit back] [doc: amber, axis 7]
- Xilonen: Holds, as a frayed fringe, a printed cuff, plates and pendants. The fringe and rips are irregular edges, not bands. [viewer: B front, A Front] [doc: xilonen, axis 7]
- Clorinde: Holds, as gold borders, white cuffs, rows of tassels and brighter linings. [viewer: B outfit front, B back] [doc: clorinde, axis 7]
- Navia: Holds, as gold piping, gold bands, cream bands, lace hems and painted ruffles. The lace hems have cut-out holes. [viewer: B front, B back] [doc: navia, axis 7]
- Zhongli: Holds, as pale scroll trim on the lapels, tan piping, cuff ornaments and tassels. [viewer: B front, B back] [doc: zhongli, axis 7]
- Wriothesley: Holds, as dark red piping, rows of silver studs, spiked sleeve ends and a fur collar. [viewer: B front, B back] [doc: wriothesley, axis 7]
- Valeriy: Holds, as pale gold piping on every piece and dark fur or feather bands at hems and collars. [viewer: A Front, A Back] [doc: valeriy, axis 7]

## C8. Palette: dark low-saturation base, one saturated colour, white, small gold accent

- Side: shape
- Outcome: promoted to [palette-and-metal-colour.md](palette-and-metal-colour.md)
- Holds for: 3 of 7, and 3 in part
- Amber: Holds. [viewer: B front] [doc: amber, axis 10]
- Xilonen: Breaks. Skin is the largest area and several saturated hues sit side by side. [viewer: B front, A Front] [doc: xilonen, axis 10]
- Clorinde: Holds. A charcoal and navy base, one blue-violet family at 38–48% saturation, white, and gold at 8% of the front view. Gold rises to 16% from behind, and sheer tights add a fifth tone. [viewer: B front, B back] [doc: clorinde, axis 10]
- Navia: Holds. A base of near-black, brown-black and navy, one yellow at 54–57% saturation, white, and gold. The yellow sits mostly behind the figure, and pale blonde hair is a second large light area. [viewer: B front, B back] [doc: navia, axis 10]
- Zhongli: Holds in part. A dark base, white and pale gold are there; the colour family is brown at low to medium saturation, and the saturated amber takes at most about 2% of the area. [viewer: B front, B back] [doc: zhongli, axis 10]
- Wriothesley: Holds in part. A dark base and one dark red are there; there is no white and almost no gold. Light grey and silver take their places. [viewer: B front, B back] [doc: wriothesley, axis 10]
- Valeriy: Holds in part. A dark base, one violet, white and gold are there; the violet is low in saturation and the gold is 11% of the front view and 16% of the back, not a small accent. [viewer: A Front, A Back] [doc: valeriy, axis 10]

## C9. Shadow tones shift hue and are set per character, not just darkened

- Side: rendering
- Outcome: promoted to [shadow-colour-and-self-shadowing.md](shadow-colour-and-self-shadowing.md)
- Holds for: 1 of 7
- Amber: Holds for the hue shift, on the white boots in dim light. [shot: ingame-back] [doc: amber, axis 10] That shadow colours are set per character comes from a recreation. [breakdown: [bjayers](https://bjayers.artstation.com/blog/category/5)]
- Xilonen: Not observable. No in-game shot. [doc: xilonen, axis 10]
- Clorinde: Not observable. No in-game shot. [doc: clorinde, axis 10]
- Navia: Not observable. No in-game shot. [doc: navia, axis 10]
- Zhongli: Not observable. No in-game shot. [doc: zhongli, axis 10]
- Wriothesley: Not observable. No in-game shot. [doc: wriothesley, axis 10]
- Valeriy: Not observable. No in-game shot. [doc: valeriy, axis 10]

## C10. A character does not cast shadows on itself and goes fully into shade, not partly

- Side: rendering
- Outcome: promoted to [shadow-colour-and-self-shadowing.md](shadow-colour-and-self-shadowing.md), where the sources disagree on both halves
- Holds for: 0 of 7
- Amber: Not observable. In daylight, face and thigh each read as one flat tone, which fits the claim but does not test it. [shot: ingame-front] [doc: amber, axis 5] A recreation states it. [breakdown: [bjayers](https://bjayers.artstation.com/blog/category/5)]
- Xilonen: Not observable. No in-game shot. [doc: xilonen, axis 5]
- Clorinde: Not observable. No in-game shot. [doc: clorinde, axis 5]
- Navia: Not observable. No in-game shot. [doc: navia, axis 5]
- Zhongli: Not observable. No in-game shot. [doc: zhongli, axis 5]
- Wriothesley: Not observable. No in-game shot. [doc: wriothesley, axis 5]
- Valeriy: Not observable. No in-game shot. [doc: valeriy, axis 5]

## C11. Outline colour follows the local material and is not black

- Side: rendering
- Outcome: promoted to [outlines.md](outlines.md)
- Holds for: 1 of 7
- Amber: Holds, on hair and skin. The line samples as dark wine around the hair, warm brown at the jaw and dark brown beside the thigh; none is black. [shot: ingame-front, ingame-back] [doc: amber, axis 6] A recreation notes that some game materials tint the outline to match. [breakdown: [bjayers](https://bjayers.artstation.com/blog/category/5)]
- Xilonen: Not observable. No in-game shot. [doc: xilonen, axis 6]
- Clorinde: Not observable. No in-game shot. [doc: clorinde, axis 6]
- Navia: Not observable. No in-game shot. [doc: navia, axis 6]
- Zhongli: Not observable. No in-game shot. [doc: zhongli, axis 6]
- Wriothesley: Not observable. No in-game shot. [doc: wriothesley, axis 6]
- Valeriy: Not observable. No in-game shot. [doc: valeriy, axis 6]

## C12. An even-width light rim runs along silhouette edges

- Side: rendering
- Outcome: promoted to [rim-light.md](rim-light.md); which edges carry it is still disputed
- Holds for: 1 of 7, in part
- Amber: Holds in part, on the white boots in one still. A lighter strip sits just inside the outline on the same side of both boots; the other side and other materials were not sampled. [shot: ingame-front] [doc: amber, axis 5] One recreation says the rim does not follow the mesh shape [breakdown: [bjayers](https://bjayers.artstation.com/blog/category/5)]; another builds it in screen space from depth. [breakdown: [Adrian Mendez](https://adrianmendez.artstation.com/projects/wJZ4Gg)]
- Xilonen: Not observable. No in-game shot. [doc: xilonen, axis 5]
- Clorinde: Not observable. No in-game shot. [doc: clorinde, axis 5]
- Navia: Not observable. No in-game shot. [doc: navia, axis 5]
- Zhongli: Not observable. No in-game shot. [doc: zhongli, axis 5]
- Wriothesley: Not observable. No in-game shot. [doc: wriothesley, axis 5]
- Valeriy: Not observable. No in-game shot. [doc: valeriy, axis 5]

## C13. The body is symmetric; asymmetry comes from one-sided accessories

- Side: shape
- Outcome: promoted to [ornament-and-garment-edges.md](ornament-and-garment-edges.md)
- Holds for: 7 of 7
- Amber: Holds. Four one-sided items on an otherwise mirror-symmetric design. [viewer: B front, B back] [doc: amber, axis 8]
- Xilonen: Holds. More than a dozen one-sided items. [viewer: B front, B back] [doc: xilonen, axis 8]
- Clorinde: Holds. Seven one-sided items, among them a drape and a banner on the left and a cord with a tassel on the right. [viewer: B front, B back] [doc: clorinde, axis 8]
- Navia: Holds. The hat trim, a glove on the right hand only, the forearm ornaments and the shoulder-bow ornaments differ between the sides. [viewer: B front, B side, A Front Detail] [doc: navia, axis 8]
- Zhongli: Holds. Three one-sided items: a chest pin, one earring and a fringe lock across the face. [viewer: B front, B back] [doc: zhongli, axis 8]
- Wriothesley: Holds. Eight one-sided items, among them a chest emblem with its chain on the right and a hanging weight at the left hip. [viewer: B front, B back] [doc: wriothesley, axis 8]
- Valeriy: Holds, at its limit. The body is symmetric, but an armour arm on the left and a half-cape on the right make the outline itself one-sided. [viewer: A Front, A Back] [doc: valeriy, axis 8]

## C14. Detail sits in clusters separated by large plain areas of cloth or skin

- Side: shape
- Outcome: promoted to [ornament-and-garment-edges.md](ornament-and-garment-edges.md)
- Holds for: 7 of 7
- Amber: Holds. Five clusters; the plain areas are cloth and hair. [viewer: A Front, B front] [doc: amber, axis 8]
- Xilonen: Holds. Five clusters; the plain areas are mostly bare skin. [viewer: B front, B back] [doc: xilonen, axis 8]
- Clorinde: Holds. Seven clusters; the plain areas are the sleeves, the skirt, the tights, the drape and the hair. [viewer: B front, B back] [doc: clorinde, axis 8]
- Navia: Holds. Seven clusters; the plain areas are the hair, the bare shoulders, the front skirt and the large yellow panels. Ornament is denser than on the other three. [viewer: B front, B back] [doc: navia, axis 8]
- Zhongli: Holds. Seven clusters; the plain areas are the upper sleeves, the body of the coat, the trousers and the hair. [viewer: B front, B back] [doc: zhongli, axis 8]
- Wriothesley: Holds. Eleven clusters; the plain areas are the waistcoat front, the trousers, the outside of the coat and the lining. [viewer: B front, B back] [doc: wriothesley, axis 8]
- Valeriy: Holds. Eight clusters; the plain areas are the coat between its piping, the trousers, the boots, the upper cape and the hair. [viewer: A Front, A Back] [doc: valeriy, axis 8]

## C15. Eye recipe: thick upper lash band with a wing and one upward spike, iris darker at the top, grey band on the white

- Side: shape
- Outcome: promoted to [eyes.md](eyes.md), with the upward spike as a common trait of the women, not a rule
- Holds for: 3 of 7, and 4 in part
- Amber: Holds. [viewer: A Face, B front] [doc: amber, axis 3]
- Xilonen: Holds, with lashes in two colours and a slit pupil. [viewer: A Face, B front] [doc: xilonen, axis 3]
- Clorinde: Holds in part. A thick lash band, an iris darker at the top and a grey band on the white; no upward spike in any view. [viewer: A Face, A 3/4 Face, B front] [doc: clorinde, axis 3]
- Navia: Holds, with red-brown strokes over the inner half of the lash band. [viewer: A Face, B front] [doc: navia, axis 3]
- Zhongli: Holds in part. A thick lash band, an iris darker at the top and a greyer band on the white; no upward spike. [viewer: A Face, A 3/4 Face, B front] [doc: zhongli, axis 3]
- Wriothesley: Holds in part. A thick lash band, an iris darker at the top and a greyer band on the white; no upward spike. [viewer: A Face, B front] [doc: wriothesley, axis 3]
- Valeriy: Holds in part. A thick lash band with a long wing and an iris darker at the top; no upward spike; the white reads grey throughout. [viewer: A Face] [doc: valeriy, axis 3]

## C16. No pure black; the darkest values sit at about 20–25%

- Side: shape
- Outcome: promoted to [palette-and-metal-colour.md](palette-and-metal-colour.md)
- Holds for: 5 of 7, and 2 in part
- Amber: Holds. Darkest areas at 20–24% value, mostly leaning red. [viewer: B front] [doc: amber, axis 10]
- Xilonen: Holds. Darkest areas at 20–25% value, close to neutral. [viewer: B front, A Front] [doc: xilonen, axis 10]
- Clorinde: Holds. Darkest areas at 22–27% value, leaning blue. [viewer: B front] [doc: clorinde, axis 10]
- Navia: Holds. Darkest cloth at 22–27% value, in neutral, warm and cool darks. The lash band is darker, at about 18%. [viewer: B front, A Face] [doc: navia, axis 10]
- Zhongli: Holds in part. No sample is pure black, but the darkest areas read 16–18% in viewer B, below the range. [viewer: B front, A Front] [doc: zhongli, axis 10]
- Wriothesley: Holds in part. No sample is pure black, but the darkest areas read 14% in viewer B, below the range. [viewer: B front] [doc: wriothesley, axis 10]
- Valeriy: Holds. Darkest areas at 23–24% value in the phoshco sheet, the only viewer for him. [viewer: A Front] [doc: valeriy, axis 10]

## C17. Hair highlights are flat, hard-edged marks painted for the hair, not a soft sheen

- Side: shape for the painted marks, rendering for the highlight they would drive
- Outcome: promoted. What light does in [hair-highlights.md](hair-highlights.md); where the pale marks sit in [hair-construction.md](hair-construction.md)
- Holds for: 0 of 7. Not observable in-game; the viewers disagree on whether the marks are there or on how strong they are, and a viewer is not evidence for highlights
- Amber: Not observable. Neither viewer shows hard-edged marks; the phoshco sheet shows a soft pale band across the back of the head, read there as viewer lighting. [viewer: A Back of Head] [doc: amber, axis 4] A recreation reports that shine marks painted in the hair textures mask a real-time specular highlight. [breakdown: [bjayers](https://bjayers.artstation.com/blog/category/5)]
- Xilonen: Not observable. Small flat marks sit on the fringe and in a row on the back of the head; whether they are ornaments or painted highlights is unverified. [viewer: B front, B back] [doc: xilonen, axis 4]
- Clorinde: Not observable. The phoshco sheet draws a row of crisp white jagged marks round the crown and a few low on the tail; the other viewer draws none there. [viewer: A Back of Head, A Back Detail, B back] [doc: clorinde, axis 4]
- Navia: Not observable. Both viewers show lighter marks on the fringe and the ringlets, in the same places: white with jagged ends in the phoshco sheet, a paler blonde with softer edges in the other viewer. [viewer: A Face, A Back Detail, B front, B back] [doc: navia, axis 4]
- Zhongli: Not observable. The phoshco sheet draws crisp white jagged marks in a ring round the crown; the other viewer draws none. [viewer: A Face, A Back of Head, B front, B back] [doc: zhongli, axis 4]
- Wriothesley: Not observable. The phoshco sheet draws one crisp white jagged mark on the fringe; the other viewer draws none. [viewer: A Face, B front] [doc: wriothesley, axis 4]
- Valeriy: Not observable. The phoshco sheet draws a row of crisp white jagged marks across the fringe; there is no second viewer. [viewer: A Face] [doc: valeriy, axis 4]

## C18. Build: about seven head-heights tall with shoes included, legs a little over half the height

- Side: shape
- Outcome: promoted to [body-build.md](body-build.md), as two builds, one for women and one for men. Fifteen characters measured later with a flat camera are in that doc, not here
- Holds for: 3 of 7, and 1 in part; 3 break on head-heights. The four women hold or hold in part; the three men break. Adult builds only
- Amber: Holds. 6.9 head-heights; legs, crotch to sole, 54%. [viewer: A Front] [doc: amber, axis 1]
- Xilonen: Holds. 7.4 head-heights including platform shoes; legs, crotch to sole, 56%. [viewer: A Front] [doc: xilonen, axis 1]
- Clorinde: Holds. About 7.0 head-heights with high heels, between 6.7 and 7.3 because the hat hides the top of the head; legs below the skirt hem 53%. [viewer: A Side] [doc: clorinde, axis 1]
- Navia: Holds in part. Legs below the skirt hem take about 54% of the height. Head-heights cannot be measured, because the hat hides the top of the head in every view; an estimate gives about 7.3, between 6.9 and 8.1. [viewer: A Front] [doc: navia, axis 1]
- Zhongli: Breaks on head-heights: about 8.4, between 8.2 and 8.6. Holds on legs: the trouser legs part 53% of the height above the soles. [viewer: A Front] [doc: zhongli, axis 1]
- Wriothesley: Breaks on head-heights: about 7.7, between 7.5 and 7.9, with tall hair and thick soles in the count. Leg length is Not observable under loose trousers. [viewer: A Front] [doc: wriothesley, axis 1]
- Valeriy: Breaks on head-heights: between 8.3 and 9.0, with flat hair. Leg length is Not observable under the coat. [viewer: A Front, A Side] [doc: valeriy, axis 1]

## C19. Folds are few: each is a painted wedge that starts at a seam, a fastening or the outline, and bunching is cut into the outline

- Side: shape
- Outcome: promoted to [trousers-shorts-and-skirts.md](trousers-shorts-and-skirts.md); the painting itself is in [painted-lines-and-fold-shapes.md](painted-lines-and-fold-shapes.md)
- Holds for: 16 of 16 in the legwear, none of which has a fold along the thigh
- Folds at the knee, the crotch, the hip or the hem only: Hu Tao, Jean, Zhongli, Tartaglia, Arlecchino, Mavuika, Alhaitham, Arataki Itto, Kazuha, Furina, Clorinde. [viewer: study legwear]
- No fold that stands out: Yelan, Xiao, Diluc, Dehya, Keqing. [viewer: study legwear]
- Steps in the outline: Zhongli, Tartaglia, Arlecchino, Diluc, Alhaitham, Itto and Xiao. Jean, Mavuika and Yelan, in skin-tight cloth, have none. [viewer: study legwear]
- Not checked: Eula and Wriothesley, whose legwear was not captured by itself.

## C20. Where one garment lies over another, its shadow is painted on the garment below, with a clean edge

- Side: shape
- Outcome: promoted to [trousers-shorts-and-skirts.md](trousers-shorts-and-skirts.md)
- Holds for: 9 of 16
- Holds: Jean, Tartaglia, Diluc, Alhaitham, Xiao, Dehya, Itto, Furina, Hu Tao. [viewer: study legwear]
- Not seen: Zhongli, Arlecchino, Mavuika, Yelan, Keqing, Kazuha, Clorinde. Some of them have a soft change of colour in the same place, without an edge. [viewer: study legwear]

## C21. A boot is a wide top, a plain shaft and a strong foot, and toe, sole and heel share one accent

- Side: shape
- Outcome: promoted to [boots-and-shoes.md](boots-and-shoes.md)
- Holds for: 6 of 8 boots for the wide top; 7 of 16 characters for the shared accent
- Wide top: Jean, Wriothesley, Dehya, Clorinde, Tartaglia, Diluc. Breaks on Eula, whose boot fits the thigh, and on Arlecchino, whose shaft is straight. [viewer: study footwear]
- Shared accent: Jean, Dehya, Clorinde, Arlecchino, Alhaitham, Eula, Wriothesley. [viewer: study footwear] [viewer: study legwear]

## C22. A coat is tight to the waist and opens below it into separate panels, with a lining that is a second design and cuffs wider than the arm

- Side: shape
- Outcome: promoted to [coats-sleeves-and-gloves.md](coats-sleeves-and-gloves.md)
- Holds for: 7 of 9 in full
- Holds: Hu Tao, Zhongli, Jean, Diluc, Tartaglia, Furina, Wriothesley. Zhongli's front lining is unsettled, because the two viewers disagree. [viewer: study coat]
- Holds in part: Arataki Itto, whose coat hangs open at the waist and has wide sleeves without a cuff. [viewer: study coat]
- Breaks: Arlecchino, whose jacket ends above the waist and has no panels. [viewer: study coat]

## C23. The brightest colour is tucked inside pleats, slits, linings, heels and soles

- Side: shape
- Outcome: promoted to [trousers-shorts-and-skirts.md](trousers-shorts-and-skirts.md); the list over all garments is in [ornament-and-garment-edges.md](ornament-and-garment-edges.md)
- Holds for: 13 of 18
- In the legwear: Itto, Keqing, Kazuha, Clorinde. [viewer: study legwear] In the footwear: Eula, Furina, Yelan, Zhongli. [viewer: study footwear] In the coat lining: Hu Tao, Diluc, Wriothesley, Arlecchino. Inside the cuff and the coat tail: Tartaglia. [viewer: study coat]
- Not seen: Jean, whose coat lining is only a lighter blue, Dehya, Xiao, Mavuika, Alhaitham. [viewer: study legwear] [viewer: study coat]

## C24. A column of ornament runs down the outer leg and gets smaller on the way

- Side: shape
- Outcome: promoted to [trousers-shorts-and-skirts.md](trousers-shorts-and-skirts.md)
- Holds for: 5 of 11 in trousers or leggings
- Holds: Jean, Arlecchino, Yelan, Alhaitham, Mavuika. [viewer: study legwear]
- Not seen: Zhongli, Tartaglia, Itto, Xiao, Diluc, Dehya. [viewer: study legwear]

## C25. A strap is painted as dark line, light line, flat colour, darker strip, with a dark band on the surface under it

- Side: shape
- Outcome: promoted to [painted-lines-and-fold-shapes.md](painted-lines-and-fold-shapes.md)
- Holds for: 1 in full, 3 in part; the other characters were not checked for the full order
- Holds: Hu Tao, on the red band of the sock. [viewer: Hu Tao study close-up]
- Holds in part: Tartaglia, light line above and dark line below on the boot straps; Wriothesley, light upper edge, dark lines and a dark band on the boot below the strap; Dehya, dark edge lines and a dark band below on the crossed straps. [viewer: study close-up] [viewer: Dehya study legwear]

## C26. One or two pale, hard-edged painted shapes decide whether a surface looks shiny or matt

- Side: shape
- Outcome: promoted to [boots-and-shoes.md](boots-and-shoes.md)
- Holds for: 3 with hard-edged shapes, 3 with a soft patch
- Hard-edged: Arlecchino, Yelan, Wriothesley. Soft: Furina, Hu Tao, Zhongli. [viewer: study footwear] [viewer: study close-up]
- Seen in both viewers on Arlecchino only. On the others the viewer's own light may add to it. [viewer: Arlecchino study close-up]
