## Basic non-energy fixed weapon:
```CS
        WeaponDefinition LargeBlockArtillery => new WeaponDefinition
        {
            Assignments = new ModelAssignmentsDef
            {
                MountPoints = new[] {
                    new MountPointDef {
                        SubtypeId = "LargeBlockLargeCalibreGun", 
                        MuzzlePartId = "None", 
                        AzimuthPartId = "None", 
                        ElevationPartId = "None",
                    },
                    
                 },
                Muzzles = new[] {
                    "muzzle_missile_001",
                },
            },            
            Targeting = new TargetingDef //Note this is used by the CTC
            {
                Threats = new[] {
                    Grids, 
                },
                SubSystems = new[] {
                    Power, Utility, Offense, Thrust, Production, Any, 
                },
            },            
            HardPoint = new HardPointDef
            {
                PartName = "Artillery", 
                DeviateShotAngle = 0.15f,
                AimingTolerance = 2f,
                HardWare = new HardwareDef
                {
                    InventorySize = 0.3f,
                    Type = BlockWeapon,
                },
                Loading = new LoadingDef
                {
                    RateOfFire = 80,
                    BarrelsPerShot = 1,
                    TrajectilesPerBarrel = 1,
                    ReloadTime = 720,
                    MagsToLoad = 1,
                },
                Audio = new HardPointAudioDef
                {
                    FiringSound = "WepLargeCalibreShot",
                    FiringSoundPerShot = true,
                },
                Graphics = new HardPointParticleDef
                {
                    Effect1 = new ParticleDef
                    {
                        Name = "Muzzle_Flash_LargeCalibre",
                        Extras = new ParticleOptionDef
                        {
                            Scale = 1f,
                        },
                    },
                },
            },
            Ammos = new[] {
                ArtilleryShell,
            },
        };
```

## Basic non-energy turret:
```CS
WeaponDefinition LargeBlockArtilleryTurret => new WeaponDefinition
        {
            Assignments = new ModelAssignmentsDef
            {
                MountPoints = new[] {
                    new MountPointDef {
                        SubtypeId = "LargeCalibreTurret",
                        MuzzlePartId = "MissileTurretBarrels",
                        AzimuthPartId = "MissileTurretBase1", 
                        ElevationPartId = "MissileTurretBarrels",
                    },                  
                 },
                Muzzles = new[] {
                    "muzzle_missile_001",
                },
            },
            Targeting = new TargetingDef
            {
                Threats = new[] {
                    Grids,
                },
                SubSystems = new[] {
                    Power, Utility, Offense, Thrust, Production, Any, 
                },
            },
            HardPoint = new HardPointDef
            {
                PartName = "Artillery Turret",
                DeviateShotAngle = 0.3f, 
                AimingTolerance = 2f, 
                AimLeadingPrediction = Advanced, 
                Ai = new AiDef
                {
                    TrackTargets = true,
                    TurretAttached = true,
                    TurretController = true,
                },
                HardWare = new HardwareDef
                {
                    RotateRate = 0.005f,
                    ElevateRate = 0.005f,
                    MinAzimuth = -180,
                    MaxAzimuth = 180,
                    MinElevation = -15,
                    MaxElevation = 60,
                    InventorySize = 0.6f,
                    Type = BlockWeapon,
                },
                Loading = new LoadingDef
                {
                    RateOfFire = 80,
                    BarrelsPerShot = 1,
                    TrajectilesPerBarrel = 1,
                    SkipBarrels = 0,
                    ReloadTime = 720,
                    MagsToLoad = 1,
                },
                Audio = new HardPointAudioDef
                {
                    FiringSound = "WepLargeCalibreShot",
                    FiringSoundPerShot = true,
                    HardPointRotationSound = "WepTurretGatlingRotate",
                    FireSoundNoBurst = true,
                },
                Graphics = new HardPointParticleDef
                {
                    Effect1 = new ParticleDef
                    {
                        Name = "Muzzle_Flash_LargeCalibre", // SubtypeId of muzzle particle effect.
                        Extras = new ParticleOptionDef
                        {
                            Scale = 1f, // Scale of effect.
                        },
                    },
                },
            },
            Ammos = new[] {
                ArtilleryShell,
            },
        };
```