This is a much more in depth and configurable system which allows for multiple lines, trails, and even individual tris/quads to be drawn in any orientation relative to the projectile. Performance wise this has slightly more overhead than the current system for a line/a trail, but allows for simplistic distance-based LODs to be setup along with cutting trail billboard counts down using `DelayBetweenSpawns`.

Note that this system is not tested and is likely not compatible with beams.

This system can be used with the previous `LineDef` without issue, and you may want to use both in certain scenarios as the new system lacks width/color random variance currently.
(the two systems are completely separate implementation-wise)

A note about these: It is VERY easy to make a projectile spawn hundreds of billboards per projectile, which adds up VERY quickly. Lines/Trails have `DelayBetweenSpawns` in order cut down these and its very recommended that you use them (w/ trails at least - lines are designed to be rendered each frame but only once).

## Header
***

```cs
AdvancedLines = new AdvBillboardsDef // This is only for when you need multiple trails, lines, and/or need them offsetted, or if your trail needs to be super long and you don't want 1000 billboards.
{                                    // 99% of the time this is not needed and should be removed
    Enable = false, // No effect for beam weapons
    UseModelRotation = false, // If true, and if the projectile has a model defined, then use that model's world matrix for use here rather than velocity for forwards and origin up for up
                              // (aka. orient the offset vectors to the projectile's model rather than velocity)
	AdvLines = new[]
	{
		... //(each line definition here separated by a comma)
	},
	AdvTrails = new[]
	{
	    ... //(your trail definitions here)
	},
	Billboards = new[]
	{
		... //(put all billboard definitions here)
	},
}
```
This is the header of the Advanced Billboards section, and has two variables, which affect all definitions in it:
- `Enable` toggles whether this definition is enabled, similar to other `Enable` bools. If you want to use this system, set it to true.
- `UseModelRotation` toggles whether the offsets in subsequent definitions are oriented relative to projectile velocity/origin up (false), or the projectile's model (true). Unless you have a model with proper orientation (on ex. drones), it is advised to keep this false. 
- `AdvLines/AdvTrails/Billboards = new` is mainly boilerplate, and is where you put each respective definition as you can have many of each.
## Lines
***
A Line definition:
```cs
new Line
{
    P0 = Vector(x: 0f, y: 0f, z: 0f), // Start of the line
    P0RandomOffset = 0f, // Applies a random offset to the start position in any direction up to this amount
    P1 = Vector(x: 0f, y: 0f, z: 0f), // End of the line
    P1RandomOffset = 0f, // Applies a random offset to the end positon in any direction up to this amount

    Color = Color(red: 1f, green: 1f, blue: 1f, alpha: 1f), // Color of the line
    FactionColor = DontUse,
    // FactionColor Options:
    // DontUse - uses the defined Color
    // Foreground - uses the user defined Icon Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
    // Background - uses the user defined Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
    // For Foreground/Background as an example, lets say we're using foreground and the user faction has a hue of 191°H 100%S, 71%V (cyan-ish (#0094b6)).
    // Converted to a color here that would be 0R, 0.580G, 0.714B, 1A --> 0R, 58.0G, 71.4B, 1A
    // If the color you defined is 500R, 0.5G, 2B, 0.05A, then the new color would be 0*500R, 58.0*0.5G, 71.4*2B, 1*0.05A = 0R, 29.0G, 142.8B, 0.05A
    // This is different to how standard lines do it, they just do the multiply by 100 step, and is done so you can scale down/up colors
    BlendType = Standard,
    // BlendType Options:
    // Standard
    // AdditiveBottom
    // AdditiveTop
    // LDR
    // PostPP
    // SDR
    Materials = new[] { // Material texture of the given line. WeaponLaser, ProjectileTrailLine, WarpBubble, etc. Progresses from top to bottom every time a new line is generated
        "ProjectileTrailLine",
    }, 
    Width = 1f, // Width in arbitrary keen™ units

    WidthFade = true, // If true, will lerp Width to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
    ColorFade = false, // If true, will lerp Color to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
    VelocityInheritence = 0f, // If not zero, the line will inherit that velocity multiplied by this amount
    AlwaysDraw = false,  // If true, prevents this tracer from being culled. Only use if you have a reason too (very individual lines)! Position used to test is midpoint of each segment
    
    MinViewDistance = 0f, // If greater than zero, then the line will not be spawned, if the distance between the current camera position and the PROJECTILE position is less than this
    MaxViewDistance = 0f, // If greater than zero, then the line will not be spawned, if the distance between the current camera position and the PROJECTILE position is greater than this
    // Spawning means that the line will be processed as if it were to be drawn. If its not spawned then it will never appear
    // (ie. if a TimeRendered = 120 line isn't spawned then it will never appear. If it is just offscreen culled then looking back will be as if it was always there)
    // You can use these to make a crude LOD system
    DelayBetweenSpawns = 0, // Number of ticks between each billboard being drawn. 0 means every tick, 1 means every other, etc.
	DelayBetweenSpawnsOffset = 0, // Offset the delay between spawns counter by this amount.
                              // For example, if DelayBetweenSpawns = 2. in ticks normally would Spawn, Skip, Skip, Spawn, etc.
                              // If DelayBetweenSpawnsOffset = 1 then in ticks it wouldbe Skip, Skip, Spawn, Skip, Skip, Spawn, etc.
                              // If DelayBetweenSpawnsOffset = 2 then in ticks it wouldbe Skip, Spawn, Skip, Skip, Spawn, Skip, etc.
    TimeRendered = 1, // In Ticks. 1 = 1 line generated per projectile, 33 is 33 lines drawn per projectile per line. Keep this number low. If this is zero it defaults to 1

    OnlyDrawIfAccelerationAligned = false, // If true, then the line will only be drawn/spawned if the projectile's acceleration dotted with the line direction is above the below value (P1 - P0)
    AccelerationDotReq = 0f, // Only used if above is true. This will define the required dot product value. Note that neither acceleration or the line length is normalized beforehand!
    LengthAffectedByAccelAlignment = false, // If true, then P1 will be scaled down to P0 based off of the absolute value of the acceleration dot product
                                            // Distance from P0-P1 will be the maximum length drawn, and for the dot product the line direction will be normalized for the dot product as well.
                                            // This will also scale width accordingly
    AccelAccountForGrav = false, // If true, then the acceleration vector will be as if the projectile was also countering gravity.
                                 
    AccelerationSizeMultiplier = 1f, // This multiplies acceleration length accordingly. This value MUST be nonzero
    // All of these acceleration settings are designed to be used for thrusters on drones/missiles if you couldn't tell

    RotateSpeed = 0, // Rotates the definition's positions around the Z axis (forward) counter clock wise by this amount in degrees per second.
},
```
### When To Spawn
- Spawning is different from culling. If a line is never spawned then it will never be rendered, while a culled line is one already spawned that just isn't on screen.
	- `AlwaysDraw = true` will mean that lines are not culled. As this usually has a minor effect on visuals keep it `false` unless you absolutely need to.
