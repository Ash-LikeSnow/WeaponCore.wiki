
## **Graphics Section**

```CS
AmmoGraphics = new GraphicDef
{
    ModelName = "", // Model Path goes here.  "\\Models\\Ammo\\Starcore_Arrow_Missile_Large"
    VisualProbability = 1f, // %
    ShieldHitDraw = false,
    Decals = new DecalDef
    {
        MaxAge = 3600,
        Map = new[]
        {
            new TextureMapDef
            {
                HitMaterial = "Metal",
                DecalMaterial = "GunBullet",
            },
            new TextureMapDef
            {
                HitMaterial = "Glass",
                DecalMaterial = "GunBullet",
            },
        },
    },
```
Model if left blank, disables spawning a mesh-based object: `ModelName = "\\Models\\Ammo\\MissileModel",` , is an example of a valid model path for this.

VisualProbility goes from 0-1f, and is how often projectiles will have ANY audio-visuals. This includes models, particles, lines, and all audio.
ShieldHitDraw governs whether the below Hit particle def will play when impacting a shield.

Decals specify applying decals to hits like gun bullet marks from gatling guns and handhelds.

```cs
    Particles = new AmmoParticleDef
    {
        Ammo = new ParticleDef
        {
            Name = "", //ShipWelderArc
            Offset = Vector(x: 0, y: 0, z: 0),
            DisableCameraCulling = false,// If true will not cull when not in view of camera, be careful with this and only use if you know you need it
            Extras = new ParticleOptionDef
            {
                Loop = false, // Set this to the same as in the particle sbc!
                Restart = false, // Whether to end a looping effect instantly when firing stops (applicable to only some ammo particles)
                MaxDistance = 800, // Maximum distance visible in meters
                MaxDuration = 0, // Maximum particle duration in seconds
                Scale = 1, // Multiplier for the particle size
                HitPlayChance = 1f, // 0-1% chance the particle is shown
            },
        },
        Eject = new ParticleDef
        {
            Name = "",
            Offset = Vector(x: 0, y: 0, z: 0),
            DisableCameraCulling = false, // If true will not cull when not in view of camera, be careful with this and only use if you know you need it
            Extras = new ParticleOptionDef
            {
                Loop = false, // Set this to the same as in the particle sbc!
                Restart = false, // Whether to end a looping effect instantly when firing stops (applicable to only some ammo particles)
                MaxDistance = 800, // Maximum distance visible in meters
                MaxDuration = 0, // Maximum particle duration in seconds
                Scale = 1, // Multiplier for the particle size
                HitPlayChance = 1f, // 0-1% chance the particle is shown
            },
        },
        WeaponEffect1Override = new ParticleDef //Optional ammo-level override for Effect1 used when a weapon fires.  Delete this section or leave name blank to disable
        {
            Name = "Muzzle_Flash_Large", // SubtypeId of muzzle particle effect.
            Offset = Vector(x: 0, y: 0, z: 0), // Offsets the effect from the muzzle empty.
            DisableCameraCulling = false, // If true will not cull when not in view of camera, be careful with this and only use if you know you need it
            Extras = new ParticleOptionDef
            {
                Loop = false, // Set this to the same as in the particle sbc!
                Restart = false, // Whether to end a looping effect instantly when firing stops (applicable to only some ammo particles)
                MaxDistance = 800, // Maximum distance visible in meters
                MaxDuration = 0, // Maximum particle duration in seconds
                Scale = 1, // Multiplier for the particle size
                HitPlayChance = 1f, // 0-1% chance the particle is shown
            },
        },
        Hit = new ParticleDef
        {
            Name = "",
            ApplyToShield = true,
            Offset = Vector(x: 0, y: 0, z: 0), // Note you can alter the directionality by passing different options:
                                            // Vector(double.MinValue, double.MinValue, double.MinValue), will align the "Up" direction of the particle opposite gravity.  Note this is computationally expensive and should not be used with rapid fire weapons
                                            // Vector(double.MaxValue, double.MaxValue, double.MaxValue), will align the "Forward" direction of the particle opposite the trajectory it was going when it hit
            DisableCameraCulling = false, // If true, will always draw particle even if off screen, regardless of distance
            Extras = new ParticleOptionDef
            {
                Loop = false, // Set this to the same as in the particle sbc!
                Restart = false, // Whether to end a looping effect instantly when firing stops (applicable to only some ammo particles)
                MaxDistance = 800, // Maximum distance visible in meters
                MaxDuration = 0, // Maximum particle duration in seconds
                Scale = 1, // Multiplier for the particle size
                HitPlayChance = 1f, // 0-1% chance the particle is shown
            },
        },
        ShieldHit = new ParticleDef //Optional particle for shield hit events (if used, this will play even if your regular hit has ApplyToShield = true).  Note that offset is ignored and figured by WC to rotate the particle to align to the shield
        {
            Name = "",
            DisableCameraCulling = false, // If true, will always draw particle even if off screen, regardless of distance
            Extras = new ParticleOptionDef
            {
                Loop = false, // Set this to the same as in the particle sbc!
                Restart = false, // Whether to end a looping effect instantly when firing stops (applicable to only some ammo particles)
                MaxDistance = 800, // Maximum distance visible in meters
                MaxDuration = 0, // Maximum particle duration in seconds
                Scale = 1, // Multiplier for the particle size
                HitPlayChance = 1f, // 0-1% chance the particle is shown
            },
        },
        VoxelHit = new ParticleDef //Optional particle for voxel hit events.  Note that offset is ignored and WC will align the "Up" direction of the particle opposite gravity if gravity is present.  
        {
            Name = "",
            DisableCameraCulling = false, // If true, will always draw particle even if off screen, regardless of distance
            Extras = new ParticleOptionDef
            {
                Loop = false, // Set this to the same as in the particle sbc!
                Restart = false, // Whether to end a looping effect instantly when firing stops (applicable to only some ammo particles)
                MaxDistance = 800, // Maximum distance visible in meters
                MaxDuration = 0, // Maximum particle duration in seconds
                Scale = 1, // Multiplier for the particle size
                HitPlayChance = 1f, // 0-1% chance the particle is shown
            },
        },
        WaterHit = new ParticleDef //Optional particle for water hit events.  Note that offset is ignored and WC will align the "Up" direction of the particle opposite gravity.  
        {
            Name = "",
            DisableCameraCulling = false, // If true, will always draw particle even if off screen, regardless of distance
            Extras = new ParticleOptionDef
            {
                Loop = false, // Set this to the same as in the particle sbc!
                Restart = false, // Whether to end a looping effect instantly when firing stops (applicable to only some ammo particles)
                MaxDistance = 800, // Maximum distance visible in meters
                MaxDuration = 0, // Maximum particle duration in seconds
                Scale = 1, // Multiplier for the particle size
                HitPlayChance = 1f, // 0-1% chance the particle is shown
            },
        },
    },
```

