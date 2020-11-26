## Snippet

```cs
            Shape = new ShapeDef 
            {
                Shape = LineShape,
                Diameter = 1,
            },
```

## Variable Descriptions

### **Shape**
- The actual shape of the projectile, tracer, or beam as it hits. Options:
  - LineShape
  - SphereShape
    - SphereShape suffers from distortion at high speeds, this means that the minimum Diameter of a SphereShape should always end up being equal to speed/60.


### **Diameter**
- For LineShape, it's the length of the line.
- For SphereShape, its the diameter of the sphere.

> 0 Diameter will default to 1
