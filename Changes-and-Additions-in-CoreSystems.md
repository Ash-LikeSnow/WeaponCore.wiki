## Dec 2026
- Added new options for how to account for launching grid speed on maneuvering smarts
- Fixed some vanilla weps missing shield damage multipliers
- Fixed Force Reload hotbar action not appearing for weapons that load multiple magazines
- Fixed bug with AdvOffsets stacking across multiple fragments (thx Nerd!)
- Fixed initial targeting raycast that would ignore voxels
- Reverted previous guidance fixes as some mods had values that caused breakage.  Split off a new guidance system allowing Degrees Per Second to be specified with directionality decoupled from velocity vector.

## Nov 2026
- Corrected some PB methods that would report range for the subgrid they are on vs the max lock range of the entire ship.
- Fixed power mode for charging weapons to use any available power.  Weapons with idle power requirements (that do not charge) will need their idle power requirement to be met to be functional.  Weapons using both idle power requirements AND charging will use the charging power group and will be functional if _any_ power is available.
- Added option for a projectile to only function/survive if it's underwater.
- Ammo change queuing and the ForceReload option are now consistent across all game modes (offline, host, client).
- Fixed (hopefully) looping sounds that had a delayed end but started playing again from playing until a world reload (yep!)
- Mod API method to change active magazine has been disabled for "Energy" magazines as it could resolve erroneously and crash
- Added advanced fire distribution option to the vanilla gatling and interior turret
- Tooltip touchup on turn cost for advance fire distribution
- Force Reload (in terminal and hotbar) now only appears for weapons with multiple ammo types, or magazines with multiple rounds in them
- WF3 blocks added to internal definitions with approximate values.  Feedback on guidance settings is welcome
- Added "Any in block" ammo selection option for weapons with multiple ammo types.  Added weapon def options to make this available and/or default for weapons.
- Fixed trails sometime spazzing out and connecting between the wrong projectiles

## Oct 2026
- Fixed camera channel hotbar actions not showing the current channel, decrease action not appearing, and decrease action not working properly
- Added additional server overrides for armor types and grid sizes (thanks official_zealiux!)
- Fixed ammo magazine pull requests sometimes calculating 0 magazines needed for cases where 1 magazine was a significant portion of the inventory space

## Sep 2026
- Fixed some blocks not requiring/consuming idle power if present at world load
- WC Warhead terminal and hotbar touchups/text changes for clarity.  Added hotbar actions to start/stop countdown and show remaining time
- Added /wc debugserver, which enables/disables DebugMod (extra logging) for all connected clients and server. Admin only
- Added a lot of logging, refactored log instances to use a bunch of constants instead of string literals
- Fixed No LOS client flicker via client killing server replicated targets
- Fixed client dropping some shots
- Fixed some clients not being updated on projectile death
- Fixed SendAdvSyncTargetPacket memory leak
- Fixed duplicate ProtoInclude for WeaponAmmoPacket
- Added per-weapon control mode options (IE painter only, auto only, etc)
- Removed "Energy" magazines from admin item creation menu (they do/did nothing)
- Fixed inconsistent checks with muzzles for clearance (sometimes a ray was used, other times occupied block spaces)

## Aug 2026
- Fixed inconsistencies in damage cutoff not applying/scaling properly or causing AOE end effects to occur
- Added new armor def options such as sacrificial plates (think ERA) and minimum threshold for any damage to occur
- Fixed aim check failing on cockpit/couch/seat blocks where the raycheck did not touch any colliders
- Added more options to damage cutoff for projectiles
- Streamlined terminal changes and addressed desync between clients with certain settings
- Added support for ToolCore, now categorizes ToolCore tools as Utility subtype, consistent with vanilla tools

