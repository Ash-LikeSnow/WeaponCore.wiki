# Main Settings

```cs
                Lines = new LineDef
                {
                    TracerMaterial = "WeaponLaser",
                    ColorVariance = Random(start: 0.75f, end: 2f), 
                    WidthVariance = Random(start: 0f, end: 0f), 
```

# Tracer

```cs
                    Tracer = new TracerBaseDef
                    {
                        Enable = true,
                        Length = 1f,
                        Width = .75f,
                        Color = Color(red: 38.25f, green: 12.5f, blue: 101f, alpha: 1),
			VisualFadeStart = 300, 
                        VisualFadeEnd = 420, 
```

## Segmentation (Tracer sub-option)

```cs
                        Segmentation = new SegmentDef
                        {
                            Material = "WeaponLaser",
                            SegmentLength = 5f,
                            SegmentGap = 3f,
                            Speed = 15f,
                            Color = Color(red: 57.375f, green: 18.75f, blue: 151.5f, alpha: 1),
                            WidthMultiplier = 1f,
                            Reverse = false,
                            UseLineVariance = false,
                            WidthVariance = Random(start: 0f, end: 0f),
                            ColorVariance = Random(start: 0f, end: 0f)
                        }
                    },
```

# Trail

```cs
                    Trail = new TrailDef
                    {
                        Enable = false,
                        Material = "WeaponLaser",
                        DecayTime = 20,
                        Color = Color(red: 153f, green: 50f, blue: 204f, alpha: 1),
                        Back = false,
                        CustomWidth = 0,
                        UseWidthVariance = false,
                        UseColorFade = true,
                    },
```

# Offset Effect

```cs
                    OffsetEffect = new OffsetEffectDef
                    {
                        MaxOffset = 0f,// 0 offset value disables this effect
                        MinLength = 1,
                        MaxLength = 1,
                    },
```
