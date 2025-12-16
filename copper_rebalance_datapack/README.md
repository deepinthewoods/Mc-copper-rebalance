# Copper Rebalance Datapack

A Minecraft 1.21.9+ datapack that rebalances copper tools and armor to match iron tier with reduced durability.

## Features

This datapack modifies copper tools and armor to have:
- **Durability**: 75% of iron tier (188 for tools, varies for armor)
- **Enchantability**: 1 (reduced from vanilla)

### Durability Values

**Tools** (all at 188, vs iron's 250):
- Copper Sword
- Copper Pickaxe
- Copper Axe
- Copper Shovel
- Copper Hoe

**Armor** (75% of iron):
- Copper Helmet: 124 (vs iron's 165)
- Copper Chestplate: 180 (vs iron's 240)
- Copper Leggings: 169 (vs iron's 225)
- Copper Boots: 146 (vs iron's 195)

## Installation

1. Download or clone this repository
2. Copy the `copper_rebalance_datapack` folder to your world's `datapacks` folder
3. Run `/reload` in-game or restart the server

## Important Limitations

**This datapack only affects newly crafted items.** Due to vanilla Minecraft limitations, datapacks cannot directly override the base properties of existing items. This means:

✅ **Works for**: Items crafted using the modified recipes
❌ **Does NOT affect**:
- Items obtained from villager trades
- Items found in loot chests
- Items already in player inventories
- Items crafted before installing the datapack

For complete coverage that affects ALL copper items regardless of source, you would need a Fabric/Forge mod with mixins instead of a datapack.

## Compatibility

- **Minecraft Version**: 1.21.9+ (Java Edition)
- **Pack Format**: 61
- Should be compatible with most other datapacks unless they also modify copper item recipes

## Technical Details

This datapack works by overriding the vanilla crafting recipes for copper equipment using the `minecraft` namespace. The modified recipes produce items with custom components:
- `minecraft:max_damage`: Sets the maximum durability
- `minecraft:enchantable`: Sets the enchantability value

## Removal

To remove this datapack:
1. Delete the `copper_rebalance_datapack` folder from your world's `datapacks` folder
2. Run `/reload` or restart the server
3. Note: Items crafted while the datapack was active will retain their modified properties

## License

This datapack is released under CC0 (public domain). Feel free to use, modify, and distribute.
