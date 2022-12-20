
## Aggressiveness and MaxLateralThrust
- Aggressiveness should ideally be between 3 and 5, and alters the turn rate to match bearing.  Read up on proportional nav, aggressiveness is the N or proportionality constant.
- MaxLateralThrust is 0-1 of how much acceleration thrust can be used, per tick, to turn.  Very low values will give a very gentle curve

## TravelTo
- This mode sends the projectile toward the given target lead point when fired.  It is not updated mid-flight.  Think of this as a time-fused flak.
