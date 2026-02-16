# Sprunki Statue Creation Guide

How to add a new Sprunki character statue to the mod. Follow these steps for each character.

## Prerequisites

- `ffmpeg` installed (for WAV → OGG conversion)
- PowerShell (for texture generation)
- Source assets in `UnzippedAssets/SprunkiBlaster/.../SprunkiAssets/sprunkis/[character]/`

## Per-Character Checklist

For each character, you need to create **6 files**. Replace `[Name]` with the PascalCase character name (e.g., `FunBot`, `Oren`, `Clover`) and `[folder]` with the source folder name (e.g., `fun-bot`, `oren`, `clover`).

### 1. Convert Audio (WAV → OGG)

Source: `UnzippedAssets/.../sprunkis/[folder]/sounds/phase1/`
Destination: `Common/Sounds/Sprunkis/[Name]/`

```bash
ffmpeg -y -i "[source]/[sound].wav" -c:a libvorbis -q:a 5 "[dest]/[sound].ogg"
```

Each character has different sound file names (beat, bass, vocal, amen, synth, etc.) — check the source folder. Convert all phase1 WAV files.

**Key:** Audio files MUST be in `Common/Sounds/` (not `Common/Audio/`). The sound event references paths relative to `Common/`.

### 2. Create Sound Event

File: `Server/Audio/SoundEvents/Sprunkis/SFX_Sprunki_[Name]_Loop.json`

```json
{
  "Layers": [
    {
      "Files": [
        "Sounds/Sprunkis/[Name]/[sound].ogg",
        "Sounds/Sprunkis/[Name]/[sound2].ogg"
      ],
      "Looping": true,
      "Volume": 0,
      "RandomSettings": {
        "MinPitch": 0,
        "MaxPitch": 0
      }
    }
  ],
  "Volume": 0,
  "Parent": "SFX_Attn_VeryQuiet"
}
```

- `Looping: true` goes at the **layer** level (not root)
- `Parent: "SFX_Attn_VeryQuiet"` controls distance attenuation
- File paths are relative to `Common/`

### 3. Create Texture (64x64 PNG)

File: `Common/Blocks/Textures/Sprunkis/[Name]_Texture.png`

Use PowerShell to generate a 64x64 color-region texture. The texture is a grid of 16x16 solid color patches that the model's UV faces reference:

| Position | Color | Used For |
|---|---|---|
| (0,0) | Character body color | Body/head faces |
| (16,0) | Darker shade of body | Body shading |
| (32,0) | Black #1a1a1a | Screen/face |
| (48,0) | Accent color (gold for Fun Bot) | Visor, trim, antenna |
| (0,16) | Eye color (cyan for Fun Bot) | Eyes, mouth (fullbright) |
| (16,16) | Secondary accent | Antenna stalks |
| (32,16) | Stone gray #707070 | Pedestal base |
| (48,16) | Dark accent | Belt details |

Each character has unique colors — check their SVG idle sprite for the palette.

### 4. Create Icon (64x64 PNG)

File: `Common/Icons/ItemsGenerated/SprunkiMods_SprunkiStatues_[Name].png`

Use PowerShell System.Drawing to paint a simplified front view of the character on a transparent background. Include: body shape, face details, distinctive features.

### 5. Create BlockyModel

File: `Common/Blocks/Models/Sprunkis/[Name].blockymodel`

Copy `FunBot.blockymodel` as a starting template and adjust:
- **Colors**: Change UV offsets to point to the correct texture regions for this character
- **Proportions**: Adjust box sizes if the character has a different body shape
- **Features**: Add/remove nodes for character-specific details

**Critical format rules:**
- Must have `"lod": "auto"` at root
- All nodes need: `id`, `name`, `position`, `orientation` (quaternion), `shape`, `children`
- Shape needs: `offset`, `stretch`, `textureLayout` (6 faces), `type`, `settings`, `unwrapMode`, `visible`, `doubleSided`, `shadingMode`
- Use `"shadingMode": "standard"` for normal faces, `"fullbright"` for glowing parts (eyes, mouth)
- Positions are relative to parent node

**Model structure (Fun Bot as reference):**
```
Root (bone, type: none)
├── Base (14x2x14, stone pedestal)
├── BodyBottom (6x4x5, narrow base)
├── BodyMid (8x4x6, with DarkBelt child)
├── BodyTop (10x4x8, with GoldBand child)
├── GoldNeck (12x2x10, transition ring)
└── Head (14x12x10, main head)
    ├── VisorFrame (13x9x1, accent color)
    │   └── Screen (11x7x1, black)
    │       ├── LeftEye (2x4x1, fullbright)
    │       ├── RightEye (2x4x1, fullbright)
    │       └── Mouth (5x1x1, fullbright)
    ├── LeftAntennaStalk + Ball
    └── RightAntennaStalk + Ball
```

### 6. Create Item Definition

File: `Server/Item/Items/Sprunkis/SprunkiMods_SprunkiStatues_[Name].json`