## Jul 2026
- Added opt-in vanilla conversion (see https://github.com/Ash-LikeSnow/WeaponCore/wiki/Vanilla-Converter)
- Fixed terminal desync when using SetWeaponHeat

## Jun 2026
- Fixed input conflict with Proximity Entry that could cause target scrolling to fail
- Fixed AimTolerance bug hunting accidentally blocking VLS style anti-projectile weapons.  They'll now properly use their AimTolerance to auto-engage projectiles.
- Added Mod and PB API methods to get current and max weapon heat levels.  Added Mod API method to set weapon heat level
- Fixed faction-colored AV not working correctly if the faction color was black
- Added new command "/wc cs" to check global shooting permission in game.

## May 2026
- Fixed Approaches end condition 3 not actually working (& refactored approach condition code to NOT inline these)
- Fixed Approaches condition Or always returning true if condition 1 or 2 was Ignore
- Fixed Approaches UpOriginDirection using OriginForward rather than OriginUp
- Fixed log init errors not showing properly and an OOM exception caused when moving logs that were too big
- Fixed issue where projectiles would fail to remove themselves from their target's Seeker list if they were killed
- Fixed idle power requirement not applying right when a weapon is built/placed
- Added bool in approaches to define if the current stage should invoke "docking" (suppresses EoL and frag spawning)
- Fixed uint overflow in logic that added time to weapons reloading that were turned off
- Fixed multiple WC warheads on one grid interacting with eachother
- Fixed WC warheads being sensitive to projections
- Fixed TimedSpawns sometimes spawning projectiles in incorrect places if LastHit was set
- Fixed clients being able to spoof who they were (switched to RegisterSecureMessageHandler)
- Reduced network load slightly for projectile synchronization
- Fixed TotalAcceleration being a vector, it's now an accumulated value
- Added new visual system for advanced tracer/trail/billboard options, as well as better projectile model manipulation (Nerd)

## Apr 2026
- Fixed corner cases with staging smarts fired in Test Mode getting a target beyond their intended range and being ignored by PD
- Fixed corner case of TargetClosest and TargetSubsystems combining to do an excessive number of raycasts, hurting performance
- Added debug message to help identify missing AmmoMagazine definitions
- Added new optional modifier to make weapons less accurate against SG (primarily for big capital ship grade weapons)
- Updated loading process to only work when weapon is working (on and powered)
- Fix issue where default -1 large/small multipliers resulted in healing NerdShields
- Improved heat bar graphic to help convey how long something takes to cool down from overheat (will be red and decrement heat level)
- Added PD Tag System to weapon config (see wiki)
- Added Weapon Definition Priority system (see wiki)


## Mar 2026
- Fixed exploit with painted targets going out of range still being targeted by smarts (Thanks Merii!)
- Fixed frags losing manual mode information causing oddities with painter vs manual mode
- Added API catch methods for invoked events to prevent server crashes
- Corrected Painter aimed smarts to only show up for PD if the current grid is targeted (should reduce screen clutter with WC Radar)
- Corrected duplication of targetable AIs during grid scan updates
- Added mod name to the incompatible weapon message to help ID which mods may require unsupported mode or should be removed
- Fixed weapon aiming to account for continuous curving motion (dodge-tank) of grids for weapons with Advanced or Accurate prediction
- Deprecated TrackAngular terminal and hotbar controls
- Added new optional weapon var (UseLimitlessPDSolver) to enable more precise intercept calcs against aggressively maneuvering projectiles
- Fixed grid/projectile collision detection ray that would give imprecise results at high relative velocities
- Fixed error with EWAR damage going to zero if grid scaling was not specified (defaulted to zero)
- Fixed time delays with EWAR effects applying, could take up to 1 second and caused inconsistent results

## Feb 2026
- Fixed Infinity error in DPS calc, which flowed to threat scores going to infinity

## Jan 2026
- Added new option for ammo to ignore grid impacts, useful for special effects
- Added OverrideShotSound to ammo, will force the ammo's specified shot sound to play even if the weapon has its own
- New heat degradation structure, see wiki for Weapon - Heat for explanations
- If HUD painting is prohibited in server settings, those options will no longer appear in the terminal
- Admin menu option "Untargetable" now used by WC
- Thank Nerd for this big batch of new hotness!
- Bugfix with NaN outputs from guidance
- Changed HUD target scrolling to only cycle between the largest grid in a group instead of every subgrid

## Dec 2025
- Added support for controller/gamepad: right trigger to fire turrets when directly controlled (ignore any messages about turrets being out of ammo, it's a limitation at present)
- Added support for controller/gamepad: left trigger to lock on to targets, left trigger on empty space to clear target selection
- Added support for controller/gamepad: holding both bumpers for camera panning now brings up WC target selection crosshair
- Added support for controller/gamepad: hold both bumpers and click left stick/right stick to scroll through targets, like mouse wheel or page up/page down
- Added ability for directly controlled turrets to lock on to targets (right mouse click or left trigger)
- Corrected issue with Keen silliness messing up inventory volume (sorter and vanilla wep based items should now properly update inventory sizes on changes)
- Added terminal info for weapons using max reloads
- Added new var in Hardware section, "FixedInventorySize"  If true, forces inventory size to be exactly as specified without world multipliers
- Clarified notes on Loading section and how world multipliers can be factored in optionally for ammo calcs
- Refactored custom damage subtype logic to eliminate doubling/extra damage (thanks Nerd!)

## Nov 2025
- Corrected issue with projectile age not being passed when a client informs the server of a fixed weapon hit, preventing AOE from processing

## Oct 2025
- Tidied up formatting of some terminal info displays
- Corrected manual range changes not propagating to AI Max Distance
- Corner case fix for low/zero range being set and attempting to use manual, now points weps out to sync dist
- Fixed projectile impulse calc at impact using Desired Speed instead of actual current speed
- Fixed EWAR not using block or grid GeneralDamageModifier values
- Updated Chinese localization (thanks 晝食｜午餐/ᐠ｡ꞈ｡ᐟ\)
- Fixed target selection circle directionality when selected target is off screen
- Fixed terminal sliders in MP showing an incorrect value (appeared to lag one input behind user)
- Fixed constraint labels for inventories
- Removed "*" affix on ammo selection if it matches the current type.  Was potentially unclear if a reload was needed
- Added "/wc ts" to toggle global permission to shoot (Courtesy of NerdE1.  Please forward any issues to him)
- Swapped data outputs for weapons/ammo/damage done from Comma delimited to Tab delimited, courtesy of NerdE1
- Clarified effective ROF (which includes reload times) vs cyclic ROF in terminal.  Updated both to include heat related slowdowns
- Fixed ScanRange option so it's properly respected in weapon targeting or projectile checks (thanks DarkXerox)
- WC based warheads (see wiki) are now impact sensitive

## Sep 2025
- Added mod API method to get info on all smart projectiles
- Added terminal info display for weapons that don't have enough power to turn on or shoot
- Updated Autocannon and Gatling projectile speeds to match vanilla (400->800m/s)
- Added option to define a mod as WC Vanilla replacer by putting a blank text file in: "Data\WCVanilla.txt"
- Improved terminal and hotbar Rate of Fire controls (if enabled for a weapon)
- Fixed power refresh calc bug, would sometimes prevent weapon firing after disconnecting from another grid
- Fixed character LOS checks in the case of NPCs/bots.
- Fixed corner case where fragments wouldn't damage distant static grids
- Added WC damage type (Kinetic/Energy) to ExtraInfo in damage methods
- Added friendly character logic to weapon LOS checks
- Fixed hand weapon fragments not interacting with firing player
- Added terminal notes when a smart may have the ability to lock on to something, but its projectile has a limited tracking angle
- Added new weapon variable in OtherDef to prohibit subsystem selection.  Targeting will still respect subsystem list in weapon def

## Aug 2025
- Code cleanup of implicit/explicit Vector3 and Vector3D casts
- Corrected vanilla subparts getting left behind after turret movement (TBD!!!)
- Fixed CTC Share Control not passing mouse trigger inputs to fixed smart launchers
- Fixed Detection Equipment breaking smart hand wep targeting (bad Ari!)
- Corrected incompatible toolbar action removal to reference the slot ID properly (thanks Cheerkin!)
- Seamless compatibility (thanks Casimir for helping set up a test environ!)

## Jul 2025
- Exposed shoot on and shoot off actions that WC was adding, then hiding
- (WC Radar API info) Added locked on bool for projectiles that target grid center, but may be targeting a subgrid
- Code cleanup in AOE, it was gross
- Fixed manual mode smarts chasing after a painter target if one is marked after they are fired.  They will now stick to the crosshair
- Fixed Character multiplier in DamageScales not defaulting to 1 as the note indicates

## Jun 2025
- Added Water Hit Sound, Water Hit Particle, and Voxel Hit Particle options to ammo defs
- Added clarifications on how the various hit sounds for ammo interacted in CoreParts repo
- Fixed bug where particles would fail to draw if the projectile didn't have a tracer
- Eliminated use of Water Mod API to render Water Mod splashes- this was ludicrously expensive and hardly noticeable
- Added toolbar actions to increase/decrease max range of turrets/smarts
- Clarified toolbar action names/display for setting min/max target size
- Added "No LOS" to right hud display options, corrected weapons reporting "Too Far" (was default) excessively
- Added feedback for hud display modes when cycling with Numpad .
- Fixed bug with custom AOE sounds and hit sounds that were the same not producing an audible sound
- Added definition-level options to prohibit weapons from targeting LG or SG, with user feedback in terminal
- Fixed Automaton Combat Block assignment of target to WC focus target, and firing of fixed smarts that use comms
- Weapons that target grid center respect objective mode options, at the level of the whole grid.  In this context disabled means no power.
- WaterMod support now includes tides
- Improved UI to hide terminal controls/hotbar actions that may not apply to weapons (like point defense that can only ever target projectiles)
- Fixed weapon list names sometimes being blank for AI Offensive Block
- Fixed CTC display of controlled weapons, including updates for loss of rotors/hinges or changing them
-  Updated hit particle options:`DisableCameraCulling` now correctly lets you start draws for offscreen particles, best used for large special effects
-  Updated hit particle options: You can add the `MaxDistance` field to the `Options` of your particle to set a further max draw distance.  No need for a Structure or Coreparts update
- Existing hit particle behaviors are preserved (draws within 600m and on screen will occur)
- Fixed "No LOS" appearing for weapons that ignore LOS
- Fixed a lack of LOS to valid nearby targets preventing weapons from firing in direct Control or Test Mode
- Updated LOS checks for possible projectile targets to use the weapon scope, similar to block/grid targets

## May 2025
- Bugfixes for new shield particle orientation
- Added PBApi method "GetAmmoCount" to see how much ammo a weapon has internally
- Reverted CTC optimization, will now lead for weapons using smarts (needed for some guns, was eliminated to save on processing and subpart movements but oh well)
- QC pass on hotbar actions/terminal controls, aligned CTC and hotbar to current weapon terminal order
- Added CanTargetSubmerged option to weapons, now they'll no longer rely on having an ammo that ignores water to aim at submerged things if used
- Added option in Smarts to "IgnoreAntiSmarts"
- Fixed Energy ammo reloading, mags to load was ignored but is now factored in to the amount of energy ammo that is "loaded" per reload event
- Fixed corner case of virtual beam updates throwing an exception if the firing grid was deleted while hit checks were waiting on a thread.
- Fixed reputation changes not appearing in SP or hosted games
- Fixed voxel LOS checks and other pauses in firing for lack of LOS

## Apr 2025
- CTC will now use a camera, if selected, for LOS and aiming checks
- CTC's controlling smarts will now share the target selected to all mounted smart weapons
- Improved CTC aiming for smarts- will no longer excessively lead and slew out of firing arc
- Improved CTC aiming for beam or hit scan weapons, skips lead estimation checks
- LOS checks through friendlies and terrain should work somewhat better, but weapon firing events will be delayed a few milliseconds as they wait to ensure LOS is clear (excluding point defense against projectiles)
- Reduced planetary voxel prefetch time from 90 to 10 ticks, should eliminate "twitching" weapons when they are following your mouse across voxel
- Weapons in Test Mode (Override) will no longer wait for LOS ray check callbacks
- Default character damage fixed to match notes in DamageScales.  Would erroneously default to zero instead of 1
- Added new weapon cfg option in "Other": AllowScopeOutsideObb.  By default the LoS check origin is adjusted to be inside the weapon block bounds, setting this true uses the actual scope position.  (coreparts structure update needed for modders)
- Changed CastRayParallel calls to CastRay.  Delays for LoS checks should be eliminated and false-positive firing at terrain or friendlies should be further reduced
- Fixed a bug with LoS on weapons that target grid center, if there was nothing at the center of the grid the ray would return a false miss and the weapon would give up that grid target
- Added additional weapon debug draws for the scope and scope forward (yellow ball at scope and line)
- Fixed subgrid layering corner cases that resulted in apparent phasing of damage
- Prohibited "Focus Fire" terminal/hotbar option for weapons that rely on comms for their target (caused them to be unable to target)
- Added ammo switching logic for interior turret ammo compatibility for legacy BPs upon placement
- Clarified HUD messages (right hand side) and terminal for weapon status, added new displays to indicate if a turret is turning to track a target, wep needs a target, or a potential target is inside min range or outside max range
- Clarified terminal ammo message to indicate if the selected ammo type isn't available, but other ammo is found in inventory (prompting user to check their selected ammo type)
- Added optional shield hit particle to ammo
- Corrected bug with fixed weps that need a target queueing up a shot with key toggle, causing them to unexpectedly fire at the next hud selected target
- Beam hit/shield hit effects will now respect HitPlayChance

## Mar 2025
- Fixed WC so it can work with a local copy and steam offline
- Added server-level option to disable HUD painter
- Made burst delay time setting in terminal more dynamic, max value is based on the greater of reload time * 3 or 600 ticks
- Fixed bug with AI blocks that are turned off interfering with players commanding weapons to fire
- Fixed additional localization text
- UI Rework and clarifications
- Added "Force Reload" button in terminal

## Feb 2025
- Expanded localization text options (If you are willing to assist with additional language localizations for WeaponCore, please reach out on Discord)
- Clarified "Tracking" control labels, added "Ships" option to filter targeting down to ships only

## Jan 2025
- Fixed corner case of Automaton controlled weapons not ceasing fire for enemies that move out of range
- Added bad modder message if ammo SBC has a magazine capacity of zero
- Temp additional debugging info in NormalShootRayCallBack and RemoveIncompatibleBlock
- Fixed issue with grids not tracking players who enter cockpits while the power is off
- Added new optional variable to set a minimum speed even if drag is used
- Optimized AI Targeting to reduce raycasts and processing overhead
- Fixed NRE caused by Section plugin
- Removed angular tracking button from fixed weps
- Limited log retention to current and previous session only
- Added more logging for the elusive SharpDX crashes

## Nov 2024
- More negative entity ID fixes for hud targeting/target cycling

## Oct 2024
- Fixed bug with weapons targeting characters through voxel
- Added PB API method for waterlilly.  Returns sorted threats with the entity ID as the key.
- Reworked hud info display to show size (diameter) of enemies instead of a block count based figure
- Reworked hud info to show speed, range, and name when minimized instead of threat, range, and name
- Added v205 (Contact) weapons to vanilla replacer
- Fixed BaseDamageCutoff not including scaling
- Updated default behavior for targeting biologicals (on if turret can target characters) and neutrals (off) to be consistent across survival and creative world.  Only applies to newly placed turrets, will not impact existing BPs.
- Fix for corner case of grid entity IDs being negative (really IDK how that was happening on one server (turns out it was Nexus))

## 22 Sep 2024
- Tweaked some terminal info display fields to account for optional custom ammo names
- Added option to limit painter targeting to the same as the weapons max targeting, vs ammo trajectory
- Adjusted some weapon position checks to more consistently use the same spot on the weapon

## 14 Sep 2024
- Revised terminal info to show internal WC ammo name followed by inventory item name in parenthesis if they are different
- "Force Reload" on block weapons/turrets will now kick out any full magazines to inventory.  If a magazine is partially expended or there isn't enough room in the weapon's inventory, it will be lost
- Fixed floating point error in ammo inventory pull logic
- Fixed some entities (like characters) not counting toward objects hit, preventing custom AV or AOE from happening.

## 12 Sep 2024
- Switched QueuedSounds race condition fix back to list with locks
- Reverted connect event (speculative seamless fix)
- Minor tweak to DroneAdvanced to scale orbits to target grid size

## 11 Sep 2024
- Projected and built blocks will no longer be built in a loaded/charged state.  Does not apply to instant projector, creative mode, or survival with creative mode tools on.
- Speculative fix for odd interactions with Seamless based on join events (added PlayerConnected event)
- Reworked terminal info display to be more player-friendly and contextually hide/show relevant information
- Fixed rare race condition in starting hardpoint sounds

## 27 Aug 2024
- Fixed NRE with smarts using painter if the firing grid jumps out of sync of the target
- Fixed corner case exception with packet pool cleanup
- Fixed application of force to only occur once per projectile impact, not per block hit
- Added penetration mechanic- see latest coreparts

## 17 Aug 2024
- Added Objective Mode terminal control and action.  Default applies the previous behavior in WC of hud-focused targets getting blocks destroyed, while targets that weren't hud-focused would only have blocks shot at until disabled.  Now players can select if they want their weapons to use that default, destroy any blocks they target, or disable any blocks they target.  The destroy/disable options apply to all targets, including hud-focused ones. 
- Sync fix for Objective Mode in MP
- Removed excessive debug log messages about aiming/gravity

## 6 Aug 2024
- Fixed painter mark cancellation discrepancy between client, server, and other clients.
- Fixed Advanced Settings tick box- now refreshes terminal when pressed and hides Track Angular Motion
- Updated RNG option descriptions for weapon targeting in CoreParts
- Fixed RNG not randomizing on the first usage

## 27 July 2024
- Added weapon camera channels to searchlights, to be consistent with other turrets
- Fixed emissive initial state setting in world load, which used to fire per keyframe instead of per unique emissive.  May have previously caused IndexOutOfRangeException in MyConcurrentTwoLevelQueue.Enqueue

## 25 July 2024
- Fixed weapons that use TargetGridCenter ignoring terminal settings on target types
- Fixed a PD corner case where TargetGridCenter-fired projectiles might have been ignored 

## 20 July 2024
- Fixed inconsistent trigger distances for TimedSpawns using proximity - modders see pin in #coresys-wc-dev
- Update min/max size thresholds on targeting to include "or equal"

## 15 July 2024
- More message/error clarifications
- Bugfix for painter used on fixed smarts that have a dumb terminal stage
- Whitelisted Gauge's grappling hook turret
- Fixed PD targeting corner case where valid target projectiles would get kicked out from tracking
- Fixed erroneous velocity inheritance for travel-to without frag that drops velocity (yes, it's as odd as it sounds)

## 6 July 2024
- Clarified some error messages for modders

## 29 June 2024
- Fixed TravelTo estimation returning the target position without lead if TimedSpawns were not used but their field serialized with defaults

## 26 June 2024
- Added drag option under Trajectory.

## 22 June 2024
- Changed vanilla replacer check to .Contains, allowing WC to detect a vanilla replacer with "WCVanilla" anywhere in the file path or steam name
- Added additional notes on subpart naming errors for modders
- Added error correction for ammo list changes and existing BPs/worlds.

## 16 June 2024
- Added optional low/fill-to thresholds for weapon inventories.  If not specified, weapons will continue to use the 25% low / 75% fill thresholds that were previously hardcoded.
- Corrected voxel prefetch to use the new server-side setting for a max distance
- Added option to include world volume multiplier in inventory calculations

## 11 June 2024
- Fixed "No Lead Group" message appearing in the terminal for fixed launchers with smart munitions
- Added Server Settings options for global small grid/large grid damage multipliers
- Added velocity inheritance to ejected components
- Started extorting modders when they request feature changes

## 8 June 2024
- Bugfix on invoked actions happening after world unload (would sometimes occur during Nexus re-routing)

## 5 June 2024
- Added option for ammo to override weapon muzzle Effect1
- Added optional Terminal Name for ammo, to specify something other than AmmoRound to appear in the terminal (such as your magazine type)

## 4 June 2024
- Clarified crash messages for duplicate weapons from different mods
- Clarified Focus Fire tooltip
- Added grav-aligned particle option (see Hit particle in ammo example on coreparts)
- Added rotation option to ejected components and new fields for RNG on speed, direction, and rotation
- Bugfix for CTCs shooting at dead NPC characters and not giving up until they were removed from the world

## 30 May 2024
- Bugfix for corner case of a block violating restricted placement boxes due to subgrids throwing an error with GetFatBlocks
- Fixed direction of ejector dummy on handweapons, it's no longer forced to be parallel to the muzzle
- Bug hunting in AlterActions and EstimateTrajectory for corner case NREs.

## 25 May 2024
- Rework of projectile on projectile damage calcs, as previously you could end up with a high primary damage projectile unintentionally surviving multiple hits and doing nearly infinite damage against other projectiles.  This was more apparent with smarts that would select and chase a new target.  Projectiles with EOL detonations could also explode multiple times without dying.
    - If your attacking projectile has a health > 0, it will deduct the HealthHitModifier damage done to the target from its own health.
    - If your attacking projectile has a health = 0, the HealthHitModifier damage it does will be deducted from the primary damage field.
    - If the attacking projectile health or primary damage drops below 0, it will die.
    - In either case, a projectile with EOL will detonate on hitting another projectile and die.
    - This should not have a noticeable impact on non-smart anti projectile weapons.

## 24 May 2024
- Added RegisterSubGrid error handling for a modified FatBlocks collection
- Repel tooltip note clarification

## 18 May 2024
- Added AntiSmartv2 that uses ewar strength and projectile health fields to distract smarts.  See EWAR section on wiki, and new enum in coreparts.
- Fixed burst count defaulting to 1 for certain sequencing actions, resulting in short cycling of weapons

## 2 May 2024
- Added SG and LG flare/firework launchers to an exemption.  They should no longer be removed.
- Added some debugging to catch an elusive SharpDX audio error
- Removed unused code/vars
- Clarified Override tooltip

## 26 Apr 2024
- Deconflicted faction color on ammo and color variance- previously having a color variance would suppress faction colors

## 20 Apr 2024
- Added SkipBlocksForAOE option under ObjectsHit in ammo definition.  Allows primary damage to count toward max block hits (if enabled) while keeping AOE damage either objects hit or blocks hit limited.  See ammo def note updates.
- Touched up MaxAbsorb + Pooled to act as described in the ammo template
- Fixed PD targeting failing to acquire smart handweapons that are dumbfired (similar to a grid-based weapon on override)

## 18 Apr 2024
- Added option to prohibit cooling when a weapon is turned off
- Corrected wiki/git links
- Fixed chat command for mod development debug mode

## 13 Mar 2024
- Corrected character targeting failure if a player was hiding behind an unowned grid/armor blocks
- Added prohibit options for shot delay and burst count under weapon UI.  This is meant for instances where players utilizing quirks of salvos may go against intended balance/impair functionality of weapons.

## 5 Mar 2024
- Reworked hit particles to remove a chance of them appearing to lag in space behind the actual impact point
- Added support for TimedSpawn proximity for painted targets
- Reworked warheads/critical reactions [https://github.com/Ash-LikeSnow/WeaponCore/wiki/Critical-Reaction---Warheads](https://github.com/Ash-LikeSnow/WeaponCore/wiki/Critical-Reaction---Warheads)
- Fixed searchlights to maintain their orientation between world loading events
- Fixed certain particles related to animation states (like prefire) hanging in space indefinitely after block removal
- Fixed TimedSpawns criteria for using the DirectAimCone- it's now only used if the pointing mode is direct AND DirectAimCone has a value

## 28 Feb 2024
* Fixed camera aiming voxel prefetch for planets (camera ray wouldn't return terrain if no grids nearby, causing weapons to aim around erratically or enabling selection of grids that should have been blocked)
* Voxel prefetch above utilized to return coordinates of voxel being looked at- manual aiming (Control Mode Manual + panning camera) should be more precise on planets 
* Added Supportive PD Terminal and Hotbar controls - players can now choose if their weapons can try to target all enemy projectiles in the area (option on) vs only projectiles targeting the construct that the weapon is on (option off)
* Added Disable Supporting PD option to weapons, in the UI def section.  Default is false.  If set to true, the weapon will be limited to defending the construct it's on and the Terminal/Hotbar options will not be available
* Fixed WC fixed weapons sometimes being present in Ship Weapons category

## 25 Feb 2024
* Updated ProjectileLockedOn and ProjectileLockedOnPos API methods to utilize master AI to account for subgrids
* Fixed cases where searchlights might have idle movement enabled, which couldn't be cycled off by players as the control was removed.  Resulted in some jittering of searchlights in some cases. 
* Bugfix to cache faction info on projectiles.
* Fixed grid AI.MaxTargetingRange (used to gather info on nearby potential targets or obstructions).  Throughout WC it was based on the lesser of AI aiming max distance or trajectory of the longest ranged weapon.  On grid initialization it was only looking at the trajectory max.  This AI.MaxTargetingRange value now updates on weapon removal as well, when it previously did not decrease until a world load event or copy/paste of the grid.
* Updated projectile targeting logic to respect "Target Neutrals" toggle on weapons
* Updated ProjectileLockedOn and ProjectileLockedOnPos API methods to only return projectiles locked onto the input grid
* Fixed NRE when stopping turret rotation sounds or some phantom spawns
* Added check for PD targeting- should not try to shoot underwater if the fired projectiles will die hitting the water surface
* Upped cooperative PD range check to the grids MaxTargetingDistance
* Fixed some projectiles hanging in space indefinitely

## 12 June 2023
* Added "Arm" action for WC-based warheads
* Fixed additional insta-recharge exploits related to certain target changes
* Added delay for a spinning weapon to spin down- will wait 60 ticks for a target before spinning down

## 3 June 2023
* Bug with drastic orientation changes on accelerating non-smarts in grav fixed
* Model orientation of non-smart projectiles in grav fixed
* Bug with Approach Orbits producing erratic paths at certain world orientations fixed
* Approach Orbit radius is now much more precise
* Added SG Searchlight
* Fixed custom home positions on block placement for sorter based weapons


## 20 Apr 2023
* Bug with persistent physics shape from using DecayPerShot > integrity fixed
* Bug with non-smart projectiles that phase through own grid fixed 
* Bug with detailed info panel scrolling fixed
* Bug with approaches in the presence of TravelTo ammunition fixed
* Bug with cycling weapons on/off to skip charging fixed
* Block restriction area detection improved, you can no longer place a block inside another restriction zone that is larger
* New mod-level API call for incoming projectile positions
* Automaton Update: AI Offensive Combat block can fire fixed weapons, including smart launchers.  CTC Sun Tracking option exposed.  Searchlights functional like turrets.  Details on Automaton integration: [Automaton-Update-Key-Notes](https://github.com/Ash-LikeSnow/WeaponCore/wiki/Automaton-Update-Key-Notes)


## 8 Mar 2023
* Bug with accelerating non-smarts not changing pointing vector from gravity fixed
* Bug with CTC (and maybe subgrid mounted turrets) parent velocity not updating fixed.  This would only occur if the parent grid didn't have a weapon directly on it.
* CTC subsystem targeting functional (based on mounted weapon config)
* CTC projectile targeting functional (based on mounted weapon config)
* EWAR bugfixes, fields show now persist up to max life time
* Additional damage from deformation (applied by Keen) fixed
* Range slider in terminal now shows the minimum based upon the hardpoint, preventing users from setting min range lower than AI minimum without realizing it.
* New option for Minimum Rate of Fire (if the slider/UI control is enabled).  Can be used to prevent cheesing heat mechanics
* Fixed hand weapon issue where entering a cockpit with a weapon in hand resulted in a loss of currently loaded ammo
* Fixed turret LOS check that would sometimes fail if collider geo was much smaller than bounding box 
* Some instances of voxel phasing at extreme distance from any other entities fixed 

## 17 Jan 2023
* Bug in DroneAdvanced orbiting a point in space and not updating for moving grids fixed
* Approaches reworked, see comments in latest CoreParts
* MaxObjectsHit fixed for AOE (first block no longer counts as 1 entity, then stops the rest of the damage)
* AOE ArmOnlyOnHit now includes water and voxel impact as a "hit"
* Zero Effort Miss nav routine added as optional, compared to the default of Proportional Nav
* Toggling the target type (grid/char/small/large) off in weapon terminal stops engaging the active target.
* Reworked MaxReloads, also now refunds in creative mode on world start.
* Min/max target size is now respected for projectiles and reacquires.
* Ewar/Antismart/rework fixes (Pre 2.0 get ripped, according to push notes)
* Added faction tracer/trail/segment colors
* MinTurnSpeed added to smarts (to prevent sharp low speed turns)
* FragOnEnd can now work with timedSpawns=true
* Non-tracking weapons can use maxtracking time

## 29 Dec 2022
* MaxTrackingTime (ticks) on weapons (fixed or turrets) will allow you cycle the block targets.  Good for multiple shots from the same weapon, like missile salvos, but overkill for rapid fire/short range weapons
* Fixed smarts that lose their target and exceed MaxTargets heading off toward 0,0,0
* ArmedWhenHit variable added for ammo, which will arm (allow AOE:EoL or Fragments) when the ammo is struck by another projectile
* Fragments on projectile death now possible when using the TimedSpawns system

## 24 Dec 2022
* MP desync conquered
* Number of raycasts for LOS checks to random blocks limited
* Voxels now block grid (HUD) and weapon targeting
* Fixed smart launchers can intercept other projectiles
* TimedSpawn fragments can attack other nearby projectiles (hot drone on drone action)
* Approaches now have a rudimentary planar orbit, more suited for planetary engagements
* Obstacle avoidance option added to Smarts, as well as a field to specify obstacle distance checks

## 6 Dec 2022
* Corrected drone nav to utilize a simple lateral acceleration model (like before) and fixed CheckFutureInteresections bug
* MP WaterAPI & planet checking updated, client-side AV will now match server and respect water surface
* Indirect fire bug fixed, where a target had LOS but no valid arc solution, resulting in a very short range shot

## 1 Dec 2022  _Hold onto your butts..._
* Synchronization added (meant for long-life missiles, drones, or things that may retarget after launch)
* Drone MP mission reassignment fixed
* Highly customizable Approaches for Smarts added
* New Smarts proportional-navigation algo and steering options (farewell U-turns!)
* HandWeapons functional (again) with access to HUD targeting
* NpcSafe flag in ammo (for handweapons)
* Advanced mode toggle to hide terminal options
* Deformation options added to ammo
* Decal options added for ammo hits
* Billboard optimizations
* Target acquisition Master/Slave/Scanner concepts
* Particle world/local matrix fix, see Ammo - AV

## 2 Jul 2022 ##
* Selection/passing of projectiles for PD was reworked.  All smart projectiles were previously (erroneously) passed.

## 29 Jun 2022 ##
* MaxActiveProjectiles functional (only meant for Drones)
* MaxReloads > 0 are enforced between sessions/saves with a persistent block history
* MaxReloads increments by 1 for weapons that start with ammo but haven't reloaded to account for creative mode "free loads"
* AOE fixed for blocks larger than 1x1x1 that aren't the point of impact
* Warheads, programmable blocks, and remote controls added to checks for suspected incoming grid drones/PMWs (Incoming Threat popup)
* Grid size switches added to weapons (terminal and hotbar)
* Critical Reactions/warheads revised.  No longer detonate on grid splits, and are impact sensitive.  Setup details: [here](https://github.com/sstixrud/WeaponCore/wiki/Critical-Reaction---Warheads)

## 14 Jun 2022 ##
* Weapon damage reporting will now show how a count of each weapon in the world
* Grid damage reporting now shows the owner of the grid
* Log entry for weapons that feel gravity, but lack advanced aiming (reminder for modders) showing dropoff at max range and 1g
* Repel "switch to incoming" range upped to 1km
* Incoming threat display refresh rate increased (200 ticks->30)

## 11 May 2022 ##
* Water splashes added for all projectiles using WaterModAPI methods and water surface location.  Splashes and bubbles are based on tracer size or AOE radius.
* Indirect fire with Smarts=none weapons that are affected by gravity has been completely reworked and is now very accurate.
* Indirect fire will default to the lower arc (assuming there are two possible arcs to the target) unless the weapon cannot depress to the lower one.
* Indirect fire from a turret no longer requires line of sight, but may still hit intervening terrain.
* In AreaOfDamage, Depth will accept a 0 or -1 to be disabled.
* Corrected damage reporting from  projectiles to weapon for after-action logs.

## 6 May 2022 ##
* WaterModAPI updated to v18 from v15.  For unk reasons v15 was not registering with the Water Mod itself on servers.
* ShootSubmerged now checks if the whole weapon is under water, not just the center, by the highest point.
* DecayPerShot options added, float.MaxValue to drop block to first build state (keeps a weapon mount/pylon), or >cube integrity to kill the launcher (whole block "flies" away)
* Ammo and Weapon config data is written to log folder for data mining/debugging, with headers as CSV.  See Ammostats.log and Wepstats.log
* Damage done by each grid is now stored live and written out to Griddmgstats.log when the grid is closed.
* Damage done by each weapon type is tallied (across the entire world) and written to dmgstats.log when the world is closed.

## 15 April 2022 ##
* Max charge rate added to weapon terminal
* PageUp/PageDown now cycle targets, and can be rebound if desired
* Fixes for drones being spawned as shrapnel, and smoothed maneuvering for drones.

## 25 February 2022 ##
* WC lockon mechanic (default numpad 0 and blinky green HUD) removed completely.  This will eliminate issues with NPCs and reduce player confusion.

## 20 February 2022 ##
* More functionality and cleanup around CTCs.
* Better aiming in gravity, more stable aiming and control in general (still more improvements coming).
* You can now fire weapons manually when you control the CTC from camera.
* Weapons are automatically assigned to the CTC, no need to manually configure. Tools, cameras and lights will be supported in the future.
* Range slider for CTC is finally working properly.
* Each CTC weapon will hold their fire based on their own ability to hit the target.

## 12 February 2022 ##
* Just to reiterate, beams can now interact with voxels.  Any rumors of server crashes when firing lasers at voxels have been greatly exaggerated.
* Custom Turret Controller functional

## 8 February 2022 ##
* Custom Turret Controller WIP for Vanilla Weapon Replacer
* Drone targeting reworked to support future assignment to point in space or friendly
* Burst/Sequencing & associated net code improvements

## 2 February 2022
* Weapon grouping/sequencing fire modes to replace Shoot Once and Click to Fire.  MP sync of projectiles.
* Advanced Offsets for child fragments (spawned via TimedSpawns) bugfixes; they're now relative to the projectiles orientation.
* Smart ammunition can now impact/damage the parent grid after the tracking delay and if line of sight to the target grid does not pass through the parent grids bounding box.  Note that weapons on small subgrids can impact the parent under certain circumstances.

## 28 January 2022
* Weapons without a target, or that need lockon, will display their status on the right hand HUD.  Players can disable this status message via a new button in the weapon terminal.

## 27 January 2022
* Drone Advanced guidance initial development launched, see [Drone Guidance](https://github.com/sstixrud/WeaponCore/wiki/Ammo---Drone-Config) page for specifics.

* New options for fragments, including advanced offsets (X,Y,Z), inherited velocity, and timed spawns, see [fragment page.](https://github.com/sstixrud/WeaponCore/wiki/Fragment-System)  Recursive/self-spawning fragments are now possible.  Please utilize a max life and max children to prevent and infinite runaway of fragment spawning.

* Patterns can now be applied to the weapon, fragment, never, or both.  Minor bug fixed in the first run of pattern starting with the second item in the list.  Full details [here](https://github.com/sstixrud/WeaponCore/wiki/Ammo---Pattern)

* Override button added to in-game control panel, this is intended for debugging/static testing to force a tracking weapon to dumbfire without a valid target.

* Sound fixes/tweaks for patterns and fragments.

* WC updates will be on an approx 2 week cycle for Steam live/stable version.  Latest working version can be found on Git, details [here](https://github.com/sstixrud/WeaponCore/wiki/Git-Version-of-CoreSystems-&-CoreParts-FAQ) on how to utilize it for development.

* DPS display added to in-game control panel for weapons

## 18 December 2021
New AOE system launched, see details [here](https://github.com/sstixrud/WeaponCore/wiki/AOE-Update)

Legacy/older configurations will still be supported, and will inherit the following properties:
* Depth = 1m
* Falloff Radiant, Detonation, or Explosive will be Exponential

## 17 December 2021
We've fixed a bug with smart projectiles which meant they were always picking their own target instead of inheriting the weapon's target, even if OverideTarget in the SmartsDef was set to false.

The following settings will have some changes in behaviour for fixed smart launchers:
* OverideTarget = true:
Nothing will change, projectile will stick pick its own target.
* OverideTarget = false and LockOnFocus = false:
The projectile will inherit the grid focus (HUD selected) target. If no target is focused, the projectile will dumbfire.
* OverideTarget = false and LockOnFocus = true:
The projectile will inherit the locked on target, but ONLY if it is within the AimingTolerance cone of the weapon (i.e. if AimingTolerance = 90 the projectile will only lock on if the target is in the hemisphere in front of the launcher).  Otherwise the projectile will dumbfire. Can set AimingTolerance = 180 for full coverage.

* For turrets firing smarts with OverideTarget = false, the projectiles will only track the target the turret is tracking.
* Addendum: Turrets should now keep tracking even if Click to Fire is on. 
## 11 December 2021
We've rewritten the aiming code a little, which should improve aiming for many weapons.

However if you currently use Offset (in HardwareDef) on a turret, you may want to check the aiming by enabling Debug in the config, as the aim position is now calculated off the elevation subpart instead of the azimuth.

## 29 November 2021
Added additional LOS checks:

* Added LOS checks to turret barrels that extend outside of their bounding box and into other blocks.

* Prevented weapons from firing without line of sight.

## 30 October 2021 WeaponCore -> CoreSystems or "WC 2.0"

### [Spreadsheet listing all changes from WeaponThread to CoreParts](https://docs.google.com/spreadsheets/d/1GQf2qdEADOsqj3NkYY6lh9mcG6UutOR89yTZ8mJbiCc/edit#gid=0)

## Incompatible changes
* Energy/Kinetic Damage is no longer unique to shields and has been moved out of the Shields section in AmmoDef.
* It is now set in a new _DamageType_ section in DamageScales.
* Damage type of ammo **Base**, **AreaEffect**, and **Detonation** can now be set independently.
* Shield damage is still only one type per ammo, default value of "ShieldDefault" is treated as Energy.
* Shields Type can now be either **Default**, **Heal**, **Bypass**, or **Emp**. **NOTE:** Bypass and Emp do nothing at the moment, and may be removed in future.

#### In summary, weapon mods using the old config system **(WeaponThread)** will all default to dealing only **Energy** damage until updated to the new config system **(CoreParts)**.

* Burst will no longer work with a ShotsInBurst value greater than (or equal to) your magazine size.
* Instead, you can set the weapon to load multiple magazines at once, and reload only after all have been fired.
* If you were using this functionality, you can bring it up to date by moving your ShotsInBurst value to MagsToLoad and DelayAfterBurst to ReloadTime. Time between shots will be set by RoF as usual.

### [Link to CoreParts repository](https://github.com/sstixrud/CoreParts)


## Armor Definitions
Instead of specifying list of subtypeIds to be treated as light or heavy armor, CoreParts lets you create an individual definition for any block.
[See example file.](https://github.com/sstixrud/CoreParts/blob/master/Data/Scripts/CoreParts/Armor.cs)
* "Kind" can be **Light**, **Heavy**, or **NonArmor**.
* Each block can have unique resistances against Kinetic and Energy damage.
* These are resistances, not damage multipliers, so higher values mean less damage taken.