- If `DelayBetweenSpawns` is greater than zero, then a line will only spawn that many ticks after a previous spawn. For 1, it would spawn a line every other tick, 2 would be 1 every 3, etc. This is useful to cut down the number of billboards.
- If `DelayBetweenSpawnsOffset` is greater than zero, then it will offset the `DelayBetweenSpawns` counter by this amount.
	- For example, if DelayBetweenSpawns = 2. in ticks normally would Spawn, Skip, Skip, Spawn, etc.
	- If DelayBetweenSpawnsOffset = 1 then in ticks it wouldbe Skip, Skip, Spawn, Skip, Skip, Spawn, etc.
	- If DelayBetweenSpawnsOffset = 2 then in ticks it wouldbe Skip, Spawn, Skip, Skip, Spawn, Skip, etc.
- `MinViewDistance`/`MaxViewDistance` will, if nonzero, specify the minimum/maximum distances required to spawn lines from the camera to the PROJECTILE, not the line itself.
- `OnlyDrawIfAccelerationAligned`, `AccelerationDotReq`, `LengthAffectedByAccelAlignment`, `AccelAccountForGrav`, and `AccelerationSizeMultiplier` are various settings allowing for "thrusters" essentially to be rendered on the projectile.
	- Direction is based off of `P1 - P0`. In other words, its the direction from `P0` to `P1`
	- `OnlyDrawIfAccelerationAligned` enables this behavior.
	- `AccelerationSizeMultiplier` will multiply the input acceleration in the calculation by this amount. If you for example a thruster facing opposite of acceleration to fire then set this negative. This affects `LengthAffectedByAccelAlignment` and can be used to scale it up/down for different "sized" thrusters for example.
	- `AccelAccountForGrav` will add gravity to the acceleration as if the projectile was fighting gravity. Ie. if its going straight on a planet, then the perceived acceleration for this will be straight up.
		- Note that this gravity is scaled by the multiplier in `TrajectoryDef`. If that value is zero this will do nothing!
	- `AccelerationDotReq` determines how "aligned/not aligned" the line must be to acceleration.
		- Internally, the calculation is `(Acceleration Vector * LengthAffectedByAccelAlignment) dot P1 - P0` to get the dot product.
		- In case you don't know what the dot product is, `A dot B = length(A) * length(B) * cos(angle between A and B)`
			- This gives a positive value if A and B are within 90° of each other (aligned), a negative value if greater than 90°, and 0° if they are exactly 90° apart.
		- Generally, good values are ±1e-5 (very small)
	- `LengthAffectedByAccelAlignment` will, if true, modify the length/width of the line based off the dot product as well.
		- Length is capped at the distance between the two points, and is calculated by being the absolute value of the dot product.
		- In the dot product calculation, this will also normalize `P1 - P0` (set its length to 1). This will result in smaller (absolute value wise) values.
	- For example, a forwards facing main thruster for a missile could have a `P0 = Vector(0,0,0)` and `P1 = Vector(0,0,30)`, `OnlyDrawIfAccelerationAligned = true`, `AccelerationDotReq = 0`, `LengthAffectedByAccelAlignment = true`, `AccelAccountForGrav = true`, `AccelerationSizeMultiplier = 10`, while the side thrusters would have a smaller `AccelerationSizeMultiplier`, and their `P1`s could be offset in the X and/or Y as opposed to Z in all different directions. (+X, -X, +Y, -Y at 15m offset for example) 


