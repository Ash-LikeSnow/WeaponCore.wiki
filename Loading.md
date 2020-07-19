# Loading - All of the fun settings!

```cs
                Loading = new LoadingDef {
                    RateOfFire = 600,
                    BarrelSpinRate = 0, 
                    BarrelsPerShot = 1,
                    TrajectilesPerBarrel = 1, 
                    SkipBarrels = 0,
                    ReloadTime = 1000, 
                    DelayUntilFire = 0, 
                    HeatPerShot = 0, 
                    MaxHeat = 0, 
                    Cooldown = 0, 
                    HeatSinkRate = 0, 
                    DegradeRof = false, 
                    ShotsInBurst = 0,
                    DelayAfterBurst = 0, 
                    FireFullBurst = false,
                    GiveUpAfterBurst = false,
```

### RateOfFire
 * How often the weapon should shoot, 3600 is once per tick.

### BarrelSpinRate
 * How fast the barrel should spin, in degrees. (confirmation needed)

### BarrelsPerShot
 * How many barrels should fire a shot, per shot.

### TrajectilesPerBarrel
 * How many tracers / projectiles should be shot, from each barrel, per shot.

### SkipBarrels 
 * x Barrels will be skipped every shot, as it cycles around.

### ReloadTime
 * How long the weapon should spend reloading after exhausting ammo / magazine
    * Time is in ticks, 6 ticks is 100ms, 60 ticks is 1 second, etc...

### DelayUntilFire 
 * Prefire mechanic, good for charge-up weapons and has its own sound
    * Time is in ticks

### HeatPerShot
 * How much heat the weapon generates per shot

### MaxHeat
 * Maximum possible heat before the weapon has to enter a cooldown state (70% of total)

### Cooldown
 * Percentage of maximum heat to be under to be able to start firing again
    * Range is .2f to .95f

### HeatSinkRate
 * Amount of heat naturally lost per second

### DegradeRof
 *  Progressively lower rate of fire after 80% of heat threshold (80% of max heat)

### ShotsInBurst
 * How many shots are in your magazine

### DelayAfterBurst
 * How long in ticks should the weapon wait before it can fire again

### FireFullBurst
 * Tells the weapon to always empty the magazine completely, if told to fire.

### GiveUpAfterBurst
 * Switch targets after burst completion