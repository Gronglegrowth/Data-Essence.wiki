# Tags
DnE includes some custom tags often used to define behavior, or a certain quality of a thing. Here are a few of the more useful ones, and what they do:

## Block Tags
* `hammer_and_chisel_collectable`: These blocks can be instamined with the Hammer and Chisel item. Usually reserved for obsidian-like blocks.
* `scannable_ores`: These blocks will appear when scanning with the Mineral-Finding Rod. By default contains `c:ores` and all Essence Crystals.
* `structure_protector_ignored`: These blocks will not be protected by Structure Protectors. By default this is reserved for structure puzzle elements, and the Structure Protector itself.

## Item Tags
* `explosive_material`: These items can be used for sparking explosions - right now this is only used for Essence Bomb making.
* `makes_<color>_dye`: These items can be processed in the Entropic Processor to get dye.

# Data Maps
For finer control over specific values, some DnE features use data maps instead of tags. Data Maps are [detailed on the NeoForge wiki](https://docs.neoforged.net/docs/1.21.1/resources/server/datamaps/).

## Items
* `plant_siphon_essence`: These items can be used as fuel in an Industrial Plant Siphon. Fields are `amount_per_tick` (production rate) and `ticks` (how many ticks the fuel lasts). Refer to [DnE's own map](https://github.com/Cmdpro/Data-Essence/blob/main/src/generated/resources/data/datanessence/data_maps/item/plant_siphon_essence.json) for an example and how to balance your numbers.