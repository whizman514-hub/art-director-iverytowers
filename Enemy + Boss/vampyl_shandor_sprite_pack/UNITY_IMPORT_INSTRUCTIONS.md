# Unity Import Instructions — hero01 Vampyl Shandor Sprite Pack

## Package contents
- 7 transparent RGBA PNG sprite sheets
- 42 transparent RGBA PNG frame files
- Each frame: 512 × 512 px
- Each sheet: 1536 × 1024 px, arranged 3 columns × 2 rows
- Metadata: `sprite_manifest.json`

## Recommended Unity version
Unity 2022.3 LTS or newer.

## Import the sprite sheets
1. Copy the `Sheets` folder into `Assets/Matchmancer/Art/Characters/hero01/Sheets/`.
2. Select all seven sheet PNG files in the Project window.
3. In the Texture Import Settings set:
   - Texture Type: **Sprite (2D and UI)**
   - Sprite Mode: **Multiple**
   - Pixels Per Unit: **100**
   - Mesh Type: **Full Rect**
   - Extrude Edges: **1**
   - Pivot: set during slicing to **Bottom Center** `(0.5, 0.0)`
   - Generate Physics Shape: **Off**
   - Read/Write: **Off** unless a runtime system requires it
   - Alpha Source: **Input Texture Alpha**
   - Alpha Is Transparency: **On**
   - Wrap Mode: **Clamp**
   - Filter Mode: **Bilinear**
   - Aniso Level: **1**
   - Generate Mip Maps: **Off**
   - Compression: **None** for source/master art; use a platform override only after visual QA
4. Open **Sprite Editor**.
5. Choose **Slice → Grid by Cell Size**.
6. Enter cell size **512 × 512**, offset `0,0`, padding `0,0`.
7. Set every sliced sprite pivot to **Bottom Center**.
8. Apply.

## Import the individual frame PNGs
1. Copy the `Frames` folder into `Assets/Matchmancer/Art/Characters/hero01/Frames/`.
2. Select all frame PNGs.
3. Use the same settings above, except:
   - Sprite Mode: **Single**
   - Pivot: **Bottom Center** `(0.5, 0.0)`

## Create animation clips
Use the frames in filename order (`00` through `05`). Suggested clips:

| Clip | Frames | FPS | Loop |
|---|---:|---:|---|
| `hero01_idle` | 6 | 8 | Yes |
| `hero01_attack` | 6 | 12 | No |
| `hero01_gethit` | 6 | 12 | No |
| `hero01_death` | 6 | 8 | No |
| `hero01_passive` | 6 | 8 | Yes |
| `hero01_active` | 6 | 12 | No |
| `hero01_heal` | 6 | 10 | No |

### Animation window workflow
1. Select the `hero01` GameObject.
2. Open **Window → Animation → Animation**.
3. Create a clip using the exact clip name above.
4. Drag the six matching sprites into the Animation timeline in numerical order.
5. Set Samples to the recommended FPS.
6. In the clip Inspector enable **Loop Time** only for `idle` and `passive`.

## Animator parameters recommendation
- Trigger: `Attack`
- Trigger: `GetHit`
- Trigger: `Death`
- Trigger: `Passive`
- Trigger: `Active`
- Trigger: `Heal`
- Bool: `IsDead`

Use `hero01_idle` as the default state. Disable transition exit time for immediate reaction clips such as Get Hit and Death. Keep Death from transitioning back to Idle.

## Alpha and quality QA
- Verify there is no white checkerboard baked into the texture.
- Inspect dark coat edges against both light and dark backgrounds.
- Confirm all sheets slice into exactly six 512 × 512 sprites.
- Keep source PNGs lossless and under version control.
