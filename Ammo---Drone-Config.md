# Background
'Drones' are essentially a projectile that moves somewhat like a missile and can spawn fragments.  They are enabled by setting Guidance = DroneAdvanced.  Their health is set and damaged by the same parameters that any other projectile uses.

## Behavior
### Flight
Drones will fly toward your selected target and orbit while shooting fragments (if enabled).  The orbit distance, added to a bounding sphere around the target, is defined by Proximity in TimedSpawns.  Fragment patterns are supported for drones.

### Strafing Attacks
If PointAtTarget=false (this applies to the fragment, not the drone itself) and PointType=direct, the drone will dive in to attack instead of orbiting while shooting.  This is equitable to the drone having a fixed weapon.  After strafing the drone will return to orbit, until it "reloads" based upon Interval or GroupSize & GroupDelay.  Aiming tolerance is set, in degrees, with DirectAimCone. 

### Drone "Consumables"
The MaxLifeTime in Trajectory determines the overall lifespan for drones.  MaxSpawns in TimedSpawns determines how many shots the drone will fire.

### Terminal Behavior
If EndOfLife or ByBlockHit area effects are set to true (IE, the drone has a warhead on board), the drone will try to crash into the target just before its max life runs out or after it reaches MaxSpawns.

If those area effects are disabled (IE, the drone doesn't have a warhead on board) then the drone will attempt to return to its parent ship just before its max life runs out, if they don't have a target, or after it reaches MaxSpawns.