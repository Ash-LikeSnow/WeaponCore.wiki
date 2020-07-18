# Start of file

```cs
using static WeaponThread.WeaponStructure.WeaponDefinition;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef.ShapeDef.Shapes;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef.GraphicDef;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef.TrajectoryDef;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef.TrajectoryDef.GuidanceType;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef.DamageScaleDef;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef.DamageScaleDef.ShieldDef.ShieldType;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef.AreaDamageDef;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef.AreaDamageDef.AreaEffectType;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef.GraphicDef.LineDef;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef.GraphicDef.LineDef.Texture;
using static WeaponThread.WeaponStructure.WeaponDefinition.AmmoDef.GraphicDef.LineDef.TracerBaseDef;
namespace WeaponThread
{
    partial class Weapons
    { // Don't edit above this line
```

This is the basic stuff that you don't really need to touch, the same as the weapon config.

# Ammo Definitions

```cs
        private AmmoDef AmmoType1 => new AmmoDef
        {
```

Just under all the `using`s, you'll see a line with your ammo definition, `AmmoType1` is the accessible name of the ammo, and that's what you list in [Ammos](https://github.com/sstixrud/WeaponCore/wiki/Ammos) in the main weapon config.

You are fully able to put multiple weapon definitions in the same file, you can see this in the [WeaponThread Ammo File](https://github.com/sstixrud/WeaponThread/blob/master/Data/Scripts/WeaponThread/AmmoTypes.cs) as it has two ammo types: [AmmoType1](https://github.com/sstixrud/WeaponThread/blob/master/Data/Scripts/WeaponThread/AmmoTypes.cs#L18) and [AmmoType2](https://github.com/sstixrud/WeaponThread/blob/master/Data/Scripts/WeaponThread/AmmoTypes.cs#L320) - be careful not to forget any brackets.

***

With this in place, you can now look to the sidebar for specific information, or click one of the links below.

  * [Initial Setup](https://github.com/sstixrud/WeaponCore/wiki/Ammo-Initial-Setup)
  * [Shape](https://github.com/sstixrud/WeaponCore/wiki/Ammo-Shape)
  * [ObjectsHit](https://github.com/sstixrud/WeaponCore/wiki/Ammo-ObjectsHit)
  * [Pattern](https://github.com/sstixrud/WeaponCore/wiki/Ammo-Pattern)
  * [Shrapnel](https://github.com/sstixrud/WeaponCore/wiki/Ammo-Shrapnel)
  * [DamageScales](https://github.com/sstixrud/WeaponCore/wiki/Ammo-DamageScales)
  * [AreaEffect](https://github.com/sstixrud/WeaponCore/wiki/Ammo-AreaEffect)
  * [Beams](https://github.com/sstixrud/WeaponCore/wiki/Ammo-Beams)
  * [Trajectory](https://github.com/sstixrud/WeaponCore/wiki/Ammo-Trajectory)
  * [AmmoGraphics](https://github.com/sstixrud/WeaponCore/wiki/Ammo-AmmoGraphics)
    * [Particles](https://github.com/sstixrud/WeaponCore/wiki/Ammo-Particles)
    * [Lines](https://github.com/sstixrud/WeaponCore/wiki/Ammo-Lines)
  * [AmmoAudio](https://github.com/sstixrud/WeaponCore/wiki/Ammo-AmmoAudio)