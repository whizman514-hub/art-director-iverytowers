# MatchMancer — Asset Organization

A clean, reorganized **copy** of the art-director assets, arranged to match **Section 6** of
*Asset Production Requirement (Art / Audio / UI)*, with files renamed toward the PDF conventions and
the true game sprites given transparent backgrounds. **Your original folders were left untouched.**

---

## Structure
```
MatchMancer Assets (Organized)/
├── Art/
│   ├── Tiles/         tile icons (transparent) + Tiles_Transparent_v2/
│   ├── Characters/    Hero Characters, Enemy + Boss, ss_characters, All Character Faces,
│   │                  Characters in Prelaunch, shop npc
│   ├── Backgrounds/   stage + board art (opaque)
│   ├── Foregrounds/   (empty — reserved)
│   ├── UI/            selection-screen mockups
│   └── Fonts/         font sheets
├── Audio/  BGM / Ambient / UI / Gameplay / Voice   (all empty — reserved, no audio exists yet)
└── _Other/            posters, skins, prompt docs, stray renders
```

## Renamed to PDF conventions
- Backgrounds: Stormbreak layers → `stage_01_bg_far/_mid/_near`; misted forest → `stage_02_bg_far` (+ `_tiles_ref`); boards → `board_dark_fantasy`, `board_mystical_grid`.
- Blue's combat art → `blue_idle_sheet`, `blue_attack_sheet`, `blue_gethit_sheet`, `blue_death_sheet`, `blue_passive_sheet`, `blue_active_sheet`, `blue_heal_sheet`.
- Already compliant: `font_ui_general`, `font_gameplay`, the enemy sprite packs.

## Transparent backgrounds (sprites cut out — verified)
Background removed and visually checked on the true game sprites (27 files):
- **Art/Tiles** — 5 tile icons (4 hex tiles were already transparent).
- **Art/Characters/shop npc** — 4 shopkeeper NPCs.
- **Art/Characters/Characters in Prelaunch** — Blue's 7 action sheets.
- **Art/Characters/Enemy + Boss/storm_stalker_sprite_pack** — 7 frames.

Already transparent (left as-is): Iron Ghoul pack, Vampyl Shandor pack, the main Character Faces, the "Matchmancer Characters" roster.

## Left as full opaque renders (on purpose)
Backgrounds, fonts, UI mockups, posters, and all **editorial / cinematic character art**
(`Hero Characters/<name>/`, alternate portraits, reference sheets).

> **ss_characters:** auto-cutout was attempted but reverted. These cinematic renders have busy,
> low-contrast backgrounds, and generic matting was unreliable — some came out clean (e.g. Ahlina),
> but others lost the subject (a dark render kept only the face) or went translucent. They're left as
> the original full renders. Tell me which specific characters you want isolated and I'll cut those
> carefully (Photoshop-grade), one by one.

## Heads-up
- `Tiles_Transparent_v2` in your source was **empty of files** when this was built (only empty
  subfolders) — likely caught by the same environment glitch that briefly wiped this copy. Check that
  set on your machine; if the tiles are back, I'll fold them in.
