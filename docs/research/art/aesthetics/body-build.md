# Body build (Genshin Impact)

Status: Established. The finding is on the shape side: three women and three men were measured in one viewer's sheets, and a fourth woman was estimated. Two parts rest on less. The men's leg length comes from one man, and the men's widths are widths of clothing, because all three wear layered outfits. No in-game shot has been measured in full; the one that was tried hides the feet.

Checked on: Amber, Xilonen, Clorinde, Navia; Zhongli, Wriothesley, Valeriy. Adult builds only.

Candidates taken in: C18.

This doc sets two builds side by side, one for women and one for men. Each value is given for both wherever it could be read.

How the numbers are counted:
- One head-height runs from the top of the hair to the chin.
- The figure runs from the top of the hair to the soles, shoes included.
- Hats, Amber's bow and Zhongli's crown tuft are left out.
- All values are approximate.

The face is in [Face construction](face-construction.md), the hair in [Hair construction](hair-construction.md), and garment edges and ornament in [Ornament and garment edges](ornament-and-garment-edges.md).

## Production brief: Blender

1. Block out two separate base bodies in an orthographic front view, a woman at about 7 head-heights (6.9 to 7.4 measured) and a man at about 8.4 (7.7 to 9.0 measured), and do not scale one to get the other.
2. Count head-heights from the top of the hair to the soles with the shoes on, one head being hair top to chin, and leave hats, bows and standing hair tufts out of the count.
3. Place the chin about 14% of the way down the woman's figure and about 12% of the way down the man's, so that his head looks small on his body.
4. Place the crotch a little above the middle of the figure on both, with the legs at 54 to 56% of the height on the woman and about 53% on the man.
5. Keep the head about the same size on both and put the man's extra height below the chin, so that he stands 5 to 20% taller than the woman.
6. Give the woman a waist about 0.6 heads wide, shoulders about 1.1 to 1.2 heads and clothed hips about 1.0 to 1.2 heads.
7. Give the man, in a layered outfit, a waist about one head wide and shoulder pieces about 1.7 to 1.8 heads wide, so that the waist is a little over half the shoulder span.
8. Model the legs of both slim and straight, keep the woman's leg one smooth shape from thigh to ankle, and put the knee about two-thirds of the way down the figure.

