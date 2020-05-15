## Snippet 

```cs
        private AmmoDef AmmoType1 => new AmmoDef
        {
            AmmoMagazine = "Energy",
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

## Variable Descriptions

### **AmmoMagazine**

- The Magazine Item The Ammo uses \ Consumes, when firing. 
- If Set to "Energy", the weapon is considered an energy weapon.
- While set to "Energy", this switches the "Weapon"s "Reload Time" into a Charge System.


### **AmmoRound**

- The Name displayed In-game to the Player, when Switching Ammunition Types, if multiple are available, to the weapon.


### **HybridRound**

- This enables or disables, the "EnergyCost" variable. 
- When Hybrid is 'True', the Ammunition when fired, takes both the "AmmoMagazine" and the energy drain rating.


### **EnergyCost**

- This is a Modifier value, being used as a Multiplier. 
- 1, means 1x the energy equation created from the Ammo's stats.
- This math is `( ( EnergyCost * DefaultDamage ) * ShotsPerSecond ) * BarrelsPerShot ) * ShotsPerBarrel )`
  - Default Damage is your Damage Value without the Modifiers. 
  - Barrels Per Shot, Refers to the number of Active Barrels firing per shot, 
  - Shots per barrel, refers to number of projectiles spawned in the same instant per Barrel.


### **BaseDamage**

- This is your Ammunition's Damage before Modifiers. 
- To give a Baseline, A Steel Plate is 100. So BaseDamage of 100, would kill 1 Steel plate before modifiers.
 

### **Mass**

- This is the Impulse, or Velocity applied onto your target, when the ammunition hits.
- At 100, this is a force of 100 units applied onto them; This is enough to hit max speed on an engineer without dampeners-on.


### **Health**

- If this is above 0, it allows your Ammunition to be targeted by Weapons.
- When Above 0, this is how much Damage your Ammunition can take from other Weapons, before dying, exploding, or similar.

### **BackKickForce**

- This is the force, applied onto the Parent Grid, when the Ammunition is fired.
- At 100, this is enough to hit max speed, without dampeners on an Engineer.

### **HardPointUsable**

- If False, prevents Players from switching to, or seeing this Ammunition as an option in a weapon.
- If true, this allows players to see & select this ammunition as an option in supported weapons.
- This value should be false, when using it for "Shrapnel" Effects.