## Armor Definitions

Like with Weapon Definitions, these need to be put in MasterConfig, this time under `ArmorDefinitions()`. Ex. `ArmorDefinitions(ExampleArmor)`

```cs
ArmorDefinition ExampleArmor => new ArmorDefinition
{
    SubtypeIds = new[] {
        "Subtype1",
        "Subtype2",
        "Subtype3",
    },
    EnergeticResistance = 1f, //Resistance to Energy damage. 0.5f = 200% damage, 2f = 50% damage
    KineticResistance = 1f, //Resistance to Kinetic damage. Leave these as 1 for no effect
    Kind = Heavy, //Heavy, Light, NonArmor - which ammo damage multipliers to apply
};
```

### `SubtypeIds`
List of all block subtype IDs that share WC Armor stats. Ensure that there are no duplicate subtype IDs!

### `EnergeticResistance` / `KineticResistance`
Resistance to WC Energy / Kinetic damage specified in ammo definitions. Higher number means less incoming damage. (Specifically, damage is multiplied by 1/resistance)

### `Kind`
Specifies which multipliers this block will recieve from an ammo's `DamageScales.Armor` multipliers. `ArmorDef.Armor` applies to both Heavy and Light, with the rest being self explanatory.
* `Heavy`
* `Light`
* `NonArmor`