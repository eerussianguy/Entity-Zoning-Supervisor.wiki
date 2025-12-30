Each spawn restriction type is represented with a Json Object. For example:

```
{
  "type": "ez_supervisor:distance_below_sea_level",
  "distance": 5
}
```

The `type` field defines the registered id of the restriction type. The other parameters the type may require are defined in the same object.

**BUILTIN TYPES**

`ez_supervisor:distance_below_sea_level`: Returns true if the entity is a certain distance below sea level.
* `distance`: The integer distance below sea level. The sea level in a vanilla world is 63.

`ez_supervisor:solid_ground`: Returns true if the entity is on the `minecraft:valid_spawn` block tag

`ez_supervisor:brightness`: Returns true if the light at the entity's position is in the defined range
* `max`: Optional integer, defines the max amount of light, inclusive. If not included, no max value is checked
* `min`: Optional integer, defines the min amount of light, inclusive. If not included, no min value is checked

`ez_supervisor:never`: Never returns true, always denies the spawn

`ez_supervisor:day_count`: Returns true based on the number of days passed in the world (visible in F3)
* `min`: Optional integer, minimum amount of days passed, exclusive, If not included, not checked.
* `max`: Optional integer, maximum amount of days passed, exclusive, If not included, not checked.
* `every_n_days`: Optional integer, defines every Nth day it should pass. For example, a value of `4` would return true on `0, 4, 8...`. If not included, not checked.

`ez_supervisor:difficulty`: Returns true if the given difficulty is in the range. Possible difficulty values: `easy`, `normal`, `peaceful`, or `hard`.
* `min`: A string difficulty value, the minimum difficulty, inclusive. So a value of `normal` would return true for `normal` and `hard`. If not included, not checked.
* `max`: A string difficulty value, the maximum difficulty, inclusive. So a value of `easy` would return true for `easy` and `peaceful`. If not included, not checked.

`ez_supervisor:day_time`: Returns true if the given time of day (which is always in the range `0-24000`) is in the provided range.
* `min`: The integer minimum time to pass. Default 0
* `max`: The integer maximum time to pass. Default 24000

`ez_supervisor:player_distance`: Returns true if the player is within the specified range.
* `min`: The integer minimum distance the player can be. Default 0
* `max`: The integer maximum distance the player can be. Default 64

`ez_supervisor:see_sky`: Returns true based on if the mob should spawn open to the sky.
* `can_see`: If the mob should see the sky. If `true`, returns `true` when the mob can see the sky. If `false`, does the opposite.

`ez_supervisor:tag`: Returns true if the mob is standing on a block with a given block tag.
* `tag`: The block tag.

`ez_supervisor:block`: Returns true if the mob is standing on a given block.
* `block`: The registry name of the block.

`ez_supervisor:fluid`: Returns true if the mob is in the given fluid. May be `minecraft:empty`.
* `fluid`: The registry name of the fluid.

`ez_supervisor:mod_loaded`: Returns true if the given mod is loaded.
* `mod_id`: The string mod id of the mod.

`ez_supervisor:slime_chunk`: Returns true if the mob is in a slime chunk, by default. 1 in 10 chunks are slime chunks by default, so the value of the rarity is by default 10. However, this is a great way to restrict mobs from spawning too close! Setting the rarity to a high value means that most chunks will never spawn that mob.
* `rarity`: The rarity of the mob being able to spawn, in 1 / N chunks.

`ez_supervisor:height_filter`: Returns true if the mob's y-level is in range.
* `min`: The minimum y level. If not included, not checked.
* `max`: The maximum y level. If not included, not checked.

`ez_supervisor:count_nearby`: Returns true if a certain amount of the same mob are within a certain distance.
* `distance`: The radius to check for mobs.
* `max_count`: An integer. If there are more of this mob than the given value, returns false. A value of `0` would disable the mob having any other of its kind spawn nearby.

`ez_supervisor:random`: Returns true if the given random chance passes. Note: A mob being denied spawning in a non-deterministic way (such as randomness) may not actually lead to the mob being more rare, as vanilla attempts to spawn mobs up to a certain amount, and will always be trying to spawn mobs.

`ez_supervisor:spawn_type`: Returns true if the mob spawns for the given reason. Can be `natural`, `chunk_generation`, `spawner`, `structure`, `breeding`, `mob_summoned`, `jockey`, `event`, `conversion`, `reinforcement`, `triggered`, `bucket`, `spawn_egg`, `command`, `dispenser`, `patrol`.
* `reason`: The mob spawn reason.

`ez_supervisor:rule_set`: Returns true if all the spawn restriction types in the given rule set return true.
* `rule`: The string name of the rule set.

`ez_supervisor:biome_tag`: Returns true if the biome at the position matches the given biome tag.
* `tag`: The biome tag's string id

`ez_supervisor:or`: Returns true if any predicates on the list return true.
* `predicates`: A list of spawn predicates. Note: this is the same format as the global spawn_restrictions file!

`ez_supervisor:and`: Returns true if all of the predicates on the list return true. This is not really useful, since all predicates are and'd, but it is provided for completeness.
* `predicates`: A list of spawn predicates. Note: this is the same format as the global spawn_restrictions file!

`ez_supervisor:copy`: Returns true if the provided entity's spawn_restriction value passes. Useful for minimizing duplicated work. NOTE: This only works for entities that are restricted via EZS already, and only for those restrictions! It does not work for arbitrary mobs!
* `entity`: The registry name of the entity, eg. `minecraft:pig`.

**Special Types**

These are `minecraft:mob`, `minecraft:monster`, and `minecraft:animal`. These return true by first checking if the entity class is an instance of `Mob`, `Animal`, and `Monster`, and then checking the default spawn conditions for those. Useful for mimicking vanilla spawn conditions yourself for specific mobs that are subclasses of those vanilla classes.

**Modded Types**

*TerraFirmaCraft*

`tfc:climate`: Returns true if the climate placement passes. This is TFC's [Climate Placement](https://terrafirmacraft.github.io/Documentation/1.18.x/worldgen/decorators/#climate) JSON.
* `climate`: The climate placement JSON Object.

**NOTE** in 1.21.x TFC has changed their climate placement JSON format but the Documentation page has not been updated. The main change is that rainfall is now called `groundwater` so the rainfall fields are `min_groundwater` and `max_groundwater` and the forest type fields have been replaced with a single `forest_types` field which provides a list of forest types. `max_forest` and `min_forest` use integers, on a range `[0,4]` representing increasing density of forest. Eg. `3` is `normal` forest.

`tfc:season`: Returns true if the current season is the one specified. Can be `spring`, `summer`, `fall`, or `winter`.
* `season`: Either the string name of the season you want the mob to spawn in, or an array (ex. `["summer", "fall"]`) of seasons you want the mob to spawn in.