Note you can alter the directionality of particles by passing different offset options:
- Vector(double.MinValue, double.MinValue, double.MinValue), will align the "Up" direction of the particle opposite gravity.  Note this is computationally expensive and should not be used with rapid fire weapons
- Vector(double.MaxValue, double.MaxValue, double.MaxValue), will align the "Forward" direction of the particle opposite the trajectory it was going when it hit


```cs
    Hit = new ParticleDef
    {
        Name = "ParticleSubtypeID",
        ApplyToShield = true,
        ShrinkByDistance = true,
        Color = Color(red: 255, green: 45, blue: 45, alpha: 32),
        Offset = Vector(x: 0, y: 0, z: 0),
        Extras = new ParticleOptionDef
        {
            Loop = true,
            Restart = false,
            MaxDistance = 5000,
            MaxDuration = 1,
            Scale = 1f,
            HitPlayChance = 1f,
        },
    },
```
This is an Particle SBC subtypeID Slot, for your wanted Particle when the projectile hits a target.
* ApplytoShield, controls if the Projectile still generates this particle if it hits a shield.
* Loop should be the same value as the particle sbc file.



***

## **Tracer Section**

```cs
    Lines = new LineDef
    {
        ColorVariance = Random(start: 0.75f, end: 2f), // multiply the color by random values within range.
        WidthVariance = Random(start: 0f, end: 0f), // adds random value to default width (negatives shrinks width)
        Tracer = new TracerBaseDef
        {
            Enable = true,
            Length = 5f, // Line Length / Distance
            Width = 0.1f, // Line Thickness. 
            Color = Color(red: 3, green: 2, blue: 1f, alpha: 1), // RBG 255 is Neon Glowing, 100 is Quite Bright.
            VisualFadeStart = 0, // Number of ticks the weapon has been firing before projectiles begin to fade their color
            VisualFadeEnd = 0, // How many ticks after fade began before it will be invisible.
            Textures = new[] {// WeaponLaser, ProjectileTrailLine, WarpBubble, etc..
                "WeaponLaser", // Please always have this Line set, if this Section is enabled.
            },
            TextureMode = Normal, // Normal, Cycle, Chaos, Wave
            Segmentation = new SegmentDef
            {
                Enable = false, // If true Tracer TextureMode is ignored
                Textures = new[] {
                    "", // Please always have this Line set, if this Section is enabled.
                },
                SegmentLength = 0f, // Uses the values below.
                SegmentGap = 0f, // Uses Tracer textures and values
                Speed = 1f, // meters per second
                Color = Color(red: 1, green: 2, blue: 2.5f, alpha: 1),
                WidthMultiplier = 1f,
                Reverse = false, 
                UseLineVariance = true,
                WidthVariance = Random(start: 0f, end: 0f),
                ColorVariance = Random(start: 0f, end: 0f)
            }
        },
        Trail = new TrailDef
        {
            Enable = false,
            Textures = new[] {
                "", // Please always have this Line set, if this Section is enabled.
            },
            TextureMode = Normal,
            DecayTime = 3, // In Ticks. 1 = 1 Additional Tracer generated per motion, 33 is 33 lines drawn per projectile. Keep this number low.
            Color = Color(red: 0, green: 0, blue: 1, alpha: 1),
            Back = false,
            CustomWidth = 0,
            UseWidthVariance = false,
            UseColorFade = true,
        },
        OffsetEffect = new OffsetEffectDef
        {
            MaxOffset = 0,// 0 offset value disables this effect
            MinLength = 0.2f,
            MaxLength = 3,
        },
    },
}

```
The Tracer Section in Full.


