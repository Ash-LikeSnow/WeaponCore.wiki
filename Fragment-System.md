## Notes about Fragments

* Every fragment must be on your weapons ammo list, and should be "HardpointUsable=false"

* Keep in mind your ammos performance cost when spawned in bulk; 100 10-meter bullets is a candle, to the Bonfire of 100 Homing 20km-ranged missiles.  Ideally you should utilize beams that last 1 tick to mimic shrapnel from a shell.

* Fragments are a full ammo projectile that can do anything a normally spawned ammo can do.  This includes additional shrapnel, which must still be on the original weapons ammo list -- Do not make an Infinity Loop, you will crash yourself.
* This makes them VERY powerful. Simple use cases include multi-stage guided missiles and flak shrapnel. More advanced use cases include drones firing (see Drone setup) as well as attaching EWAR to a damage projectile in conjunction with patterns.

* Fragments should, in general, use the Energy magazine type.

## The Definition
```cs
Fragment = new FragmentDef // Formerly known as Shrapnel. Spawns specified ammo fragments on projectile death (via hit or detonation).
{
    AmmoRound = "", // AmmoRound field of the ammo to spawn.
    Fragments = 100, // Number of projectiles to spawn.
    Degrees = 15, // Cone in which to randomize direction of spawned projectiles.
    Reverse = false, // Spawn projectiles backward instead of forward.
    DropVelocity = false, // fragments will not inherit velocity from parent.
    Offset = 0f, // Offsets the fragment spawn by this amount, in meters (positive forward, negative for backwards), value is read from parent ammo type.
    Radial = 0f, // Determines starting angle for Degrees of spread above.  IE, 0 degrees and 90 radial goes perpendicular to travel path
    MaxChildren = 0, // number of maximum branches for fragments from the roots point of view, 0 is unlimited
    IgnoreArming = true, // If true, ignore ArmOnHit or MinArmingTime in EndOfLife definitions
    ArmWhenHit = false, // Setting this to true will arm the projectile when its shot by other projectiles.
    AdvOffset = Vector(x: 0, y: 0, z: 0), // advanced offsets the fragment by xyz coordinates relative to parent, value is read from fragment ammo type.
    TimedSpawns = new TimedSpawnDef // disables FragOnEnd in favor of info specified below, unless ArmWhenHit or Eol ArmOnlyOnHit is set to true then both kinds of frags are active
    {
        Enable = false, // Enables TimedSpawns mechanism
        Interval = 0, // Time between spawning fragments, in ticks, 0 means every tick, 1 means every other
        StartTime = 0, // Time delay to start spawning fragments, in ticks, of total projectile life
        MaxSpawns = 1, // Max number of fragment children to spawn
        Proximity = 1000, // Starting distance from target bounding sphere to start spawning fragments, 0 disables this feature.  No spawning outside this distance
        ParentDies = true, // Parent dies once after it spawns its last child.
        PointAtTarget = true, // Start fragment direction pointing at Target
        PointType = Predict, // Point accuracy, Direct (straight forward), Lead (always fire), Predict (only fire if it can hit)
        DirectAimCone = 0f, //Aim cone used for Direct fire, in degrees
        GroupSize = 5, // Number of spawns in each group
        GroupDelay = 120, // Delay between each group.
    },
},
```

### Examples of Radial

This is Radial=90 and Degrees=0, which produces a flat outward pattern perpendicular to the projectile trajectory.

![](https://github.com/Ash-LikeSnow/WeaponCore/blob/master/.github/radial90.jpg)


This is Radial=45 and Degrees=10, which produces a hollow cone (45 deg) and a fragment cone 10 deg thick.

![](https://github.com/Ash-LikeSnow/WeaponCore/blob/master/.github/radial30.jpg)

### TimedSpawns
(Aka proximity spawns, because naming)
When enabled, will disable fragment spawning on death and will instead try to spawn fragments when the ammo is close to its target.
* Note: This will not work properly if the ammo is not `Smart`

* Distance is calculated with respect to their target without any consideration for other blocks on the grid
* With very fast moving projectiles this will cause some variation in where exactly they trigger once inside prox distance.  Make sure your projectile isn't moving more in one tick than the proximity value!

* All time values are measured in ticks