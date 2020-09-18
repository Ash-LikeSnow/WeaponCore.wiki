## Snippet

```cs
            ObjectsHit = new ObjectsHitDef
            {
                MaxObjectsHit = 0, 
                CountBlocks = false, 
            },
```

### MaxObjectsHit
 * Maximum number of entities the projectile is allowed to hit, will self-destroy if reached.

### CountBlocks
 * Makes the counter account for individual armor blocks.
    * Without this, armor profiles are counted as *one* entity.