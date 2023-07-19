FEN provides multiple recipe types for its different mechanics. 
They are documented here so that you don't have to dig trough our code to find info about them. 

If you use these in your mod and don't have a hard dependency on FEN,
it's recommended to use resource conditions from fapi to disable your recipe when FEN is missing.

## Barrel Recipes
Generic barrel recipes account for all recipes in barrels besides milking. 
They have a separate page [here](Barrel-Crafting).

## Milking Recipes
Milking recipes are triggered when an entity steps on a barrel. Afterwards the entity will get a short cooldown before it can be milked again.
```json5
{
  "type": "fabricaeexnihilo:milking",
  "entity": "minecraft:cow",           // The type of entity as an ingredient (note: tags are under 'tags/entity_types')
  "fluid": "fabricaeexnihilo:milk",    // The fluid that will be produced as an id
  "amount": 810,                       // The amount of fluid that will be produced, in droplets
  "cooldown": 20                       // The amount of ticks the entity will be on cooldown for after milking
}
```

## TODO
TODO: Crucible, Crucible heat source, Witchwater world interaction, Witchwater entity 
interaction, hammering, crooking sieveing
