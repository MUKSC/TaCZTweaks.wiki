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
    "regex": "minecraft:(?!blue_).+",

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