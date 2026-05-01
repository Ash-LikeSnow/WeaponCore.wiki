The Definition Priority System (put on wiki)
Previously:
Having multiple weapon definitions on the same block with the same part name would crash WC during setup as there were duplicate weapons essentially. This meant that in order to modify a WC mod, you had to either copy the entire mod and get permission from the mod author, or use WC server overrides, which do not contain every variable and cannot add new ammo types. It has also meant that WC vanilla replacers required some way of telling WC not to load its own vanilla replacer, and this was done through a WCVanilla name tag or file. Even then, loading multiple WC vanilla replacers would crash even if they were say bundled as a larger modpack.

Now:
If there are multiple definitions with the same part name & subtype ID (like say someone is adjusting stats of another's mod), then the definition with the highest priority will be loaded.
For people making their own mod, its recommended to leave this at zero.
For people MODIFYING other people's mod, its recommended to set this at anything greater than zero (ie. 1) so your changes override the original mod, and list that mod as a dependency.
This effectively allows mod adjuster-like behavior without relying on mod load order, although the entire definition must be copied for it to work properly

those modifying stats can just have the definitions in their place w/o copying any models, sbc files, or sounds to the modified mod.
Some notes:

WC Server config overrides will still work and still take priority.
This has depreciated all WCVanilla tags; they are no longer needed and no longer checked for. Internally, the vanilla weapons have a priority of -2.1 billion (int.MinValue) and so will always be replaced by a replacer if one is present w/o the need to check.
This is done per subtype, not per weapon definition
When a weapon definition is overriden, it will log in debug.log
WC Mod API Get all definitions will give all WeaponDefinitions, including overriden ones
ammostats and wepstats will correctly list values even if overriden.