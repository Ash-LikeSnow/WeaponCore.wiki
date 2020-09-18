# Hardware - How your turret works!

```cs
                HardWare = new HardwareDef {
                    RotateRate = 45f,
                    ElevateRate = 45f,
                    MinAzimuth = -180,
                    MaxAzimuth = 180,
                    MinElevation = -10,
                    MaxElevation = 50,
                    FixedOffset = false,
                    InventorySize = 15f,
                    Offset = Vector(x: 0, y: 0, z: 0),
                },
```

### All of the numbers are in degrees, rates in degrees per second 

## A lot of these shouldnt need specific explanations, so here are the ones that might not be clear:

### FixedOffset
 * Use if the weapon is static

### InventorySize
 * Modifies weapon cargo capacity, probably in litres.

### Offset
 * Offsets the aim-path calculation from the center of the turret by an XYZ amount