## Overview ##
- `None`:  No guidance, but acceleration, lifetime, trajectory, and speed still apply
- `Remote`:  Not implemented
- `TravelTo`:  This mode sends the projectile toward the given target lead point when fired.  It is not updated mid-flight.  Think of this as a time-fused flak.
- `Smart`:  Guided projectile, based on properties in Smarts or Approaches
- `SmartDetectTravelTo`, `DetectSmart`, `DetectFixed`:  Mines.  Explore and let me know

## Total Acceleration
- Total acceleration is usable on `Smart` ammos.  It limits how much acceleration (in m/s) can be applied, and counts BOTH straight line acceleration and turning.  Note that drag is not modelled, and projectiles do not constantly "thrust."
	- This does not account for gravity.

## Smart Steering
- Aggressiveness should ideally be between 3 and 5, and alters the turn rate to match bearing.  Read up on proportional nav, aggressiveness is the N or proportionality constant.
- `NavAcceleration` is ideally half of Aggressiveness
- `MaxLateralThrust` is 0-1 of how much acceleration thrust can be used, per tick, to turn.  Very low values will give a very gentle curve
- `SteeringLimit` sets a hard limit on how many degrees per tick, and is more realistic than `MaxLateralThrust`
- `AccelClearance` and `TrackingDelay` are two methods to allow a Smart to get clear of the firing grid
- `OffsetMinRange` sets a distance from target to stop "drunk" missile or random trajectory changes

## Notes on smarts and focus (hud or AI) targets
- If you want to simulate a fire and forget weapon, set `FocusOnly = true` and `MaxTargets = 1`
- For a pseudo "beam ride" where you want the player to have to keep the focused target selected, set `FocusOnly = true`, `FocusEviction = true` and `MaxTargets = 1`
- If you want the projectile to follow any changes of the HUD selected target while in flight, set `FocusOnly = true` and `MaxTargets = 0` (unlimited)