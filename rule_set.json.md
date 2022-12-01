The rule_set.json specifies lists of [Spawn Restriction Types](https://github.com/eerussianguy/Entity-Zoning-Supervisor/wiki/Spawn-Restriction-Types) in order to make their use less repetitive. It is a json object {} with a key value mapping (aka, strings mapped to other json objects like `"thing": {}`.

The key of the map represents the unique name of the rule set. Inside the json:
* `predicates`: Exactly the same as that in [spawn_restriction.json](https://github.com/eerussianguy/Entity-Zoning-Supervisor/wiki/spawn_restriction.json), a list of spawn restriction types.

Example JSON:

```
{

  "my_fancy_rule_set": {
    "predicates": [
		{
			"type": "ez_supervisor:never"
		}
	]

  }

}
```