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

### **Diameter**
- For LineShape, it's the length of the line.
- For SphereShape, its the diameter of the sphere.

> 0 Diameter will default to 1