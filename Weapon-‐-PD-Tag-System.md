This is a new, more complex system for subdividing projectiles into categories, and turrets can then act on them via allowing/disallowing targeting certain categories. Consider this an extension of Targeting.IgnoreDumbProjectiles.

For turrets, tags can be "hardcoded" defined in Targeting.ProjectileTagsList, and the method the turret uses to interpet this list is based on ProjectileTagsMeaning.

BlacklistOr - the weapon will NOT fire at any projectile if it has atleast one of the above tags
BlacklistAnd - the weapon will NOT fire at any projectile if it has ALL of the above flags
WhitelistOr - the weapon will ONLY fire at a projectile if it has atleast one of the above tags
WhitelistAnd - the weapon will ONLY fire at a projectile if it has ALL of the above tags
(where above tags refers to Targeting.ProjectileTagsList)
Additionally, it is possible to let users assign them individually, and this is done through the Hardpoint.Ui.UiSetTags settings. Enable enables this to happen, UiSetTags.ProjectileTagsList is the list of tags that are either the only ones allowable, or blocked from being set by the user, depending on whether ListIsBlacklist (if true then they are the ones being blocked from being set). AllowUserWhitelistChange adds a dropdown menu to set the meaning of the lists, effectively giving them control over ProjectileTagsMeaning from above.
The two lists operate in tandem but are only interpeted as the same things. This means that the hardcoded list will be joined with whatever values the user set based on ProjectileTagsMeaning to filter targets.
This UI requires advanced settings to be on to be shown.
Image of the terminal UI with tags from an as of yet unreleased mod, with the UI set to whitelist tags from that mod as well as WC drones:
image
Hovering over each tag in the list will show the internal tag as well.
image
This is an image of the weapon info of the same weapon, listing the selected tags in the UI as well as the whitelist mode. This will not be shown if no tags are listed.
image
This is an image of the weapon info showing the currrently selected ammo's tags. This will show up for every projectile if they are targetable (Health > 0).

For ammos, most of these tags are manually defined and assigned in ProjectileTags.cs files, although WC automatically defines a couple based on a projectile's guidance type:
wc:dumb - set if GuidanceType = None
wc:smart - set if GuidanceType = Smart
wc:drone - set if GuidanceType = DroneAdvanced
wc:mine - set if GuidanceType is any of the mine types
wc:travelto - set if GuidanceType = TravelTo