## Snippet

```cs
            Shrapnel = new ShrapnelDef
            {
                AmmoRound = "",
                Fragments = 100,
                Degrees = 15,
                Reverse = false,
                RandomizeDir = false, 
            },
```

## Quick Explanation

In simple terms, this is a way for ammo to turn into another ammo. Some use cases:

- A slow missile going super speed after getting close to a target
- A MIRV-type grenade, one round explodes into 20 smaller fragment rounds

## Variable Descriptions

### **AmmoRound**

- The AmmoRound that the parent ammo will shrapnel into.

### **Fragments**

- How many shots of the new ammo should be fired once shrapnelling occurs.

### **Degrees**

- [Range: 0-180] A random degree is picked for each shrapnel, declare the maximum degrees here

### **Reverse**

- Makes the shrapnel fire backwards, instead of forwards.

### **RandomizeDir**

- Like **Reverse** but it will pick randomly between backwards and forwards.