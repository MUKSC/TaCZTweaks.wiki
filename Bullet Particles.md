Using bullet particles, you can add various particles to bullets.  
In order to define a bullet particle, you need to create a data pack for it.  
If you don't know how to make a data pack, please refer to other resources such as [Minecraft Wiki](https://minecraft.wiki/w/Data_pack).

Each bullet particle must be defined in a directory named `bullet_particles`.  
For example: `data/example/bullet_particles/example_particles.json`  

There are 2 types of bullet particles: `block` and `entity`, which are specified by the `type` field.

## Block Particles
In block particles, you can make bullets emit particles on different situations.
```json5
{
    "type": "block",
    // Specifies the targets for this particles
    // Can be omitted and it will be used as a fallback, which will be used if no other particles are applicable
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
    // Specifies the target blocks for this particles
    // Accepts both block ids and block tags
    // Can be omitted and it will be used as a fallback, which will be used if no other particles are applicable
    "blocks": [
        "minecraft:stone",
        "#forge:glass"
    ],
    // All of the following 3 have the same data structure
    // Specifies the particle to emit on the corresponding situation
    // Accepts either a single object or a list of objects
    // Can be omitted and there will be no particle for it
    // Note: If the bullet pierces, the "pierce" particle will be emitted instead of the "hit" particle
    "hit": ...,
    "pierce": ...,
    "break": {
        // Specifies the particle type, use the same format as `/particle` command
        // `%s` will be replaced with the ID of the block hit
        "particle": "minecraft:block %s",
        // Can be omitted and defaults to `~ ~ ~`
        "position": {
            // In the "absolute" type, the coordinates you specified will be treated as absolute coordinates
            "type": "absolute",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0,

            // In the "relative" type, the coordinates you specified will be treated as relative coordinates of the bullet (`~ ~ ~` in commands)
            "type": "relative",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0,

            // In the "local" type, the coordinates you specified will be treated as local coordinates of the bullet (`^ ^ ^` in commands)
            "type": "local",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        },
        // It doesn't really make sense to use anything other than "absolute" type in here
        // Can be omitted and defaults to `0 0 0`
        "delta": {
            // In the "absolute" type, the coordinates you specified will be treated as absolute coordinates
            "type": "absolute",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0,

            // In the "relative" type, the coordinates you specified will be treated as relative coordinates of the bullet (`~ ~ ~` in commands)
            "type": "relative",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0,

            // In the "local" type, the coordinates you specified will be treated as local coordinates of the bullet (`^ ^ ^` in commands)
            "type": "local",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        },
        // Can be omitted and defaults to 0.0
        "speed": 0.0,
        // Can be omitted and defaults to 1
        "count": 1,
        // Can be omitted and defaults to false
        "force": false
    }
}
```

## Entity Particles
In entity particles, you can make bullets emit particles on different situations.
```json5
{
    "type": "entity",
    // Specifies the targets for this particles
    // Can be omitted and it will be used as a fallback, which will be used if no other particles are applicable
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
    // Specifies the target entities for this particles
    // Accepts both entity ids and entity tags
    // Can be omitted and it will be used as a fallback, which will be used if no other particles are applicable
    "entities": [
        "minecraft:creeper",
        "#minecraft:skeletons"
    ],
    /// All of the following 3 have the same data structure
    // Specifies the particle to emit on the corresponding situation
    // Accepts either a single object or a list of objects
    // Can be omitted and there will be no particle for it
    // Note: If the bullet pierces, the "pierce" particle will be emitted instead of the "hit" particle
    "hit": ...,
    "pierce": ...,
    "kill": {
        // Specifies the particle type, use the same format as `/particle` command
        "particle": "minecraft:block minecraft:redstone_block",
        // Can be omitted and defaults to `~ ~ ~`
        "position": {
            // In the "absolute" type, the coordinates you specified will be treated as absolute coordinates
            "type": "absolute",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0,

            // In the "relative" type, the coordinates you specified will be treated as relative coordinates of the bullet (`~ ~ ~` in commands)
            "type": "relative",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0,

            // In the "local" type, the coordinates you specified will be treated as local coordinates of the bullet (`^ ^ ^` in commands)
            "type": "local",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        },
        // It doesn't really make sense to use anything other than "absolute" type in here
        // Can be omitted and defaults to `0 0 0`
        "delta": {
            // In the "absolute" type, the coordinates you specified will be treated as absolute coordinates
            "type": "absolute",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0,

            // In the "relative" type, the coordinates you specified will be treated as relative coordinates of the bullet (`~ ~ ~` in commands)
            "type": "relative",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0,

            // In the "local" type, the coordinates you specified will be treated as local coordinates of the bullet (`^ ^ ^` in commands)
            "type": "local",
            "x": 0.0,
            "y": 0.0,
            "z": 0.0
        },
        // Can be omitted and defaults to 0.0
        "speed": 0.0,
        // Can be omitted and defaults to 1
        "count": 1,
        // Can be omitted and defaults to false
        "force": false
    }
}
```