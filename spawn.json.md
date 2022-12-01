The **spawn.json** adds mobs to biomes. This works by adding them to the biome's spawn list, which causes the game's natural spawner to spawn them. However, this means that if a mob lacks something called a spawn placement (which is registered by the mod adding the mob) it cannot currently be added to any biomes. Practically, this means that something like a snow golem which doesn't already spawn in some form cannot be added currently.

The JSON file is represented by an array (which is just []) containing json objects, represented by stuff enclosed by {}.

Each object specifies a spawn to add to a biome. An entity can be specified in two different spawns, to allow it do be added to the biome with different conditions, if preferred. However, one should never add the same entity to the same biome twice. The spec is as follows:

* `entity`: An entity (ex. `"minecraft:pig"`) or list (ex. `["minecraft:pig", "minecraft:cow"]`) of entity registry names to add. If it is a list, the a spawn will be added for each of the entities specified.
* `biomes`: A list (ex. `["minecraft:swamp", "minecraft:plains"]`)  of biome registry names that the mob should be added to.
* `min_count`: When spawning the animal, the minimum pack size.
* `max_count`: When spawning the animal, the maximum pack size.
* `weight`: The weight of the animal when chosen for spawning. Higher values make the spawn more common compared to other mobs.

An example spawn.json:

```
[
	{
		"entity": "minecraft:pig",
		"biomes": ["minecraft:mushroom_fields"],
		"weight": 100
	},
	{
		"entity": ["minecraft:stray", "minecraft:cat"],
		"biomes": ["minecraft:mushroom_fields", "minecraft:plains"],
		"min_count": 4,
		"max_count": 7,
		"weight": 1
	},
	{
		"entity": "minecraft:husk",
		"weight": 10
	}
]
```