```cs
 Tracer = new TracerBaseDef
{
    Enable = true, // If Tracer will be used.
    Length = 5f, // Line Length / Distance
    Width = 0.1f, // Line Thickness. 
    Color = Color(red: 3f, green: 2f, blue: 1f, alpha: 1f),

```
Basic Tracer section
* Length is the Length of the Tracer element itself in meters, width is the actual width of the line in some arbitrary keen unit™
* Color is RGBA, with emissive support;  Numbers in the 100-255 range have extensive bloom
* Note: Color RGB is 0-1f if you want no bloom. Numbers higher will scale down, conserving color ratios. 
* Note: A above 1 can cause issues.
* Note: Enable = true governs all lines, if you want no tracer but want a trail keep this enable true and set Color and Width to zero.

```cs
    Textures = new[] {// WeaponLaser, ProjectileTrailLine, WarpBubble, etc..
        "WeaponLaser",
    },
    TextureMode = Normal, // Normal, Cycle, Chaos, Wave
    Segmentation = new SegmentDef
    {
        Enable = false, // If true Tracer TextureMode is ignored
        Textures = new[] {
            "",
        },
        SegmentLength = 0f, // Uses the values below.
        SegmentGap = 0f, // Uses Tracer textures and values
        Speed = 1f, // meters per second
        Color = Color(red: 1, green: 2, blue: 2.5f, alpha: 1),
        WidthMultiplier = 1f,
        Reverse = false,
        UseLineVariance = true,
        WidthVariance = Random(start: 0f, end: 0f),
        ColorVariance = Random(start: 0f, end: 0f)
    }
},

```
Animated Tracer section.

