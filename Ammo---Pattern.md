### **Patterns**
- This is an array where you list each AmmoRound you want in the pattern
- You can have as many as you want, and have duplicates:
```cs
Patterns = new[] {
    "YourAmmoRoundName1",
    "YourAmmoRoundName2",
    "YourAmmoRoundName3",
    "YourAmmoRoundName4",
},
Mode = Fragment, // Select when to activate this pattern, options: Never, Weapon, Fragment, Both 
TriggerChance = 1f, // This is %
Random = false, // This randomizes the number spawned at once, NOT the list order.
RandomMin = 1,
RandomMax = 1,
SkipParent = false, // Skip the Ammo itself, in the list
PatternSteps = 1, // Number of Ammos activated per round, will progress in order and loop. Ignored if Random = true.
```

`Mode`
* `Weapon` - Pattern will be applied to the weapon firing. Useful for mixed belts like tracer-solid-solid, or for having virtual beams akin to real-virtual(x14)
* `Fragment` - Pattern will be applied when the weapon fragments. Can be used for fragment RNG, drones having different weapons, or for having the weapon split off into multiple different fragments
* `Both` - Pattern will be applied to both weapon and fragment
* `Never` - Turns off this feature

`TriggerChance`
- The chance that the pattern will play. [0 to 1, and any floating point number in-between]
- If the pattern isn't triggered, the parent ammo will fire or the fragment ammo listed in fragment will spawn`

`RandomMin` / `RandomMax`
- On each fire, pick a random number of ammos spawned at once.  This is quantity of spawns at once, not a randomized order.  The upper and lower limits are set by RandomMin and RandomMax

`SkipParent`
- Does not apply to `Mode = Fragment`
- On fire, skip the ammo that the pattern originated from.
- If false, it is included in the random ammo selection

`PatternSteps`
- Number of Ammos activated per round, will progress in order and loop. Ignored if Random = true.
- Useful to be able to fire multiple types of projectiles with one fire animation

