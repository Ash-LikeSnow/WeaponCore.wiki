The Turret Targeting System, or Turret AI, is what controls, & configures Turret Target priority, Block-Priority-listing, and targeting limits.

```
 Targeting = new TargetingDef  
            {
                 Threats = new[] { // Targeting List; Valid are Grids, Projectiles, Characters, Meteors, 
                    Grids,
                },
                  SubSystems = new[] { // Subsystem Basic priority system, leave only "any" to disable. Decoys are in Utility.
                    Thrust, Utility, Offense, Power, Production, Any,
                },
                ClosestFirst = true, // tries to pick closest targets first (blocks on grids, projectiles, etc...).
                IgnoreDumbProjectiles = false, // Don't fire at non-smart projectiles.
                LockedSmartOnly = false, // Only fire at smart projectiles that are locked on to parent grid.
                MinimumDiameter = 0, // 0 = unlimited, Minimum radius of threat to engage.
                MaximumDiameter = 0, // 0 = unlimited, Maximum radius of threat to engage.
                MaxTargetDistance = 0, // 0 = unlimited, Maximum target distance that targets will be automatically shot at.
                MinTargetDistance = 0, // 0 = unlimited, Min target distance that targets will be automatically shot at.
                TopTargets = 0, // 0 = unlimited, max number of top targets to randomize between.
                TopBlocks = 0, // 0 = unlimited, max number of blocks to randomize between
                StopTrackingSpeed = 0, // do not track target threats traveling faster than this speed
            },
```

The Basic Turret AI Code Block


***

## Threats

```
Threats = new[] { // Targeting List; Valid are Grids, Projectiles, Characters, Meteors, 
                    Grids,
```
Threats, are the target types, the Turret will accept, this means Grids, Characters , Projectiles, Meteors, this is also a Priority list of these types; If your Turret does not have one of these, Players will not be able to enable or disable Targeting of that Type.

You can only, in-game, as a player, disable or enable, a Target type, if the Turret, has it in this list.

Projectiles, has special connections to other lines in the targeting Code Block

Grids, include PMW, and is also used by the "Repulse" targeting mode (in-game)


***

# SubSystem Targeting

```
 SubSystems = new[] { // Subsystem Basic priority system, leave only "any" to disable. Decoys are in Utility.
                    Thrust, Utility, Offense, Power, Production, Any,
                },
```
These are the Pools, or Groups, of Block types, on a targeted Grid, that are randomized within.

In this example, Thrusters if in range, are prioritized, which then randomizes which of the thrusters in range to fire at, if no thrusters are', it moves to the next group, in this case, Utilities.

* Thrust Contains Thrusters
* Utility Contains inactivate Decoys, Cockpits, Upgrade Modules, and other minor items
* Offense Contains Weapon systems
* Power Contains Reactors, Batteries, Solar Panels, Wind Turbines, and other Power Sources & Items
* Production Contains Refineries, Assemblers, and other Production based Items
* Any, disables the Priority system, if it the only Subsystem available; It is any system, or block, in range.

Decoys, can be set, to mimic any Subsystem, at will, allowing these Decoys to add themselves to any group; **Decoys do not override targeting**, they merely add themselves to the randomized list of valid block targets in their group.



***

### Additional Targeting Refinement

```
   ClosestFirst = true, // tries to pick closest targets first (blocks on grids, projectiles, etc...). Relative to Turret itself.
                IgnoreDumbProjectiles = false, // Don't fire at non-smart projectiles. 
                LockedSmartOnly = false, // Only fire at smart projectiles that are locked on to parent grid.```

ClosestFirst, refers to closest to the Turret's position, at time of targeting, this is best used by AMS units, with MinTargetDistance.

IgnoreDumbProjectiles , refers to the targeting of Projectiles with Health (Can be shot down), that do not have any 'Smart' or Homing system.

LockedSmartOnly, refers to "Smart" type projectiles, with Homing, or other systems, assuming they have Health, that are locked onto the Parent Grid: Smart Projectiles locked onto other Grids will be ignored, if this setting is enabled.

```
  MinimumDiameter = 0, // 0 = unlimited, Minimum radius of threat to engage.  Meters of Measurement.
                MaximumDiameter = 0, // 0 = unlimited, Maximum radius of threat to engage. Meters of Measurement.
                MaxTargetDistance = 0, // 0 = unlimited, Maximum target distance that targets will be automatically shot at.
                MinTargetDistance = 0, // 0 = unlimited, Min target distance that targets will be automatically shot at.```

Target Size in Meters, as there is no small-grid & large-grid settings, these two lines are your Min & Max controls.

* To Ensure a weapon fires at anything, set to 0.
* To Ensure a weapon fires only at small targets, set a Max.
* To Ensure a weapon fires only at large targets, set a Min.

Target Distance, is relative to Turret, to prevent turrets engaging too close to themselves (to avoid rotation speed issues, grid-locking the turret into a loop of never firing), or to limit the AI From engaging targets at their Ammunition's full range (useful for longer-range Player-control, shorter-range AI weapons, or simply limiting ER-Ranged Weapons-fire)

```
 TopTargets = 0, // 0 = Randomization Disabled. Suggested 4-8. Lower Numbers are better performant.
                TopBlocks = 0, // 0 = unlimited, max number of blocks to randomize between
                StopTrackingSpeed = 0, // do not track target threats traveling faster than this speed. IE, If it moves at 10km\s, and this is set to 1k, it ain't shooting it.```

TopTargets, is the number of targets on the Turret's list, at any one time.

Top Blocks, refers to grid targets, and the number of tracked blocks per grid, to randomize between, under the SubSystem Targeting Priorities.

StopTrackingSpeed, refers to the m\s speed of the target, this is to prevent Turrets tracking Targets that they can not rotate, elevate fast enough to aim at, or targets that their projectiles are too slow to intercept. (To reduce jamming turrets onto impossible targets)



***

### Connected AI Properties

```
 AimingTolerance = 1f, // 0 - 180 firing angle , How off-Target the Weapon can fire, if AI Controlled.
                AimLeadingPrediction = Off, // Off, Basic, Accurate, Advanced -- Targeting Effectiveness, higher levels improves Turret Intelligence in leading their shots.

```
Located in ` HardPoint = new HardPointDef`, these lines, control the Turret's tolerances for aiming; a High aim tolerance, means the Weapon system will fire even if the muzzle(s) are off-target by the listed degrees.
* An 0, means that the Turret will only fire if their Muzzle(s) is directly aimed at the target with no exception.
* An value of 20, means the Turret will fire even if the muzzle is 20 degrees away from the target.

AimLeadingPrediction , is the "Skill", of the AI, in handling leading their shots on a moving target: The higher the setting, the more effective the Turret is, in handling target motion with their shots.

```    LockOnFocus = false, // System targets your Grid's locked-on target, Used  by both Turrets & other weapons.
                    SuppressFire = false, // Disables automatic fire of Turrets, useful for Gimbals.
```
Located in `   HardWare = new HardwareDef`

The LockOnFocus Line, controls if the AI will override their own target, to fire on their Parent Grid's lock-on target, while the SupressFire, disables the Turret's automatic Fire, requiring the Player to press the trigger.


```   GiveUpAfterBurst = false, //  If Turret disengages Target after firing full Burst.```
Located in `   Loading = new LoadingDef {`

This Line, tells the AI, to re-target once the Weapon's BurstCount is depleted, useful on weapons with a long travel time but quick fire rates.


***




