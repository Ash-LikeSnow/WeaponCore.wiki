# Damage Scales

This page will cover all of the damage scales.

## Modifier Values Cheat Sheet

Note that modifiers are CUMULATIVE as they stack!

- -1  = disabled
- 0 = no damage
- 0.5f = half damage
- 1 = 100% of available damage
- 2 = 200% of available damage
- You can have any float you want, 0.01f to 10000 and higher if you desire

***


## Initial Settings

```cs
            DamageScales = new DamageScaleDef
            {
                MaxIntegrity = 0f, 
                DamageVoxels = true, 
                SelfDamage = false, 

                Characters = -1f,
```

### MaxIntegrity
- This refers to the hit block's total HP value, when above 0, this setting is active. When Active, any block with Total HP higher than this, is Immune to this projectile's damage.

### DamageVoxels
- Refers to the Projectile's ability to remove voxels inside any Explosion radius if Present, or within the Projectile's Shape.

### SelfDamage
- Refers to the ability to hit your own grid & turret.

### Characters 
- It is a multiplier, so a value of 0.1 results in dealing only 10% of your BaseDamage when hitting Characters.

***

## Falloff

```cs
                FallOff = new FallOffDef
                {
                    Distance = 5000, // Distance at which max damage begins falling off.
                    MinMultipler = 0.45f, // value from 0.0f to 1f where 0.1f would be a min damage of 10% of max damage.
                },
```

### Distance 
- Refers to the Range from the Origin (Turret, Weapon, Projectile), that causes Damage Fall-Off To start.  0 is a valid entry, and will scale damage over the max trajectory, subject to the multiplier below.
### MinMultiplier
- Refers to the scaling down of Damage at the max effect. This is in %, a value of 0.1, will cause damage to reduce down to 10% at the furthest distance past "Distance" Value.  Range is from 0 to 1.  Anything less than 0 will disable falloff.


***

## Grids

```cs
                Grids = new GridSizeDef
                {
                    Large = -1f,
                    Small = -1f,
                },
```
This modifies Damage dealt to Grids.

It is a multiplier, so a value of 0.1 results in dealing only 10% of your BaseDamage when hitting Grids.

A value of 2, will result in 200% (Double Damage), if hitting Grids.

Large-Grid & Small-Grid, respond to their respective grid-sizes, and are independent of each other.


***

## Armor

```cs
                Armor = new ArmorDef
                {
                    Armor = -1f,
                    Light = -1f,
                    Heavy = -1f,
                    NonArmor = -1f,
                },
```

### Armor
- A global modifier for any type of armor

### Light
- A modifier for light armor

### Heavy
- A modifier for heavy armor

### NonArmor
- Anything that isn't armor, batteries, LCD's, anything.

***

## Shields

```cs
                Shields = new ShieldDef
                {
                    Modifier = 10f,
                    Type = Energy,
                    BypassModifier = -1f,
                },
```

### Modifier
- An overal damage modifier towards shields (see [cheatsheet](https://github.com/sstixrud/WeaponCore/wiki/Ammo-DamageScales#modifier-values-cheat-sheet))

### Type 
- Your options for the kind of damage you want to do to shields 
  - Kinetic
  - Energy
  - Emp
  - Bypass
- Note that Kinetic and Energy can be affected by a user's shield modulation.
- EMP will progressively damage/disable the shield block directly

### BypassModifier
- A percentage reduction of the ammo as it bypasses shields
  - 0.25f will reduce your BaseDamage to 25%, if a Shield is bypassed.

***

## Custom 

```cs
                Custom = new CustomScalesDef
                {
                    IgnoreAllOthers = false,
                    Types = new[]
                    {
                        new CustomBlocksDef
                        {
                            SubTypeId = "Test1",
                            Modifier = -1f,
                        },

                        // you can have as many as you want
                    },
                },
```

This is a setting for enthusiasts, who want to tweak specific damage to specific blocks, be they mod blocks or vanilla blocks

### SubTypeId
- The SubTypeId of the block you want to have a specific damage modifier

### Modifier 
- See [cheatsheet](https://github.com/sstixrud/WeaponCore/wiki/Ammo-DamageScales#modifier-values-cheat-sheet)

### IgnoreAllOthers
- Any block that does not match the custom blocks defined, will be ignored (passed through) by ammo


