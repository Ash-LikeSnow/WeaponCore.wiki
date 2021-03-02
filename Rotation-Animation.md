Rotation is kinda bunk at the moment.

The following:
```cs
LinearPoints = new[]
      {
         Transformation(0, 0, 0), //linear movement //Z = forward
      },
```
breaks rotation

***

The following:
```cs
LinearPoints = new XYZ[0],
```
lets rotation work

The rest of this is undocumented. I encourage you to join the [WeaponCore Discord](https://discord.gg/qyEtQwPC5K) and ask around for help.