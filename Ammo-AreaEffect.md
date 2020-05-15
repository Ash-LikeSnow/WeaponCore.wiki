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

## Explosive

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
