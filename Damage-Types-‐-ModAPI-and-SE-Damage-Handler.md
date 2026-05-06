Relevant to mods that use before/after damage handlers:

WC passes damage types (from the Keen enum) as follows
- Block damage: `Bullet`
- Block damage if a shield was penetrated: `Drill`
- Block self damage (weapons that damage themselves firing): `Drinder`
- Block explosive/AOE damage: `Explosion`

WC will also pass Energy or Kinetic in the ExtraInfo for projectile and AOE damage to blocks.