Sources for this brief:
- Orthographic view: [Blender Manual, Perspective/Orthographic](https://docs.blender.org/manual/en/latest/editors/3dview/navigate/projections.html)
- Heights behind rule 5, measured by players and not confirmed by the developer: [Wotpack, character heights](https://wotpack.ru/en/rost-personazhej-genshin-impact-vse-geroi-v-polnyj-rost/) and [Land of Games, character heights](https://landofgames.ru/en/articles/feature/22310-rost-personazhej-v-genshin-impact-samye-vysokie-i-nizkie-geroi.html)

## Production brief: Three.js / WebGPU

The models are authored elsewhere; these rules cover what the runtime must keep intact and how to check it.

1. Load the woman's and the man's build as two separate models, and do not make one from the other with a uniform scale, which changes the height but not the number of heads.
2. Check head-heights through an `OrthographicCamera`: about 7 for a woman (6.9 to 7.4 measured) and about 8.4 for a man (7.7 to 9.0 measured), from the top of the hair to the soles with shoes on and hats and bows hidden.
3. Get the figure's height with `Box3.setFromObject()` and `getSize()` on a group that holds only head, hair, body and shoes, and divide it by the distance from hair top to chin.
4. Check three landmarks in the same orthographic view: the chin about 14% of the way down on a woman and 12% on a man, the crotch at about 44 to 46% and 47%, and the knee at about two-thirds on both.
5. Keep both builds in one world scale, at one unit per metre about 1.57 to 1.76 units tall for a woman and 1.86 to 1.89 for a man.
6. Before judging proportions through a `PerspectiveCamera`, move it far back and lower its `fov`, because a close camera enlarges the head and lowers the head count.

Sources for this brief:
- Orthographic camera: [three.js docs, OrthographicCamera](https://threejs.org/docs/pages/OrthographicCamera.html)
- Measuring a model: [three.js docs, Box3](https://threejs.org/docs/pages/Box3.html)
- Field of view: [three.js docs, PerspectiveCamera](https://threejs.org/docs/pages/PerspectiveCamera.html)
- Heights behind rule 5, measured by players and not confirmed by the developer: [Wotpack, character heights](https://wotpack.ru/en/rost-personazhej-genshin-impact-vse-geroi-v-polnyj-rost/) and [Land of Games, character heights](https://landofgames.ru/en/articles/feature/22310-rost-personazhej-v-genshin-impact-samye-vysokie-i-nizkie-geroi.html)

## What holds

Finding: The adults checked fall into two builds. The women stand about 7 head-heights tall and the men about 8.4, and wherever the legs can be read they take a little over half the height. [doc: amber, axis 1] [doc: xilonen, axis 1] [doc: clorinde, axis 1] [doc: navia, axis 1] [doc: zhongli, axis 1] [doc: wriothesley, axis 1] [doc: valeriy, axis 1]

The two builds side by side. The values come from axis 1 of the seven docs named above; shares of the height are worked out from them. [inferred]

| | Women | Men |
|---|---|---|
| Head-heights | 6.9, 7.0 and 7.4 measured; Navia about 7.3, estimated | 7.7, 8.4, and 8.3 to 9.0 |
| Head, as a share of the height | 13.5 to 14.5% | 11 to 13% |
| Legs, as a share of the height | 54% and 56% to the crotch; 53% and 54% to a skirt hem | 53%, one man |
| Waist | 0.4 to 0.65 heads; 6 to 9% of the height | 1.0 to 1.5 heads over a coat or waistcoat; 13 to 17% of the height |
| Shoulders | 1.1 heads bare on Navia; 1.2 on Xilonen; 1.5 over Clorinde's shoulder boards | 1.7 and 1.8 heads over shoulder pieces; 2.5 over Valeriy's armour and mantle |
| Hips | 1.0 to 1.2 heads, two of the three over a skirt | Not recorded; covered by coats |
| Shoes in the count | Block-heeled boots, platform sandals with a high heel, high-heeled ankle boots, heeled boots | Low heels, thick soles, heavy shoes |

Per character:
- Amber: 6.9 head-heights; legs 54% from crotch to sole; waist about 0.4 heads, the narrowest of the seven. Her shoulders are about as wide as the head with its hair, a different unit from the other rows. [doc: amber, axis 1] In-game, standing idle, she measures at least 6.3 head-heights down to the ankle, with the feet hidden by grass. That does not contradict the viewer. [shot: ingame-front] [doc: amber, axis 1]
- Xilonen: 7.4 head-heights with platform shoes; legs 56% from crotch to the underside of the platform; shoulders about 1.2 heads, waist 0.6, hips 1.1. [doc: xilonen, axis 1] She wears her coat in that view, and her doc does not say whether its fur was counted in the shoulders.
- Clorinde: about 7.0 head-heights in high heels, between 6.7 and 7.3 because a hat covers the top of the head; legs below the skirt hem 53%; waist 0.6 heads; skirt at the hips 1.0. [doc: clorinde, axis 1]
- Navia: about 7.3 head-heights in heels, an estimate between 6.9 and 8.1 because her hat hides the top of the head in every view; legs below the skirt hem about 54%; bare shoulders 1.1 heads, waist 0.65, skirt at the hips 1.2. [doc: navia, axis 1]
- Zhongli: about 8.4 head-heights, between 8.2 and 8.6; the trouser legs part 53% of the height above the soles; shoulder plates about 1.8 heads, coat about one head at the waist. [doc: zhongli, axis 1]
- Wriothesley: about 7.7 head-heights, between 7.5 and 7.9, with tall hair and thick soles in the count; jacket shoulders about 1.7 heads, waistcoat about one head at the waist. Loose trousers and knee plates hide where the legs part. [doc: wriothesley, axis 1]
- Valeriy: 9.0 head-heights in one view and 8.3 in another; armour and mantle about 2.5 heads across, about 1.5 at the belt. His coat hides where the legs part. [doc: valeriy, axis 1]

Range:
- Spread inside each build: about half a head among the three women measured, about 1.3 heads among the men. The two groups come close: Xilonen at 7.4 and Wriothesley at 7.7 are 0.3 apart. [doc: xilonen, axis 1] [doc: wriothesley, axis 1] Navia's estimate reaches 8.1, so she neither confirms nor breaks the gap. [doc: navia, axis 1]
- What moves the count besides the body: tall hair makes the head measure taller and the count lower, as on Wriothesley; flat hair does the opposite, as on Valeriy. [doc: wriothesley, axis 1] [doc: valeriy, comparison] Heels, platforms and soles raise it. No doc has a barefoot figure.
- Legs below a skirt hem are a minimum, because the hem sits below the crotch. On Clorinde and Navia the true share is higher than 53 and 54%. [inferred]
- Down the figure from the top of the hair, the crotch sits at about 44 to 46% on two women and 47% on one man, worked out from the leg shares above. [inferred] The knee sits at about 68% on Clorinde. [doc: clorinde, axis 1] On Wriothesley the coat ends at about knee level at 62%, and on Valeriy the knee guards start at 68%. [doc: wriothesley, axis 1] [doc: valeriy, axis 1]
- Shape of the legs: one long smooth shape on Amber and Clorinde; straight and slim on Zhongli and Valeriy, the first under a coat and the second in tall boots. [doc: amber, axis 1] [doc: clorinde, axis 1] [doc: zhongli, axis 1] [doc: valeriy, axis 1]
- Shoulders to waist on the men: over clothing, the waist or belt is 56 to 58% of the shoulder span on all three, worked out from the pixel widths in axis 1 of their docs. [inferred] The clothing sets both widths, so this describes the outline, not the body under it.
- What stands on top of the counted height: Amber's bow about 0.4 heads, Clorinde's hat and plume about three-quarters of a head, Zhongli's tuft about 0.2. [doc: amber, axis 1] [doc: clorinde, axis 1] [doc: zhongli, axis 1] A player who measured the whole cast in-game reports that hats, hair ornaments and heels add more height to women than to men. [community: S5]
- Heights in centimetres, as players measured them:
  - Amber 163 or 157; Xilonen 176 without her ears; Zhongli 186 or 189; Wriothesley 189. The first figure is from S7, the second from S8. [community: S7, S8] Clorinde and Navia are both listed at 179, but with their hats. [community: S7]
  - Divided by the head counts above, a head with its hair comes out at about 22 to 25 cm on all four, women and men alike. That puts the men's extra height below the chin, not in a larger head. [inferred] S8 leaves the hairstyle out of its heights and S7 does not say what it does, so this is a rough check, not a measurement. [community: S8]
- Body classes: players sort the cast into classes by sex and height. Amber is in the medium female class; Xilonen, Clorinde and Navia are in the tall female class; Zhongli and Wriothesley are in the tall male class. [community: S5, S6, S7, S9] No source was opened for Valeriy. The women's build here therefore spans two of those classes. Amber has the lowest count of the four, but Clorinde's margin of error includes it, so no difference between the two classes is shown.
- Over time: a 2025 article, resting on one player's comparison pictures, says characters from Natlan are the tallest in most classes and have smaller-looking heads. [community: S10] A 2026 article says early models had larger heads on narrower bodies and newer ones are better balanced, most of all the adult men, without necessarily being taller. It gives no measurements. [community: S11] In our set the newest woman, Xilonen, and the newest man, Valeriy, do have the highest counts. But Zhongli, from version 1.1, counts higher than Wriothesley, from version 4.1. Seven characters are too few to show a trend. [doc: xilonen, axis 1] [doc: valeriy, axis 1] [doc: zhongli, axis 1] [doc: wriothesley, axis 1]

Exceptions:
- None of the seven breaks its own build. Candidate C18 stated one build of about seven head-heights for everyone; the three men break that, which is why this doc describes two. [doc: zhongli, axis 1] [doc: wriothesley, axis 1] [doc: valeriy, axis 1]
- Builds not checked: the medium male class, and the larger male body reported for Varka. [community: S7, S9] The child build is out of scope for this research.
- Body parts not recorded in any character doc: neck length, arm length, and the size of hands and feet.
- Official art is not a guide to these proportions. A video that refits every in-game model to its official art puts the difference at about three-fifths of a head for adult women and one-fifth for adult men. [community: S12] The page does not say in words which of the two has the larger head.

The viewer:
- All counts come from the phoshco viewer. The other viewer gave 0.3 to 1.2 fewer head-heights on the five characters measured in both, and is not used for proportions. [doc: amber, axis 1] [doc: xilonen, axis 1] [doc: clorinde, axis 1] [doc: zhongli, axis 1] [doc: wriothesley, axis 1] Its camera appears to sit closer. [inferred] The phoshco camera has some perspective too. Details are in [references/viewers.md](../references/viewers.md).

## How it is made

The developer says:
- Character models are built from three-view drawings, to shared standards for tessellation, topology and textures. [official: S1]
- The model has to match the concept art. [official: S2, S3, S4]
- Nothing was found on proportions, on the number of builds, or on characters sharing a body. The four press reports of the GDC 2021 talk that were opened for this topic do not mention them. [official: S1, S2, S3, S4]

Recreations do: nothing on this topic. The two recreations used across this research are about shading and are silent on the body. [breakdown: S14, S15] No breakdown of how the bodies are built was found. That proportions belong to the mesh and are not made by the renderer is our own reading. [inferred]

Disagreements, all between players:
- Heights. Amber is given as 163 and as 157 cm, Zhongli as 186 and as 189. [community: S7, S8] One page makes Wriothesley taller than Zhongli [community: S7]; a player who measured from heel to crown in-game finds Zhongli the tallest of the tall men. [community: S5, S6] The methods differ: pixel measurements together with figures from game files gathered by a leak account [community: S7], standing in ponds [community: S8], and in-game measurement in steps of half a centimetre. [community: S5] In-game shots of both men side by side on flat ground would settle that pair.
- Number of classes. Three sources count five. [community: S5, S8, S9] One adds a larger male class for Varka. [community: S7]
- Whether characters of one class share a body. In one discussion, some players say a base model is reused, and others say each model is new and only the skeleton and animations are shared. [community: S13] The maker of the refitting video says the models do not simply reuse one body, because characters of one class differ in height. [community: S12] Front views at one scale of two characters from the same class, both in close-fitting outfits, would show whether shoulders, waist, crotch and knees line up.

## Sources

- S1. [Famitsu report (in Japanese) of miHoYo's GDC 2021 talk "'Genshin Impact': Crafting an Anime Style Open World", given by Haoyu Cai](https://www.famitsu.com/news/202107/23228135.html). Three-view drawings and shared modelling standards. Silent on proportions and body types.
- S2. [4Gamer report of the same talk](https://www.4gamer.net/games/486/G048621/20210724002/), in Japanese. The 3D model must reproduce the concept art. Silent on proportions.
- S3. [GameLook report of the same talk](http://www.gamelook.com.cn/2021/07/448744/), in Chinese. Model and details must reproduce the concept art. Silent on proportions.
- S4. [Youxi Putao on Sohu, translation of the same talk](https://www.sohu.com/a/480331378_204824), in Chinese. The team keeps the model's look close to the concept art. Silent on proportions.
- S5. [さねりあ on HoYoLAB, heights of all characters and outfits, updated to version 5.7a](https://www.hoyolab.com/article/34301610), in Japanese. Measured by hand in-game from heel to crown, not from game files. Five height groups. The figures are in images and were not read; only the text was used.
- S6. [さねりあ on HoYoLAB, the earlier edition, updated to version 4.8b](https://www.hoyolab.com/article/20956615), in Japanese. Same method. Places Navia, Clorinde, Zhongli and Wriothesley in their groups.
- S7. [Wotpack, "Genshin Impact Character Heights"](https://wotpack.ru/en/rost-personazhej-genshin-impact-vse-geroi-v-polnyj-rost/), 9 October 2026. Heights and body class per character. By its own account it draws on pixel measurements, official information, and figures from game files gathered by a leak account. Facts only, nothing copied.
- S8. [Land of Games, "Character Height in Genshin Impact"](https://landofgames.ru/en/articles/feature/22310-rost-personazhej-v-genshin-impact-samye-vysokie-i-nizkie-geroi.html), 21 May 2024. Heights estimated in-game by standing in ponds, up to the top of the head without hats or hairstyles.
- S9. [Inverse, on body types in Genshin Impact](https://inverse.com/gaming/genshin-impact-needs-more-diverse-body-types), 22 March 2023. An opinion piece. Names five body types with example characters.
- S10. [The Nerd Stash, on the Natlan character models](https://thenerdstash.com/genshin-impact-fans-discover-a-small-yet-welcome-change-in-the-new-natlan-character-models), 8 January 2025. Rests on one Reddit user's comparison pictures.
- S11. [TopupList, character models from version 1.0 to 7.0](https://topuplist.com/zh-cn/blogs/detail/genshin-impact-character-model-evolution-version-1-0-to-7-0), 26 August 2026, in Chinese. General impressions; names no evidence.
- S12. [须弥生草姬 on Bilibili, in-game models refitted to the official art](https://www.bilibili.com/video/BV1Kz4y137DK/), 14 August 2023, in Chinese. The page text was read; the video was not watched.
- S13. [r/Genshin_Impact, "Same base model"](https://redlib.ssps.io/r/Genshin_Impact/comments/1jzudf4/same_base_model), 15 April 2025, read through a mirror. Players' opinions on shared bodies and skeletons.
- S14. [bjayers on ArtStation, "Blender NPR: Recreating the Genshin Impact Shader"](https://bjayers.artstation.com/blog/category/5). Opened for this topic and silent on it.
- S15. [Adrian Mendez, "Genshin Impact Character Shader Breakdown (Unity URP)"](https://adrianmendez.artstation.com/projects/wJZ4Gg). Opened for this topic and silent on it.
- Character docs: [amber.md](../characters/amber.md), [xilonen.md](../characters/xilonen.md), [clorinde.md](../characters/clorinde.md), [navia.md](../characters/navia.md), [zhongli.md](../characters/zhongli.md), [wriothesley.md](../characters/wriothesley.md), [valeriy.md](../characters/valeriy.md).
- Viewer limits: [references/viewers.md](../references/viewers.md).

Tool documentation is listed under each brief.

## Open questions

1. Do the counts hold in-game? One full-body front shot each of a woman and a man, standing idle on flat ground, feet visible, taken from far away, would settle it.
2. How long are a man's legs? Only Zhongli's could be read. A front view of a man in close-fitting trousers and a short top would show it, and would also give shoulders and waist without a coat over them.
3. How many head-heights is Navia? A viewer capture with the hat hidden, if the viewer allows it, would replace the estimate.
4. How many head-heights is Valeriy? A larger full-body view would close the gap between 8.3 and 9.0.
5. Do the medium and tall female classes differ in proportions, or only in size? A second medium-class woman without tall shoes, measured in the same viewer, would help.
6. How long are neck and arms, and how large are hands and feet, on each build? The front and side views of the phoshco sheets can be measured for this once the sheets are at hand again.
7. Have proportions changed with newer versions? Two characters of the same class, one early and one recent, measured in the same viewer, would test it.
