The spawn_restriction.json restricts the spawns of certain entities. It is represented by an array of objects, where each object specifies the entity that it is for and then a set of predicates.

* `entity`: The entity registry name. Cannot be a list.
* `predicates`: An array of [Spawn Restriction Types](https://github.com/eerussianguy/Entity-Zoning-Supervisor/wiki/Spawn-Restriction-Types)
* `overwrite_mod_predicate`: A boolean. If not specified, defaults to false. If true, the game will not check a mod's internal spawn conditions, which by default EZS does not overwrite. This is useful if a mod's spawn restrictions have checks that are unexpected (ie, limiting the check to only plains or something like that).

Example spawn_restriction.json:
```
[
	{
		"entity": "minecraft:squid",
                "overwrite_mod_predicate": true,
		"predicates": [
			{
				"type": "ez_supervisor:distance_below_sea_level",
				"distance": 10
			},
			{
				"type": "ez_supervisor:brightness",
				"max": 5
			}
		]
	},
	{
		"entity": "minecraft:husk",
		"predicates": [
			{
				"type": "ez_supervisor:distance_below_sea_level",
				"distance": 5
			},
			{
				"type": "minecraft:monster",
				"any_light": false
			}
		]
	},
	{
		"entity": "minecraft:zombie",
		"predicates": [
			{
				"type": "ez_supervisor:rule_set",
				"rule": "my_fancy_rule_set"
			}
		]
	}
]
```

An example spawn_restriction.json that works for TFC:
```
[
	{
		"entity": "minecraft:zombie",
		"predicates": [
			{
				"type": "tfc:climate",
				"climate": {
					"max_temperature": 15,
					"max_rainfall": 150,
					"min_forest": "normal"
				}
			}
		]
	}
]