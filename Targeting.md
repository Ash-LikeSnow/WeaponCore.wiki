## Snippet
```cs
            Targeting = new TargetingDef  
            {
                Threats = new[] {
                    Grids,
                },
                SubSystems = new[] {
                    Thrust, Utility, Offense, Power, Production, Any,
                },
                ClosestFirst = true,
                IgnoreDumbProjectiles = false, 
                LockedSmartOnly = false, 
                MinimumDiameter = 0, 
                MaximumDiameter = 0, 
                MaxTargetDistance = 0, 
                MinTargetDistance = 0, 
                TopTargets = 4, 
                TopBlocks = 4, 
                StopTrackingSpeed = 1000, 
            },
```