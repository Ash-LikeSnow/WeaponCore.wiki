### Approaches

What are approaches? How do they interact with other config variables?  What problems do they solve? 

At the most basic level an "approach" is a collection of variables that allow you, the mod author, to tell the projectile how to "approach"
a desired "destination" (aka position) when certain conditions are met and what to then do once it has arrived.  I say "destination/position" and not "target" on
purpose, while the desired destination may be the "target" it often is not.  Keep in mind that approaches merely "influence" the projectiles path to
a desired position, they do not absolutely determine it.  Instead you are telling the projectile where you want it to go and through which
trajectory it should travel to get there, but ultimately you are setting the desired flight path, you are not the pilot.

Approaches are an extension of Smarts and these variables are applied ontop of, not in place of, all other config variables. This means anything
you set in other parts of the config will still influence approaches and sometimes in unexpected ways (i.e. trackingDelay or not finding a target
can delay when an approaches begins).  In a few cases approaches have variables that override/alter/extend how non-approach variables behave.

Approaches will not alter the path of a projectile until its start condition is met (and optionally maintained).  Prior to "starting" the
projectile will behave as it would have had there was no approach defined.  This is also the case once all approaches have completed. 

Approaches require you to think about projectile navigation in an abstract manner.  This is a good time to restate that you are merely "influencing" the
projectile, you are not controlling/piloting it.  The battlefield is dynamic, always changing, you are setting objectives and providing rules to follow
if certain conditions are met, nothing more.  You must also remember that although you are setting variables like positionB, positionC, elevation, lead
upDirection, forwardDirection etc... these variables merely "influence" the projectiles heading relative to its current position and velocity, they do not
represent its actual source nor destination positions, directions nor elevation.

Said another way, imagine your projectile half way between its launcher and the "target" and it is at this time that your approach "starts".  If you were
to then draw this scene out visually, you would draw three spheres representing positions which we will call "projectile current position (aka positionA)", "positionB"
and "positionC", where you only get to define the latter two.  You then define two directions, a forward direction and an up direction.  You can
also optionally set a desired "elevation" relative to the up direction and a desired "lead" relative to the forward direction, applied to the positionB and/or
positionC.  Now draw a 1 and 2 that represents the modified positionB and positionC positions (taking into account elevation, lead, and rotations).  Your
projectiles heading will by default attempt to steer to modified C position (2), or alternatively to modified B (1) if you set TrajectoryRelativeToB to true.

### Approaches = new []{},

This is the definition for all your approaches. You will only have one of these in an ammo definition. If your ammo does not use approaches then you can safely delete this wrapper and everything inside it.

-----

### new ApproachDef {},

This is the definition for each individual approach. You can have as many approaches as you need for your ammo to do what it wants. Normally, approaches will execute in order, one after the other until the end condition of the final approach is met. If the projectile is still alive when the end condition of the final approach is met, then the projectile will revert to normal Smart projectile behaviour. This usually means homing in on the target and hitting it.

-----

### Restart

Sometimes it's fine to just let your approaches run from start to finish in the order you specify. Other times, you will want to reuse some approaches to set up a "pattern" of behaviour for your projectile. An example would be a "drone" type projectile that orbits the target, occasionally turning towards the target to strafe it with guns or missiles, and then returning to orbit it again. You may want to run this multiple times and Restart is the key to that.

-----

### RestartCondition

This tells the approach what to do if the end condition is met before the start condition. For example, your approach uses DistanceToPositionC, where PositionC is the enemy target, as a start condition and EnemyTargetLoss as an end condition. If the target is destroyed and there are no more targets for the projectile then the start condition cannot be met. Then end condition can, however, be met and so RestartCondition tells the approach what to do next. The options for RestartCondition are as follows:

_**Wait**_: The default setting, this will pause the approaches.

_**MoveToPrevious**_: Go back to the approach before this one. Be careful not to get into an endlessly cycling loop.

