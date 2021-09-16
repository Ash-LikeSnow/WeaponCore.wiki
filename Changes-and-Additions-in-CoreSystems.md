# Work in Progress

## Incompatible changes:
* Energy/Kinetic Damage is no longer unique to shields and has been moved out of the Shields section in AmmoDef.
* It is now set in a new _DamageType_ section in DamageScales.
* Damage type of ammo **Base**, **AreaEffect**, and **Detonation** can now be set independently.
* Shield damage is still only one type per ammo, default value of "ShieldDefault" is treated as Energy.
* Shields Type can now be either **Default**, **Heal**, **Bypass**, or **Emp**.

### In summary, weapon mods using the old config system **(WeaponThread)** will all default to dealing only **Energy** damage until updated to the new config system **(CoreParts)**.
### [Link to CoreParts repository](https://github.com/sstixrud/CoreParts)