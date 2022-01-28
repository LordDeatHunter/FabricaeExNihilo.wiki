# Intro
FEN provides multiple recipe types for it's different mechanics. They are documented here so that you don't have to dig trough our code to find info about them. 

If you use these in your mod and don't have a hard dependency on FEN it's recommended to use resource conditions from fapi to disable your recipe when FEN is missing.

# List of Recipe Types
## Barrel Composting
```json5
{
  "type": "fabricaeexnihilo:compost",
  "result": "minecraft:dirt",          // The result, can be any item stack, but works best with block.
  "input": "#minecraft:leaves",        // The item(s) use, can be any item ingredient 
  "increment": 0.125,                  // How much the compost is filled per item. 1 = full
  "color": "00AA00"                    // The color the item preview in the compost will be.
}
```

## Fluid Combination
These recipes trigger when a fluid is in the barrel and an other one is on top.
```json5
{
  "type": "fabricaeexnihilo:fluid_combination",
  "contained": "minecraft:water",                // The fluid that is in the barrel as a fluid ingredient
  "other": "#c:brine",                           // The fluid that is on top of the barrel as a fluid ingredient
  "result": {                                    // The resulting barrel state
    "id": "item",
    "stack": "minecraft:ice"
  }
}
```