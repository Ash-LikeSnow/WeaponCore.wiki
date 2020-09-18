# UI - Otherwise known as player options

```cs
                Ui = new UiDef {
                    RateOfFire = false,
                    DamageModifier = false,
                    ToggleGuidance = false,
                    EnableOverload =  false,
                },
```

## These are essentially player options that appear in a weapon's terminal.

### RateOfFire
 * Enables a slider that allows the player to slow down the weapon's Rate of Fire - the maximum remains the same, but can be lowered.

### DamageModifier
 * Allows the user to lower the Damage Per Shot that the weapon does, via a slider.

### ToggleGuidance
 * Allows the player to toggle tracking on the weapon

### EnableOverload
 * Allows the weapon to damage beyond its base values, actively affects heat generation as well.