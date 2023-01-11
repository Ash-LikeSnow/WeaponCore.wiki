## Invisible frag, bare minimum:
```
private AmmoDef Example_Ammo => new AmmoDef
{
    AmmoMagazine = "Energy",
    BaseDamage = 100,
    NoGridOrArmorScaling = true, 
    Trajectory = new TrajectoryDef
    {
        DesiredSpeed = 300,
        MaxLifeTime = 120,
    },
};
```


## Invisible frag with grid/armor modifiers:
```
private AmmoDef Example_Ammo => new AmmoDef
{
    AmmoMagazine = "Energy",
    BaseDamage = 100,
    Trajectory = new TrajectoryDef
    {
        DesiredSpeed = 300,
        MaxLifeTime = 120,
    },
    DamageScales = new DamageScaleDef
    {
        Grids = new GridSizeDef
        {
            Large = 0.5f,
            Small = 1.5f,
        },
        Armor = new ArmorDef
        {
            Armor = -1f,
            Light = -1f,
            Heavy = -1f,
            NonArmor = -1f,
        },
    },
};
```