_**MoveToNext**_: The most commononly used option, this will simply move on to the next approach.

_**ForceRestart**_: This option allows you to jump around your approach list depending on how you set up the RestartList. It's like a GOTO command.

-----

### RestartList

This is where you tell the approach where to GOTO when it reaches its end condition.

RestartList = new[] 
{
},

This is the definition for the restart "destinations", i.e. which approach you want to GOTO from here. You will have one of these in each approach.

new WeightedIdListDef
{
},

This is the definition for each "GOTO destination". What's inside this definition will define which approach you will jump to, how many times, and how often. the options to set inside the wrapper are as follows:

_**ApproachId**_: The number of the approach that you want to to jump to when restart is triggered. Remember that your first approach is number 0. A value of -1 here will disable this definition.

_**MaxRuns**_: How many times you want the approach in ApproachId to be "jumped to".

_**Weight**_= Random(X, Y): Think of this as a set of dice. All the definitions inside RestartList roll a number between X and Y whenever the restart is triggered. Whichever definition rolls the highest number, that is the ApproachId that will be jumped to.

_**EndWeightMod**_: This is a way of assigning importance to each of the three end conditions within this specific definition. If you're only using one end condition then you can leave this set to 0. If you're using two or three end conditions, however, you can use these weightings to tell the definition which of the end conditions is more important for this particular definition. If two or more end conditions are met then you can use these weightings in different definitions to assign different approaches to jump to depending on which end condition was met.

-----

### Operators and options

Because you have two start and three end conditions available to use, you will need to tell your approach how to decide whether it has in fact started or ended. You can use a variety of AND and OR operators; these work exactly as it sounds

_**CanExpireOnceStarted**_: The default is false which means the approach will run as specified until an end condition is met. If set to true, the approach can end without and end condition being met.

**ForceRestart**: If set to true, this makes the approach activate the RestartCondition as soon as the end conditions are met, even if no start conditions were met. The approach will then check what is specified in RestartCondition and take action accordingly. Set this to true to activate the RestartList and jump to another approach that may not necessarily be the next one in the sequence. If you have MoveToNext set in RestartCondition then typically you would set this to false.

-----

### Start and End Conditions

You have two Start and three End conditions, so a total of five conditions, available to control when an approach will start and when it will end. Any of the available options may be used in any of the start or end conditions but never use the same condition for more than one start or more than one end condition in the same approach.

At this point it may be helpful to understand what the three basic positions are in approaches:

_**PositionA**_: This is the current position of your projectile, so in essence your projectile is always at PositionA.

_**PositionB**_: This is the point your projectile was at when the approach started.

_**PositionC**_: This is the point that your projectile is aiming for; it could be the physical target grid but it could also be a point in space.

What the approach mechanics attempt to do is guide your projectiles from PositionB to PositionC; taking into account the various variables that you will specify later on in the approach.

The options for start and end are as follows:

* _**Ignore**_: Use this to effectively disable a start or end condition. Obviously don't use Ignore for all five conditions because then the approach will never run.

* _**DistanceFromPositionC**_: This is a <= condition, which means it will trigger when the projectile is less than or equal to the specified distance from PositionC.

* _**DistanceToPositionC**_: This is a >= condition, which means it will trigger when the projectile is greater than or equal to the specified distance from PositionC.

* _**DistanceFromPositionB**_: This is a <= condition, which means it will trigger when the projectile is less than or equal to the specified distance from PositionB.

* _**DistanceToPositionB**_: This is a >= condition, which means it will trigger when the projectile is greater than or equal to the specified distance from PositionB.

* _**DistanceFromTarget**_: This is a <= condition, which means it will trigger when the projectile is less than or equal to the specified distance from the physical target.

* _**DistanceToTarget**_: This is a >= condition, which means it will trigger when the projectile is greater than or equal to the specified distance from the physical target.

* _**DistanceFromEndTrajectory**_: NEEDS EXPLANATION

