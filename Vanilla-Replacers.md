Vanilla replacers offer a way to customize the vanilla weapons themselves, in a WC format. By default WC will replace vanilla weapons (by subtypeID) with very similar values to approximate the original capability/range/damage output. If you are setting up a world, do not use more than one replacer.

If you choose to make your own, keep the following in mind:
- Vanilla weapons cannot support more than one weapon on each subtype
- Vanilla weapons should keep to the same part names and hardware types as the baseline WC replacers. If they do not WC will force them to be the same. These can be found in WeaponCore under `CoreSystems\Coreparts\Definitions`, and are also listed here

- List of part names and their corresponding vanilla subtypes:
  - `Large Gatling Turret` for `LargeGatlingTurret`, `LargeGatlingTurretReskin`
  - `Small Gatling Gun` for `SmallGatlingGun`, `SmallGatlingGunWarfare2`
  - `Small Gatling Turret` for `SmallGatlingTurret`, `SmallGatlingTurretReskin`
  - `Large Missile Launcher` for `LargeMissileLauncher`
  - `Large Missile Turret` for `LargeMissileTurret`
  - `Large Missile Turret` for `LargeMissileTurretReskin`
  - `Small Missile Launcher` for `SmallMissileLauncher`, `SmallMissileLauncherWarfare2`
  - `Reloadable Missile Launcher` for `SmallRocketLauncherReload`
  - `Small Missile Turret` for `SmallMissileTurret`, `SmallMissileTurretReskin`
  - `Interior Turret` for `LargeInteriorTurret`
  - `Autocannon` for `SmallBlockAutocannon`
  - `Autocannon Turret` for `AutoCannonTurret`
  - `Large Assault Cannon Turret` for `LargeBlockMediumCalibreTurret`
  - `Assault Cannon` for `SmallBlockMediumCalibreGun`
  - `Small Assault Cannon Turret` for `SmallBlockMediumCalibreTurret`
  - `Artillery` for `LargeBlockLargeCalibreGun`
  - `Artillery Turret` for `LargeCalibreTurret`
  - `Large Railgun` for `LargeRailgun`
  - `Small Railgun` for `SmallRailgun`
  - `Searchlight` for `LargeSearchlight`, `SmallSearchlight`
