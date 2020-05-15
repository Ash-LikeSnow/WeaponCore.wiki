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
                    },
```
## Descriptions:

**SubtypeId** - The SubTypeID you set in your block's `Cubeblock.sbc` file

**AimPartId** - Where the turret "sees" from, this can usually be "None" or your elevation subpart

**MuzzlePartId** - The subpart, if present, that contains all of your muzzle empties

**AzimuthPartId** - The subpart on your model that rotates left and right

**ElevationPartId** - The subpart on your model that rotates up and down


## Extra:

If your weapon is static (not a turret,) set everything but `SubtypeId` to be "None" (case-sensitive)

You can have multiple mount point definitions! [See here](https://github.com/sstixrud/WeaponThread/blob/master/Data/Scripts/WeaponThread/Gatling.cs#L14-L31)