### Positioning your line
- Each line is defined via two points relative to the projectile, `P0` (start) and `P1` (end).
- Each point within a line can be randomly offset (`P0RandomOffset`, `P1RandomOffset`), which, when a new line is generated will offset that point in any direction up to that amount.
- These points can be rotated around the forward direction CCW by setting `RotateSpeed` to a nonzero value in degrees per second.
- `VelocityInheritence` defines how much of the velocity this line will inherit from the projectile at the time of spawning. 0 means the line will not move, 1 means it will move with the projectile, and -1 means it will move opposite how the projectile was at the time of spawning. This of course has no effect if the line is only rendered for a single tick.

### How your line looks/lasts
- `TimeRendered` is how many ticks the line stays around. Most use cases of lines keep this as 1, and this value can become a source of lag quickly if higher.
- `Color` defines the color of your line. `0-1` inclusive is the normal color range, while values greater than 1 result in bloom. Alpha channel however should be strictly between `0-1` inclusive.
- `FactionColor` allows you to (partially) override the color with that of the ammo's block's owner's faction.
	- `DontUse` turns this feature off
	- `Foreground` uses the user defined Icon Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
	- `Background` uses the user defined Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
	- If this is used, note that the faction color is modified! It is first multiplied by 100 and then componentwise multiplied by the color you've defined.
		- Ex. `Foreground`  and the user faction has a hue of `191°H 100%S, 71%V` (cyan-ish (`#0094b6`)) as their icon hue.
		-  Converted to a color here that would be `0R, 0.580G, 0.714B, 1A --> 0R, 58.0G, 71.4B, 1A`
		- If the color you defined is `500R, 0.5G, 2B, 0.05A`, then the new color would be `0*500R, 58.0*0.5G, 71.4*2B, 1*0.05A = 0R, 29.0G, 142.8B, 0.05A`
- `Width` is how wide the line is visually, in arbitrary keen™ units. Eyeball it.
- `WidthFade` will, if true, lerp `Width` down to 0 the longer the line stays around, with it reaching 0 when the line reaches `TimeRendered`
- ColorFade will, if true, lerp `Color` down to `0R, 0G, 0B, 0A` the longer the line stays around, with it reaching that value when the line reaches `TimeRendered`. Color proportions remain the same.
- `Materials` is a list of textures. These will be used in order from top to bottom, and will be iterated on whenever a line would spawn based off of `DelayBetweenSpawns`. Ie. it will still iterate if the line isn't rendered due to acceleration, but will only iterate once throughout each spawn cycle.
	- There are no settings to change the order:
		- If for example you want them to iterate top to bottom then to top, just copy the list, reverse it, and then append that list onto the original
		- If you would like it randomize, then pre-randomize it.