* _**DistanceToEndTrajectory**_: NEEDS EXPLANATION

* _**Lifetime**_: This is a >= condition, which means it will trigger when the projectile has been alive for a total time greater than or equal to the number specified (this is in game ticks, not seconds). MaxLifeTime specified in Trajectory is used for this option.

* _**DeadTime**_: This is a <= condition, which means it will trigger when the projectile has less a lifetime left that is less than or equal to the number specified (this is in game ticks, not seconds). MaxLifeTime specified in Trajectory is used for this option.

* _**MinTravelRequired**_: This is a >= condition, which means it will trigger when the projectile has travelled a distance, in this approach alone, greater than or equal to the specified distance (in metres).

* _**MaxTravelRequired**_: This is a <= condition, which means it will trigger when the projectile has travelled a distance, in this approach alone, less than or equal to the specified distance (in metres).

* _**Spawn**_: Triggers when the projectile spawns. If using a multi-stage vehicle then this can be used per stage spawn, not just at the initial shooting point.

* _**DesiredElevation**_: This condition will trigger when the projectile has reached the specified elevation relative to the elevation reference specified later on in the approach.

* _**NextTimedSpawn**_: This is a <= condition, which means it will trigger when the projectile's next timed fragment spawn is due to happen in a time less than or equal to the time specified (this is in game ticks, not seconds).

* _**SinceTimedSpawn**_: This is a >= condition, which means it will trigger when the projectile's last timed fragment spawn happened in a time greater than or equal to the time specified (this is in game ticks, not seconds). Useful for checking out of ammo.

* _**RelativeLifetime**_: This is a >= condition, which means it will trigger when the projectile has been in this approach for a time greater than or equal to the time specified (this is in game ticks, not seconds).

* _**RelativeDeadTime**_: NEEDS EXPLANATION

* _**RelativeSpawns**_: This is a >= condition, which means it will trigger when the projectile has spawned a number of timed fragment spawns greater than or equal to the specified number.

* _**EnemyTargetLoss**_: This is a >= condition, which means it will trigger when the projectile has had no target for a time greater than or equal to the time specified (this is in game ticks, not seconds).

* _**RelativeHealthLost**_: This is a >= condition, which means it will trigger when the projectile has taken damage greater than or equal to the specified number. The Health specified at the start of the ammo definition is used for this condition.

* _**HealthRemaining**_: This is a <= condition, which means it will trigger when the projectile has health less than or equal to the specified number. The Health specified at the start of the ammo definition is used for this condition.

These conditions may be used in many different combinations, in conjunction with Operators, as options in the following variables:

_**StartCondition1**_
_**StartCondition2**_
_**EndCondition1**_
_**EndCondition2**_
_**EndCondition3**_

Once the conditions have been set, values need to be assigned to each one so that the approach can decide when conditions are met. All distance values are in metres and all time values are in game ticks (60 ticks per second). Values are entered into:

_**Start1Value**_
_**Start2Value**_
_**End1Value**_
_**End2Value**_
_**End3Value**_

-----

### Events

There are two special events in each approach that can be used. They are:

_**StartEvent**_: A trigger when the approach starts.

_**EndEvent**_: A trigger when the approach ends.

A number of different special actions can be assigned to each of these events as follows:

* _**DoNothing**_: Does nothing; this is the default.

* _**EndProjectile**_: Despawns the projectile; does not trigger end of life AOE. 

* _**EndProjectileOnRestart**_: Despawns the projectile if Restart is triggered.

* _**StorePositionA**_: Stores the current position of the projectile.

* _**StorePositionB**_: Stores the position the projectile was at when the approach started.

* _**StorePositionC**_: Stores the position the projectile was at when the approach ended.

* _**Refund**_: Refunds heat to the weapon (reduces weapon heat) by the amount specified in HeatRefund and / or refunds a reload if MaxReloads is specified in the weapon.cs file.

It makes sense to use StorePositionB with StartEvent and StorePositionC with EndEvent.

