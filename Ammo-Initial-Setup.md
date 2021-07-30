## Snippet 

```cs
        private AmmoDef AmmoType1 => new AmmoDef
        {
            AmmoMagazine = "",
            AmmoRound = "MyAmmoName",
            HybridRound = false, 
            EnergyCost = 0.88f,
            BaseDamage = 1000f,
            Mass = 0f, 
            Health = 1000,
            BackKickForce = 0f,
            EnergyMagazineSize = 500,
            HardPointUsable = true, 
```

***

`private AmmoDef AmmoType1 => new AmmoDef` 

- This line creates the root of your ammo
- You can change `AmmoType1` to anything you want, as its just an identifier
- This name is what you put in the `Ammos` section of your main weapon definition

## Variable Descriptions

### **AmmoMagazine**

- The Magazine item the Ammo uses / consumes, when firing. 
- If Set to "Energy", the weapon is considered an energy weapon.
- While set to "Energy", this switches the "Weapon"s "Reload Time" into a Charge System.
- This is the name also displayed to the player


### **AmmoRound**

- Unique identifier for each ammo definition.
- Used to specify Shrapnel, Patterns, and server config Ammo Modifiers.
- Is displayed as ammo name in terminal.


### **HybridRound**

- This enables or disables, the "EnergyCost" variable if the ammo fired is an actual physical ammo.
- When Hybrid is 'True', the Ammunition when fired, takes both the "AmmoMagazine" and the energy drain rating.


### **EnergyCost**

- This is a Modifier value, being used as a Multiplier. 
- 1, means 1* the energy equation created from the Ammo's stats.
- This math is `( ( EnergyCost * DefaultDamage ) * ShotsPerSecond ) * BarrelsPerShot ) * ShotsPerBarrel )`
  - Default Damage is your Damage Value without the Modifiers. 
  - Barrels Per Shot, Refers to the number of Active Barrels firing per shot, 
  - Shots per barrel, refers to number of projectiles spawned in the same instant per Barrel.


### **BaseDamage**

- This is your ammunition's damage before modifiers. 
- To give a baseline, A Steel Plate is 100. So BaseDamage of 100, would do 1 Steel plate worth of integrity damage before modifiers.
 

### **Mass**

- This is the impulse, or velocity applied onto your target, when the ammunition hits.
- At 100, this is a force of 100 units applied onto them; This is enough to hit max speed on an player without dampeners on.


### **Health**

- If this is above 0, it allows your Ammunition to be targeted by Weapons.
- When above 0, this is how much damage your projectile can take from other weapons, before dying, exploding, or similar.

### **BackKickForce**

- This is the reactionary force applied onto the Parent Grid when the ammunition is fired.

### **EnergyMagazineSize**

- If you are not using any physical ammo, you can use this to set how many shots this ammo type can fire before reloading.

### **HardPointUsable**

- If False, prevents players from cycling to, or seeing this ammunition as an option in a weapon.
- If true, this allows players to see & cycle to this ammunition as an option in supported weapons.
- This value should be false, when using it for "Shrapnel" or "Pattern" effects.