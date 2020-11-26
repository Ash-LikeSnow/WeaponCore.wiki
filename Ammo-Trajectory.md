# Trajectory

```cs
            Trajectory = new TrajectoryDef
            {
                Guidance = None,
                TargetLossDegree = 0f,
                TargetLossTime = 0, 
                MaxLifeTime = 0, 
                AccelPerSec = 0f,
                DesiredSpeed = 300,
                MaxTrajectory = 5000, 
                FieldTime = 0, 
                GravityMultiplier = 0f, 
                SpeedVariance = Random(start: 0, end: 0), 
                RangeVariance = Random(start: 0, end: 0), 
		MaxTrajectoryTime = 0, 
```

### Guidance
 * **None**: No guidance.
 * **Smart**: Homing projectile.
 * **Remote**: Unimplemented.
 * **TravelTo**: If the weapon has a target, fly towards that target, otherwise fly until MaxTrajectory is reached.
 * **DetectFixed**: Enables mine functionality, this one spawns and stays in a position.
 * **DetectSmart**: Enables mine functionality, this one will home in on targets.
 * **DetectTravelTo**: Enables mine functionality, this one will fly to a point and then become a fixed mine.

### TargetLossDegree
 * Treat this like a cone where your projectile can see, if the target goes outside this cone, the projectile will lose the target.
   * 0 value disables this option

### TargetLossTime
 * Amount of active ticks the projectile is allowed to not have a target.
   * 0 value disables this option

### MaxLifeTime
 * Amount of active ticks the projectile is allowed to exist for, will be removed when time is reached.

### AccelPerSec
 * Starting speed, and how much it should accelerate per second until DesiredSpeed is reached.

### DesiredSpeed
 * Max possible speed of the projectile.
   * DO NOT SET HIGHER THAN 4100 - there's a limit to speed due to the inability to detect voxel intersections accurately at higher speeds
### MaxTrajectory
 * Maximum flight range of the projectile

### FieldTime
 * A value in ticks, that causes the projectile to come to rest, spawn a field and remain for a time
   * 0 value disables this option

### GravityMultiplier
 * Influences the trajectory of the projectile downwards based on the amount of gravity present
   * 0 value disables this option

### SpeedVariance
 * Random subtraction from DesiredSpeed within the range specified.

### RangeVariance
 * Random subtraction from MaxTrajectory within the range specified.

### MaxTrajectoryTime
 * How long the weapon must fire before it reaches MaxTrajectory.
    * This is most useful for long beam weapons, as the beam will start with no length and then take the specified amount of time to reach the end, instead of immediately being full length on fire

# Smart Guidance

```cs
                Smarts = new SmartsDef
                {
                    Inaccuracy = 0f, 
                    Aggressiveness = 1f, 
                    MaxLateralThrust = 0.5, 
                    TrackingDelay = 1, 
                    MaxChaseTime = 1800, 
                    OverideTarget = true, 
                    MaxTargets = 0,
                },
```

### Inaccuracy
 * 0 is perfect, hit accuracy will be a random number of meters between 0 and this value.
   * 0 value disables this option.

### Aggressiveness
 * Controls how responsive tracking is.
    * Should not be more than 2

### MaxLateralThrust
 * Controls how sharply the trajectile may turn.
    * Range is between 0 and 1
    * Multiplied by the AccelPerSecond to determine maximum lateral acceleration

### TrackingDelay
 * How far the projectile must travel before tracking can begin.
   * Measured in Shape diameter units traveled.

### MaxChaseTime
 * How much time the projectile can spend tracking and following a target.
   * Measured in game ticks.

### OverideTarget
 * When set to true, the ammo picks its own target, does not use the target determined by the weapon itself.

### MaxTargets 
 * Number of targets allowed before despawning.
   * 0 value makes this option unlimited.

### NoTargetExpire 
 * Allows the projectile to expire without ever having a target after exceeding TargetLossTime when spawned.

### Roam
 * The projectile will roam the current area after target loss.


# Mines

```cs
                Mines = new MinesDef
                {
                    DetectRadius = 200,
                    DeCloakRadius = 100,
                    FieldTime = 0,
                    Cloak = false,
                    Persist = false,
                },
```

### DetectRadius
 * Spherical detection radius in meters, mine will trigger if a grid passes into this radius.

### DeCloakRadius
 * How close a grid/player has to be to the mine before it will become visible
   * Dependent on cloak

### FieldTime
 * A value in ticks, that causes the mine to spawn a field and remain for a time.
   * 0 value disables this option

### Cloak
 * The mine will become invisible once active

### Persist
 * The mine will remain in place after world reload, or game load.  If this is false. This mine will despawn upon reload, and won't exist after a save is loaded