## Trails
***
```cs

A trail definition:
```cs
new Trail
    {
        P0 = Vector(x: 0f, y: 0f, z: 0f), // Offset from projectile center
        P0RandomOffset = 0f, // Applies a random offset to the start position in any direction up to this amount. Note that trails will be contiguous, so any offset from last tick will be kept the same

        Color = Color(red: 1f, green: 1f, blue: 1f, alpha: 1f),  // Color of the trail
        FactionColor = DontUse,
        // FactionColor Options:
        // DontUse - uses the defined Color
        // Foreground - uses the user defined Icon Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
        // Background - uses the user defined Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
        // For Foreground/Background as an example, lets say we're using foreground and the user faction has a hue of 191°H 100%S, 71%V (cyan-ish (#0094b6)).
        // Converted to a color here that would be 0, 0.580, 0.714, 1 --> 0, 58.0, 71.4, 1
        // If the color you defined is 500, 0.5, 2, 0.05, then the new color would be 0*500, 58.0*0.5, 71.4*2, 1*0.05 = 0, 29.0, 142.8, 0.05
        // This is different to how standard lines do it, they just do the multiply by 100 step, and is done so you can scale down/up colors
        BlendType = Standard,
        // BlendType Options:
        // Standard
        // AdditiveBottom
        // AdditiveTop
        // LDR
        // PostPP
        // SDR
        Materials = new[] { // Material texture of the given line. WeaponLaser, ProjectileTrailLine, WarpBubble, etc. Progresses from top to bottom every time a new line is generated
            "WeaponLaser",
        },
        Width = 1f, // Width in arbitrary keen™ units

        WidthFade = true, // If true, will lerp Width to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
        ColorFade = false, // If true, will lerp Color to 0R, 0G, 0B, 0A as time approaches TimeRendered. Does nothing for TimeRendered = 1
        AlwaysDraw = false,  // If true, prevents this tracer from being culled. Only use if you have a reason too (very individual lines)! Position used to test is midpoint of each segment.
                             // If you're using this because `DelayBetweenSpawns` is large, reduce `DelayBetweenSpawns` over setting this to true.
        
        MinViewDistance = 0f, // If greater than zero, then the current trail line will not be spawned, if the distance between the current camera position and the PROJECTILE position is less than this
        MaxViewDistance = 0f, // If greater than zero, then the  current trail line will not be spawned, if the distance between the current camera position and the PROJECTILE position is greater than this
        // Spawning means that the line will be processed as if it were to be drawn. If its not spawned then it will never appear
        // (ie. if a TimeRendered = 120 line isn't spawned then it will never appear. If it is just offscreen culled then looking back will be as if it was always there)
        // You can use these to make a crude LOD system
        DelayBetweenSpawns = 1, // Number of ticks between a new line being drawn. 0 means every tick, 1 means every other, etc.
                                // When a new line is not being drawn, the previous trail line will be extended to the new projectile position
                                // Use when possible, especially for unguided projectiles with straight trails
                                // For best results, keep DelayBetweenSpawns + 1 a clean multiple of TimeRendered (in this case a value of 1+1=2 divides 10 evenly into 5 lines
        DelayBetweenSpawnsOffset = 0, // Offset the delay between spawns counter by this amount.
                              // For example, if DelayBetweenSpawns = 2. in ticks normally would Spawn, Skip, Skip, Spawn, etc.
                              // If DelayBetweenSpawnsOffset = 1 then in ticks it wouldbe Skip, Skip, Spawn, Skip, Skip, Spawn, etc.
                              // If DelayBetweenSpawnsOffset = 2 then in ticks it wouldbe Skip, Spawn, Skip, Skip, Spawn, Skip, etc.
        
        TimeRendered = 10, // In Ticks. 1 = 1 line generated per projectile, 33 is 33 lines drawn per projectile per trail. Keep this number low, although it can be offset with DelayBetweenSpawns. If this is zero it defaults to 1

        RotateSpeed = 0f, // Rotates the definition's positions around the Z axis (forward) counter clock wise by this amount in degrees per second.
        
    }
