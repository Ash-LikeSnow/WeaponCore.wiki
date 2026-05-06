## AOE & Detonation: Concepts
### Definition
```cs
AreaOfDamage = new AreaOfDamageDef // Note AOE is only applied to the Player/Grid it hit (and nearby projectiles) not nearby grids/players.
{
    ByBlockHit = new ByBlockHitDef
    {
        Enable = true,
        Radius = 5f, // Meters
        Damage = 5f,
        Depth = 1f, // Max depth of AOE effect, in meters. 0=disabled, and AOE effect will reach to a depth of the radius value
        MaxAbsorb = 64000f, // Soft cutoff for damage (total, against shields or grids), except for pooled falloff.  If pooled falloff, limits max damage per block.
        Falloff = Pooled, //.NoFalloff applies the same damage to all blocks in radius
        //.Linear drops evenly by distance from center out to max radius
        //.Curve drops off damage sharply as it approaches the max radius
        //.InvCurve drops off sharply from the middle and tapers to max radius
        //.Squeeze does little damage to the middle, but rapidly increases damage toward max radius
        //.Pooled damage behaves in a pooled manner that once exhausted damage ceases.
        //.Exponential drops off exponentially.  Does not scale to max radius
        Shape = Diamond, // Round or Diamond shape.  Diamond is more performance friendly.
    },
    EndOfLife = new EndOfLifeDef
    {
        Enable = true,
        Radius = 5f, // Radius of AOE effect, in meters.
        Damage = 5f,
        Depth = 1f, // Max depth of AOE effect, in meters. 0=disabled, and AOE effect will reach to a depth of the radius value
        MaxAbsorb = 64000f, // Soft cutoff for damage (total, against shields or grids), except for pooled falloff.  If pooled falloff, limits max damage per block.
        Falloff = Pooled, //.NoFalloff applies the same damage to all blocks in radius
        //.Linear drops evenly by distance from center out to max radius
        //.Curve drops off damage sharply as it approaches the max radius
        //.InvCurve drops off sharply from the middle and tapers to max radius
        //.Squeeze does little damage to the middle, but rapidly increases damage toward max radius
        //.Pooled damage behaves in a pooled manner that once exhausted damage ceases.
        //.Exponential drops off exponentially.  Does not scale to max radius
        ArmOnlyOnHit = false, // Detonation only is available, After it hits something, when this is true. IE, if shot down, it won't explode.
        MinArmingTime = 100, // In ticks, before the Ammo is allowed to explode, detonate or similar; This affects shrapnel spawning.
        NoVisuals = false,
        NoSound = false,
        ParticleScale = 1,
        CustomParticle = "particleName", // Particle SubtypeID, from your Particle SBC
                                         // If you need to set a custom offset, specify it in the "Hit" particle
        CustomSound = "soundName", // SubtypeID from your Audio SBC, not a filename
        Shape = Diamond, // Round or Diamond shape.  Diamond is more performance friendly.
    },
},
```

`ByBlockHit` - This governs generating explosions for every block hit with an ammo's base damage. This can result in very variable damage. 
`EndOfLife` - This governs generating explosions at the end of the projectile's life. Usually occurs once the ammo has expende all of its BaseDamage destroying blocks, but can also occur when a projectile is shot down or reaches its max trajectory if `ArmOnlyOnHit = false`




## AOE Settings
### `Enable`
Toggles whether each AOE effect is enabled or not.

### `Damage`
Baseline damage.  This will be multiplied by various scales such as global damage, area damage modifiers, block integrity modifiers, etc.

### `Radius`
Maximum distance from impact point, in meters, that damage can be applied.

### `Falloff`
Options to control how damage is applied based upon distance from impact point.
![](https://github.com/sstixrud/WeaponCore/blob/master/.github/Falloff.JPG)

`NoFallOff` - applies the same damage to all blocks in radius
`Linear` - drops evenly by distance from center out to max radius
`Curve` - drops off damage sharply as it approaches the max radius
`InvCurve` - drops off sharply from the middle and tapers to max radius
`Squeeze` - does little damage to the impact point, but rapidly increases damage toward max radius.  IE, outer edge takes the most damage
`Pooled` - each hit decreases the pool by the damage done, enforcing an upper limit
`Exponential` - follows 1/x where x is the number of blocks from the center. IE second block from center gets 1/2, third gets 1/3, fourth gets 1/4, etc.

### `MaxAbsorb`
This has two behaviors:  For any falloff type except pooled, this is a cutoff that stops application of damage after it's reached.  IE, a max damage limit useful for large radius weapons.

If falloff type is pooled, then max absorb is a **PER BLOCK** limit of damage to be applied, and is deducted from the total damage.  IE, pooled with damage 600 and maxabsorb 100 would apply 100 damage to 6 blocks.  If this effect isn't desired for a pooled damage weapon, leave maxabsorb at zero.

### `Depth`
Maximum depth to apply damage into the grid that was hit, along direction of hit.  Setting a high radius with a low depth would generate a "pancake" shaped hit on the surface of the target.  

### `Shape`
Diamond - This is a high performance shape and should be utilized for ALL weapons with a radius less than 5 meters.

![](https://github.com/sstixrud/WeaponCore/blob/master/.github/diamond.jpg)

Round - A more circular, or spherical, shape that does have a higher processing cost.  Do NOT use for high rate of fire weapons.

![](https://github.com/sstixrud/WeaponCore/blob/master/.github/round.jpg)

_You can enable transparency on hits by setting debug to true in your weapon configuration.  Transparency is not permanent and will revert to normal on a reload_

## EndOfLife specific Settings
```cs
ArmOnlyOnHit = false, // Detonation only is available, After it hits something, when this is true. IE, if shot down, it won't explode.
MinArmingTime = 100, // In ticks, before the Ammo is allowed to explode, detonate or similar; This affects shrapnel spawning.
NoVisuals = false,
NoSound = false,
ParticleScale = 1,
CustomParticle = "particleName", // Particle SubtypeID, from your Particle SBC
                                 // If you need to set a custom offset, specify it in the "Hit" particle
CustomSound = "soundName", // SubtypeID from your Audio SBC, not a filename
```
### `ArmOnlyOnHit`
When true, EndOfLife explosions will only occur if the ammo has hit a character, grid, or voxel.

### `MinArmingTime`
If > 0, then the ammo will not do damage and spawn shrapnel (unless otherwise specified) until it has lived for atleast this amount of ticks.

### `NoVisuals` / `NoSound`
Disables spawning an explosion particle / spawning an explosion sound when EndOfLife occurs 

### `CustomParticle` / `CustomSound`
Allows you to customize the particle / sound sbc subtype spawned

## AOE Shield Interactions
### Damage calculation:
AOE damage versus Defense Shields is calculated by multiplying the damage by the falloff averages listed below. This is capped by MaxAbsorb as well.

NoFalloff: 1 * radius

Linear: 0.55 * radius

Curve: 0.81 * radius

InvCurve: 0.39 * radius

Squeeze: 0.22 * radius

Exponential: 0.29 * radius

Pooled: 1 (no radius multiplier to respect damage as the total pool)

Shields using Nerd's Shield Framework will be multiplied according to its given radius function (not in control of WC), and does not care about the type of falloff.



