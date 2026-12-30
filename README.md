# Swingshot

High skill 3rd person game.

One repo. Research in, product out. Research describes what other games do; production is what we make.

Two games are being researched:

- **Genshin Impact**, for how its characters look: shapes, clothing, colour, lines and shading.
- **GunZ: The Duel**, for how its movement, sword fighting, blocking and shooting worked.

The docs hold findings in our own words, with a source or a viewer reading behind them. There are no pictures, models or files from either game here.

## Where things stand

As of 28 December 2026. Every written doc is a draft until Mustafa has read it.

| Part | State | Full list |
|---|---|---|
| Genshin look | 15 topics, 7 characters and one rendering report written. Enemies and regions not started | [Art index](docs/research/art/INDEX.md) |
| GunZ mechanics | Version history and 6 systems written. Techniques and play styles not started | [Mechanics index](docs/research/mechanics/INDEX.md) |
| Production briefs | None yet | [docs/briefs](docs/briefs) |
| Decisions | None yet | [Decisions](docs/decisions.md) |
| Blender files and web demo | None yet | [blender](blender), [web](web) |

### Genshin Impact: how characters look

| Topic | Docs |
|---|---|
| Body and head | [Body build](docs/research/art/aesthetics/body-build.md), [Face construction](docs/research/art/aesthetics/face-construction.md), [Eyes](docs/research/art/aesthetics/eyes.md), [Hair construction](docs/research/art/aesthetics/hair-construction.md) |
| Clothing | [Coats, sleeves and gloves](docs/research/art/aesthetics/coats-sleeves-and-gloves.md), [Trousers, shorts and skirts](docs/research/art/aesthetics/trousers-shorts-and-skirts.md), [Boots and shoes](docs/research/art/aesthetics/boots-and-shoes.md), [Ornament and garment edges](docs/research/art/aesthetics/ornament-and-garment-edges.md) |
| Colour and painted detail | [Palette and metal colour](docs/research/art/aesthetics/palette-and-metal-colour.md), [Painted lines and fold shapes](docs/research/art/aesthetics/painted-lines-and-fold-shapes.md) |
| Light and lines added by the game | [Outlines](docs/research/art/aesthetics/outlines.md), [Face shading](docs/research/art/aesthetics/face-shading.md), [Shadow colour and self-shadowing](docs/research/art/aesthetics/shadow-colour-and-self-shadowing.md), [Rim light](docs/research/art/aesthetics/rim-light.md), [Hair highlights](docs/research/art/aesthetics/hair-highlights.md) |
| Characters, one by one | [Amber](docs/research/art/characters/amber.md), [Xilonen](docs/research/art/characters/xilonen.md), [Clorinde](docs/research/art/characters/clorinde.md), [Navia](docs/research/art/characters/navia.md), [Zhongli](docs/research/art/characters/zhongli.md), [Wriothesley](docs/research/art/characters/wriothesley.md), [Valeriy](docs/research/art/characters/valeriy.md) |
| Report | [How Genshin Impact renders its characters](docs/research/art/references/reports/2026-12-26-character-rendering.md) |

Each topic and character doc opens with two short production briefs, one for Blender and one for Three.js / WebGPU. They are the quickest way in.

### GunZ: The Duel: how it played

| Topic | Docs |
|---|---|
| Which version we describe, and why | [Versions](docs/research/mechanics/versions.md) |
| Systems | [Movement](docs/research/mechanics/systems/movement.md), [Animation cancel](docs/research/mechanics/systems/animation-cancel.md), [Melee](docs/research/mechanics/systems/melee.md), [Blocking](docs/research/mechanics/systems/blocking.md), [Ranged](docs/research/mechanics/systems/ranged.md), [Hit registration](docs/research/mechanics/systems/hit-registration.md) |
| Terms and evidence tags | [Conventions](docs/research/mechanics/_conventions.md) |
| Report | [First survey of sources](docs/research/mechanics/references/reports/2026-11-13-landscape.md) |

### How sure a doc is

