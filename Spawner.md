To have enemies appear in the level, we take advantage of the Spawner class.  

# General Spawner Parent Class

This is the primary class that controls how all child spawners spawn enemies.

## SpawnEnemy()

The primary function inside the Spawner class is the function SpawnEnemy().  

```
// Spawner.cs
protected void SpawnEnemy(GameObject enemy, float spawnChanceTop, float spawnChanceRight, float spawnChanceBottom, float spawnChanceLeft, float maxAmountToSpawn)
```

It takes the game object of the enemy that is spawning, 4 float values that represent the likelihood it will spawn from a certain side of the screen, and a cap on how many to spawn in one frame, as running SpawnEnemy once has a potential to spawn 2 or 3 of said enemy in one frame *(it can depend on the enemy, and is determined by the Level Scriptable Object)*

It will instantiate the enemy under the following conditions:
- enough time has passed (each enemy has a timer that delays when another spawn attempt can be made so this isn't happening every frame)
- if there is room to spawn one (also see the Enemy classes). If there are too many of that specific enemy on-screen, it will not spawn more.
- if the timer for the level is not 0 (also see the GameManager class)