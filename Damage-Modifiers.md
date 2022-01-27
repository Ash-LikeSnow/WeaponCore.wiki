# Damage Modifiers

Damage Modifiers, are multipliers that increase, or decrease damage to specific target types, block types, or to change behavior against Shields (Defense Shields Specifically)

These Modifiers, primarily are multiplying your Projectile's BaseDamage Value.

* An Projectile with a BaseDamage of 100 (1 Steel Plate's worth), against an block of Light armor, with no modifier deals 100 Damage
* An Projectile with a BaseDamage of 100 (1 Steel Plate's worth), against an block of Light armor, with 1.5f modifier deals 150 Damage
* An Projectile with a BaseDamage of 100 (1 Steel Plate's worth), against an block of Light armor, with 0.5f modifier deals 50 Damage

This is the basic concept.



***



```
Characters = -1f,
                Grids = new GridSizeDef
                {
                    Large = -1f,
                    Small = -1f,
                },
                Armor = new ArmorDef
                {
                    Armor = -1f,
                    Light = -1f,
                    Heavy = -1f,
                    NonArmor = -1f,
                },
```

This is a basic Modifier section, with no Modifier bonuses or penalties to any type of grid, or armor.

Shields have their own area, which will be explained in another part of this page.


***


## Grids

```
   Large = -1f,
   Small = -1f,
```
These are the Grid Type Modifiers.

Small-Grid is given additional resistance, than Large-Grid by default, that this setting further adds onto; Primarily, this added resistance is on weaponry, listed as NonArmor.


***


## Armor

` Armor = -1f,`
This is the General Armor Modifier; It affects armor blocks.

Armor, when dealt increasing high force, will deform increasingly quickly, which can trigger unintended Keen armor deformation damages, which can break nearby blocks.

` Light = -1f,`
This is specific to blocks classified (by Keen, or by MasterConfig files) as Light Armor.

Light Armor has no special characteristics, to account for, unless additional mods are added.


` Heavy = -1f,`
This is specific to blocks classified (by Keen or by MasterConfig files) as Heavy Armor.

Heavy Armor, has a natural 50% Resistance to Damage, (in vanilla, specific to cubes only), keep this in mind, when adjusting this value.

` NonArmor = -1f,`
This is the general modifier for all blocks not classified as a type of armor, this means Thrusters, Cockpits, Turrets, Guns, Reactors, and more.

As this includes Turrets & other Weapons, which can have their own increased Damage Mitigation, keep aware of what the intended target is when setting this. 
```
 Armor = new ArmorDef
                {
                    Armor = -1f,
                    Light = -1f,
                    Heavy = 0.25f,
                    NonArmor = -1f,
                },

```
In This example, the projectile will deal 100% of damage against Light armor, and 75% reduced damage against HeavyArmor, this damage is then further Reduced by 50% due to HeavyArmor's natural resistances.

A Projectile of 100 Damage, if used for this example will do;
* 100 Damage to Light Armor
* 25 Damage to Heavy Armor (12.5, after Resistances)
* 100 Damage to Non Armor


```
 Armor = new ArmorDef
                {
                    Armor = -1f,
                    Light = 2f,
                    Heavy = -1f,
                    NonArmor = 3f,
                },

```
In This example, the projectile will deal 200% of damage against Light armor, and 100% damage against HeavyArmor, this damage is then Reduced by 50% due to HeavyArmor's natural resistances.

In this example, NonArmor also will take 300% of the Projectile's Damage, due to the `NonArmor = 3f,` changes.

A Projectile of 100 Damage, if used for this example will do;
* 200 Damage to Light Armor
* 100 Damage to Heavy Armor (50, after Resistances)
* 300 Damage to Non Armor


```
 Armor = new ArmorDef
                {
                    Armor = -1f,
                    Light = -1f,
                    Heavy = 0f,
                    NonArmor = 0.5f,
                },

```
In This example, the projectile will deal 100% of damage against Light armor, and 100% reduced damage against HeavyArmor, this damage is then further Reduced by 50% due to HeavyArmor's natural resistances.

In this example, NonArmor also will take only 50% of the Projectile's Damage, due to the `NonArmor = 0.5f,` changes.

A Projectile of 100 Damage, if used for this example will do;
* 100 Damage to Light Armor
* 0 Damage to Heavy Armor (0, after Resistances)
* 50 Damage to Non Armor




***

## Shields

Shields take damage in 2 types (Energy & Kinetic), this is paired to the Shield Modulation capabilities, Shields modulated reduce & increase damage from your Projectile, based on your Damage Type (Bypass deals Energy Damage to the shield, when it splits damage, the remaining damage is dealt to the grid using your BaseDamage's type).

Shield Modifiers are for their specific projectile, and will not be inherited by spawned Shrapnel.


```
Shields = new ShieldDef
                {
                    Modifier = -1f,
                    Type = Kinetic,
				
```

This is an "Kinetic" Type, that has no modifiers to projectile shield damage.

```
Shields = new ShieldDef
                {
                    Modifier = 0.25f,
                    Type = Kinetic,
				
```
This is an example, of an "Kinetic" Type, that reduces projectile shield damage by 50% (0.5x)

```
Shields = new ShieldDef
                {
                    Modifier = 5f,
                    Type = Energy,
				
```
This is an example, of an "Energy" Type, that increases projectile shield damage by 500% (5x)

```
Shields = new ShieldDef
                {
                    Modifier = -1f,
                    Type = Energy,
BypassModifier = 0.5f
				
```
This is an example of an "Energy" Type, that ignores the Shield at a cost of 50% of its damage being delivered to the shield, and the rest to the Ship\Station under the Shield: Shrapnel is not affected by this Modifier, and if spawned on impact, from a shield-piercing projectile, will not be reduced by this %


```
Shields = new ShieldDef
                {
                    Modifier = -1f,
                    Type = Energy,
BypassModifier = -1f
				
```

This is an example, of an intact Bypass line, that is disabled.


***


