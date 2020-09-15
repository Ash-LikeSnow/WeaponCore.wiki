# Graphics - Particles to make your weapon look cool!

```cs
                Graphics = new HardPointParticleDef {

                    Barrel1 = new ParticleDef {
                        Name = "", 
                        Color = Color(red: 0, green: 0, blue: 0, alpha: 1),
                        Offset = Vector(x: 0, y: -1, z: 0),

                        Extras = new ParticleOptionDef {
                            Loop = false, //DEPRECATED DO NOT USE
                            Restart = false,
                            MaxDistance = 50,
                            MaxDuration = 6, //DEPRECATED DO NOT USE
                            Scale = 1f,
                        },
                    },
                    Barrel2 = new ParticleDef {
                        Name = "",
                        Color = Color(red: 0, green: 0, blue: 0, alpha: 1),
                        Offset = Vector(x: 0, y: -1, z: 0),

                        Extras = new ParticleOptionDef {
                            Loop = false, //DEPRECATED DO NOT USE
                            Restart = false,
                            MaxDistance = 150,
                            MaxDuration = 6, //DEPRECATED DO NOT USE
                            Scale = 1f,
                        },
                    },
                },
            },
```

## Main:

### Name
 * Name of the particle you want played, for instance: `Smoke_LargeGunShot` or `Muzzle_Flash_Large` or `BlockDestroyedExplosion_Tiny`.

### Color
 * RGBA value for the tracer effect, the RGB values are unlimited, and the higher the value, the higher the emisssivity / bloom is.

### Offset
 * XYZ offset value for where the particle should be spawned, offset from the center of the muzzle empty.

***

## Extras:

*Unsure if these still work due to Keen's recent change to exclusively CPU particles, and some "other" changes*

### [!] Loop
 * DEPRECATED - DO NOT USE

### Restart
 * Should the particle fully restart if called again.

### MaxDistance
 * How far away the player can be until the particle stops rendering

### [!] MaxDuration
 * DEPRECATED - DO NOT USE

### Scale
 * Scale of the particle, 1 is normal sized.
