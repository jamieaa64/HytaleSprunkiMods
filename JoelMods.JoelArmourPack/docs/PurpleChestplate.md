# Joel's Purple Chestplate

OP chestplate armor item for the JoelArmourPack mod. Spawn-only (no crafting recipe).

## File Structure

```
JoelMods.JoelArmourPack/
  manifest.json                          (IncludesAssetPack = true)
  Server/
    Item/Items/Armor/Joel/
      JoelMods_JoelArmourPack_Armor_Purple_Chestplate.json
    Languages/en-US/
      items.lang
  Common/
    Icons/ItemsGenerated/
      JoelMods_JoelArmourPack_Armor_Purple_Chestplate.png  (64x64)
    Items/Armors/JoelMods_JoelArmourPack/
      Chest.blockymodel
      Chest_Texture.png                                     (128x64)
```

## Stats

| Stat                  | Value        | Copper Chest (for comparison) |
|-----------------------|--------------|-------------------------------|
| Quality               | Legendary    | —                             |
| BaseDamageResistance  | 0.95 (95%)   | ~0.05                         |
| Physical Resistance   | +50          | +0                            |
| Projectile Resistance | +50          | +0                            |
| Health Bonus          | +300         | ~+6-9 per piece               |
| MaxDurability         | 6000         | 80                            |
| DurabilityLossOnHit   | 1            | 1                             |

## Spawning In-Game

```
/give JoelMods_JoelArmourPack_Armor_Purple_Chestplate
```

Server must be restarted after adding/changing mod files (hot-reload is broken).

## Notes

- Icon and model are simple purple placeholders — replace with proper art later
- No crafting recipe; only obtainable via `/give`
- Translation keys are in `Server/Languages/en-US/items.lang`
- CosmeticsToHide: Overtop, Undertop (hides chest cosmetics when equipped)
