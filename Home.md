# Welcome to the WeaponCore Modder Wiki!
This Wiki, contains additional Information, intended to be paired (for best results, Optional), with the Tutorial Files available on the WeaponCore Discord; Pages are constantly being updated, expanded, and added, as the Systems are changed, refined, and expanded.

WeaponCore 2.X, or CoreSystems, comprises the APIs and code base, whereas CoreParts contains the weapon, armor, or system modder-level "blueprint" for creation.  Take a look at [CoreParts](https://github.com/sstixrud/CoreParts) for the proper structure and sample files. 

While we work, on Transitioning to WeaponCore 2.0 & New Documention, we still have this older generation tutorial, available as a reference point:  [WeaponThread Examples](https://cdn.discordapp.com/attachments/804196401675501588/840338937296977930/WeaponThreadExamples.zip) to get a general sense of how your files should be structured.


## Note From Kreeg; Wiki is Content is still being updated, checked, expanded, and Re-worked, from previous Generations, and for the new Major version.

```
Mod Folder
└── Data
    ├── Scripts/WeaponThread
    │           ├── script
    │           │   └──[slave files]
    │           ├── AdvancedAnimation.cs
    │           ├── AmmoTypes.cs
    │           ├── Weapon.cs
    │           └── MasterConfig.cs
    └── [SBC files]
```

Note: everything except for `MasterConfig.cs` is *loosely named* - meaning they can be named whatever you want, for organizations sake.

Please, for the sake of any Bug-fixing, or assistance, try to keep names containing "Ammo" for Ammo CS, Weapon (Or some identifier that it's a weapon), Animation (at the end, or where-ever), so your CS files can be identified more easily, so we can help you with less trouble.

The same can be asked for SBCs, as a "Weapon" SBC that contains Cubeblock Entries but no Weapon entries can be quite troublesome for solving problems.

More specific information can be found in the sidebar.
