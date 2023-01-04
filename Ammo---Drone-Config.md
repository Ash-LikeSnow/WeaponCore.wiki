# Background
'Drones' are essentially a projectile that moves somewhat like a missile and can spawn fragments.  They are enabled by setting **Guidance = DroneAdvanced**.  Their health is set and damaged by the same parameters that any other projectile uses.

## Behavior
### Flight
Drones will fly toward your selected target and orbit while shooting fragments (if enabled).  The orbit distance, added to a bounding sphere around the target, is defined by **Proximity** in **TimedSpawns** for hostile targets.  Fragment patterns are supported for drones.

### Strafing Attacks
If **PointAtTarget=false** (this refers to the fragment orientation, not the drone itself), the drone will dive in to attack instead of orbiting while shooting.  This is equitable to the drone having a fixed weapon.  After strafing the drone will return to orbit, until it "reloads" based upon **Interval** or **GroupSize** & **GroupDelay**.  Aiming tolerance is set, in degrees, with **DirectAimCone**. 

### Drone "Consumables"
The **MaxLifeTime** in Trajectory determines the overall lifespan for drones.  **MaxTrajectory** will also limit the lifetime travel of a drone, so ensure it's high enough for your drone to return to base.  **MaxSpawns** in **TimedSpawns** determines how many shots the drone will fire.

### Obstacle Avoidance
If **CheckFutureIntersection = true** in Smarts, the drone will look for obstacles in its path and try to avoid them.  The **MaxSpeed** is utilized by default, but you can set your own distance in **FutureIntersectionRange**.

### Terminal Behavior
If **EndOfLife** or **ByBlockHit** area effects are set to true (IE, the drone has a warhead on board), the drone will try to crash into the target just before its max life runs out or after it reaches **MaxSpawns**.

If those area effects are disabled (IE, the drone doesn't have a warhead on board) then the drone will attempt to return to its parent ship just before its max life runs out, if they don't have a target, or after it reaches **MaxSpawns**.  30 seconds of **MaxLifeTime** are taken from your specified value and held in reserve to dock.

### Conceptual usage examples
* A drone with a warhead (EndOfLife.Enabled=true) could be armed with two (MaxSpawns=2) missiles that fire forward (PointAtTarget=false) at the target (PointType=lead) and use their own tracking to home in.  After firing those two missiles, the drone would "kamikaze" into the target to deliver the warhead.

* A drone without a warhead (EndOfLife.Enabled=false) could have a laser 'turret' onboard with no ammo limit (MaxSpawns=0) that fires at the target (PointAtTarget=true and PointType=predict or lead) as the drone orbits.  Once the drone runs low on fuel, accounting for the flight time home, (MaxLifeTime) it heads home and docks.

* A drone without a warhead (EndOfLife.Enabled=false) could have a forward facing cannon (PointAtTarget=true and PointType=direct) with 50 rounds on board (MaxSpawns=50) that strafes the target as it dives in from orbiting, once the target is aligned within 5 degrees (DirectAimCone=5).  Once the drone runs low on ammo or fuel, accounting for the flight time home, (MaxLifeTime) it heads home and docks.

## Debug Display Options

* In the weapons config, set Debug=true

* Drones will have a line drawn between them and their current target, color coded as follows:

Transit: Blue (headed towards a target, not orbiting)

Approach: Cyan (approaching orbit from Transit, ensure a smooth transition)

Kamikaze: White (final dive at a target)

Return: Yellow (on final approach to the "mothership")

Dock: Purple (last bit of docking manuever)

Strafe: Pink (diving in to shoot at target)

Escape: Red (dodging obstacle)

Orbit: Green (cruising on orbit)


* Drones will have a 10m sphere drawn around them showing their current mission:

Attack: Red 

Defend: Blue (heading home or to a friendly to defend)

ReturnToBase: Green (heading home to dock)