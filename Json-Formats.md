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
TODO: Write this down.

# Entity Stack
TODO: Write this down.

# Loot Entry
TODO: Write this down.