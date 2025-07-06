## Target
```json5
{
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
}
```