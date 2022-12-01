Each spawn restriction type is represented with a Json Object. For example:

```
{
  "type": "ez_supervisor:distance_below_sea_level",
  "distance": 5
}
```

The `type` field defines the registered id of the restriction type. The other parameters the type may require are defined in the same object.