Textures area, refers to SubtypeIDs from an TransparentMaterials SBC, and specific texture method; DDS BC3 or DDS BC7, with a custom series of tracer textures' aligned & split into strips.

TextureModes
* Normal - only use the first texture SubtypeID
* Cycle - Cycles through every texture and then goes back to the beginning (0, 1, 2,..., n, 0, 1, 2)
* Wave - Goes from start to finish and then back to start (0, 1, 2,..., n, n-1, n-2,..., 2, 1, 0)
* Chaos - Random selection

Textures are cycled once per tick.



```cs
Trail = new TrailDef
{
    Enable = false, // If Trail is spawned.
    Textures = new[] {
        "",
    },
    TextureMode = Normal,
    DecayTime = 1, //  Time in Ticks, (60 per second), that the trail exists. 120 means 2 seconds before each trail section despawns.
    Color = Color(red: 0, green: 0, blue: 1, alpha: 1),
    Back = false,
    CustomWidth = 0,
    UseWidthVariance = false, 
    UseColorFade = true,
},

```
This is spawned, when enabled, where the projectile is.
* Back = true changes this to the end of the tracer above.

Color is the same as above.

CustomWidth uses some arbitrary keen unit™ and is the starting width of the tracer. If UseColorFade = false this will be linearly interpolated to zero at the end of the trail.

UseWidthVariance will use the width variance specified at the top of the Lines section.

UseColorFade will have the trail fade out color wise rather than decrease in width. 

Decay, is the lifespan in ticks, of your Trail behind the projectile; Longer decay times is more expensive - Decay = 60 means 60 billboards are spawned, per projectile with this; if RPM and projectile lifetime means there are 10 projectiles with Decay = 60 there are 600 billboards that could be onscreen; Billboards start to lag in the few thousands on lower end machines, and this is shared through ALL mods.

```cs
OffsetEffect = new OffsetEffectDef
{
    MaxOffset = 0,// 0 offset value disables this effect
    MinLength = 0.2f,
    MaxLength = 3,
},
```
This allows for lightning-like effects on the base tracer, NOT trail.
* MaxOffset determines how far the offset is from the projectile.
* MinLength and MaxLength determine the minimum and maximum length between segments. Note that smaler values on large tracers mean that many more billboards are used per projectile, see above. Divide Tracer.Length by MinLength to get the maximum amount of billboards seen per tick.
* Note: The segmentation starts at the back of the projectile (or start of the beam) and so long as there is some distance left of the tracer to cover with OffsetEffect then it will fill it without regard to how much distance is left. In other words, this effect can overshoot the front of the projectile (or end of the beam).

## Advanced Billboard Section
- See [the advanced billboard page](https://github.com/Ash-LikeSnow/WeaponCore/wiki/Ammo%E2%80%90%E2%80%90%E2%80%90Audio%E2%80%90Visual%E2%80%90Advanced%E2%80%90Billboards).

***

## **Audio Section**

```cs
AmmoAudio = new AmmoAudioDef // Audio, references SubtypeIDs from Audio SBC.
{
    TravelSound = "",
    HitSound = "",
    ShieldHitSound = "",
    PlayerHitSound = "",
    VoxelHitSound = "",
    FloatingHitSound = "",
    HitPlayChance = 0.5f,
    HitPlayShield = true,
}
```
These are expecting Audio SBC SubtypeIDs, and are played relative to the projectile.
