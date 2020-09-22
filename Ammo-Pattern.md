## Snippet


```cs
            Pattern = new AmmoPatternDef
            {
                Ammos = new[] {
                    "YourAmmoRoundName",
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
- This is an array where you list each AmmoRound you want in the pattern
- You can have as many ammos as you want:
```cs
Ammos = new[] {
    "YourAmmoRoundName1",
    "YourAmmoRoundName2",
    "YourAmmoRoundName3",
    "YourAmmoRoundName4",
},
```

### **Enable**
- Enables the pattern sector.

### **TriggerChance**
- The chance that the pattern will play. [0 to 1, and any floating point number in-between]

### **Random**
- On each fire, pick a random ammo. (Overrides min and max completely)

### **RandomMin** and **RandomMax**
- (With random off) This is the RANGE of ammos that is available to the random ammo picker.


### **SkipParent**
- On fire, skip the ammo that the pattern originated from.
  - If false, it is included in the random ammo selection

![explanation](http://protogen.ga/p/rBl2JMZvX5.png)

![other explanation](http://protogen.ga/p/r1gspnJw06.png)
