Using bullet sounds, you can add various sounds to bullets.  
In order to define a bullet sound, you need to create a data pack for it.  
If you don't know how to make a data pack, please refer to other resources such as [Minecraft Wiki](https://minecraft.wiki/w/Data_pack).

Each bullet sound must be defined in a directory named `bullet_sounds`.  
For example: `data/example/bullet_sounds/example_sounds.json`  

There are 3 types of bullet sounds: `block`, `entity`, `whizz` and `constant`, which are specified by the `type` field.

## Block Sounds
In block sounds, you can make bullets play sounds on different situations.
```json5
{
    "type": "block",
    // Specifies the targets for this sounds
    // Can be omitted and it will be used as a fallback, which will be used if no other sounds are applicable
    "target": {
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
    },
    // Specifies the target blocks for this sounds
    // Accepts both block ids and block tags
    // Can be omitted and it will be used as a fallback, which will be used if no other sounds are applicable
    "blocks": [
        "minecraft:stone",
        "#forge:glass"
    ],
    // All of the following 3 have the same data structure
    // Specifies the sound to play on the corresponding situation
    // Accepts either a single object or a list of objects
    // Can be omitted and there will be no sound for it
    // Note: If the bullet pierces, the "pierce" sound will play instead of the "hit" sound
    "hit": ...,
    "pierce": ...,
    "break": {
        "sound": "minecraft:block.amethyst_block.hit",
        // Can be omitted and defaults to 1.0
        "volume": 1.0,
        // Can be omitted and defaults to 1.0
        "pitch": 1.0
    }
}
```

## Entity Sounds
In entity sounds, you can make bullets play sounds on different situations.
```json5
{
    "type": "entity",
    // Specifies the targets for this sounds
    // Can be omitted and it will be used as a fallback, which will be used if no other sounds are applicable
    "target": {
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
    },
    // Specifies the target entities for this sounds
    // Accepts both entity ids and entity tags
    // Can be omitted and it will be used as a fallback, which will be used if no other sounds are applicable
    "entities": [
        "minecraft:creeper",
        "#minecraft:skeletons"
    ],
    // All of the following 3 have the same data structure
    // Specifies the sound to play on the corresponding situation
    // Accepts either a single object or a list of objects
    // Can be omitted and there will be no sound for it
    // Note: If the bullet pierces, the "pierce" sound will play instead of the "hit" sound
    "hit": ...,
    "pierce": ...,
    "kill": {
        "sound": "minecraft:block.amethyst_block.hit",
        // Can be omitted and defaults to 1.0
        "volume": 1.0,
        // Can be omitted and defaults to 1.0
        "pitch": 1.0
    }
}
```

## Whizz Sounds
In whizz sounds, you can make bullets play sounds when they pass by a player.
```json5
{
    "type": "whizz",
    // Specifies the targets for this sounds
    // Can be omitted and it will be used as a fallback, which will be used if no other sounds are applicable
    "target": {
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
    },
    // Specifies the sounds to play based on the distance
    "sounds": [
        {
            // This sound will be played if the distance is smaller than this value
            "threshold": 2.0,
            "sound": {
                "sound": "minecraft:block.amethyst_block.hit",
                // Can be omitted and defaults to 1.0
                "volume": 1.0,
                // Can be omitted and defaults to 1.0
                "pitch": 1.0
            }
        }
    ]
}
```

## Constant Sounds
In constant sounds, you can make bullets play sounds at a specified interval.
```json5
{
    "type": "constant",
    // Specifies the targets for this sounds
    // Can be omitted and it will be used as a fallback, which will be used if no other sounds are applicable
    "target": {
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
    },
    // Specifies the tick interval to play sounds
    // E.g.1 means every tick
    "interval": 1,
    // Specifies the sound to play
    "sounds": [
        {
            "sound": "minecraft:item.firecharge.use",
            // Can be omitted and defaults to 1.0
            "volume": 1.0,
            // Can be omitted and defaults to 1.0
            "pitch": 1.0
        }
    ]
}
```