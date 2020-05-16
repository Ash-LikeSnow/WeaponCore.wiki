## Snippet


```cs
            Pattern = new AmmoPatternDef
            {
                Ammos = new[] {
                    "YourAmmoDefName",
                },
                Enable = true,
                TriggerChance = 1f,
                Random = false,
                RandomMin = 0,
                RandomMax = 0,
                SkipParent = false,
```

## Variable Descriptions

### **Ammos**
- This is an array where you list each ammo you want in the pattern
- You can have as many ammos as you want:
```cs
Ammos = new[] {
    "YourAmmo1",
    "YourAmmo2",
    "YourAmmo3",
    "YourAmmo4",
},
```

### **Enable**
- [True|False] Enables the pattern sector.

### **TriggerChance**
- [0-1 Float] The chance that the pattern will play.

### **Random**
- [True|False] On each fire, pick a random ammo. (Overrides min and max completely)

### **RandomMin** and **RandomMax**
- (With random off) This is the RANGE of ammos that is available to the random ammo picker.


### **SkipParent**
- [True|False] On fire, skip the ammo that the pattern originated from.
  - If false, it is included in the random ammo selection

![explanation](http://protogen.ga/p/rBl2JMZvX5.png)

![other explanation](http://protogen.ga/p/r1gspnJw06.png)

> This is utter insanity.