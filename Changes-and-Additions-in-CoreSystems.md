# Work in Progress

### [Spreadsheet listing all changes from WeaponThread to CoreSystems](https://docs.google.com/spreadsheets/d/1GQf2qdEADOsqj3NkYY6lh9mcG6UutOR89yTZ8mJbiCc/edit#gid=0)

## Incompatible changes
* Energy/Kinetic Damage is no longer unique to shields and has been moved out of the Shields section in AmmoDef.
* It is now set in a new _DamageType_ section in DamageScales.
* Damage type of ammo **Base**, **AreaEffect**, and **Detonation** can now be set independently.
* Shield damage is still only one type per ammo, default value of "ShieldDefault" is treated as Energy.
* Shields Type can now be either **Default**, **Heal**, **Bypass**, or **Emp**. **NOTE:** Bypass and Emp do nothing at the moment, and may be removed in future.

### In summary, weapon mods using the old config system **(WeaponThread)** will all default to dealing only **Energy** damage until updated to the new config system **(CoreParts)**.
### [Link to CoreParts repository](https://github.com/sstixrud/CoreParts)


## Armor Definitions
Instead of specifying list of subtypeIds to be treated as light or heavy armor, CoreParts lets you create an individual definition for any block.
[See example file.](https://github.com/sstixrud/CoreParts/blob/master/Data/Scripts/CoreParts/Armor.cs)
* "Kind" can be **Light**, **Heavy**, or **NonArmor**.
* Each block can have unique resistances against Kinetic and Energy damage.
* These are resistances, not damage multipliers, so higher values mean less damage taken.