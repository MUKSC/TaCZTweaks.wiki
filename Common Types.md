## Value Range
```json5
{
    // Exact value
    "min": 3.0,
    "max": 3.0,

    // Closed-ended range
    "min": 0.0,
    "max": 5.0,

    // Open-ended range with no upper bound
    "min": 0.0,

    // Open-ended range with no lower bound
    "max": 5.0
}
```

## Target
```json5
{
    // In the "all_of" target type, you specify other target types
    // Matches if all of them are valid
    "type": "all_of",
    "terms": [
        {
            "type": ...
        }
    ],

    // In the "any_of" target type, you specify other target types
    // Matches if any of them is valid
    "type": "any_of",
    "terms": [
        {
            "type": ...
        }
    ],

    // In the "inverted" target type, you specify other target type
    // Matches if it doesn't match (in other words, it inverts the condition)
    "type": "inverted",
    "term":{
        "type": ...
    },

    // In the "gun" target type, you specify gun ids
    "type": "gun",
    "values": [
        "tacz:m320"
    ],

    // In the "category" target type, you specify gun categories
    // "pistol", "sniper", "rifle", "shotgun", "smg", "rpg" and "mg"
    "type": "category",
    "values": [
        "pistol"
    ],

    // In the "ammo" target type, you specify ammo ids
    "type": "ammo",
    "values": [
        "tacz:40mm"
    ],

    // In the "regex" target type, you specify a regex pattern
    // You can specify either "gun" or "ammo" in the "match" field to change the target
    "type": "regex",
    "match": "gun",
    "regex": "tacz:scar_.+",

    // In the "predicate" target type, you specify an entity predicate for the bullet
    "type": "predicate",
    "predicate": ...,

    // In the "damage" target type, you specify a range of damage (see "Value Range")
    // This always refers to the current damage of the bullet, rather than the damage on the specs
    "type": "damage",
    "values": [
        ...
    ],

    // In the "speed" target type, you specify a range of speed (see "Value Range")
    // This always refers to the current speed of the bullet, rather than the speed on the specs
    // As a reference, Glock has a speed value of 150
    "type": "speed",
    "values": [
        ...
    ],

    // Matches if the gun has a silencer attached
    "type": "silenced",

    // Matches if the bullet's burst index matches the `index` value
    // The 'burst index' is the index of a bullet within a single burst firing sequence
    "type": "burst_index",
    // A value or a value range
    "index": ...,

    // Matches if the bullet's pellet index mathces the `index` value
    // The 'pellet index' is the index of a bullet within a single shotgun fire
    "type": "pellet_index",
    // A value or a value range
    "index": ...,

    // In the "random_chance" target type, you specify a chance that this target will match
    "type": "random_chance",
    // The percentage in decimals
    "chance": 0.5
}
```

## Block Target
```json5
{
    // In the "all_of" block target type, you specify other block target types
    // Matches if all of them are valid
    "type": "all_of",
    "terms": [
        {
            "type": ...
        }
    ],

    // In the "any_of" block target type, you specify other block target types
    // Matches if any of them is valid
    "type": "any_of",
    "terms": [
        {
            "type": ...
        }
    ],

    // In the "inverted" block target type, you specify other block target type
    // Matches if it doesn't match (in other words, it inverts the condition)
    "type": "inverted",
    "term":{
        "type": ...
    },

    // In the "block" block target type, you specify block ids
    "type": "block",
    "values": [
        "minecraft:stone"
    ],

    // In the "block_tag" block target type, you specify block tag ids
    "type": "block_tag",
    "values": [
        "#forge:glass"
    ],

    // In the "regex" block target type, you specify a regex pattern
    "type": "regex",
    "regex": "minecraft:(?!blue_).+",

    // In the "predicate" block target type, you specify a block predicate
    "type": "predicate",
    "predicate": ...,

    // In the "tier" block target type, you specify a mining level
    "type": "tier",
    "tier": "minecraft:netherite",

    // In the "hardness" block target type, you specify a range of hardness values (see "Value Range")
    "type": "hardness",
    "range": ...
}
```

## Entity Target
```json5
{
    // In the "all_of" entity target type, you specify other entity target types
    // Matches if all of them are valid
    "type": "all_of",
    "terms": [
        {
            "type": ...
        }
    ],

    // In the "any_of" entity target type, you specify other entity target types
    // Matches if any of them is valid
    "type": "any_of",
    "terms": [
        {
            "type": ...
        }
    ],

    // In the "inverted" entity target type, you specify other entity target type
    // Matches if it doesn't match (in other words, it inverts the condition)
    "type": "inverted",
    "term":{
        "type": ...
    },

    // In the "entity" entity target type, you specify entity ids
    "type": "entity",
    "values": [
        "minecraft:creeper"
    ],

    // In the "entity_tag" entity target type, you specify entity tag ids
    "type": "entity_tag",
    "values": [
        "#minecraft:skeletons"
    ],

    // In the "regex" entity target type, you specify a regex pattern
    "type": "regex",
    "regex": ".+zombie.+",

    // In the "predicate" entity target type, you specify an entity predicate
    "type": "predicate",
    "predicate": ...,

    // In the "health" entity target type, you specify a range of health value (see "Value Range")
    // You can specify either "raw" or "percentage" in the "unit" field to change the unit
    "type": "health",
    "unit": "raw",
    "range": ...,

    // In the "armor" entity target type, you specify a range of armor values (see "Value Range")
    "type": "armor",
    "range": ...,

    // In the "armor_toughness" entity target type, you specify a range of armor toughness values (see "Value Range")
    "type": "armor_toughness",
    "range": ...
}
```