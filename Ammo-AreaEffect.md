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
  - Field Effect, damage converted to Thruster-Force units, Applies Force to Grids inside Field, towards Field Center.
- **EmpField**
  - Field Effect, Damage Value is used in Non-Traditional Way, "Damage" is now checked against Affected Block HP, once Block HP is depleted, EMP Effects are triggered.
- **OffenseField**
  - Field Effect, Damage Value is used for Severity of Effects. Effect is chosen at random from Pool, Pool includes Block Shutdown, Ownership Transfer, Setting Scramble.
  - Akin to EMP, Block HP must be "Depleted" by Effect Damage, before Effecs occur.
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
  - If it is 0, it will use the original BaseDamage Value', after the aforementioned BaseDamage has depleted the block the projectile first hits.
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
