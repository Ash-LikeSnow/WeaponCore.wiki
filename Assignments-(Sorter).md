## Snippet:
```cs
            Assignments = new ModelAssignmentsDef 
            {
                MountPoints = new[] {
                    new MountPointDef {
                        SubtypeId = "",
                        AimPartId = "",
                        MuzzlePartId = "",
                        AzimuthPartId = "",
                        ElevationPartId = "",
                        DurabilityMod = 1f,
                        IconName = ""
                    },
                },
                Barrels = new [] {
                    "muzzle_barrel_001",
                    "muzzle_barrel_002",
                    "etc"
                },
            },
```
## Mountpoints:

**SubtypeId** - The SubTypeID you set in your block's `Cubeblock.sbc` file

**! AimPartId** - THIS IS ESSENTIALLY OBSOLETE, SET TO "None"

**MuzzlePartId** - The subpart, if present, that contains all of your muzzle empties

**AzimuthPartId** - The subpart on your model that rotates left and right

**ElevationPartId** - The subpart on your model that rotates up and down

**DurabilityMod** - Durability modifier for subpart sections of a weapon

**IconName** - a dds icon, this will be set as the icon in the inventory slots of your weapon when nothing is populating them

*Note: you can exclude the `subpart_` tag from any entries (`subpart_my_object` would just be `my_object`)*

## Barrels:

This array is where you list all of the available barrel empties you expect the weapon to use.

## Extra:

 * If your weapon is static (not a turret,) set everything but `SubtypeId` to be "None" (case-sensitive) 

   * This tells the weapon that empties like barrels are on the main model (not a subpart) and that it shouldnt be looking for other subparts.

 * You can have multiple mount point definitions! [See here](https://github.com/sstixrud/WeaponThread/blob/master/Data/Scripts/WeaponThread/Gatling.cs#L16-L37)