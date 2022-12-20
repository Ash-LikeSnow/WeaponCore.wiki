## Threats
- Threats are the target types the Turret will seek.  The order of the Threats list also sets priority.  If your Turret does not have a Threat type listed, players will not be able to enable or disable it in the control panel.

## Subsystems and Decoys
- Thrust: Thrusters
- Jumping: Jump drives
- Utility: Contains inactive Decoys, Cockpits, Upgrade Modules, and other minor items
- Offense: Weapons
- Power: Power producers or power storage blocks
- Production: Refineries, Assemblers, and other production based items
- Any, disables the Priority system, if it the only Subsystem available; It is any system, or block, in range. (please ask Kreeg for translation)

- **Decoys do not override targeting** they merely add themselves to the randomized list of valid block targets in their subsystem group.

## Target Distance
- If MaxTargetDistance is left at 0, the AI maximum range will be determined by the MaxTrajectory of the current ammo


## Communication
¯\_(ツ)_/¯


***

### Connected AI Properties

```
 AimingTolerance = 1f, // 0 - 180 firing angle , How off-Target the Weapon can fire, if AI Controlled.
                AimLeadingPrediction = Off, // Off, Basic, Accurate, Advanced -- Targeting Effectiveness, higher levels improves Turret Intelligence in leading their shots.

```
Located in ` HardPoint = new HardPointDef`, these lines, control the Turret's tolerances for aiming; a High aim tolerance, means the Weapon system will fire even if the muzzle(s) are off-target by the listed degrees.
* An 0, means that the Turret will only fire if their Muzzle(s) is directly aimed at the target with no exception.
* An value of 20, means the Turret will fire even if the muzzle is 20 degrees away from the target.

AimLeadingPrediction , is the "Skill", of the AI, in handling leading their shots on a moving target: The higher the setting, the more effective the Turret is, in handling target motion with their shots.

```    LockOnFocus = false, // System targets your Grid's locked-on target, Used  by both Turrets & other weapons.
                    SuppressFire = false, // Disables automatic fire of Turrets, useful for Gimbals.
```
Located in `   HardWare = new HardwareDef`

The LockOnFocus Line, controls if the AI will override their own target, to fire on their Parent Grid's lock-on target, while the SupressFire, disables the Turret's automatic Fire, requiring the Player to press the trigger.


```   GiveUpAfterBurst = false, //  If Turret disengages Target after firing full Burst.```
Located in `   Loading = new LoadingDef {`

This Line, tells the AI, to re-target once the Weapon's BurstCount is depleted, useful on weapons with a long travel time but quick fire rates.


***




