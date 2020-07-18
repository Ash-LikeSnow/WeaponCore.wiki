# Ai - What your turret can do!

```cs
                Ai = new AiDef {
                    TrackTargets = false,
                    TurretAttached = false,
                    TurretController = false,
                    PrimaryTracking = false,
                    LockOnFocus = false,
                },
```

### TrackTargets
 * Enables the weapon to be aware of its surroundings, and know when targets are in range.

### TurretAttached
 * Enables turret functionality.

### TurretController
 * The turret in this WeaponDefinition has control over where other turrets aim.

### PrimaryTracking
 * The turret in this WeaponDefinition selects targets for other turrets that do not have tracking capabilities.

### LockOnFocus
 * The weapon will fire as soon as it has a solution for whatever the player is focusing.