-----

### Reference Points

When flying an approach, the projectile needs to know which way is up, which way is forward and where to measure elevation from. This is less important in space but still needs to be specified.

Forward is specified as follows:

* _**ForwardElevationDirection**_: Forward is defined relative to the elevation reference.
* _**ForwardRelativeToBlock**_: The forward direction of the block the projectile originated from. This is not updated if the block position changes.
* _**ForwardRelativeToShooter**_: The forward direction of the block the projectile originated from. This is updated if the block position changes.
* _**ForwardRelativeToGravity**_: The pull of gravity (if any) defines the forward direction. Will not work in artificial gravity.
* _**ForwardTargetDirection**_: The direction the target is travelling defines forward. This could be constantly changing and may therefore produce odd results.
* _**ForwardTargetVelocity**_: The velocity of the target defines forward. This could be constantly changing and may therefore produce odd results.
* _**ForwardStoredStartPosition**_: If a start position was saved at StartEvent then forward can be oriented to it. This position is absolute and will not update if the launcher's position changes.
* _**ForwardStoredEndPosition**_: If an end position was saved at EndEvent then forward can be oriented to it. This position is absolute and will not update if the launcher's position changes.
* _**ForwardStoredStartLocalPosition**_: If a local start position was saved at StartEvent then forward can be oriented to it. This position is relative and will update if the launcher's position changes.
* _**ForwardStoredEndLocalPosition**_: If a local end position was saved at EndEvent then forward can be oriented to it. This position is relative and will update if the launcher's position changes.
* _**ForwardOriginDirection**_: Orients forward to whatever the forward direction was at the time of the projectile's origin (may be different if multi-stage is used).

Up is speciified in much the same way:

* _**UpRelativeToBlock**_: The up direction of the block the projectile originated from. This is not updated if the block position changes.
* _**UpRelativeToShooter**_: The up direction of the block the projectile originated from. This is updated if the block position changes.
* _**UpRelativeToGravity**_: The pull of gravity (if any) defines the up direction. Will not work in artificial gravity.
* _**UpTargetDirection**_: The direction the target is travelling defines up. This could be constantly changing and may therefore produce odd results.
* _**UpTargetVelocity**_: The velocity of the target defines forward. This could be constantly changing and may therefore produce odd results.
* _**UpStoredStartPosition**_: If a start position was saved at StartEvent then up can be oriented to it. This position is absolute and will not update if the launcher's position changes.
* _**UpStoredEndPosition**_: If an end position was saved at EndEvent then up can be oriented to it. This position is absolute and will not update if the launcher's position changes.
* _**UpStoredStartLocalPosition**_: If a local start position was saved at StartEvent then up can be oriented to it. This position is relative and will update if the launcher's position changes.
* _**UpStoredEndLocalPosition**_: If a local end position was saved at EndEvent then up can be oriented to it. This position is relative and will update if the launcher's position changes.
* _**UpOriginDirection**_: Orients up to whatever the up direction was at the time of the projectile's origin (may be different if multi-stage is used).
* _**UpElevationDirection**_: Up is defined relative to the elevation reference.

PositionB, PositionC and Elevation can all be specified using the same set of options as follows:

* _**Origin**_: Where the projectile originated from. If using multi-stage projectiles this may not be the shooter block.
* _**Shooter**_: The actual weapon that fired the projectile. This position is updated if the shooter moves.
* _**Target**_: The actual physical grid target.
* _**Surface**_: Typically the surface of a planet.
* _**MidPoint**_: A point half way between PositionB and PositionC.
* _**PositionA**_: The projectile's current position.
* _**Nothing**_: Don't use any reference. Elevation should be set to this in space.
* _**StoredStartPosition**_: The position stored at the start of the approach by StartEvent. This position is absolute and will not update if the launcher's position changes.
* _**StoredEndPosition**_: The position stored at the end of the approach by EndEvent. This position is absolute and will not update if the launcher's position changes.
* _**StoredStartLocalPosition**_: The local position stored at the start of the approach by StartEvent. This position is relative and will update if the launcher's position changes.
* _**StoredEndLocalPosition**_: The local position stored at the end of the approach by EndEvent. This position is relative and will update if the launcher's position changes.

