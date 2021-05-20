The Shrapnel System, is an Ammo CS line set, that allows you to spawn another "Projectile", on the death of your current Projectile.

The System does not care, what kind of projectile, you spawn, it can be Beams, Missiles, bullets, EWAR, whatever you please, as long as you properly, identify it.

```
            Shrapnel = new ShrapnelDef
            {
                AmmoRound = "AmmoNameHere",
                Fragments = 100,
                Degrees = 15,
                Reverse = false,
                RandomizeDir = false, 
            },
```


AmmoRound, is found in your Ammo CS File', for the Ammo you want to spawn as Shrapnel.

```
private AmmoDef YourShrapnelAmmoClassID => new AmmoDef // From your Ammo CS File, 
        {
            AmmoMagazine = "Energy",
            AmmoRound = "MyShrapnelPattern",
```
This is your Shrapnel Ammo Definition; This is what you intend, to have spawn as shrapnel.

```
private AmmoDef YourAmmoClassID => new AmmoDef // From your Ammo CS File, 
        {
            AmmoMagazine = "Energy",
            AmmoRound = "MyAmmo",
```
This is your Normal Ammo Definition; This is what you fire.

The First YourShrapnelAmmoClassID , is your Ammo Class ID, this not what you use for Shrapnel, this is what you NEED to put in your Weapon's Ammo list however, for it to function in the Shrapnel system.
`HardPointUsable = false, // set to false if this is a shrapnel ammoType and you don't want the turret to be able to select it directly.`
Your shrapnel must also have this line, set to false.

In this case, "MyShrapnelPattern" is what you put down.

```
            Shrapnel = new ShrapnelDef
            {
                AmmoRound = "MyShrapnelPattern",
                Fragments = 100,
                Degrees = 15,
                Reverse = false,
                RandomizeDir = false, 
            },
```
This will now spawn, your Shrapnel, 100 of them, at randomized between 0 & 15 degrees forward.

Reverse, fires this backwards, while Randomize randomizes all directions: Great for EWAR Deployment, while Randomize is great for explosives.

## Notes about Shrapnel

* Every Shrapnel, must be on your Weapon's Ammo List, in order to function, and must be "HardpointUsable" False, or it will not spawn properly.

* Keep in mind your Ammo's Performance cost, when Spawned in Bulk; 100 10-meter bullets is a candle, to the Bonfire of 100 Homing 20km-ranged missiles.

* Shrapnel, is a full ammo projectile, and can do anything, an normally spawned ammo can do, including Shrapnel; Shrapnel, for these, must still be on the Original Weapon's Ammo list -- Do not make an Infinity Loop, you will crash yourself.

* Shrapnel, does not require the Energy Magazine type, it can do either, It is suggested to have your Shrapnel use Energy, regardless if your Main Ammo uses Physical Magazines, to ensure no odd behaviors.

