(this page needs to be actually filled out)

## Damage Handler
- If unregistering in UnloadData, wrap in a try catch block or an exception may be thrown due to mod unloading order: If WC unloads before your mod does then a NRE will be thrown as WC's Session is null.