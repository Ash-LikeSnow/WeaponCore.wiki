# Work in Progress

## Incompatible changes:
* Energy/Kinetic Damage is no longer unique to shields and has been moved out of the Shields section in AmmoDef.
* It is now set in a new _DamageType_ section in DamageScales.
* Damage type of ammo **Base**, **AreaEffect**, and **Detonation** can now be set independently.
* Shield damage is still only one type per ammo, default value of "ShieldDefault" is treated as Energy.
* Shields Type can now be either **Default**, **Heal**, **Bypass**, or **Emp**.