- **Status** says whether it has been read: `draft`, then `reviewed`. Only Mustafa sets `reviewed`.
- **Confidence** says how strong the evidence is. The two index files explain the scale each research uses.
- Tags in square brackets, such as `[official]` or `[viewer: ...]`, show where a statement comes from. What is not known is written down as unknown, under "Open questions" where a doc has that section.

## Layout

```
docs/
  research/
    art/                      written only by the Genshin art-style research
      INDEX.md                every doc, status, confidence
      _axes.md                agreed dissection axes; change only by agreement
      aesthetics/             game-wide look findings, one file per topic, via art-style-aesthetics-synthesis
        _candidates.md        findings that may hold game-wide, with their status per character
      characters/             one file per character, via art-style-character-dissection
      weapons/                only when a weapon deserves its own doc; otherwise inside the character file
      enemies/                one file per enemy type
      regions/                one file per region
      references/sources.md   every link used, with what it was used for
      references/shots.md     in-game screenshots, viewer sheets and study captures, grouped by subject; links where there is one
      references/viewers.md   model viewers used for viewer sheets, and how each differs from the game
      references/reports/     raw Research reports, saved unedited; never rewritten
    mechanics/                written only by the GunZ mechanics research
      INDEX.md                every doc, status, confidence, reference version
      _conventions.md         agreed vocabulary: version labels, evidence tags, importance scale, action names, doc formats; change only by agreement
      versions.md             version landscape: which builds exist, what differs, which one is the reference
      systems/                game-wide rules, one file per system; explained once, linked from techniques
        movement.md           dash, wall-run, wall-jump, air control, tumble
        animation-cancel.md   which actions interrupt which animations, and when
        melee.md              sword and dagger attacks, hitboxes, launch
        blocking.md           blocking melee and bullets
        ranged.md             weapon classes, shotgun spread, reload, weapon swap
        hit-registration.md   how hits are decided between players; netcode and lag behaviour
      techniques/             one file per technique, via mechanic-deconstruction
        butterfly.md
        slash-shot.md
        reload-shot.md
        ...
      styles/                 one file per play style: techniques it chains, weapons, why players chose it
        _survey.md            every style name found, naming conflicts resolved, what was searched for and not found
        k-style.md
        ...
      references/sources.md   every link used, with what it was used for and which version it describes
      references/footage.md   links to videos with timestamps, grouped by technique
      references/reports/     raw Research reports, saved unedited; never rewritten
  briefs/                     production contracts, maintained by hand
    art/blender/
    art/web/
    mechanics/
  decisions.md                every deliberate departure from the reference: date, what, why
blender/                      source files, textures, exports
web/                          Three.js / WebGPU demo
.claude/skills/               the skills the research runs on: art-style-character-dissection, art-style-aesthetics-synthesis, mechanic-deconstruction
CLAUDE.md                     loaded by every Claude Code session; points to this README
```

Under `docs/research/`, a doc file exists only once it has been written. The names in the layout show what is expected, not what is there; `INDEX.md` in each folder lists what is there.

## Rules for research bots

1. Write only inside your own folder under `docs/research/`.
2. Update `INDEX.md` every time a doc is added or changed.
3. Game-wide findings go in `aesthetics/` or `systems/`, not repeated per character or technique.
4. Link screenshots and footage; never commit images or video.
5. Describe the reference game. Never propose what our game should do.

## Rules for the production bot

1. Read the brief first; briefs are the contract.
2. Open research only when a brief is unclear or silent.
3. If brief and research disagree, the brief wins; log it in `docs/decisions.md`.
4. Never edit `docs/research/`.

## Updating a brief

When a research doc changes, its Production Brief section is read again, and the matching file in `docs/briefs/` is updated by hand, with the research commit noted.

## What does not belong here

- Screenshots, video or other captured media. Link them from the `references/` files.
- Anything copied from either game: assets, characters, code or data files. We reproduce styles and systems. Rules and values read from a game's files or source code may be written down as facts, in our own words.
