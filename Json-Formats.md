FEN uses some custom formats to make writing recipes easier.
This page documents the format of them to avoid cluttering the recipe pages with explanations.

## Fluid and Block Ingredients
FEN uses a custom system for fluid and block ingredients in some of its recipe types.
These allow specifying a single entry with the id as a string or a tag with the id prefixed with `#`.
Unlike vanilla, multiple entries in one ingredient are not supported. 
It's recommended that you create a tag if you need this.

Older versions of FEN also used this system for item ingredients, but we switched to the vanilla system for better interaction.

Examples: `"minecraft:carrot"`, `"#minecraft:saplings"`

## Item Stacks
Our custom item stack format allows for stacks without nbt to be written as plain ids while allowing for stacks with nbt and count.

```json5
"minecraft:carrot"
```
```json5
{
  "item": "minecraft:gold_ingot",  // Item id
  "count": 10,                     // Amount of items, optional
  "nbt": {"someTag": "value"}      // Nbt of the stack in json form, optional 
}
```

## Color
We allow colors to be specified and strings containing a hex code for the color or as a integer representing the color.
```json5
11141205 // Number
```
```json5
"AA0055" // Hex color
```

## Fluid Type
Fluids can be specified as a simple id or with nbt data. 
```json5
"minecraft:water"
```
```json5
{
  "type": "minecraft:lava",    // Id of the fluid
  "nbt": {"temperature": 100}  // Nbt in json format, optional
}
```

## Entity Stack
Entity stacks are a concept used in barrel recipes for spawning entities. 
They contain an entity type as well as an optional count and nbt tag to apply.
```json5
{
  "type": "minecraft:blaze",  // The id of the type of entity
  "data": {},                 // Nbt to applied to the entity (in json form), optional
  "size": 1                   // The amount of entities, defaults to 1
}
```

## Loot Entry
Loot entries consist of an [item stack](#item-stacks) and a list of chances. They are used in a few types of 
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