-----

### Updates

There are a number of variables that can be configured to adjust the reference points during an approach.

_**AdjustForward**_: Whether to adjust the forward direction during the approach.

_**AdjustUp**_: Whether to adjust the up direction during the approach.

_**AdjustPositionB**_: Whether to adjust the approach's start position over time.

_**AdjustPositionC**_: Whether to adjust the approach's end position over time.

_**LeadRotateElevatePositionB**_: Will change PositionB by adding lead distance, rotation and elevation to it.

_**LeadRotateElevatePositionC**_: Will change PositionC by adding lead distance, rotation and elevation to it.

_**TrajectoryRelativeToB**_: Temporarily change the projectile's trajectory to be relative to PositionB if A is closer to B than C.

_**ElevationRelativeToC**_: Temporarily change the projectile's elevation to be relative to PositionC if A is closer to C than B.

-----

### Tweaks

These options will allow you to alter the behaviour of the projectile on a per-approach basis as follows:

_**AngleOffset**_: This will change the up and forward directions for this approach. A one time only adjustment between 0 and 1. Start by using small values such as 0.2 as large values can have unpredictable results, especially when orbiting.

_**AngleVariance**_: Set a random variance for the AngleOffset; again start with small values such as 0.1 and adjust as necessary.

_**ElevationTolerance**_: If elevation is set as a start or end condition, then this number will increase the margin around the elevation where the approach will consider the condition met.

_**TrackingDistance**_: How far the projectile will travel before turning to fly from PositionB to PositionC.

_**DesiredElevation**_: How far above the specified elevation reference you want your projectile to fly duing this approach.

-----

### Storage Values

Each approach is capable of storing two positions. One can be stored at the start and one can be stored at the end. While the most obvious use case may seem like storing start and end positions, there are other options that are available as well. These stored positions can then be accessed by any other approach and this section is used to specify that as follows:

_**StoredStartId**_: Which approach did you store a position using StartEvent. Remember, the first approach is 0 (zero).

_**StoredEndId**_: Which approach did you store a position using EndEvent.

_**StoredStartType**_: What type of position was stored at StartEvent. This uses the same list of values as PositionB / PositionC / Elevation and could be fixed position or a local position which will update.

_**StoredEndType**_: What type of position was stored at EndEvent, using the same list as StoredStartType.

-----

### Leading Behavior

_**LeadDistance**_: This will alter PositionC by the specified number of metres in the forward direction.

_**PushLeadByTravelDistance**_: As the projectile travels, the lead point will move further proportional to the distance travelled.

-----

### Speed / Acceleration Modifiers

This section allows you to modify the speed and acceleration values of the projectile on a per-approach basis. This is very useful when constructing "drones" or terminal stages.

_**AccelMulti**_: Multiply your projectile's acceleration by this value. Values smaller than 1 will decrease acceleration.

_**DeAccelMulti**_: Multiply your projectile's deacceleration by this value. Values smaller than 1 will decrease acceleration.

_**TotalAccelMulti**_: Multiply your projectile's total acceleration by this value. Values smaller than 1 will decrease acceleration.

_**SpeedCapMulti**_: Multiply your projectile's speed by this value. Values smaller than 1 will decrease speed.

Any changes to acceleration will also have the effect of changing the turning characteristics of your projectile.

-----

### Orbit Control

Here you can tell the projectile to orbit PositionC at a given distance. That distance can be varied "randomly" using offsets. Be careful making the offsets too large as this could have unintended side effects, especially if the orbit radius is small.

_**Orbit**_: A simple boolean to instruct the projectile to orbit PositionC.

