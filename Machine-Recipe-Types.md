Every machine has a unique recipe type, which is of course data-driven. These are put in the usual place, `<datapack root>/data/<your namespace>/recipe/`.

## Ordinary Recipes
These recipes are considered "ordinary" because the alternative is recipes which require Data to know how to craft. The recipe types in this category belong to machines which do not require player Data at all.
### Drying Recipes
Drying (`datanessence:drying`) recipes dry out a fluid (and optionally soak an additive item) into an item. They have the following parameters:
* `time`: time, in ticks, for this recipe to process.
* `input`: a fluid.
* `additive`: an ingredient.
* `result`: an item output.

Example:
```json
{
  "type": "datanessence:drying",
  "time": 800,
  "input": {
    "id": "minecraft:lava",
    "amount": 1000
  },
  "additive": {
    "tag": "c:netherracks"
  },
  "result": {
    "id": "minecraft:magma_block"
  }
}
```

### Entropic Processing Recipes
Entropic Processing (`datanessence:entropic_processing`) recipes grind an item into something else. They have the following parameters:
* `input`: an ingredient.
* `time`: time, in ticks, for this recipe to process.
* `result`: an item output.

Example:
```json
{
  "type": "datanessence:entropic_processing",
  "input": { "item": "datanessence:tethergrass" },
  "time": 100,
  "result": { "id": "datanessence:bonding_powder", "count": 3 }
}
```

### Genderfluid Transition Recipes
Genderfluid Transition (`datanessence:genderfluid_transition`) recipes are a secret, and have the following fields:
* `input`: ingredient.
* `output`: item result.

Example:
```json
{
  "type": "datanessence:genderfluid_transition",
  "input": { "item": "datanessence:transcendental_tether" },
  "result": { "id": "datanessence:trans_tether" }
}
```

### Melting Recipes
Melting (`datanessence:melting`) recipes melt an item into a fluid. They have the following fields:
* `input`: ingredient.
* `time`: time, in ticks, for this recipe to process.
* `result`: fluid.

Example:
```json
{
  "type": "datanessence:melting",
  "input": { "item": "minecraft:mud" },
  "result": { "id": "minecraft:water", "amount": 250 },
  "time": 25
}
```

### Metal Shaping Recipes
Metal Shaping (`datanessence:metal_shaping`) recipes process metal into a rod or plate or similar. Note that Metal Shaper recipes require an item with the `datanessence:mold` data component set to the id of the desired recipe to work! These recipes have the following fields:
* `input`: ingredient.
* `time`: time, in ticks, for this recipe to process.
* `result`: item output.

Example:
```json
{
  "type": "datanessence:metal_shaping",
  "input": { "item": "datanessence:ecliptrum_ingot" },
  "time": 100,
  "result": { "id": "datanessence:reflective_panel", "count": 1 }
}
```

### Mineral Purification Recipes
Mineral Purification (`datanessence:mineral_purification`) recipes serve as part one of the ore processing chain. They contain the following fields:
* `input`: ingredient.
* `time`: time, in ticks, for this recipe to process.
* `result`: item output.
* `nuggetResult`: object containing the `id` of an item and `count`. The actual result will be 0-9*`count` - it serves as a multiplier.

Example:
```json
{
    "type": "datanessence:mineral_purification",
    "input": { "tag": "c:ores/coal" },
    "time": 400,
    "result": { "id": "minecraft:coal" },
    "nuggetResult": { "id": "datanessence:coal_lump", "count": 2 }
}
```

## Data-Locked Recipes
The recipe types in this category have a few common fields, which set the Data required for the recipe to be craftable - either by the player personally, in the case of Fabrication, or to load the recipe into a Data Drive, in the case of the other machines in this category. The fields common to all of these recipes are:
* `entry`: a Data Tablet Entry id which this recipe requires to craft.
* `completion_stage`: **optional** integer, which completion stage of the entry the player must be on to craft this. If not present, the entry must be fully completed to perform the craft.
### Fabrication Recipes
Fabrication recipes are very similar to crafting recipes, with some extras. There are two kinds, `datanessence:shapeless_fabrication_recipe` and `datanessence:shaped_fabrication_recipe`, both of which share fields with the matching vanilla crafting recipe types, which will not be covered here. The parameters unique to Fabrication recipes are:
* `essenceCost`: a map that sets how much of which Essence(s) this recipe takes to make.
* `time`: time, in ticks, for this recipe to process. Defaults to 20.

Example:
```json
{
  "type": "datanessence:shaped_fabrication_recipe",
  "essenceCost": { "datanessence:essence": 200 },
  "time": 200,
  "entry": "datanessence:essence_manipulation/essence_derivation_spike",
  "pattern": [
    " R ",
    "CGC",
    "OEO"
  ],
  "key": {
    "C": { "item": "datanessence:capacitance_panel" },
    "G": { "item": "datanessence:ecliptrum_cog_assembly_2x" },
    "R": { "item": "datanessence:extrication_rod" },
    "E": { "item": "datanessence:essence_shard" },
    "O": { "item": "datanessence:polished_obsidian" }
  },
  "result": { "id": "datanessence:essence_derivation_spike" }
}
```

### Fluid Mixing Recipes
Fluid Mixing (`datanessence:fluid_mixing`) recipes mix one fluid, (optional) a second fluid, and (optional) an additive item, into a third fluid. They have the following fields:
* `essenceCost`: integer, how much Industrial Essence this recipe costs.
* `fluid_input`: a fluid.
* `fluid_input_2`: **optional**, a fluid.
* `item_input`: **optional**, an ingredient.
* `result`: the item output of this recipe.

Example:
```json
{
  "type": "datanessence:fluid_mixing",
  "essenceCost": 50,
  "fluid_input": {
    "id": "minecraft:water",
    "amount": 1000
  },
  "item_input": {
    "item": "datanessence:traversite_road_chunk"
  },
  "result": {
    "id": "datanessence:genderfluid",
    "amount": 1000
  },
  "time": 100,
  "entry": "datanessence:tools/genderfluid"
}
```

### Infusion Recipes
Infusion (`datanessence:infusion`) recipes dump Essence into an item, turning it into another item. They have the following fields:
* `essenceCost`: a map that sets how much of which Essence(s) this recipe takes to make.
* `input`: ingredient.
* `result`: item result.

Example:
```json
{
  "type": "datanessence:infusion",
  "essenceCost": {
    "datanessence:essence": 500
  },
  "entry": "datanessence:machinery/industrial_infuser_processing",
  "input": {
    "item": "minecraft:ancient_debris",
    "count": 1
  },
  "result": {
    "id": "minecraft:netherite_scrap",
    "count": 2
  }
}
```

### Synthesis Recipes
Synthesis (`datanessence:synthesis`) recipes take two items and combine them into a third, with Essence. They have the following fields:
* `essenceCost`: a map that sets how much of which Essence(s) this recipe takes to make.
* `input`: ingredient.
* `input2`: ingredient.
* `time`: time, in ticks, for this recipe to process.
* `result`: item result.

Example:
```json
{
  "type": "datanessence:synthesis",
  "essenceCost": {
    "datanessence:essence": 50
  },
  "input": { "item": "datanessence:wire_spool" },
  "input2": { "item": "datanessence:lunar_essence_shard" },
  "time": 100,
  "result": { "id": "datanessence:lunar_essence_wire", "count": 4 },
  "entry": "datanessence:essence_manipulation/lunar_essence_transfer"
}
```