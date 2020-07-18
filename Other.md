# Other - Random stuff

```cs
                Other = new OtherDef {
                    GridWeaponCap = 0,
                    RotateBarrelAxis = 0,
                    EnergyPriority = 0,
                    MuzzleCheck = false,
                    Debug = false,
                },
```

### GridWeaponCap
 * Enables weapon placement limits on a per-grid basis, if cap is reached, the user will have the block deselected before they can place more.
    * The smallest weapon cap assigned to a subTypeId takes priority.

### RotateBarrelAxis
 * 0 = No barrel rotation
 * 1 = X axis
 * 2 = Y axis
 * 3 = Z axis

### EnergyPriority
 * 0 = Lowest - Shares power with shields.
 * 1 = Medium - Shares power with thrusters and overpowers shields.
 * 2 = Highest -  Does not share power, it will use all available power until energy requirements met.

### MuzzleCheck
 * Enables Line-of-Sight checking for each individual barrel
    * It is worth noting that LOS checking is already a thing, but defaults to subpart center with this off
    * With this on, WeaponCore will check each barrel for LOS, and gets more expensive to do as barrel count rises

### Debug
 * Shows various debug lines on the weapon, and prints debug info to the terminal.