_**OrbitRadius**_: How far away from PositionC to orbit.

_**OffsetMinRadius**_: The minimum amount to offset the orbit by.

_**OffsetMaxRadius**_: The maximum amount to offset the orbit by.

_**OffsetTime**_: How often to change the orbit offset.

-----

### Other Variables

Here are the miscellaneous settings that don't really fit anywhere else but can have a big impact on your projectile's performance.

**_NoTimedSpawns_**: If your projectile used timed fragment spawns, for example a "drone" with guns, then you can set this to false to tell it not to shoot in this approach, or true if you want it to shoot.

_**DisableAvoidance**_: If you want the projectile to stop actively trying to avoid the target or home grid. Useful for recovery and docking of "drones", otherwise leave as false.

_**IgnoreAntiSmart**_: If true, will make your projectile ignore countremeasures that would otherwise attempt to change your projectile's target. Again, for simulating piloted fighter craft you can set this to true.

_**HeatRefund**_: How much heat to refund (subtract) from the firing weapon if Refund was specified in StartEvent or EndEvent.

_**ReloadRefund**_: If Refund was specified in StartEvent or EndEvent, then use this boolean to subtract one reload from the running reload counter. Related to MaxReload in the weapon.cs file.

_**ToggleIngoreVoxels**_: Swap the IgnoreVoxels value set earlier in the ammo defintion. If it was set to true, then setting this to true as well will make IgnoreVoxels false for this approach only.

_**SelfAvoidance**_: Setting this to true will make the projectile try its best to not fly into its parent grid. Set to false for recovery and docking procedures.

_**TargetAvoidance**_: Setting this to true will make the projectile actively avoid flying into the target. Again, set to false for recovery and docking procedures.

_**SelfPhasing**_: If set to true, the projectile will phase through the parent grid. Use this whenever you like but consider the realism aspect; best used on launch and docking of "fighter craft" or "drones".

_**SwapNavigationType**_: Switches between ProNav and ZeroEffort depending on what was set in Smarts -> AltNavigation. Generally you should use ProNav but some precise maneuvers like launch and docking may benefit from ZeroEffort.

-----

### Alternate Particles

These work exactly the same as the default particle for the projectile that you will specify further down in the ammo definition. What these do, however, is allow you to change that default particle on a per-approach basis. This means that you could specify different exhaust colors / sizes for different approaches. For example, a missile could have a long smoke filled exhaust plume at launch and then a smaller, hotter exhaust plume in a later approach stage.

StartParticle is a further option for customising your projectile. This is a particle that will spawn when the approach begins. A use case for this could be the separation of a rocket's second stage from its first stage. In addition to a different exhaust plume you could also specify a quick "explosion" type particle to further embellish the splitting of the two stages.

-----

### Alternate Models

_**AlternateModel**_: Allows you to specify a different MWM model for use in this stage. A good example of this would be a "fighter craft" that has fired its missiles and is returning home. A model with empty underwing pylons could be used for this and subsequent approaches. It's the little details that count.

_**AlternateSound**_: This could be a different travel sound to use for this stage, or even a once off "shot" sound for a short stage like booster separation.

_**ModelRotateTime**_: This is a time, in game ticks, during the which the model will visually rotate to face the target. This does not change the trajectory of the projectile, only its visual orientation. Using this, you can set up satrfing maneuvers while orbiting a ship for example. If you set it to 0 then no rotation will take place. If you set it to 1, the projectile will instantly snap to face the target. This can look a little jarring so a value of around 30 - 60 is recommended, depending on the size of the projectile and the effect you're trying to achieve. If you have two successive approaches that both require the projectile to face the target, then the second approach should have a ModelRotateTime that is smaller than the first one. That way, the approach considers that the second turn to target has already been achieved and will not try to turn it again. Once the approaches with positive ModelRotateTime(s) are complete the model will turn back to point in its original direction. It will do so using the longest time specified when turning towards the target in previous approaches.

-----