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