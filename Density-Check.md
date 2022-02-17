In minecraft bedrock edition density checking is foundational to a mob spawning. In bedrock a general mob can only spawn if the following conditions are met:
* Total mob loaded in the world is less than 200 total
* Mobs of the same "cap" are not exceeding the density limit
** Example, Hostile cave mobs in 1.18 have a density cap of 16
* individual monsters density cap is not exceeded
* light conditions are correct for the mob

# what is density
Density is measured from the spot the mob _would_ be spawned. So this is measured from the Spawn platforms not the AFK spots. Density is chunk aligned and counts the mobs for the 4 chunk grid around the spawn spot. This includes chunks that were unloaded but loaded since the last server restart (yes there are ways to have mobs in unloaded chunks that are not counted, but this pack doesn't deal with that strange use case).

