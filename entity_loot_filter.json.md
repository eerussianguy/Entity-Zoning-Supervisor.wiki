The entity_loot_filter.json allows for filtering and replacing drops of entities. It only provides basic functionality. For more complicated changes, instead use a [Loot Table](https://minecraft.fandom.com/wiki/Loot_table) in a datapack.

It is an array [] of json objects {}. Each object specifies a different filter.

* `ingredient`: Either a forge Ingredient JSON, or a string. If just a string, must be the registry name of an item, for example `minecraft:wool`. If not specified, it will always drop once per entity regardless of the dropped item.
* `output`: The registry name of an item to replace the drop. IF empty, then nothing will drop rather than the drop being replaced.
* `entity`: An entity registry name (ex. `"minecraft:sheep"`) or list of names (ex. `["minecraft:sheep"]`). If omitted, filter is valid for all entities.
* `multiplier`: A float, multiplies the count of the item dropped. Note that some drops can be in single stacks, so multipliers of decimal values may not have good behavior, as the count is rounded up after the multiplier. If there is no `ingredient` specified, it is rounded up and used as the count of the spawned item.
* `killed_by_player`: If true, the filter won't work unless the mob was killed by a player.

Example JSON:
```
[
	{
		"ingredient": "minecraft:beef",
		"output": "minecraft:string",
		"multiplier": 2
	},
	{
		"ingredient": {
			"entity": "minecraft:sheep",
			"tag": "minecraft:wool",
			"output": "minecraft:rotten_flesh",
			"killed_by_player": true
		}
	}
]
```