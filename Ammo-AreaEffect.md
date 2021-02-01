# Area Damage Definition

## Initial Settings

```cs
            AreaEffect = new AreaDamageDef
            {
                AreaEffect = Explosive, 
                Base = new AreaInfluence
                {
                    Radius = 10f, // the sphere of influence of area effects
                    EffectStrength = 0f, // For ewar it applies this amount per pulse/hit, non-ewar applies this as damage per tick per entity in area of influence. For radiant 0 == use spillover from BaseDamage, otherwise use this value.
                },
                Pulse = new PulseDef 
                {
                    Interval = 0,
                    PulseChance = 0,
                },
```
## AreaEffect

| Effect Name     | Resulting Effect                                                                                                                                                                   | Notes                                                                             |
|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Disabled        | No AOE effect will be created by this projectile.                                                                                                                                  |                                                                                   |
| Explosive       | Standard Area-of-Effect damage, has natural damage-falloff from explosion Center.                                                                                                  |                                                                                   |
| Radiant         | Area-of-Effect damage, without damage-falloff.                                                                                                                                     |                                                                                   |
| AntiSmart       | Anti-Missile/Anti-Projectile Field, replaces the tracked targets of any homing projectile to field center.                                                                         | Damage converted to effectiveness.                                                |
| JumpNullField   | Field effect, disables jump systems of grids inside field.                                                                                                                         |                                                                                   |
| EnergySinkField | Field Effect, damage converted to Energy Units, removes energy of Grids inside Field.                                                                                              |                                                                                   |
| AnchorField     | Field Effect, disables thrust inside field.                                                                                                                                        |                                                                                   |
| EmpField        | Field Effect, Damage Value is used in Non-Traditional Way, "Damage" is now checked against Affected Block HP,  once Block HP is depleted, EMP Effects are triggered.               |                                                                                   |
| OffenseField    | Scrambling Field Effect, Damage Value is used for Severity of Effects. Effect is chosen at random from Pool, Pool includes:  Block Shutdown, Ownership Transfer, Setting Scramble. | Akin to EMP, Block HP must be "Depleted" by Effect Damage,  before effects occur. |
| NavField        | Field Effect, Damage Value is converted to Severity, interacts & dampens Gyro power & Thrust ability.                                                                              |                                                                                   |
| DotField        | Damage-Over-Time Field, Damage is applied via the Pulse System, to grids & projectiles within the Field.                                                                           |                                                                                   |
| PushField       | Reverse tractor effect, pushes away from the center of the field, AreaEffectDamage is force.                                                                                       |                                                                                   |
| PullField       | Tractor effect, pulls towards the center of the field, AreaEffectDamage is force.                                                                                                  |                                                                                   |

### Radius
* Simply a sphere of influence, set in meters(?)

### EffectStrength 
* This defines the kind of damage (or effect) that your AreaEffect will have on nearby objects
    * For ewar it applies this amount per pulse/hit
    * For non-ewar it applies this as damage per tick per entity in area of influence.
    * For radiant, 0 = use spillover from BaseDamage, otherwise use this value.

### Pulse
* Interval
    * How often in game ticks an AreaEffect will trigger (60 ticks = 1 second)
* PulseChance
    * Chance ranging from 0-100 that an entity will be hit in the pulse interval


***
## Explosions

```cs
                Explosions = new ExplosionDef
                {
                    NoVisuals = false,
                    NoSound = false,
                    NoShrapnel = false,
                    NoDeformation = false,
                    Scale = 1,
                    CustomParticle = "",
                    CustomSound = "",
                },
```

### NoShrapnel
* Keen variable, undocumented other than name, seems to disable shrapnelling, needs testing

### NoDeformation
* Keen variable, probably disables the block damage deformation



***
## Detonation

```cs
                Detonation = new DetonateDef
                {
                    DetonateOnEnd = false,
                    ArmOnlyOnHit = false,
                    DetonationDamage = 1000000,
                    DetonationRadius = 75,
                    MinArmingTime = 0,
                },
```

### DetonateOnEnd
 * Should the ammo detonate (if the projectile ends, due to hitting its target, hitting maxlifetime or reaching maxTrajectory)

### ArmOnlyOnHit 
 * Should the ammo only truly detonate when a valid hit is registered (not being shot down)

### DetonationDamage
 * Amount of damage the detonation effect should do to blocks around it

### DetonationRadius
 * Effective damage radius in meters of the detonation effect

### MinArmingTime
 * Specifies a time value, in ticks, that the projectile has to be active for before it will be armed.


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