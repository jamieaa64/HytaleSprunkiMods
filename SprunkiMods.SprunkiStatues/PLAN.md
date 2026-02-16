# Sprunki Statues — Hytale Modpack Plan

Bring Sprunki characters from SprunkiBlaster into Hytale as interactive statue blocks. When a player "uses" a statue, it plays that character's song on loop. Start with **Fun Bot**, then expand to all 20 characters.

**Mod ID:** `SprunkiMods:SprunkiStatues`
**Type:** Pure data/asset pack (no Java plugin needed)

---

## Technical Constraints

| Constraint | Detail |
|---|---|
| Audio format | Hytale only supports **OGG Vorbis** — WAV files must be converted |
| Sprite format | Sprunki sprites are **SVG** — must be rasterized to PNG for textures |
| Interactive blocks | Use `IsUsable: true` flag + `AmbientSoundEventId` for looping sound |
| 3D models | Create `.blockymodel` files approximating 2D character shapes with box nodes |
| Hot-reload | Broken — must restart server after every change |

---

## Source Assets

All Sprunki assets live in:
```
UnzippedAssets/SprunkiBlaster/Sprunki-blaster/sprunki-blaster/SprunkiAssets/sprunkis/
```

Each character folder contains:
```
[character-name]/
├── sprites/
│   ├── phase1/          # Normal sprites (SVGs: idle.svg, anim.svg, anim2.svg...)
│   └── phase2/          # Horror sprites
├── sounds/
│   ├── phase1/          # Normal sounds (WAV)
│   └── phase2/          # Horror sounds (WAV)
└── icons/               # Small SVG icons
```

### All 20 Characters

| # | Folder | Sound Type | Phase 1 Files | Phase 2 Files |
|---|--------|-----------|---------------|---------------|
| 0 | oren | beat | beat.wav, beat2.wav | beat3.wav, beat4.wav |
| 1 | clover | bass | bass.wav, bass2.wav | bass3.wav, bass4.wav |
| 2 | gray | vocal | vocal.wav, vocal2.wav | vocal3.wav, vocal4.wav |
| 3 | **fun-bot** | amen | amen.wav, amen2.wav | amen3.wav, amen4.wav |
| 4 | sky | synth | synth.wav, synth2.wav | synth3.wav, synth4.wav |
| 5 | mr-sun | lead | lead.wav, lead2.wav | lead3.wav, lead4.wav |
| 6 | wenda | pad | pad.wav, pad2.wav | pad3.wav, pad4.wav |
| 7 | mr-tree | perc | perc.wav, perc2.wav | perc3.wav, perc4.wav |
| 8 | brud | fx | fx.wav, fx2.wav | fx3.wav, fx4.wav |
| 9 | simon | choir | choir.wav, choir2.wav | choir3.wav, choir4.wav |
| 10 | kevin | stab | stab.wav, stab2.wav | stab3.wav, stab4.wav |
| 11 | pintop | arp | arp.wav, arp2.wav | arp3.wav, arp4.wav |
| 12 | mr-fun-computer | glitch | glitch.wav, glitch2.wav | glitch3.wav, glitch4.wav |
| 13 | vineria | string | string.wav, string2.wav | string3.wav, string4.wav |
| 14 | raddy | horn | horn.wav, horn2.wav | horn3.wav, horn4.wav |
| 15 | durple | sub | sub.wav, sub2.wav | sub3.wav, sub4.wav |
| 16 | garnold | pluck | pluck.wav, pluck2.wav | pluck3.wav, pluck4.wav |
| 17 | tunner | key | key.wav, key2.wav | key3.wav, key4.wav |
| 18 | jevin | vox | vox.wav, vox2.wav | vox3.wav, vox4.wav |
| 19 | owakcji | noise | noise.wav, noise2.wav | noise3.wav, noise4.wav |

Fun Bot (index 3) is the default/starter character — begin with this one.

---

## Mod File Structure