```
All of these settings are present in a `Line` definition, and are functionally identical. As such I will only note the differences between a line and a trail here.
- Unlike a line, a `Trail` is only defined by one point, `P0`. Individual lines are then drawn between each `P0` relative to the projectile at differing points in time, and so often look better than long lines if you're trying to use them as such.
- Two trail spawns separated by `DelayBetweenSpawns` will connect to each other, which means that `DelayBetweenSpawns` can be used to make very long trails have almost no performance cost.

I (Nerd) will personally recommend using these over the old trail definition for lag purposes because `DelayBetweenSpawns` exists.

## Billboards
***
A billboard definition:
```cs
new Billboard
{
    // Positions of the quad corners relative to the projectile
    // If you want a triangle instead of a quad, set P3 equal to P2. This is a performance optimization.
    P0 = Vector(x: 0f, y: 0f, z: 0f),
    P1 = Vector(x: 0f, y: 0f, z: 0f),
    P2 = Vector(x: 0f, y: 0f, z: 0f),
    P3 = Vector(x: 0f, y: 0f, z: 0f),

    Color = Color(red: 1f, green: 1f, blue: 1f, alpha: 1f), // Color of the billboard
    FactionColor = DontUse,
    // FactionColor Options:
    // DontUse - uses the defined Color
    // Foreground - uses the user defined Icon Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
    // Background - uses the user defined Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
    // For Foreground/Background as an example, lets say we're using foreground and the user faction has a hue of 191°H 100%S, 71%V (cyan-ish (#0094b6)).
    // Converted to a color here that would be 0R, 0.580G, 0.714B, 1A * 100 --> 0R, 58.0G, 71.4B, 1A
    // If the color you defined is 500R, 0.5G, 2B, 0.05A, then the new color would be 0*500R, 58.0*0.5G, 71.4*2B, 1*0.05A = 0R, 29.0G, 142.8B, 0.05A
    // This is different to how standard lines do it, they just do the multiply by 100 step, and is done to enable scaling up/down color channels
    BlendType = Standard,
    // BlendType Options:
    // Standards
    // AdditiveBottom
    // AdditiveTop
    // LDR
    // PostPP
    // SDR
    Materials = new[] { // Material texture of the given billboard. Progresses from top to bottom
        "MaterialSquare",
    },

    DelayBetweenSpawns = 0, // Number of ticks between each billboard being drawn. 0 means every tick, 1 means every other, etc.
    DelayBetweenSpawnsOffset = 0, // Offset the delay between spawns counter by this amount.
                                  // For example, if DelayBetweenSpawns = 2. in ticks normally would Spawn, Skip, Skip, Spawn, etc.
                                  // If DelayBetweenSpawnsOffset = 1 then in ticks it wouldbe Skip, Skip, Spawn, Skip, Skip, Spawn, etc.
                                  // If DelayBetweenSpawnsOffset = 2 then in ticks it wouldbe Skip, Spawn, Skip, Skip, Spawn, Skip, etc.

    MinViewDistance = 0f, // If greater than zero, then the billboard will not be drawn, if the distance between the current camera position and the PROJECTILE position is less than this
    MaxViewDistance = 0f, // If greater than zero, then the billboard will not be drawn, if the distance between the current camera position and the PROJECTILE position is greater than this
    // You can use these to make a crude LOD system

    RotateSpeed = 0f, // Rotates the definition's positions around the Z axis (forward) counter clock wise by this amount in degrees per second.
}
```
Compared to a line or trail, there are far less settings. This is because billboards don't (currently) support `TimeRendered` and all the settings that rely on it, and rather than only rendered where they are specified (rotation included) without fading. They also do not support randomizing their positions for the same reason.
	Note that `DelayBetweenSpawns`/`DelayBetweenSpawnsOffset` is still here. You can use this to make keyframes.

Think of a billboard as a triangle or as a quad (depending on P3), that you are placing on the projectile.

`P0 - P3` defines the vertices of that triangle or quad - A triangle uses `P0-P2` with `P3 = P2` (VALUE WISE) while a quad uses all 4.

The rest of the settings are functionally identical to their counterparts in `Line`/`Trail`.

## Examples
***

One example of this in use is:

https://github.com/user-attachments/assets/75f18cbd-42ab-4bb5-a06e-b093d02e5f6f

A battle like this, with very long (120 tick trail drones/88 tick trail missiles) trails and ~100 drones & many missiles only peaks at ~3k billboards up close, and only ~1k far away due to setting `DelayBetweenSpawns` to 3 only rendered up close, and a separate trail w/ a higher `DelayBetweenSpawns` value only rendered far away. Something like this would previously take like 15k billboards with the old system at the same trail lengths.

The drone's definition can be found [here](https://github.com/Ash-LikeSnow/WeaponCore/wiki/Ammo%E2%80%90%E2%80%90%E2%80%90AVAB%E2%80%90Ex1) as an example.