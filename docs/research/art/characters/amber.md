# Amber (Genshin Impact)

Outfit: 5-Star Outrider, her default outfit. [community: S5] Neither viewer page names the outfit it shows. The match rests on four visible features: brown shorts with small side slits, brown gloves, a dark corset and a dark hip pouch. [viewer: B front] A press comparison lists exactly these as the original design that the alternate outfit, 100% Outrider, changed. [community: S6]

Game version or shot date: Viewer captures made on 13 November 2026. The game version the viewer models come from is unverified. The two in-game stills carry no date or version.

Confidence: Low. There are two in-game shots, `ingame-front` and `ingame-back`, both gameplay: YouTube playthrough footage captured by Mustafa. Two is fewer than three, and most renderer-side fields are still not observable. The game version, platform and graphics preset of the footage are unknown. No brief rule rests on the stills yet.

Shots used:
- Viewer sheet A: 16 labelled views (Front, 3/4 Front, 1/4 Front, Side, 3/4 Back, 1/4 Back, Back, Face, 1/4 Face, 3/4 Face, Footwear, Front Detail, 3/4 Front Detail, Back Detail, 3/4 Back Detail, Back of Head). Bind pose, red backdrop, viewer lighting. Tagged `[viewer: A <view>]`.
- Viewer captures B: four captures (front, back, outfit front, outfit back; the last two show the clothing on a blank mannequin). Bind pose, white backdrop, viewer lighting. Tagged `[viewer: B <view>]`.
- In-game stills: YouTube playthrough footage, captured by Mustafa, no link. `ingame-front` (daylight, standing in grass, no interface in the crop) and `ingame-back` (dim light, HUD visible). Tagged `[shot: <name>]`.

Links and capture details are in [references/shots.md](../references/shots.md).

How each viewer differs from the in-game stills is recorded in [references/viewers.md](../references/viewers.md).

## Production brief: Blender

These rules cover the model and its textures only. The rules for what light adds are game-wide and have their own docs: [Outlines](../aesthetics/outlines.md), [Face shading](../aesthetics/face-shading.md), [Shadow colour and self-shadowing](../aesthetics/shadow-colour-and-self-shadowing.md), [Hair highlights](../aesthetics/hair-highlights.md), [Rim light](../aesthetics/rim-light.md) and, for how metal responds to light, [Palette and metal colour](../aesthetics/palette-and-metal-colour.md). There are no rules yet for how other materials respond to light.

1. Block out the body in an orthographic front view at about seven head-heights, with shoulders about one head wide and legs a little over half the height. (Axis 1)
2. Model the face as a smooth surface whose only clear relief is a small nose tip, draw the mouth line and the lower lid line in the face texture, and build each brow as a thin strip of its own, held just off the skin with the Offset of a Shrinkwrap modifier. (Axis 2. Brows that float off the skin: [breakdown: S7]; that they are a piece of their own: [inferred]; not seen on Amber)
3. Paint each iris and its pupil mark in Texture Paint, and build the upper lash, the crease line above it and the two highlights as separate pieces, with the highlights on the same side in both eyes, not mirrored. (Axis 3. Separate lash and crease line: [breakdown: S7]; separate highlights: [breakdown: S7, S8]; not seen on Amber)
4. Build hair from a smooth cap plus a few thick, tapered clumps with pointed tips, and paint strand lines and a darker-crown-to-lighter-tip gradient onto them instead of modelling strands. (Axis 4)
5. Draw stitches, seams, crease marks and trim edges as thin dark strokes on the base-colour texture in Texture Paint, and keep them out of the mesh. (Axis 6)
6. End every garment piece with a trim band or a hard colour change, and model the largest trims, such as cuff bands and boot tops, as raised geometry. (Axis 7)
7. Group ornament into a few clusters (head, neck and chest, belt line, boot tops) and leave sleeves, shorts and lower legs plain. (Axis 8)
8. Model the body and main garments with a Mirror modifier, then add accessories that exist on one side only as separate, unmirrored objects. (Axis 8)
9. Give each material region one flat base colour, and build the palette from a dark, low-saturation family over roughly half the figure, one saturated signature colour, white, and a metal accent under a tenth of the area. (Axis 10)
10. Paint metal accents as a desaturated khaki-gold, around 30% saturation and 70–78% value, with lighter and darker flat facets, not as saturated yellow. (Axis 10)

