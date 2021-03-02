## Snippet
```cs
            Emissives = new []
            {

// Copy starting here
                Emissive(
                    EmissiveName: "MyAwesomeEmissive",
                    Colors: new []
                    {
                        Color(red:0, green: 0, blue:0, alpha: 1),
                        Color(red:0.05f, green: .021f, blue:0, alpha: .05f),

                    },
                    IntensityFrom:0, 
                    IntensityTo:1,
                    CycleEmissiveParts: false,
                    LeavePreviousOn: true,
                    EmissivePartNames: new []
                    {
                        "MyEmissiveMaterialName"
                    }
                 ),
// Copy up to here

             },



```

This is undocumented. I encourage you to join the [WeaponCore Discord](https://discord.gg/qyEtQwPC5K) and ask around for help.
