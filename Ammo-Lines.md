# Main Settings

```cs
                Lines = new LineDef
                {
                    ColorVariance = Random(start: 0.75f, end: 2f), 
                    WidthVariance = Random(start: 0f, end: 0f), 
```

# Tracer

```cs
                    Tracer = new TracerBaseDef
                    {
                        Enable = true,
                        Length = 1f,
                        Width = 0.4f,
                        Color = Color(red: 1, green: 1, blue: 1, alpha: 1),
                        VisualFadeStart = 0, 
                        VisualFadeEnd = 0, 
                        Textures = new[] {
                            "WeaponLaser",
                        },
                        TextureMode = Normal,
```

## Segmentation (Tracer sub-option)

```cs
                        Segmentation = new SegmentDef
                        {
                            Enable = true, 
                            Textures = new[] {
                                "SegmentTexture1",
                                "SegmentTexture2",
                                "etc",
                            },
                            SegmentLength = 30f, 
                            SegmentGap = 0f, 
                            Speed = 150f, 
                            Color = Color(red: 1, green: 1, blue: 1, alpha: 1),
                            WidthMultiplier = 1f,
                            Reverse = false,
                            UseLineVariance = true,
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
                        Textures = new[] {
                            "WeaponLaser",
                        },
                        TextureMode = Normal,
                        DecayTime = 128,
                        Color = Color(red: 0, green: 0, blue: 1, alpha: 1),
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
                        MaxOffset = 0f,
                        MinLength = 1,
                        MaxLength = 1,
                    },
```
