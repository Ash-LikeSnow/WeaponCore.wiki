
This is the definition for the drone's advanced billboards.
```cs
AdvancedLines = new AdvBillboardsDef // This is only for when you need multiple trails, lines, and/or need them offsetted. 99% of the time this is not needed and should be removed
{
    Enable = true,
    UseModelRotation = true, // If true, and if the projectile has a model defined, then use that model's world matrix for use here rather than velocity for forwards
    // Any position (P0-P3) has +X = right, +Y = up, +Z = backwards. Up is muzzle up when the weapon fired and can be rotated. Forwards is projectile velocity, unless UseModelRotation = true
    AdvLines = new[]
    {
        // Each line defined here will be drawn from P0 to P1 according to the settings relative to the projectile, and will not reference eachother
        new Line
        {
            P0 = Vector(x: 0, y: 0, z: 5), // Start of the line
            P0RandomOffset = 0, // Applies a random offset to the start position in any direction up to this amount
            P1 = Vector(x: 10, y: 0, z: 5), // End of the line
            P1RandomOffset = 0, // Applies a random offset to the end positon in any direction up to this amount

            Color = Color(red: 2, green: 2, blue: 2, alpha: 1), // Color of the line
            FactionColor = Foreground,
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
            Materials = new[] { "SciFiThrusterFlame" }, // Material texture of the given line. WeaponLaser, ProjectileTrailLine, WarpBubble, etc..
            Width = 1f, // Width in arbitrary keen™ units

            WidthFade = false, // If true, will lerp Width to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            ColorFade = false, // If true, will lerp Color to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            VelocityInheritence = 0, // If not zero, the line will inherit that velocity multiplied by this amount
            AlwaysDraw = false,  // IF true, prevents this tracer from being culled. Only use if you have a reason too (very long tracers/trails). Position used to test is midpoint of each segment

            OnlyDrawIfAccelerationAligned = true, // If true, then the line will only be drawn/spawned if the projectile's acceleration dotted with the line direction is above the below value (P1 - P0)
            AccelerationDotReq = -1e-9f, // Only used if above is true. This will define the required dot product value. Note that neither acceleration or the line length is normalized beforehand!
            LengthAffectedByAccelAlignment = true, // If true, then P1 will be scaled down to P0 based off of the absolute value of the acceleration dot product
                                                    // Distance from P0-P1 will be the maximum length drawn, and for the dot product the line direction will be normalized for the dot product as well.
                                                    // This will also scale width accordingly
            AccelAccountForGrav = true, // If true, then the acceleration vector will be as if the projectile was also countering gravity.
            AccelerationSizeMultiplier = 10f, // This multiplies acceleration length accordingly. This value MUST be nonzero
                                              // All of these acceleration settings are designed to be used for thrusters on drones/missiles if you couldn't tell

            MaxViewDistance = 0, // If greater than zero, then the line will not be drawn/spawned) if the distance between the current camera position and the PROJECTILE position is greater than this
            // Spawning means that the line will be processed as if it were to be drawn. If its not spawned then it will never appear (ie. if a TimeRendered = 120 line isn't spawned then it will never appear. If it is just culled then it will be drawn as long as conditions are met)

            RotateSpeed = 0, // Rotates the definition's positions around the Z axis (forward) counter clock wise by this amount in degrees per second.
            DelayBetweenSpawns = 0, // Number of ticks between a new line being drawn. 0 means every tick, 1 means every other, etc.
            TimeRendered = 1, // In Ticks. 1 = 1 line generated per projectile, 33 is 33 lines drawn per projectile per line. Keep this number low. If this is zero it defaults to 1
        },
        new Line
        {
            P0 = Vector(x: 0, y: 0, z: 5), // Start of the line
            P0RandomOffset = 0, // Applies a random offset to the start position in any direction up to this amount
            P1 = Vector(x: -10, y: 0, z: 5), // End of the line
            P1RandomOffset = 0, // Applies a random offset to the end positon in any direction up to this amount

            Color = Color(red: 2, green: 2, blue: 2, alpha: 1), // Color of the line
            FactionColor = Foreground,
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
            Materials = new[] { "SciFiThrusterFlame" }, // Material texture of the given line. WeaponLaser, ProjectileTrailLine, WarpBubble, etc..
            Width = 1f, // Width in arbitrary keen™ units

            WidthFade = false, // If true, will lerp Width to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            ColorFade = false, // If true, will lerp Color to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            VelocityInheritence = 0, // If not zero, the line will inherit that velocity multiplied by this amount
            AlwaysDraw = false,  // IF true, prevents this tracer from being culled. Only use if you have a reason too (very long tracers/trails). Position used to test is midpoint of each segment
            OnlyDrawIfAccelerationAligned = true, // If true, then the line will only be drawn/spawned if the projectile's acceleration dotted with the line direction is above the below value (P1 - P0)
            AccelerationDotReq = -1e-9f, // Only used if above is true. This will define the required dot product value. Note that neither acceleration or the line length is normalized beforehand!
            LengthAffectedByAccelAlignment = true, // If true, then P1 will be scaled down to P0 based off of the absolute value of the acceleration dot product
                                                    // Distance from P0-P1 will be the maximum length drawn, and for the dot product the line direction will be normalized for the dot product as well.
                                                    // This will also scale width accordingly
            AccelAccountForGrav = true, // If true, then the acceleration vector will be as if the projectile was also countering gravity.
            AccelerationSizeMultiplier = 10f, // This multiplies acceleration length accordingly. This value MUST be nonzero
                                              // All of these acceleration settings are designed to be used for thrusters on drones/missiles if you couldn't tell

            MaxViewDistance = 0, // If greater than zero, then the line will not be drawn/spawned) if the distance between the current camera position and the PROJECTILE position is greater than this
            // Spawning means that the line will be processed as if it were to be drawn. If its not spawned then it will never appear (ie. if a TimeRendered = 120 line isn't spawned then it will never appear. If it is just culled then it will be drawn as long as conditions are met)

            RotateSpeed = 0, // Rotates the definition's positions around the Z axis (forward) counter clock wise by this amount in degrees per second.
            DelayBetweenSpawns = 0, // Number of ticks between a new line being drawn. 0 means every tick, 1 means every other, etc.
            TimeRendered = 1, // In Ticks. 1 = 1 line generated per projectile, 33 is 33 lines drawn per projectile per line. Keep this number low. If this is zero it defaults to 1
        },
        new Line
        {
            P0 = Vector(x: 0, y: 0, z: 5), // Start of the line
            P0RandomOffset = 0, // Applies a random offset to the start position in any direction up to this amount
            P1 = Vector(x: 0, y: 10, z: 5), // End of the line
            P1RandomOffset = 0, // Applies a random offset to the end positon in any direction up to this amount

            Color = Color(red: 2, green: 2, blue: 2, alpha: 1), // Color of the line
            FactionColor = Foreground,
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
            Materials = new[] { "SciFiThrusterFlame" }, // Material texture of the given line. WeaponLaser, ProjectileTrailLine, WarpBubble, etc..
            Width = 1f, // Width in arbitrary keen™ units

            WidthFade = false, // If true, will lerp Width to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            ColorFade = false, // If true, will lerp Color to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            VelocityInheritence = 0, // If not zero, the line will inherit that velocity multiplied by this amount
            AlwaysDraw = false,  // IF true, prevents this tracer from being culled. Only use if you have a reason too (very long tracers/trails). Position used to test is midpoint of each segment

            OnlyDrawIfAccelerationAligned = true, // If true, then the line will only be drawn/spawned if the projectile's acceleration dotted with the line direction is above the below value (P1 - P0)
            AccelerationDotReq = -1e-9f, // Only used if above is true. This will define the required dot product value. Note that neither acceleration or the line length is normalized beforehand!
            LengthAffectedByAccelAlignment = true, // If true, then P1 will be scaled down to P0 based off of the absolute value of the acceleration dot product
                                                    // Distance from P0-P1 will be the maximum length drawn, and for the dot product the line direction will be normalized for the dot product as well.
                                                    // This will also scale width accordingly
            AccelAccountForGrav = true, // If true, then the acceleration vector will be as if the projectile was also countering gravity.
            AccelerationSizeMultiplier = 10f, // This multiplies acceleration length accordingly. This value MUST be nonzero
                                              // All of these acceleration settings are designed to be used for thrusters on drones/missiles if you couldn't tell

            MaxViewDistance = 0, // If greater than zero, then the line will not be drawn/spawned) if the distance between the current camera position and the PROJECTILE position is greater than this
            // Spawning means that the line will be processed as if it were to be drawn. If its not spawned then it will never appear (ie. if a TimeRendered = 120 line isn't spawned then it will never appear. If it is just culled then it will be drawn as long as conditions are met)

            RotateSpeed = 0, // Rotates the definition's positions around the Z axis (forward) counter clock wise by this amount in degrees per second.
            DelayBetweenSpawns = 0, // Number of ticks between a new line being drawn. 0 means every tick, 1 means every other, etc.
            TimeRendered = 1, // In Ticks. 1 = 1 line generated per projectile, 33 is 33 lines drawn per projectile per line. Keep this number low. If this is zero it defaults to 1
        },
        new Line
        {
            P0 = Vector(x: 0, y: 0, z: 5), // Start of the line
            P0RandomOffset = 0, // Applies a random offset to the start position in any direction up to this amount
            P1 = Vector(x: 0, y: -10, z: 5), // End of the line
            P1RandomOffset = 0, // Applies a random offset to the end positon in any direction up to this amount

            Color = Color(red: 2, green: 2, blue: 2, alpha: 1), // Color of the line
            FactionColor = Foreground,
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
            Materials = new[] { "SciFiThrusterFlame" }, // Material texture of the given line. WeaponLaser, ProjectileTrailLine, WarpBubble, etc..
            Width = 1f, // Width in arbitrary keen™ units

            WidthFade = false, // If true, will lerp Width to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            ColorFade = false, // If true, will lerp Color to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            VelocityInheritence = 0, // If not zero, the line will inherit that velocity multiplied by this amount
            AlwaysDraw = false,  // IF true, prevents this tracer from being culled. Only use if you have a reason too (very long tracers/trails). Position used to test is midpoint of each segment

            OnlyDrawIfAccelerationAligned = true, // If true, then the line will only be drawn/spawned if the projectile's acceleration dotted with the line direction is above the below value (P1 - P0)
            AccelerationDotReq = -1e-9f, // Only used if above is true. This will define the required dot product value. Note that neither acceleration or the line length is normalized beforehand!
            LengthAffectedByAccelAlignment = true, // If true, then P1 will be scaled down to P0 based off of the absolute value of the acceleration dot product
                                                    // Distance from P0-P1 will be the maximum length drawn, and for the dot product the line direction will be normalized for the dot product as well.
                                                    // This will also scale width accordingly
            AccelAccountForGrav = true, // If true, then the acceleration vector will be as if the projectile was also countering gravity.
            AccelerationSizeMultiplier = 10f, // This multiplies acceleration length accordingly. This value MUST be nonzero
                                              // All of these acceleration settings are designed to be used for thrusters on drones/missiles if you couldn't tell

            MaxViewDistance = 0, // If greater than zero, then the line will not be drawn/spawned) if the distance between the current camera position and the PROJECTILE position is greater than this
            // Spawning means that the line will be processed as if it were to be drawn. If its not spawned then it will never appear (ie. if a TimeRendered = 120 line isn't spawned then it will never appear. If it is just culled then it will be drawn as long as conditions are met)

            RotateSpeed = 0, // Rotates the definition's positions around the Z axis (forward) counter clock wise by this amount in degrees per second.
            DelayBetweenSpawns = 0, // Number of ticks between a new line being drawn. 0 means every tick, 1 means every other, etc.
            TimeRendered = 1, // In Ticks. 1 = 1 line generated per projectile, 33 is 33 lines drawn per projectile per line. Keep this number low. If this is zero it defaults to 1
        },
        new Line // main thrust
        {
            P0 = Vector(x: 0, y: 0, z: 0), // Start of the line
            P0RandomOffset = 0, // Applies a random offset to the start position in any direction up to this amount
            P1 = Vector(x: 0, y: 0, z: 30), // End of the line
            P1RandomOffset = 0, // Applies a random offset to the end positon in any direction up to this amount

            Color = Color(red: 4, green: 4, blue: 4, alpha: 1), // Color of the line
            FactionColor = Foreground,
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
            Materials = new[] { "SciFiThrusterFlame" }, // Material texture of the given line. WeaponLaser, ProjectileTrailLine, WarpBubble, etc..
            Width = 1f, // Width in arbitrary keen™ units

            WidthFade = false, // If true, will lerp Width to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            ColorFade = false, // If true, will lerp Color to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            VelocityInheritence = 0, // If not zero, the line will inherit that velocity multiplied by this amount
            AlwaysDraw = false,  // IF true, prevents this tracer from being culled. Only use if you have a reason too (very long tracers/trails). Position used to test is midpoint of each segment
            
            OnlyDrawIfAccelerationAligned = true, // If true, then the line will only be drawn/spawned if the projectile's acceleration dotted with the line direction is above the below value (P1 - P0)
            AccelerationDotReq = 0, // Only used if above is true. This will define the required dot product value. Note that neither acceleration or the line length is normalized beforehand!
            LengthAffectedByAccelAlignment = true, // If true, then P1 will be scaled down to P0 based off of the absolute value of the acceleration dot product
                                                    // Distance from P0-P1 will be the maximum length drawn, and for the dot product the line direction will be normalized for the dot product as well.
                                                    // This will also scale width accordingly
            AccelAccountForGrav = true, // If true, then the acceleration vector will be as if the projectile was also countering gravity.
            AccelerationSizeMultiplier = 10f, // This multiplies acceleration length accordingly. This value MUST be nonzero
                                              // All of these acceleration settings are designed to be used for thrusters on drones/missiles if you couldn't tell

            MaxViewDistance = 0, // If greater than zero, then the line will not be drawn/spawned) if the distance between the current camera position and the PROJECTILE position is greater than this
            // Spawning means that the line will be processed as if it were to be drawn. If its not spawned then it will never appear (ie. if a TimeRendered = 120 line isn't spawned then it will never appear. If it is just culled then it will be drawn as long as conditions are met)

            RotateSpeed = 0, // Rotates the definition's positions around the Z axis (forward) counter clock wise by this amount in degrees per second.
            DelayBetweenSpawns = 0, // Number of ticks between a new line being drawn. 0 means every tick, 1 means every other, etc.
            TimeRendered = 1, // In Ticks. 1 = 1 line generated per projectile, 33 is 33 lines drawn per projectile per line. Keep this number low. If this is zero it defaults to 1
        },
        new Line
        {
            P0 = Vector(x: 0, y: 0, z: -5), // Start of the line
            P0RandomOffset = 0, // Applies a random offset to the start position in any direction up to this amount
            P1 = Vector(x: 0, y: 0, z: -13), // End of the line
            P1RandomOffset = 0, // Applies a random offset to the end positon in any direction up to this amount

            Color = Color(red: 2, green: 2, blue: 2, alpha: 1), // Color of the line
            FactionColor = Foreground,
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
            Materials = new[] { "SciFiThrusterFlame" }, // Material texture of the given line. WeaponLaser, ProjectileTrailLine, WarpBubble, etc..
            Width = 1f, // Width in arbitrary keen™ units

            WidthFade = false, // If true, will lerp Width to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            ColorFade = false, // If true, will lerp Color to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            VelocityInheritence = 0, // If not zero, the line will inherit that velocity multiplied by this amount
            AlwaysDraw = false,  // IF true, prevents this tracer from being culled. Only use if you have a reason too (very long tracers/trails). Position used to test is midpoint of each segment
            
            OnlyDrawIfAccelerationAligned = true, // If true, then the line will only be drawn/spawned if the projectile's acceleration dotted with the line direction is above the below value (P1 - P0)
            AccelerationDotReq = -1e-9f, // Only used if above is true. This will define the required dot product value. Note that neither acceleration or the line length is normalized beforehand!
            LengthAffectedByAccelAlignment = true, // If true, then P1 will be scaled down to P0 based off of the absolute value of the acceleration dot product
                                                    // Distance from P0-P1 will be the maximum length drawn, and for the dot product the line direction will be normalized for the dot product as well.
                                                    // This will also scale width accordingly
            AccelAccountForGrav = true, // If true, then the acceleration vector will be as if the projectile was also countering gravity.
            AccelerationSizeMultiplier = 10f, // This multiplies acceleration length accordingly. This value MUST be nonzero
                                              // All of these acceleration settings are designed to be used for thrusters on drones/missiles if you couldn't tell

            MaxViewDistance = 0, // If greater than zero, then the line will not be drawn/spawned) if the distance between the current camera position and the PROJECTILE position is greater than this
            // Spawning means that the line will be processed as if it were to be drawn. If its not spawned then it will never appear (ie. if a TimeRendered = 120 line isn't spawned then it will never appear. If it is just culled then it will be drawn as long as conditions are met)

            RotateSpeed = 0, // Rotates the definition's positions around the Z axis (forward) counter clock wise by this amount in degrees per second.
            DelayBetweenSpawns = 0, // Number of ticks between a new line being drawn. 0 means every tick, 1 means every other, etc.
            TimeRendered = 1, // In Ticks. 1 = 1 line generated per projectile, 33 is 33 lines drawn per projectile per line. Keep this number low. If this is zero it defaults to 1
        },
    },
    AdvTrails = new[]
    {
        // Each line defined here will be drawn from P0 of last tick to P0 of this tick relative to the projectile
        // This does not support velocity inheritance in order to not have to iterate through all trails
        new Trail
        {
            P0 = Vector(x: 0, y: 0, z: 5), // Offset from projectile center
            P0RandomOffset = 0, // Applies a random offset to the start position in any direction up to this amount. Note that trails will be contiguous, so any offset from last tick will be kept the same

            Color = Color(red: 0.25f, green: 0.25f, blue: 0.25f, alpha: 0.25f),  // Color of the trail
            FactionColor = Foreground,
            // FactionColor Options:
            // DontUse - uses the defined Color
            // Foreground - uses the user defined Icon Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
            // Background - uses the user defined Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
            // For Foreground/Background as an example, lets say we're using foreground and the user faction has a hue of 191°H 100%S, 71%V (cyan-ish (#0094b6)).
            // Converted to a color here that would be 0, 0.580, 0.714, 1 --> 0, 58.0, 71.4, 1
            // If the color you defined is 500, 0.5, 2, 0.05, then the new color would be 0*500, 58.0*0.5, 71.4*2, 1*0.05 = 0, 29.0, 142.8, 0.05
            BlendType = Standard,
            // BlendType Options:
            // Standard
            // AdditiveBottom
            // AdditiveTop
            // LDR
            // PostPP
            // SDR
            Materials = new[] { "WeaponLaser" }, // Material texture of the given line. WeaponLaser, ProjectileTrailLine, WarpBubble, etc..
            Width = 1f, // Width in arbitrary keen™ units

            WidthFade = true, // If true, will lerp Width to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            ColorFade = false, // If true, will lerp Color to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            AlwaysDraw = false,  // IF true, prevents this tracer from being culled. Only use if you have a reason too (very long tracers/trails). Position used to test is midpoint of each segment
            MinViewDistance = 0,
            MaxViewDistance = 3600, // If greater than zero, then the line will not be drawn/spawned) if the distance between the current camera position and the PROJECTILE position is greater than this

            RotateSpeed = 0, // Rotates the definition's positions around the Z axis (forward) counter clock wise by this amount in degrees per second.
            DelayBetweenSpawns = 3, // Number of ticks between a new line being drawn. 0 means every tick, 1 means every other, etc.
                                    // When a new line is not being drawn, the previous trail line will be extended to the new projectile positon
                                    // Use when possible, especially for unguided projectiles with straight trails
            TimeRendered = 120, // In Ticks. 1 = 1 line generated per projectile, 33 is 33 lines drawn per projectile per line. Keep this number low. If this is zero it defaults to 1
        },
        new Trail
        {
            P0 = Vector(x: 0, y: 0, z: 5), // Offset from projectile center
            P0RandomOffset = 0, // Applies a random offset to the start position in any direction up to this amount. Note that trails will be contiguous, so any offset from last tick will be kept the same

            Color = Color(red: 0.25f, green: 0.25f, blue: 0.25f, alpha: 0.25f),  // Color of the trail
            FactionColor = Foreground,
            // FactionColor Options:
            // DontUse - uses the defined Color
            // Foreground - uses the user defined Icon Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
            // Background - uses the user defined Hue in their faction icon color * 100 (except A) componentwise multiplied by the defined color
            // For Foreground/Background as an example, lets say we're using foreground and the user faction has a hue of 191°H 100%S, 71%V (cyan-ish (#0094b6)).
            // Converted to a color here that would be 0, 0.580, 0.714, 1 --> 0, 58.0, 71.4, 1
            // If the color you defined is 500, 0.5, 2, 0.05, then the new color would be 0*500, 58.0*0.5, 71.4*2, 1*0.05 = 0, 29.0, 142.8, 0.05
            BlendType = Standard,
            // BlendType Options:
            // Standard
            // AdditiveBottom
            // AdditiveTop
            // LDR
            // PostPP
            // SDR
            Materials = new[] { "WeaponLaser" }, // Material texture of the given line. WeaponLaser, ProjectileTrailLine, WarpBubble, etc..
            Width = 1f, // Width in arbitrary keen™ units

            WidthFade = true, // If true, will lerp Width to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            ColorFade = false, // If true, will lerp Color to 0 as time approaches TimeRendered. Does nothing for TimeRendered = 1
            AlwaysDraw = false,  // IF true, prevents this tracer from being culled. Only use if you have a reason too (very long tracers/trails). Position used to test is midpoint of each segment
            MinViewDistance = 3600,
            MaxViewDistance = 0, // If greater than zero, then the line will not be drawn/spawned) if the distance between the current camera position and the PROJECTILE position is greater than this

            RotateSpeed = 0, // Rotates the definition's positions around the Z axis (forward) counter clock wise by this amount in degrees per second.
            DelayBetweenSpawns = 7, // Number of ticks between a new line being drawn. 0 means every tick, 1 means every other, etc.
                                    // When a new line is not being drawn, the previous trail line will be extended to the new projectile positon
                                    // Use when possible, especially for unguided projectiles with straight trails
            TimeRendered = 120, // In Ticks. 1 = 1 line generated per projectile, 33 is 33 lines drawn per projectile per line. Keep this number low. If this is zero it defaults to 1
        },
    },
}
```

`UseModelRotation = true` is used in order to have the thrusters line up with the visual model as seen in the video.
There are 6 lines and 2 trails.
All use `Foreground` for their faction color, although components are multiplied differently from the lines (to give more bloom) and the trails (to make them less bright).
- The 6 lines are for thrusters in each of the 6 directions. The one facing backwards (a forwards facing thruster) is much longer than the others, and they all only draw if accel is aligned and will scale accordingly with a accel size mult of 10.
	- As a result of emulating thrusters they use `SciFiThrusterFlame` as their material, because it looks cool.
- The 2 trails are a basic LOD setup. One trail has a `DelayBetweenSpawns = 3` but is only rendered within 3600m, while the other has a `DelayBetweenSpawns = 7` and is only rendered outside of 3600m, but are otherwise identical. They are offset 5m back to line up with the thruster.
	- The `DelayBetweenSpawns` are odd numbers as adding 1 makes them 4 and 8 respectively, which are both factors of 120: 120/4 = 30 (30 billboards per projectile at close range) and 120/8 = 15 (15 billboards per projectile at long range).

Note that in this example some of the comments may be wrong as they were an earlier version than the present ones in `CoreParts`/above.