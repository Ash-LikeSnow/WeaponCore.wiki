## Targeting - What do you want to shoot...?
```cs
         Targeting = new TargetingDef  
            {
                Threats = new[] {
                    Grids,
                },
                SubSystems = new[] {
                    Thrust, Utility, Offense, Power, Production, Any,
                },
                ClosestFirst = true,
                IgnoreDumbProjectiles = false, 
                LockedSmartOnly = false, 
                MinimumDiameter = 0, 
                MaximumDiameter = 0, 
                MaxTargetDistance = 0, 
                MinTargetDistance = 0, 
                TopTargets = 4, 
                TopBlocks = 4, 
                StopTrackingSpeed = 1000, 
            },
```

### Threats
 * Defines threat types that you weapon will pay attention to, valid types are:
    * Grids
    * Characters
    * Neutrals
    * Meteors
    * Projectiles
    * Other

### SubSystems
 * Defines what ship sub-systems the turrets can focus at a given time
 * Players can tell turrets to target a specific subsystem ingame through the terminal, based on whats on this list.
 * Valid types are:
    * Any
    * Offense
    * Utility
    * Power
    * Production
    * Thrust
    * Jumping
    * Steering

### ClosestFirst
 * The turret will try to pick the closest valid target to it first. (blocks on grids, projectiles, etc...)

### IgnoreDumbProjectiles
 * The turret will not fire at non-smart projectiles.

### LockedSmartOnly
 * The turret will only fire at smart projectiles that are locked onto the parent grid.

### MinimumDiameter / MaximumDiameter
 * Minimum and maximum radius of threat to engage.

### MinTargetDistance / MaxTargetDistance
 * Minimum / Maximum target distance that targets will be automatically shot at.

### TopTargets
 * Maximum number of top targets to randomize between.

### TopBlocks
 * Maximum number of blocks to randomize between

### StopTrackingSpeed
 * Targets travelling over this set speed will not be tracked.