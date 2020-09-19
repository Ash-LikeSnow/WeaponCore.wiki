# Area Damage Definition

## Initial Settings

```cs
            AreaEffect = new AreaDamageDef
            {
                AreaEffect = Explosive, 
                AreaEffectDamage = 1000f, 
                AreaEffectRadius = 3,
                Pulse = new PulseDef 
                {
                    Interval = 0,
                    PulseChance = 0,
                },
```

### AreaEffect
- **Disabled**
  - No AOE effect will be created by this projectile. 

- **Explosive** 
  - Standard Area-of-Effect damage, has natural damage-falloff from explosion Center.

- **Radiant** 
  - Area-of-Effect damage, without damage-falloff.

- **AntiSmart** 
  - Anti-Missile/Anti-Projectile Field, replaces the tracked targets of any homing projectile to field center. 
  - Damage converted to effectiveness.

- **JumpNullField**
  - Field effect, damage converted to Degree. Disables jump systems of grids inside field.

- **EnergySinkField**
  - Field Effect, damage converted to Energy Units, removes energy of Grids inside Field.

- **AnchorField**
  - Field Effect, disables thrust inside field.

- **EmpField**
  - Field Effect, Damage Value is used in Non-Traditional Way, "Damage" is now checked against Affected Block HP, once Block HP is depleted, EMP Effects are triggered.

- **OffenseField**
  - Field Effect, Damage Value is used for Severity of Effects. Effect is chosen at random from Pool, Pool includes Block Shutdown, Ownership Transfer, Setting Scramble.
  - Akin to EMP, Block HP must be "Depleted" by Effect Damage, before effects occur.

- **NavField**
  - Field Effect, Damage Value is converted to Severity, interacts & dampens Gyro power & Thrust ability. 

- **DotField**
  - Damage-Over-Time Field, Damage is applied via the Pulse System, to grids & projectiles within the Field.

- **PushField**
  - Reverse tractor effect, pushes away from the center of the field, AreaEffectDamage is force.

- **PullField**
  - Tractor effect, pulls towards the center of the field, AreaEffectDamage is force.


## AreaEffectDamage
- This is the BaseDamage Value , used for the AreaEffect 
  - If it is 0, it will use the original BaseDamage value, after the aforementioned BaseDamage has depleted the block the projectile hits first.
  - This means, it will use the remaining overflow damage from the ammo's BaseDamage.
- When you set this Value above 0, It will instead use that value independently of the BaseDamage remaining damage potential.

***
## Explosions

```cs
                Explosions = new ExplosionDef
                {
                    NoVisuals = false,
                    NoSound = false,
                    Scale = 1,
                    CustomParticle = "",
                    CustomSound = "",
                },
```

 * Most of this is hopefully self explanatory, it's mostly visual.


***
## Detonation

```cs
                Detonation = new DetonateDef
                {
                    DetonateOnEnd = false,
                    ArmOnlyOnHit = false,
                    DetonationDamage = 1000000,
                    DetonationRadius = 75,
                },
```

### DetonateOnEnd
 * Should the ammo detonate (as if its hit a target) at the end of its MaxTrajectory

### ArmOnlyOnHit 
 * Should the ammo only truly detonate when a valid hit is registered (not being shot down)

### DetonationDamage
 * Amount of damage the detonation effect should do to blocks around it

### DetonationRadius
 * Effective damage radius in meters of the detonation effect


***
## EwarFields

```cs
                EwarFields = new EwarFieldsDef
                {
                    Duration = 0,
                    StackDuration = false,
                    Depletable = false,
                    MaxStacks = 10,
                    TriggerRange = 5f,
                },
```

### Duration
 * Time in ticks that the EWAR Field is active

### StackDuration
 * Adds duration to remaining duration each EWAR pulse hit (citation needed)

### Depletable
 * "Depletable will subtract from baseHealth of the projectile on hit, otherwise it will exist until its time expires"

### MaxStacks
 * Maximum amount of times that duration can get stacked

### TriggerRange
 * Activates field effect once target is this range away from the projectile (citation needed)