```
UserData/Saves/ModWorld/mods/SprunkiMods.SprunkiStatues/
├── manifest.json
├── PLAN.md                                              (this file)
├── Server/
│   ├── Block/Blocks/Sprunkis/
│   │   ├── SprunkiMods_SprunkiStatues_FunBot.json          (block definition)
│   │   └── ... (one per character)
│   ├── Audio/SoundEvents/Sprunkis/
│   │   ├── SprunkiMods_SprunkiStatues_FunBot_Loop.json     (looping sound event)
│   │   └── ... (one per character)
│   └── Languages/en-US/
│       └── blocks.lang                                   (display names)
└── Common/
    ├── Blocks/Models/Sprunkis/
    │   ├── FunBot.blockymodel                            (3D statue model)
    │   └── ...
    ├── Blocks/Textures/Sprunkis/
    │   ├── FunBot_Texture.png                            (rasterized from SVG)
    │   └── ...
    └── Audio/SoundEvents/Sprunkis/
        ├── FunBot/
        │   ├── amen.ogg                                  (converted from WAV)
        │   └── amen2.ogg
        └── ... (one folder per character)
```

---

## Implementation Steps

### Step 1: Create Mod Skeleton

**manifest.json:**
```json
{
  "Group": "SprunkiMods",
  "Name": "SprunkiStatues",
  "Version": "1.0.0",
  "Description": "Interactive Sprunki character statues that play music",
  "Authors": [{"Name": "Jamie", "Email": "jamie@freelygive.org.uk", "Url": ""}],
  "Website": "",
  "Dependencies": {},
  "OptionalDependencies": {},
  "LoadBefore": {},
  "DisabledByDefault": false,
  "IncludesAssetPack": true,
  "SubPlugins": []
}
```

Create all subdirectories in the structure above.

### Step 2: Convert Fun Bot Audio (WAV → OGG)

Requires `ffmpeg` installed on the system.

```bash
ffmpeg -i amen.wav -c:a libvorbis -q:a 5 amen.ogg
ffmpeg -i amen2.wav -c:a libvorbis -q:a 5 amen2.ogg
```

Source: `...sprunkis/fun-bot/sounds/phase1/`
Destination: `Common/Audio/SoundEvents/Sprunkis/FunBot/`

### Step 3: Create SoundEvent Definition

**`Server/Audio/SoundEvents/Sprunkis/SprunkiMods_SprunkiStatues_FunBot_Loop.json`:**
```json
{
  "Layers": [
    {
      "Files": [
        "Audio/SoundEvents/Sprunkis/FunBot/amen.ogg",
        "Audio/SoundEvents/Sprunkis/FunBot/amen2.ogg"
      ],
      "Volume": 0.8,
      "RandomSettings": {
        "Type": "RandomNoRepeat"
      }
    }
  ],
  "MaxDistance": 20.0,
  "AudioCategory": "Music"
}
```

Note: Exact field names need to be validated against vanilla SoundEvent examples in `UnzippedAssets/Assets/Server/Audio/SoundEvents/`. Looping behavior may require an `IsLooping` field or may be handled by the `AmbientSoundEventId` block property automatically.

### Step 4: Rasterize Fun Bot SVG → PNG Texture

The Fun Bot idle SVG has a viewBox of `150x276`. Rasterize to a power-of-2 texture size (e.g. `128x256` or `64x128`).

Options for SVG → PNG conversion:
- **PowerShell + System.Drawing** (no extra installs, but limited SVG support)
- **Inkscape CLI**: `inkscape idle.svg --export-type=png --export-width=128 --export-height=256 -o FunBot_Texture.png`
- **Browser-based**: Open SVG, screenshot, crop

The texture needs to be laid out so blockymodel UV faces can map character features (head, body, screen, antenna) to the correct regions.

### Step 5: Create Fun Bot BlockyModel

Design a simplified 3D statue from box nodes. Fun Bot's key visual features:
- **Rectangular robot body** (gray/silver `#babebf`)
- **Black screen/face** with cyan oval eyes (`#4df6ff`)
- **Gold/yellow visor frame** (`#ffc633`)
- **Two gold antenna spheres** on stalks
- **Mouth** (cyan arc below eyes)
- **Tapered lower body** (narrower at base)

Proposed node hierarchy:
```
Root
├── Base (flat pedestal, stone-colored)
├── Body (main rectangle, gray)
│   ├── Screen (black rectangle with face texture)
│   ├── Visor (gold frame around screen)
│   ├── LowerBody (tapered section, gray)
│   └── Mouth (small bar, cyan)
├── LeftAntenna
│   ├── Stalk (thin yellow bar)
│   └── Ball (small gold sphere/cube)
└── RightAntenna
    ├── Stalk (thin yellow bar)
    └── Ball (small gold sphere/cube)
```

