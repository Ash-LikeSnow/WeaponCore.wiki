# Audio - What your weapon sounds like!
```cs
                Audio = new HardPointAudioDef {
                    PreFiringSound = "",
                    FiringSound = "", 
                    FiringSoundPerShot = false,
                    ReloadSound = "",
                    NoAmmoSound = "",
                    HardPointRotationSound = "", 
                    BarrelRotationSound = "", 
                    FireSoundEndDelay = 0, 
                },
```

### PreFiringSound 
 * Sound to be played in DelayUntilFire period.

### FiringSound 
 * Sound to be played upon firing

### FiringSoundPerShot 
 * Create a sound effect for each shot

### ReloadSound 
 * Sound to be played during reload time

### NoAmmoSound
 * Sound to be played when out of ammo

### HardPointRotationSound
 * Turret rotation sounds

### BarrelRotationSound
 * Barrel spinning sound

### FireSoundEndDelay
 * Delays stopping the FiringSound by x ticks after Firing event ends
