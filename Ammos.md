## Snippet
```cs
Ammos = new [] {
                AmmoType1,
                AmmoType2
            },
```

## Description

This block is where you tell the weapon what [ammo definitions](https://github.com/sstixrud/WeaponCore/wiki/Ammo-Configuration#ammo-definitions) you want it to be able to use.

*Note: be aware that if you're using [patterns](https://github.com/sstixrud/WeaponThread/blob/master/Data/Scripts/WeaponThread/AmmoTypes.cs#L47-L57) or [shrapnel](https://github.com/sstixrud/WeaponThread/blob/master/Data/Scripts/WeaponThread/AmmoTypes.cs#L39-L46), you need to list all the ammo available to the shrapnel/pattern definitions, or the weapon won't fire the shrapnel or pattern ammo.*