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

    // In the "damage" target type, you specify a range of damage
    // This always refers to the current damage of the bullet, rather than the damage on the specs
    "type": "damage",
    "values": [
        // Ranged value, you can also omit the other side to make it an open-ended range
        {
            "min": 5.0,
            "max": 10.0
        },
        // Exact value
        {
            "min": 3.0,
            "max": 3.0
        }
    ],

    // In the "speed" target type, you specify a range of speed
    // This always refers to the current speed of the bullet, rather than the speed on the specs
    // As a reference, Glock has a speed value of 150
    "type": "speed",
    "values": [
        {
            "min": 10.0
        }
    ]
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

    // In the "tier" block target type, you specify a mining level
    "type": "tier",
    "tier": "minecraft:netherite",

    // In the "hardness" block target type, you specify a range of hardness values
    "type": "hardness",
    "range": {
        "min": 0.0,
        "max": 10.0
    }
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

    // In the "health" entity target type, you specify a range of health value
    // You can specify either "raw" or "percentage" in the "unit" field to change the unit
    "type": "health",
    "unit": "raw",
    "range": {
        "min": 0.0,
        "max": 10.0
    },

    // In the "armor" entity target type, you specify a range of armor values
    "type": "armor",
    "range": {
        "min": 0.0,
        "max": 10.0
    },

    // In the "armor_toughness" entity target type, you specify a range of armor toughness values
    "type": "armor_toughness",
    "range": {
        "min": 0.0,
        "max": 10.0
    }
}
```