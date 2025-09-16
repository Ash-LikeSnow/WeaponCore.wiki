Relevant to mods that use before/after damage handlers:

WC passes damage types (from the Keen enum) as follows
- Block damage: bullet
- Block damage if a shield was penetrated: drill
- Block self damage (weapons that damage themselves firing): grinder
- Block explosive/AOE damage: explosion

WC will also pass Energy or Kinetic in the ExtraInfo for projectile and AOE damage to blocks.