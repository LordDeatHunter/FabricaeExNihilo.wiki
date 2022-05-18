FEN uses some custom formats to make writing recipes easier.

# Ingedients
Our custom ingredient system allows for easier ingredient writing. An ingredient can be just a id or a tag id prefixed by a `#`.

```json5
"minecraft:carrot"
"#minecraft:saplings"
```

# Item Stacks
Our custom item stack format allows for stacks without nbt to be written as plain ids while allowing for stacks with nbt and count.

```json5
"minecraft:carrot"
{
  "item": "minecraft:gold_ingot",  // Item id
  "count": 10,                     // Amount of items, optional
  "nbt": {"someTag": "value"}      // Nbt of the stack in json form, optional 
}
```

# Color
We allow colors to be specified and strings containing a hex code for the color or as a integer representing the color.
```json5
"AA0055" // Hex color
11141205 // Number
```

# Fluid Type
Fluids can be specified as a simple id or with extra data
```json5
"minecraft:water"
{
  "type": "minecraft:lava",    // Id of the fluid
  "nbt": {"temperature": 100}  // Nbt in json format, optional
}
```

# Barrel State
Barrels can be in one of five different types of states: `empty`, `fluid`, `item`, `alchemy` and `compost`. They all have different nbt data.

## Empty
The empty state is the simplest. It doesn't contain any additional info.
```json5
{
  "id": "empty"
}
```
## Item
The item state is also quite simple. It only stores a single item stack.
```json5
{
  "id": "item",
  "stack": "minecraft:compass" // Extended stacks also supported
}
```
## Fluid
The fluid state is a bit more complicated. It stores a fluid variant and the amount of fluid.
```json5
{
  "id": "fluid",
  "fluid": "minecraft:water", // Any fluid variant, can include nbt
  "amount": 81000             // Amount of fluid, 81000 == bucket
}
```
## Compost
The compost state has a lot of properties: The eventual result, how full it it, how far it is done composting and the color.
```json5
{
  "id": "compost",
  "result": "minecraft:dirt", // The eventual result as an item stack
  "amount": 0.5,              // The amount of fill, out of 1
  "progress": 0,              // The progress of conversion, out of 1
  "color": "AABBCC"           // Color
}
```
## Alchemy
The most complicated state. 
```json5
{
  "id": "alchemy",
  "before": {                     // The barrel state before this one, used in rendering
    "id": "item",
    "stack": "minecraft:compass"
  },
  "after": {                     // The barrel state this barrel will be in after the alchemy is done.
    "id": "item",
    "stack": "minecraft:clock"
  },
  "toSpawn": {                   // An entity stack that will be spawned on top of the barrel
    "type": "minecraft:pig",
    "count": 0
  },
  "countdown": 10,               // Countdown until the alchemy is done. Decremented by the efficiency level of the barrel + 1
  "byproduct": {                 // A loot entry that will be spawned, optional
    "stack": "minecraft:air",
    "chances": []
  }
}
``` 

# Entity Stack
TODO: Write this down.

# Loot Entry
Loot entries consist of an item stack and a list of chances. They are used in a few types of 
recipes.
```json5
{
  "stack": "minecraft:apple",
  "chances": [
    1.0,
    0.5,
    0.25
  ]
}
````