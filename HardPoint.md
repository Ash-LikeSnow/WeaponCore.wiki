## Snippet 

```cs
            HardPoint = new HardPointDef 
            {
                WeaponName = "My Weapon Name",
                DeviateShotAngle = 0f,
                AimingTolerance = 1f, 
                AimLeadingPrediction = Off, 
                DelayCeaseFire = 0, 
                AddToleranceToTracking = false,
```

### WeaponName
 * Weapon name that is shown in the terminal info.
 * Must be different for every weapon definition that has the same SubtypeId as another weapon.
     * For instance, each definition in a multiweapon must have a unique WeaponName.

### DeviateShotAngle
 * Every shot, deviate the accuracy by x degrees

### AimingTolerance
 * Envision a cone, this cone's diameter in x degrees dictates how far off target the weapon is allowed to start firing from.
    * Useful if you find your weapon tracking fine but waiting to fire, for no discernible reason

### AimLeadingPrediciton
 * Off - No leading, good for beam weapons.
 * Basic - Simple target leading.
 * Accurate - Accurate target leading, takes more variables into account.
 * Advanced - Like accurate but accounts for gravity and more.

### DelayCeaseFire
 * How long in ticks after firing should the weapon continue firing, useful for beams.

### AddToleranceToTracking 
 * Lets limited movement weapons target faster by letting them target at their max extents PLUS this variable
    * Weapon will still only fire once the target is within it's actual aim cone, but it lets the weapon anticipate better.