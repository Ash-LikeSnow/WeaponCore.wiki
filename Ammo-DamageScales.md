
# Damage Modifiers

Damage Modifiers, are multipliers that increase, or decrease damage to specific target types, block types, or to change behavior against Shields (Defense Shields Specifically)

These Modifiers, primarily are multiplying your Projectile's BaseDamage Value.

* A Projectile with a BaseDamage of 100 (1 Steel Plate's worth), against an block of Light armor, with no modifier deals 100 Damage
* A Projectile with a BaseDamage of 100 (1 Steel Plate's worth), against an block of Light armor, with 1.5f modifier deals 150 Damage
* A Projectile with a BaseDamage of 100 (1 Steel Plate's worth), against an block of Light armor, with 0.5f modifier deals 50 Damage

This is the basic concept.

All modifiers are multiplicative.

```cs
DamageScales = new DamageScaleDef
{
    MaxIntegrity = 0f, // Blocks with integrity higher than this value will be immune to damage from this projectile; 0 = disabled.
    DamageVoxels = false, // Whether to damage voxels.
    SelfDamage = false, // Whether to damage the weapon's own grid.
    HealthHitModifier = 0.5, // How much Health to subtract from another projectile on hit; defaults to 1 if zero or less.
    VoxelHitModifier = 1, // Voxel damage multiplier; defaults to 1 if zero or less.
    Characters = -1f, // Character damage multiplier; defaults to 1 if zero or less.
    // For the following modifier values: -1 = disabled (higher performance), 0 = no damage, 0.01f = 1% damage, 2 = 200% damage.
    FallOff = new FallOffDef
    {
        Distance = 0f, // Distance at which damage begins falling off.
        MinMultipler = 0.5f, // Value from 0.0001f to 1f where 0.1f would be a min damage of 10% of base damage.
    },
    Grids = new GridSizeDef
    {
        Large = -1f, // Multiplier for damage against large grids.
        Small = -1f, // Multiplier for damage against small grids.
    },
    Armor = new ArmorDef
    {
        Armor = -1f, // Multiplier for damage against all armor. This is multiplied with the specific armor type multiplier (light, heavy).
        Light = -1f, // Multiplier for damage against light armor.
        Heavy = -1f, // Multiplier for damage against heavy armor.
        NonArmor = -1f, // Multiplier for damage against every else.
    },
    Shields = new ShieldDef
    {
        Modifier = 1f, // Multiplier for damage against shields.
        Type = Default, // Damage vs healing against shields; Default, Heal
        BypassModifier = -1f, // If greater than zero, the percentage of damage that will penetrate the shield.
    },
    DamageType = new DamageTypes // Damage type of each element of the projectile's damage; Kinetic, Energy
    {
        Base = Kinetic, // Base Damage uses this
        AreaEffect = Energy,
        Detonation = Energy,
        Shield = Energy, // Damage against shields is currently all of one type per projectile. Shield Bypass Weapons, always Deal Energy regardless of this line
    },
    Deform = new DeformDef
    {
        DeformType = HitBlock,
        DeformDelay = 30,
    },
    Custom = new CustomScalesDef
    {
        SkipOthers = NoSkip, // Controls how projectile interacts with other blocks in relation to those defined here, NoSkip, Exclusive, Inclusive.
        Types = new[] // List of blocks to apply custom damage multipliers to.
        {
            new CustomBlocksDef
            {
                SubTypeId = "Test1",
                Modifier = -1f,
            },
            new CustomBlocksDef
            {
                SubTypeId = "Test2",
                Modifier = -1f,
            },
        },
    },
},

```

### Basic Modifiers
This is the Damage Scales & Damage Modifier Section, this handles damage multiplication.

``` cs
MaxIntegrity = 0f, // Blocks with integrity higher than this value will be immune to damage from this projectile; 0 = disabled.
DamageVoxels = false, // Whether to damage voxels.
SelfDamage = false, // Whether to damage the weapon's own grid.
HealthHitModifier = 0.5, // How much Health to subtract from another projectile on hit; defaults to 1 if zero or less.
VoxelHitModifier = 1, // Voxel damage multiplier; defaults to 1 if zero or less.
Characters = -1f, // Character damage multiplier; defaults to 1 if zero or less.
```

MaxIntegrity, means the HP of the targeted block, if above the given value, will be immune to this Projectile: Block HP is measured in Hundreds.

DamageVoxels, controls if the Projectile will delete voxels on contact. Recommended to keep this value off as deleting voxels can be laggy, especially for high firerate weapons.

SelfDamage, allows the weapon to damage the parent grid.

HealthHitModifier, is the AMS Value, for the Projectile: On contact with a Projectile that has Health, this value is removed from that HP.

Projectile HP ranges typically in low numbers, such as 1-3, HealthHitModifier follows this trend: Please keep these values Low.

Beam Weapons, apply their AMS Value per tick: a Value of 1 on a Beam, is 60xValue per Second (assuming 3600 RPM).

Characters is the multiplier against characters (like the player). It should be noted that characters only have 100 hp at the start (assuming no mods), much less than blocks. If you want guns to not one shot characters, keep this value close to zero.  

### Falloff
```cs
FallOff = new FallOffDef
{
    Distance = 5000f, // Distance at which max damage begins falling off.
    MinMultipler = 0.5f, // value from 0.0f to 1f where 0.1f is equal to a min damage of 10% of max damage.
},
```

`Distance` is measured in Meters, away from the Projectile's Origin (Typically your Weapon), and is the **start point** for Fall-Off to begin.

`MinMultiplier`, is the **lowest** % that your Projectile's death can reach, **at the furthest range**.

FallOff is determined via linear interpolation from 1x at Distance and MinMultiplier at the projectile's max range.

Ex. A projectile with a 10000m range has hit a target at 8000m, with the above falloff definitions.
* The MinMultiplier will take effect at 10000m, or 10000 - 5000 = 5000m past the FallOff distance.
* It has traveled 8000 - 5000 = 3000m past the Falloff start, and as such is 3000 / 5000= 0.6 of the way there.
* As such, the damage it will deal is (1 - 0.6)\*1 + 0.6\*0.5 = 0.7x, or 70% damage


### Grids & Armor
```cs
Grids = new GridSizeDef
{
    Large = 1f, // Multiplier for damage against large grids.
    Small = 1f, // Multiplier for damage against small grids.
},
Armor = new ArmorDef
{
    Armor = 1f, // Multiplier for damage against all armor. This is multiplied with the specific armor type multiplier (light, heavy).
    Light = 1f, // Multiplier for damage against light armor.
    Heavy = 1f, // Multiplier for damage against heavy armor.
    NonArmor = 1f, // Multiplier for damage against every else.
},

```

These are the most common Damage Modifiers: -1 is 1x, 1 is 1x, 2x is double damage, 0.5f is 50% damage reduction.

Characters, are Player & NPC Character objects.

Large & Small Grid, damage is modified by these values.

* `Armor`, is basic armor blocks (light or heavy)
* `Light` is the Light type of Armor blocks
* `Heavy`, is the Heavy Armor type.
* `Non-Armor`, is any block (such as Turrets, Engines, Cockpits), that is not an Armor-Block.

Additional blocks can be added to each armor type in WC Armor Defs.


### Shields
```cs
Shields = new ShieldDef
{
    Modifier = 1f, // Multiplier for damage against shields.
    Type = Default, // Damage vs healing against shields; Default, Heal
    BypassModifier = -1f, // 0-1 will bypass shields and apply that damage amount as a scaled %.  -1 is disabled.  -2 to -1 will alter the chance of penning a damaged shield, with -2 being a 100% reduction
    HeatModifier = 1, // scales how much of the damage is converted to heat, negative values subtract heat.
},
			
```

Shields determines the damage modifier vs shield mods. Note that some shield mods (namely Cython's Energy Shields) do not support this.

Type can be either Default (harms shields) or Heal (heals shields)
BypassModifier can be used to bypass shield protections.
* `BypassModifier = 1f` will completely bypass the shield
* `BypassModifier = 0.5f` will have 50% of its damage go through the shield, with the rest being applied to the shield.

`HeatModifier` is Defense Shields specific at the moment.

### Damage Types
```cs
DamageType = new DamageTypes // Damage type of each element of the projectile's damage; Kinetic, Energy
{
    Base = Energy, // Base Damage uses this
    AreaEffect = Energy,
    Detonation = Energy,
    Shield = Energy, // Damage against shields is currently all of one type per projectile. Shield Bypass Weapons, always Deal Energy regardless of this line
},
```
This determines the damage type of various parts of the projectile.
* Certain mods have some blocks do better against Energy or Kinetic damage
* Defense Shields can usually be configured to block one type of damage vs the other

Kinetic is generally penetration damage model projectiles and shrapnel.
AreaEffect and Detonation is usually Energy

`Shield` will apply to all of the above should it be damaging shields. 

### Deformation
```cs
Deform = new DeformDef
{
    DeformType = NoDeform, // HitBlock- applies deformation to the block that was hit
                           // AllDamagedBlocks- applies deformation to all blocks damaged (for AOE)
                           // NoDeform- applies no deformation
    DeformDelay = 0, // Time in ticks to wait before applying another deformation event (prevents excess calls for deformation every tick or from multiple sources)
},
```
Deform determines how weapons will deform deformable blocks (generally armor blocks)
DeformDelay should ideally be greater than zero to reduce lag.

### Custom

```cs
Custom = new CustomScalesDef
{
    SkipOthers = NoSkip, // Controls how projectile interacts with other blocks in relation to those defined here, NoSkip, Exclusive, Inclusive.
    Types = new[] // List of blocks to apply custom damage multipliers to.
    {
        new CustomBlocksDef
        {
            SubTypeId = "Test1",
            Modifier = -1f,
        },
        new CustomBlocksDef
        {
            SubTypeId = "Test2",
            Modifier = -1f,
        },
    },
},
```

This allows your projectile to deal modified damage to specific blocks.

`SkipOthers`
* `NoSkip` - Applies your given modifier to the given blocks, and damages other blocks normally
* `Exclusive` - Your projectile will ONLY damage the given blocks
* `Inclusive` - Your projectile will not damage the given blocks regardless of modifier, and do damage to other blocks normally

