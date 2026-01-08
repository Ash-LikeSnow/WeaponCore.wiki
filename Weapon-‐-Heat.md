- Makes prohibit HUD painter remove the terminal controls/actions pertaining to it
  - Tested in SP and on DS (mostly a clientside fix)
- Add int `AmmoDef.HeatNeededToFire`
  - Makes an ammo require heat in order to be able to be fired.
  - With DisableOverheat and AllowNegativeHeatModifier you can turn heat into a powerup bar to be spent on more powerful ammos which subtract heat, or make certain ammos only available on high heat levels.
  - It should be noted that this does NOT subtract the heat, use `AmmoDef.AllowNegativeHeatModifier` to subtract the desired amount.
  - This still needs some sort of terminal display for why the weapon won't fire if this happens.
  - Tested in SP but should be fine on DS
- Add bool `WeaponDefinition.HardPointDef.LoadingDef.DisableOverheat`
  - Disables weapon overheating, but keeps DegradeRof. Useful if you want DegradeRof but want the weapon to keep shooting even at max heat.
  - (At some point I want to make the heat bar when this happens white rather than red but idk how to texture and don't really want to find out.)
  - Tested in SP but should be fine on DS
- Add bool `AmmoDef.AllowNegativeHeatModifier`
  - Bypasses ammo.AmmoDef.HeatModifier > 0 check to allow ammo types to reduce heat on weapons. Done this way to preserve backwards compatibility.
  - Useful for having ammo types that take away rather than give heat.
- Add bool `AmmoDef.AmmoAudioDef.OverrideShotSound`
  - When true, will use the ammo's ShotSound regardless of the given weapon's shot sound.
  - Technically this can already be done with weapon sound set to an empty string w/ all ammos setting theirs but this would make it easier for "special ammos" to have a special sfx on multiple weapons with different shot sounds (this also wasn't notated anywhere).
  - Tested in SP but should be fine on DS
- Add bool `AmmoDef.IgnoreGrids`
  - Disables collisions with grid and defense shields. Designed for fragments designed to time things (where a grid could disrupt) or for anti projectile weapons being able to fire through grids.
  - While this allows weapons to fire through their own grids, they will not automatically do so (because raycast checks only return the nearest hit entity, and skipping ray checks could result in the weapon trying to fire through voxels when it shouldn't). 
  - (I don't feel like figuring out a solution that doesn't use the raycast function which returns all hit entities. Changes in WeaponTracking relating to this were trying to fix this but keeping them in is a small performance boost.)
  - Tested in SP but should be fine on DS
- Add struct `WeaponDefinition.HardPointDef.LoadingDef.DegradeSettingsDef` and a `DegradeSettingsDef` field to `WeaponDefinition.HardPointDef.LoadingDef`|
  - if DegradeRof is active (heat went above `HeatThresholdStart` and has not went below `HeatThresholdEnd`, and `Loading.DegradeRof = true`), then multiply rof by a linear interpolation between RofAt0Heat and RofAt100Heat, using CurrentHeat/MaxHeat as the value.
  - Add float `HeatThresholdStart` - Heat percentage where DegradeRof activates, until heat percentage goes below `HeatThresholdEnd`; mustbe between 0.00001f and 1f or it defaults to 0.8f
  - Add float `HeatThresholdEnd` - Heat percentage where DegradeRof ends, until heat percentage goes back above `HeatThresholdStart`; must be between 0.00001f and 1f or it defaults to 0.4f
  - Add float `RofAt0Heat` - ROF multiplier when DegradeRof is active, if heat was at 0%, NOT when it is at the start threshold; must be greater than 0 or it defaults to 1f
  - Add float `RofAt100Heat` - ROF multiplier when DegradeRof is active, if heat was at 100%, NOT when it is at the end threshold; must be greater than 0 or it defaults to 0.25f
  - Tested in SP but should be fine on DS
- Implement GetMaxPower in the API (was todo)
  - Tested in SP but should be fine on DS
- Add float `WeaponDefinition.HardPointDef.LoadingDef.HeatSinkRateOverheatMult`
  - Multiplier to `LoadingDef.HeatSinkRate` when the weapon is overheated. 0 disables, negative values are allowed. Beware this makes a weapon unusable should it overheat if it doesn't also have negative `LoadingDef.HeatSinkRate`, which does not work properly at the moment (heat does not update unless it has heat).
  - Tested in SP but should be fine on DS
  
New stuff will need to be added to CoreParts. Descriptions put here should be sufficient for the comments.

I should also mention that the new stuff bricks DPS calcs if used... I don't even want to know how cancer that will be to fix.