# Trajectory

```cs
            Trajectory = new TrajectoryDef
            {
                Guidance = None,
                TargetLossDegree = 0f,
                TargetLossTime = 0, 
                MaxLifeTime = 0, 
                AccelPerSec = 0f,
                DesiredSpeed = 300,
                MaxTrajectory = 5000, 
                FieldTime = 0, 
                GravityMultiplier = 0f, 
                SpeedVariance = Random(start: 0, end: 0), 
                RangeVariance = Random(start: 0, end: 0), 
		MaxTrajectoryTime = 0, 
```

## Smart Guidance

```cs
                Smarts = new SmartsDef
                {
                    Inaccuracy = 0f, 
                    Aggressiveness = 1f, 
                    MaxLateralThrust = 0.5, 
                    TrackingDelay = 1, 
                    MaxChaseTime = 1800, 
                    OverideTarget = true, 
                    MaxTargets = 0,
                },
```

## Mines

```cs
                Mines = new MinesDef
                {
                    DetectRadius = 200,
                    DeCloakRadius = 100,
                    FieldTime = 1800,
                    Cloak = false,
                    Persist = false,
                },
```