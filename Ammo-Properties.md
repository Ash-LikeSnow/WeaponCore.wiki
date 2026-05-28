# Sections:

**You can delete sections that will not be needed/used.  The only special consideration is DamageScales.  If you don't need it, set NoGridOrArmorScaling = true and then delete away.  [Examples can be found here.](https://github.com/Ash-LikeSnow/WeaponCore/wiki/Ammo---Trimming-Sections)**

***

## AmmoMagazine
- **You do not need to make a Magazine named "Energy", there is an "Energy" AmmoMagazine entry in WeaponCore itself. Do not override it.**
**NOTE THAT YOUR VANILLA WEAPON SBC SHOULD POINT TO ENERGY FOR THE MAGAZINE, OR IT WILL EAT AT LEAST ONE MAGAZINE OF YOUR AMMO**

## Health
- Health is the projectile's HP pool when facing point-defense weapons or AntiSmart EWAR.  Projectiles with a Health of 0 are NOT targetable or interceptable by AntiSmart EWAR.
- Typical projectile health values range from 1-5 for rockets/small missiles, 6-20 for heavier "torpedoes," and upwards of 80 for drones.
- The "damage" done in projectile on projectile hits is derived from the HealthHitModifier, not BaseDamage
- Further info on damage vs health in projectile on projectile hits:
    - If your attacking projectile has a health > 0, it will deduct the HealthHitModifier damage done to the target from its own health.
    - If your attacking projectile has a health = 0, the HealthHitModifier damage it does will be deducted from the primary damage field.
    - If the attacking projectile health or primary damage drops below 0, it will die.
    - In either case, a projectile with EOL will detonate on hitting another projectile and die.
    - This should not have a noticeable impact on non-smart anti projectile weapons.

## Mass/Recoil Physics 
- Mass is kilograms, and is multiplied by velocity upon impact.  Shape diameter has no impact, as we're not modelling point loads.
- BackKickForce is in newtons, and is applied to the firing grid from the muzzle.

***

## **Shrapnel/Fragment Section**

Fragments, or shrapnel, are spawned upon the death of the current projectile.  There are many options to control the quantity and distribution of fragments, detailed at the [Ammo - Fragment Properties](https://github.com/Ash-LikeSnow/WeaponCore/wiki/Shrapnel-System) page.

***

## **Damage Scales Section**

Damage Scales are modifiers that alter how much damage is applied to various items, block types, or shields.  For full details please visit [Ammo - Damage Scales](https://github.com/Ash-LikeSnow/WeaponCore/wiki/Damage-Scales)

***
## **Area Of Effect Section**

These effects can apply damage to a range of blocks based upon custom settings.  They can be thought of as blast, explosive, splash, etc.  Consult [Ammo - AOE Properties](https://github.com/Ash-LikeSnow/WeaponCore/wiki/AOE-Update) for specifics.

There is an additional group of effects, collectively called EWAR, that can be utilized as well.  **IF ANY EWAR SETTING IS USED, BASE OR AOE DAMAGE WILL NOT BE APPLIED!**  They go above and beyond basic damage, with unique alterations to block or grid behavior.  Full details can be found on the [Ammo - Electronic Warfare System (EWAR)](https://github.com/Ash-LikeSnow/WeaponCore/wiki/Electronic-Warfare-System) page.

***


## **Beam Section**
- Weapon RPM should be 3600 for "laser" type constant effects. Otherwise, make sure to put a trail w/ decent `TimeRendered` on the beam to avoid flashing lights.
- `VirtualBeams` and `OneParticle` should be used (true) for optimal performance. Note that `VirtualBeams` will require Pattern setups.
- Beams that should interact with asteroids should have `FakeVoxelHitTicks` > 0 to avoid lag - Raycasting into voxels is incredibly performance intensive. 

## **Trajectory Section**
- Please set a `MaxLifeTime`!  Since projectiles inherit ship velocities, you can accidentally make a projectile that sits in space "forever"
- `TotalAcceleration` is essentially deltaV, used for **both** accel and turning. Only works with Smart ammos, and does NOT account for gravity.
- `GravityMultiplier` > 0 will allow a projectile to experience gravity.  Low values, like 0.20, can be used to have a projectile slowly fall, whereas higher values can give a greatly exaggerated arc.  Artificial gravity does nothing to projectiles. Because Keen gravity falls off to the seventh power, "normal" gravity arc math is adopted by WC.  This means the gravity amount/direction can't be updated after firing.
- `DeaccelRate`: Only works for mines and EWAR projectiles.  Any value >0 will cause the projectile to slow based upon acceleration (must be >0 to work) to stop at max trajectory.  Make sure max life time is long enough for projectile to slow, or oddities may occur.

Visit the [Ammo - Guidance System (Homing, Mines, Self-Guided)](https://github.com/Ash-LikeSnow/WeaponCore/wiki/Projectile-Guidance-Systems)
 for details on smarts and guidance types.

***
## **AmmoGraphics, Tracer, Audio Sections**

These are the audio and visual components of your ammo, and include hit effects.  Consult [Ammo - Audio Visual](https://github.com/Ash-LikeSnow/WeaponCore/wiki/Ammo---Audio-Visual) for specifics.