```json
{
  "TranslationProperties": {
    "Name": "items.SprunkiMods_SprunkiStatues_[Name].name"
  },
  "PlayerAnimationsId": "Block",
  "Categories": ["Blocks.Structural"],
  "Icon": "Icons/ItemsGenerated/SprunkiMods_SprunkiStatues_[Name].png",
  "IconProperties": {
    "Scale": 0.28,
    "Rotation": [22.5, 45.0, 22.5],
    "Translation": [0.0, -42.0]
  },
  "BlockType": {
    "Material": "Solid",
    "DrawType": "Model",
    "Opacity": "Transparent",
    "CustomModel": "Blocks/Models/Sprunkis/[Name].blockymodel",
    "CustomModelTexture": [
      {
        "Texture": "Blocks/Textures/Sprunkis/[Name]_Texture.png",
        "Weight": 1
      }
    ],
    "HitboxType": "Statue_Full",
    "Flags": {},
    "BlockSoundSetId": "Stone",
    "BlockParticleSetId": "Stone",
    "VariantRotation": "NESW",
    "Gathering": { "Breaking": { "GatherType": "Rocks" } },
    "Support": { "Down": [{ "FaceType": "Full" }] },
    "InteractionHint": "server.interactionHints.turnoff",
    "Interactions": {
      "Use": {
        "Interactions": [{
          "Type": "ChangeState",
          "Changes": { "default": "Off", "Off": "On", "On": "Off" }
        }]
      }
    },
    "State": {
      "Definitions": {
        "On": {
          "AmbientSoundEventId": "SFX_Sprunki_[Name]_Loop",
          "Light": { "Color": "#eee" }
        },
        "Off": {
          "InteractionHint": "server.interactionHints.turnon",
          "AmbientSoundEventId": null,
          "Light": null
        }
      }
    }
  },
  "Recipe": {
    "Input": [{ "ItemId": "Ore_Copper", "Quantity": 1 }],
    "BenchRequirement": [{
      "Id": "Furniture_Bench",
      "Type": "Crafting",
      "Categories": ["Furniture_Misc"]
    }]
  },
  "Tags": { "Type": ["Furniture"] },
  "Scale": 0.6,
  "ItemSoundSetId": "ISS_Blocks_Stone",
  "MaxStack": 1
}
```

### 7. Add Language Entry

Append to `Server/Languages/en-US/items.lang`:
```
SprunkiMods_SprunkiStatues_[Name].name = [Display Name] Statue
```

## Gotchas & Lessons Learned

| Issue | Solution |
|---|---|
| Audio must be OGG Vorbis | Convert with `ffmpeg -c:a libvorbis -q:a 5` |
| Audio files go in `Common/Sounds/` | NOT `Common/Audio/` — sound events reference `"Sounds/..."` paths |
| `?` icon in inventory | Must provide `Icon` field + actual PNG in `Common/Icons/ItemsGenerated/` |
| Purple/black texture | Check model `shadingMode` is `"standard"` (not `"flat"`), verify texture path matches |
| Can't place block | Use valid `HitboxType` like `"Statue_Full"` (not `"Full"`) |
| TranslationProperties prefix | Use `"items.X.name"` (not `"server.items.X.name"`) for mods |
| Sound plays on place | Use `ChangeState` toggle pattern instead of root `AmbientSoundEventId` |
| Colored light washes model | Use `"Light": {"Color": "#eee"}` (warm white) + `fullbright` shading on glowing nodes |
| Hot reload broken | Must restart server after every file change |
| BlockyModel format strict | Always copy from a working model, never write from scratch |

## All 20 Characters

| # | Folder | PascalCase | Sound Files | Body Color |
|---|--------|-----------|-------------|------------|
| 0 | oren | Oren | beat, beat2 | TBD |
| 1 | clover | Clover | bass, bass2 | TBD |
| 2 | gray | Gray | vocal, vocal2 | TBD |
| 3 | fun-bot | FunBot | amen, amen2 | #babebf (done) |
| 4 | sky | Sky | synth, synth2 | TBD |
| 5 | mr-sun | MrSun | lead, lead2 | TBD |
| 6 | wenda | Wenda | pad, pad2 | TBD |
| 7 | mr-tree | MrTree | perc, perc2 | TBD |
| 8 | brud | Brud | fx, fx2 | TBD |
| 9 | simon | Simon | choir, choir2 | TBD |
| 10 | kevin | Kevin | stab, stab2 | TBD |
| 11 | pintop | Pintop | arp, arp2 | TBD |
| 12 | mr-fun-computer | MrFunComputer | glitch, glitch2 | TBD |
| 13 | vineria | Vineria | string, string2 | TBD |
| 14 | raddy | Raddy | horn, horn2 | TBD |
| 15 | durple | Durple | sub, sub2 | TBD |
| 16 | garnold | Garnold | pluck, pluck2 | TBD |
| 17 | tunner | Tunner | key, key2 | TBD |
| 18 | jevin | Jevin | vox, vox2 | TBD |
| 19 | owakcji | Owakcji | noise, noise2 | TBD |