**Critical blockymodel format requirements** (learned from Iron Chest):
- Top-level `"lod": "auto"` field required
- Each node needs: `id`, `name`, `position`, `orientation` (quaternion `[x,y,z,w]`), `shape`
- Shape needs: `offset`, `stretch`, `textureLayout` (per face: `angle`, `type`, `settings`, `unwrapMode`, `visible`, `doubleSided`, `shadingMode`)
- Use Iron Chest blockymodel (`UnzippedAssets/Assets/Common/Items/Armors/Iron/Chest.blockymodel`) as structural reference

Model should be roughly 1-2 blocks tall (~16-32 units).

### Step 6: Create Block Definition

**`Server/Block/Blocks/Sprunkis/SprunkiMods_SprunkiStatues_FunBot.json`:**
```json
{
  "BlockType": {
    "DrawType": "Model",
    "CustomModel": "Blocks/Models/Sprunkis/FunBot.blockymodel",
    "CustomModelTexture": "Blocks/Textures/Sprunkis/FunBot_Texture.png",
    "Flags": {
      "IsUsable": true
    },
    "AmbientSoundEventId": "SprunkiMods_SprunkiStatues_FunBot_Loop"
  },
  "TranslationProperties": {
    "Name": "blocks.SprunkiMods_SprunkiStatues_FunBot.name"
  }
}
```

**Open question:** `AmbientSoundEventId` may play automatically when the block is placed (ambient loop). If we want toggle-on-use behavior instead, we may need **State definitions** where Use interaction switches between a silent state and a playing state. Check vanilla interactive blocks (chests, jukeboxes) for examples of state-based sound toggling.

### Step 7: Create Language File

**`Server/Languages/en-US/blocks.lang`:**
```
SprunkiMods_SprunkiStatues_FunBot.name = Fun Bot Statue
```

### Step 8: Enable Mod in Save Config

Add to `UserData/Saves/ModWorld/config.json`:
```json
"SprunkiMods:SprunkiStatues": true
```

---

## Sound Sync Considerations

The original SprunkiBlaster game syncs all character sounds to a global ticker so they play in rhythm together. For Hytale:

| Approach | Feasibility | Notes |
|----------|-------------|-------|
| **Same-length loops** | Easy | If all WAV files are the same BPM/duration, they'll roughly sync when started together |
| **Java plugin global clock** | Hard | Plugin manages a global beat counter, triggers sounds at beat boundaries. Requires Java plugin code. |
| **Accept slight desync** | Easiest | Sprunki loops naturally blend even with slight timing offset |

**Recommendation for Phase 1:** Accept natural sync behavior. The musical loops are designed to layer well regardless of exact timing (this is how the web game works when adding characters one at a time).

---

## Phased Rollout

### Phase 1: Fun Bot Only (Current)
- Prove the full pipeline works: SVG→texture, WAV→OGG, blockymodel, block definition, sound event
- Get a single statue placing, rendering, and playing sound in-game

### Phase 2: All 20 Characters
- Apply the same pipeline to remaining 19 characters
- Automate/script the repetitive parts (audio conversion, block definitions, lang entries)
- Each character needs a unique blockymodel shaped to their silhouette

### Phase 3: Enhancements
- Phase 2 (horror) variants as alternate statues
- Idle animations via `.blockyanim` (bobbing, pulsing, eye glow)
- Improved textures with proper UV mapping
- Sound sync improvements if technically feasible

---

## Dependencies & Tools Needed

- **ffmpeg** — WAV to OGG conversion
- **SVG rasterizer** — Inkscape, PowerShell System.Drawing, or browser
- **Reference files** — Vanilla assets in `UnzippedAssets/Assets/` for format validation

## Testing

1. Install `ffmpeg` and verify WAV→OGG conversion works
2. Restart Hytale server with ModWorld save
3. Check server logs for `SprunkiMods.SprunkiStatues` mod loading (no errors)
4. Spawn statue: `/give SprunkiMods_SprunkiStatues_FunBot`
5. Place the statue block in the world
6. Use (interact with) the statue — verify sound plays and loops
7. Verify the 3D model renders with correct colors/texture
8. Walk away — verify sound attenuates with distance (`MaxDistance: 20`)