Sources for this brief:
- Orthographic view: [Blender Manual, Perspective/Orthographic](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/projections.html)
- Texture Paint: [Blender Manual, Texture Paint introduction](https://docs.blender.org/manual/en/latest/sculpt_paint/texture_paint/introduction.html)
- Mirror modifier: [Blender Manual, Mirror Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/mirror.html)
- Shrinkwrap modifier and its Offset: [Blender Manual, Shrinkwrap Modifier](https://www.blender.org/manual/en/modeling/modifiers/deform/shrinkwrap.html)
- Separate pieces in rules 2 and 3: [a study of one model released by miHoYo](https://blog.tenp-kukan.com/10741/) and, for the highlights, [a frame capture of the mobile version](https://habr.com/en/articles/874866). Game-wide: [Face construction](../aesthetics/face-construction.md) and [Eyes](../aesthetics/eyes.md).

Changed on 2026-12-26: rules 2 and 3 used to say that the brows, lash lines, crease line and highlights are painted.

## Production brief: Three.js / WebGPU

The model and textures are authored elsewhere; these rules cover what the runtime must keep intact. The rules for shading, outlines and lighting are game-wide and have their own docs: [Outlines](../aesthetics/outlines.md), [Face shading](../aesthetics/face-shading.md), [Shadow colour and self-shadowing](../aesthetics/shadow-colour-and-self-shadowing.md), [Hair highlights](../aesthetics/hair-highlights.md), [Rim light](../aesthetics/rim-light.md) and, for how metal responds to light, [Palette and metal colour](../aesthetics/palette-and-metal-colour.md).

1. Check proportions through an `OrthographicCamera`, because a close perspective camera changed the measured height from 6.9 to 5.7 head-heights between the two viewers. (Axis 1)
2. Set `colorSpace = SRGBColorSpace` on every base-colour texture so the flat colours display as authored. (Axis 10)
3. Take stitches, seams and crease marks from the base-colour map, and do not generate them with an edge-detection pass. (Axis 6)
4. Draw both eye highlights as small meshes of their own with a `MeshBasicMaterial`, fixed in front of the iris, and do not add a specular or reflection highlight to the eye material. (Axis 3. Separate highlights: [breakdown: S7, S8], not seen on Amber)
5. Render hair clumps as opaque geometry with no alpha fade at the tips. (Axis 4)
6. Load the brows, the upper lashes and the crease lines as meshes of their own, and set `polygonOffset = true` with a negative factor and negative units on their materials, so they do not flicker against the skin. (Axes 2 and 3. Separate lash and crease line: [breakdown: S7]; separate brows: [inferred] from brows that float off the skin in the same model; not seen on Amber)

Sources for this brief:
- Orthographic camera: [three.js docs, OrthographicCamera](https://threejs.org/docs/pages/OrthographicCamera.html)
- Texture colour space: [three.js manual, Color Management](https://threejs.org/manual/pages/color-management.html) and [three.js docs, Texture](https://threejs.org/docs/pages/Texture.html)
- Unlit material for the highlights: [three.js docs, MeshBasicMaterial](https://threejs.org/docs/pages/MeshBasicMaterial.html)
- Depth offset: [three.js docs, Material](https://threejs.org/docs/pages/Material.html)
- Separate pieces in rules 4 and 6: [a study of one model released by miHoYo](https://blog.tenp-kukan.com/10741/) and, for the highlights, [a frame capture of the mobile version](https://habr.com/en/articles/874866).

Changed on 2026-12-26: rule 4 used to keep the eye highlights in the base-colour map, and rule 6 is new.

## Dissection

Left and right are the character's own. Measurements and colour values are approximate.

### 1. Silhouette and proportions

Observation:
- Height is about 6.9 head-heights from the top of the hair to the soles, bow excluded (head 98 px, figure 676 px). [viewer: A Front]
- The same measure gives 5.7 in B front (head 180 px, figure 1029 px). [viewer: B front] That capture is not used for proportions: its camera appears to sit close and look down, which enlarges the head. [inferred]
- The bow adds about 0.4 head-height on top. [viewer: A Front]
- Shoulders are about as wide as the head with its hair. The waist is about 0.4 head wide. [viewer: A Front]
- Legs, crotch to sole, take about 54% of the height. [viewer: A Front]
- Head silhouette: a round hair mass, two long upright bow loops, and two small tufts sticking out sideways at ear level. [viewer: A Front, B back]
- Torso silhouette: slim, with sleeves that end in cuffs wider than the upper arm. [viewer: B outfit front]
- Hair reaches the belt at the back and fans into pointed locks. [viewer: B back]
- Legs read as one long, smooth shape from mid-thigh to toe. [viewer: A Front]
- Hip accessories break the outline on both sides: a tall case on the right thigh, and on the left a pouch plus a hanging tassel that ends just below the top of the white boot. [viewer: A Front, B front]
- In-game, in idle pose, the arms hang and the sleeves read as wide bells, so the outline is narrower than in bind pose. Height is at least 6.3 head-heights down to the ankle; grass hides the feet. [shot: ingame-front]

Technique: How proportions are made, and how this build compares with the others: see [Body build](../aesthetics/body-build.md).

### 2. Head and face construction

Observation:
- The face is a smooth surface with almost no modelled features. The nose is a small point, visible in profile, with no bridge line or nostrils. [viewer: A Side, A Face]
- The mouth is a short line with barely raised lips. [viewer: A Face, B front]
- The chin is small and pointed, the cheeks full, and the jaw has no visible angle. [viewer: A Face, A 3/4 Face]
- The eyes sit low: their centre is about 60–65% of the way down from hair top to chin. [viewer: A Front, A Face]
- Each eye, lash wings included, is about a third of the face width. The gap between the eyes is about one eye-width. [viewer: A Face]
- Eyebrows are thin, short, dark lines, mostly covered by the fringe. [viewer: A Face, B front]
- A faint pink tint sits under each eye, strongest toward the outer corner. [viewer: B front]
- Ears are small, simple and mostly hidden by hair. [viewer: A 3/4 Face]
- Whether brows or eyes show through the hair in-game: Not observable. An in-game face close-up would resolve it.
- Face shading under side light: Not observable. In-game face shots lit from the front and from the side would resolve it.
- Viewer B's lighting shows lip and nose volume as soft shading, while the in-game face is one flat tone with a single small highlight dot on the nose and a short mouth line. [viewer: B front] [shot: ingame-front]

Technique:
- Face surface, brows and mouth: see [Face construction](../aesthetics/face-construction.md).
- Face shading: see [Face shading](../aesthetics/face-shading.md).

### 3. Eyes

Observation:
- Upper lash: a thick dark band that tapers to a pointed wing at the outer corner, with one upward spike about a third of the way in from the outer corner. [viewer: A Face, B front]
- The outer corner carries a red-brown tint, and the lower outer edge is drawn in orange-red. [viewer: A Face]
- A thin crease line sits above the lash, and a thin, short line marks the lower lid. [viewer: A Face, B front]
- The white of the eye has a grey band under the upper lash. [viewer: A Face]
- Iris: a tall oval cut off by the upper lash, with a darker ring at its edge. It is dark red-brown at the top, grades to orange, and has a bright yellow rounded patch in the lower centre. A small dark vertical mark stands for the pupil. [viewer: A Face, B front]
- Each iris has two highlights: a larger round white dot at upper image-right and a smaller pink oval at upper image-left. [viewer: A Face]
- The highlights sit on the same side in both eyes, not mirrored, and stay in place across three camera angles. [viewer: A Face, A 1/4 Face, A 3/4 Face]
- The iris is about 35 px wide in the largest view, so finer detail is Not observable. An in-game face close-up would resolve it.
- In-game the irises read yellower than in either viewer. [shot: ingame-front]

Technique: How the iris, lashes and highlights are built: see [Eyes](../aesthetics/eyes.md). Whether the game shades the eyes or adds a moving highlight: Not observable. In-game face close-ups from two angles would resolve it.

### 4. Hair: shape language, clumps, highlight, shadow

Observation:
- A smooth cap covers the skull. [viewer: B back, A Back of Head]
- The fringe is five to seven large, flat, pointed clumps. The central clump crosses the bridge of the nose and ends in a forked point between the eyes. [viewer: B front, A Face]
- Side locks frame the face down to jaw level and end in points. [viewer: B front]
- At the back the hair is one mass to the shoulder blades, then splits into eight to ten thick, tapered locks with pointed tips. The outer locks flick outward. [viewer: B back, A Back]
- Thin darker lines run along the clumps and separate them. There are no individual strands. [viewer: B front, B back]
- Clump edges are crisp, with no fade at the tips. [viewer: B back]
- Base colour is a dark, low-saturation brown: about `#4F3F3F` at the crown and about `#634C44`, lighter and warmer, in the lower lengths. [viewer: B front, B back] The same crown-to-tip shift shows under viewer A's different lighting. [viewer: A Back Detail]
- A red hairband with a thin gold edge carries the bow. [viewer: B front, A 3/4 Face]
- Highlight shape, shadow tone and whether the highlight moves with the camera: Not observable. Two in-game hair close-ups from different camera heights, in daylight, would resolve it.
- Viewer A shows a soft pale band across the back of the head. That is the viewer's lighting and is not evidence. [viewer: A Back of Head]
- In-game the hair reads as a dark wine-brown, about `#5A2D3A`, redder and more saturated than the viewers' base colour. [shot: ingame-front]

Technique:
- Cap, locks, strand lines and the colour shift: see [Hair construction](../aesthetics/hair-construction.md).
- Highlights: see [Hair highlights](../aesthetics/hair-highlights.md).

### 5. Skin: tone, shading bands, rim light

Observation:
- Base tone is very pale and warm, about `#FFEDD7` on cheek and thigh. [viewer: B front]
- Skin shows on the face, neck, upper chest, wrists and a band of thigh. [viewer: A Front]
- Shading bands and rim light beyond the two notes below: Not observable. In-game shots in direct sun and in shade would resolve it.
- In-game, in daylight, the face is one flat tone, about `#F5CCB0`. The neck is slightly darker and more saturated, about `#F5BFA1`, and meets the face at a hard edge under the jaw. The thigh is one flat tone across its width. [shot: ingame-front]
- In-game, a lighter strip, about `#E6CFC6` against `#C0B5B4`, sits just inside the outline on the same side of both boots. [shot: ingame-front]

Technique: Shading: see [Shadow colour and self-shadowing](../aesthetics/shadow-colour-and-self-shadowing.md). Rim light: see [Rim light](../aesthetics/rim-light.md).

### 6. Outlines and inner lines

Observation:
- Outlines: neither viewer draws one. [viewer: A Front, B front]
- In dim light a dark brown line, about `#533E20`, separates the thigh from the grass behind it and is darker than both. [shot: ingame-back]
- Where outlines vanish and how their thickness changes with distance: Not observable. In-game front, side and back shots at two distances would resolve it.
- In-game, a thin dark line surrounds the whole silhouette and separates overlapping parts. It is about 2 px wide where the figure is at least 724 px tall, roughly 0.3% of figure height. [shot: ingame-front]
- The line's colour follows what it borders. It samples as dark wine, about `#462638`, around the hair, and as warm brown, about `#B2785E`, at the jaw. No sampled line is pure black. [shot: ingame-front]
- Lines drawn onto the surface:
  - Dashed stitches: dark dashes along each sleeve and around the armhole, cream dashes along the corset seams, dashes on the pocket flaps. [viewer: B outfit front, B outfit back]
  - Seams and edges: dark lines along the hood seams, the shorts' centre seam, the pocket outlines and the belt edges, and a lighter line just inside the shorts hem. [viewer: B outfit front, B outfit back]
  - Creases: two short tapered strokes at each knee, front and back. [viewer: B front, B back]
  - Trim edges: a thin dark line beside most gold trim, including the bow corners, hood trim and lacing frame. [viewer: B front, B outfit back]
  - Slot marks along the goggle rims. [viewer: B outfit front]
  - Hair strand lines, brows, lashes and mouth line, as covered in Axes 2 to 4. [viewer: B front]
- The knee creases and corset seam lines stay visible in-game. [shot: ingame-front]

Technique:
- Surface lines: see [Painted lines and fold shapes](../aesthetics/painted-lines-and-fold-shapes.md).
- Outlines: see [Outlines](../aesthetics/outlines.md).

### 7. Clothing: structure, layering, trim, how pieces end

Observation:
- Jacket: red, hooded and cropped. It ends at mid-back in a curved hem notched at the centre, stays open at the front, and has long sleeves. The hood lies flat on the upper back. [viewer: B outfit back, B outfit front]
- Cuffs: each sleeve ends in an oversized dark-brown cuff, wider than the sleeve and joined to it by a raised gold band. A tight near-black inner sleeve shows below the cuff. [viewer: B outfit front]
- Chest piece: white, with a dark-brown V-shaped collar band and a small gold ornament at its centre. [viewer: B outfit front] A white layer also shows at the back between the jacket hem and the corset. [viewer: B back]
- Corset: dark brown, from under the bust to the belt, with a shaped top edge. At the back it has a red laced panel framed in gold. [viewer: B outfit front, B outfit back]
- Belt: salmon-brown with darker loops. [viewer: B outfit back]
- Shorts: dark brown and short, with a notched slit on each side that shows a white lining with a zigzag edge, and two back pockets. [viewer: B outfit front, B outfit back]
- Boots: white and thigh-high. The top section is a red band. The white part starts at a gold-trimmed scalloped edge that rises to a point on the outer thigh. The heel is a small dark block; toe caps and sole rim are gold. [viewer: B front, B back, A Footwear]
- Gloves: dark brown with a red ribbed cuff and a gold plate on the back of the hand. [viewer: B back]
- Goggles: brass rims and dark-brown lenses, worn round the neck. [viewer: B outfit front]
- Bow: two long upright red loops. [viewer: B front]
- How pieces end: every piece ends in a contrasting band or a hard colour change. Examples are the gold band at the cuffs, the gold scalloped trim at the boot tops, the gold trim on the hood, the lighter line at the shorts hem and the red ribbing at the glove cuff. No edge is frayed, soft or faded. [viewer: B outfit front, B outfit back, B front]
- Cuff outlines are visibly polygonal, made of straight segments. [viewer: B outfit back]

Technique:
- Large forms, trims and how pieces end: see [Ornament and garment edges](../aesthetics/ornament-and-garment-edges.md).
- Folds are few and painted: the same darker fold shapes on sleeves and hood show under both viewers' lighting. [inferred]
- How painted folds are made across the game: see [Painted lines and fold shapes](../aesthetics/painted-lines-and-fold-shapes.md).

### 8. Detail and ornament

Observation:
- Detail clusters in five places: the head (bow, eyes), the neck and chest (goggles, collar ornament, corset emblems), the belt line (ornaments, pouches, gem), the boot tops (gold trim and a gold winged ornament on the outer side) and the toes. [viewer: A Front, B front]
- Plain areas: the sleeves apart from one stitch line, the shorts, the hair lengths and the whole white length of the boots apart from the knee creases. [viewer: B front, B back]
- Asymmetry: four things break an otherwise mirror-symmetric design. [viewer: B front, B back]
  - A gold cross sits on the right bow loop only. [viewer: B front, B back]
  - A dark thigh strap with a gold buckle sits on the right leg only. [viewer: B front, B back]
  - A tall dark case hangs on the right thigh from a diagonal strap. Gold leaf-shaped ornaments mark where the strap meets the belt, front and back. [viewer: B front, B back]
  - The left hip carries a smaller pouch, a red gem and a tassel. [viewer: B front, B back]
- Emblems: two gold emblems on the corset's centre line, a large crest above a smaller winged shape; a gold chevron at the base of the hood; gold plates on both upper sleeves; gold triangular caps on both bow tips. [viewer: B outfit front, B outfit back, B front]
- Gems: one. A round red gem in a gold setting at the left hip, with a symbol inside. [viewer: B front, A Front Detail]
- Tassel: three or four long feather shapes hang below the gem. They are red with pale rib marks and fade to orange at the tips. [viewer: B back]
- Gold ornament carries lighter and darker flat facets. [viewer: B outfit front]
- Which emblems are raised and which are flat: Not observable. A close-up at a raking angle would resolve it.

Technique: How ornament is built: see [Ornament and garment edges](../aesthetics/ornament-and-garment-edges.md).

### 9. Materials

Observation:
- How cloth, metal, leather, glass and the gem respond to light: Not observable. In-game close-ups of the goggles, gold trim, belt and gem in direct sun, from two camera angles, would resolve it.
- The viewers show only the painting underneath. Gold trim is painted in two or three flat tones. The goggle lenses are painted as a vertical gradient from dark brown to orange-brown. The gem is painted with a bright rim. [viewer: B outfit front, B front]
- In-game the corset emblem samples at about `#B99C7F`, close in saturation and value to the viewer's `#BFAB86`, and the goggle rims carry brighter spots up to about `#F3CDAF`. [shot: ingame-front]

Technique: Unverified in-game. How recreations shade metal: see [Palette and metal colour](../aesthetics/palette-and-metal-colour.md).

### 10. Colour

Observation: Base colours were sampled from B front and B back, the most evenly lit views. The viewer still lights the model, and the skin sample sits at full brightness, so highlights may be clipped. [viewer: B front, B back] Viewer A, sampled as a check, agrees on hue and reads darker: red `#872F34`, hair `#543D3D`, white `#DCD9D6`, skin `#ECD8C1`. [viewer: A Front]

| Role | Where | Approx. base colour | Saturation, value |
|---|---|---|---|
| Dominant: dark browns | Hair | `#4F3F3F` to `#634C44` | 20–31%, 31–39% |
| | Shorts, corset | `#5A4343`, `#523F3F` | 23–26%, 32–35% |
| | Cuffs, gloves | `#694B4B`, `#5D4545` | 26–29%, 36–41% |
| | Pouch, case | `#34302F`, `#3E3634` | 10–16%, 20–24% |
| Secondary: red | Jacket, bow, boot tops | `#A63F3F`, `#9E3B3B` | 62–63%, 62–65% |
| Secondary: white | Boots, chest piece | `#E5E2DF`, `#EAE6E4` | 3%, 90–92% |
| Skin | Cheek, thigh | `#FFEDD7` | 16%, 100% |
| Accent: gold | Trims, emblems | `#BFAB86`, facets up to `#C6B58B` | 27–30%, 67–78% |
| Accent | Belt | `#9B675D` | 40%, 61% |
| Accent | Tassel tips | `#DC9056` | 61%, 86% |
| Near-black | Inner sleeves | `#3B3A3E` | 6%, 24% |

- Area in bind pose, front view: dark browns 42%, white 19%, red 17%, gold 8%, skin 7%. Back view: dark browns 57%, white 17%, red 12%, gold 4%, skin 4%. [viewer: B front, B back]
- Saturation: only the red is strongly saturated. The browns sit at 20–30%. The gold is a desaturated khaki, not yellow. [viewer: B front]
- Black: there is no pure black. The darkest areas are the near-black inner sleeves and the brown-black pouch. [viewer: B front]
- White: slightly warm, and used for the two largest plain areas, the boots and the chest piece. [viewer: B front]
- Hue: every dark colour except the inner sleeves leans red, hue 0–15°, not neutral or blue. [viewer: B front, B back]
- Iris colour values: Not observable. The iris is too small to sample in every view; an in-game face close-up would resolve it.
- Lit tone and shadow tone: observed for white only, in dim light (see below). For every other colour: Not observable. In-game shots of the same pose in direct sun and in shade would resolve it.
- The textures themselves hold a second, darker tone in places: red `#A63F3F` with `#953C3C` under the hood, and white `#EAE6E4` with `#CAC5C1` under the bust. [viewer: B front, B outfit front]
- Daylight still: red `#902126`, hair `#5A2D3A`, corset `#43262B`, white `#C0B5B4`, skin `#F5CCB0`. Against the viewer's base colours these are darker, more saturated and shifted toward red. The white reading suggests the figure is in shade or the still has a warm cast. [shot: ingame-front]
- In dim light the white boots split into two flat tones with a hard edge, lit about `#A4A5A4` and shadow about `#756B78`. The shadow tone is cooler and leans purple; it is not just darker. [shot: ingame-back]

Technique: Flat base colours: see [Palette and metal colour](../aesthetics/palette-and-metal-colour.md). A few darker shapes are painted. [inferred] Shadow colours: see [Shadow colour and self-shadowing](../aesthetics/shadow-colour-and-self-shadowing.md).

### 11. Weapon

Observation: Not observable. No view and no still shows a bow. An in-game shot with the bow in hand, one with it stowed if it stays visible, and the bow's name would resolve it.

Technique: Not observable, for the same reason.

### 12. Readability

Observation:
- From the front, four shapes identify her: the two upright bow loops on a round dark head, long dark hair to the belt, a red upper body, and long white legs under a red band. [viewer: A Front]
- From behind, hair hides most of the red. The bow, the red boot tops and the white legs carry the identity. [viewer: B back]
- Neighbouring blocks differ strongly in value: white at about 90%, red at about 65%, dark brown at about 31–35%. [viewer: B front]
- In motion: Not observable. Three frames of a run cycle would resolve it.
- At a distance: at about 430 px tall the bow, hair mass, red bands and white legs still separate clearly, while the gold detail no longer reads. [shot: ingame-back] Smaller sizes: Not observable. An in-game shot with the figure small in frame would resolve it.

Technique: The large blocks are separated by value first and hue second. [inferred]

### 13. Fit with the world

Observation:
- By day, with the figure small in frame: Not observable. An in-game shot in Mondstadt in daylight would resolve it.
- In daylight, against green grass, a blue-grey cliff and a pale building, her red and dark brown do not occur in the background, so the figure separates by hue as well as by outline. [shot: ingame-front]
- In dim light on dark grass, the white legs and red bands stay the brightest and most saturated shapes in frame. [shot: ingame-back]

Technique:
- The developer says characters and scenes are rendered in separate passes, and that characters receive real-time light and ambient environment light, including cast shadows such as trees, through a 24-hour cycle. [official: S1]
- On console, characters get a directional ambient-occlusion effect computed from capsules that follow the skeleton. [official: S2]

## Comparison

### With other characters

None yet. This is the first doc in `characters/`.

### Game-wide candidates

Supports: C1, C2, C3, C4, C5, C6, C7, C8, C9, C11, C12, C13, C14, C15, C16, C18.

Breaks: none.

The candidates and their evidence are in [aesthetics/_candidates.md](../aesthetics/_candidates.md).

## Sources

- S1. [Famitsu report (in Japanese) of miHoYo's GDC 2021 talk "'Genshin Impact': Crafting an Anime Style Open World", given by Haoyu Cai](https://www.famitsu.com/news/202107/23228135.html). Covers the character pipeline, separate passes for characters and scenes, the face shadow mask, and real-time and ambient light on characters. This is a press report of the talk, not the talk itself. Silent on cel shading, outlines and hair.
- S2. [miHoYo, Unite Seoul 2020, "From Mobile to Console: Genshin Impact's rendering technology on Console", slides by Zhenzhong Yi](https://image.docswell.com/s/UnityJapan/KWRPQ5-210617-unity-dojo20211mihoyozhenzhongyi). Covers the two rendering pipelines (PC and console; mobile), "PBR based stylized rendering" (slide 9) and capsule ambient occlusion for characters (slides 32–34). Silent on toon shading, outlines, rim light, hair and faces.
- S3. [Adrian Mendez, "Genshin Impact Character Shader Breakdown (Unity URP)"](https://adrianmendez.artstation.com/projects/wJZ4Gg). A recreation in Unity. Covers the light and shadow split, face shadow texture, hair highlight, metal, outline and edge highlight. It does not claim the game uses the same methods.
- S4. [bjayers on ArtStation, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.artstation.com/blog/category/5). A recreation in Blender, mixed with statements about how the game behaves. Covers painted shadows in textures, shadow ramps, the face light map, hair shine masks, metal, inverted-hull outlines and rim light.
- S5. [Game8, "How to Get the 5-Star Outrider Outfit"](https://game8.co/games/Genshin-Impact/archives/355423). Names 5-Star Outrider as Amber's default outfit.
- S6. [Screen Rant, Rain Kengly, 28 January 2022, on the alternate outfits](https://screenrant.com/genshin-impact-alternate-outfits-jean-mona-rosaria-amber/). Lists what changed between Amber's original outfit and 100% Outrider.
- S7. [点P空間, a look at the structure of an MMD model in Blender (in Japanese)](https://blog.tenp-kukan.com/10741/). Describes one model released by miHoYo without naming the character: the upper lash, the crease line and the highlights are objects of their own, the lower lashes are painted, and the brows float slightly off the skin. Its author suspects that the released model differs from the one in the game.
- S8. [Pavel Kornev on Habr, frame capture of the mobile version (in Russian)](https://habr.com/en/articles/874866). Says that the highlights in the eyes are geometry. Not tied to a named character.

Tool documentation is listed under each brief.

## Open questions

1. Which game version, platform and graphics preset do the two in-game stills show? The footage does not say.
2. Which game version do the viewer models come from?
3. In-game shots that would lift this doc above Low. Record game version, platform and graphics preset with each, because PC and console use a different rendering pipeline from mobile. [official: S2]

   | Shot | Fills |
   |---|---|
   | Front, side and back, full body, idle, flat light | Axes 1, 5, 6 |
   | The same from farther away | Axes 6, 12 |
   | Face close-up, lit from the front and from the side | Axes 2, 3 |
   | Hair close-up from two camera heights, in daylight | Axis 4 |
   | Same pose in direct sun and in shade | Axes 5, 10 |
   | Goggles, gold trim, belt and gem in sun, from two angles | Axes 8, 9 |
   | Bow in hand, bow stowed, and the bow's name | Axis 11 |
   | Figure small in frame in Mondstadt, by day | Axes 12, 13 |
   | Three frames of a run cycle | Axis 12 |

4. Which outline method does the game use? What is known, and what would settle it, is in [Outlines](../aesthetics/outlines.md).
5. Are the darker fold shapes part of the base-colour texture, or does viewer B's shader add them? They also show under viewer A's lighting, which points to the texture. An in-game shot in flat light would confirm it.
6. Do brows and eyes show through the fringe in-game?
