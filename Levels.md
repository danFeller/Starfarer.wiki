Progressing from level to level is based on whether the time in a level is up and if there are no more enemies on screen. This is determined in the GameManager Class.

# LevelSO

This is a Unity Scriptable Object for the spawning behavior in each level. It contains information for every NPC in the game where each enemy's spawning configuration in a given level is of the form:

```
    [Header("{Name of Enemy} Spawn Configuration")]
    public int {Name of Enemy}MaxCount = 16;
    public float {Name of Enemy}SpawnChanceTop = 100f;
    public float {Name of Enemy}SpawnChanceRight = 0f;
    public float {Name of Enemy}SpawnChanceBottom = 0f;
    public float {Name of Enemy}SpawnChanceLeft = 0f;
    public float {Name of Enemy}MaxAmountToSpawn = 4f;
```

If you wish to make your own enemies, you can add their spawning behavior here.  

The information in this file is used in the respective Spawner class for each enemy; this is through the function ConfigureSpawning(), a function all spawner classes have which is of the form:

```
    void ConfigureSpawning()
    {
        {Name of Enemy}MaxCount = levels[0].{Name of Enemy}MaxCount;
        {Name of Enemy}SpawnChanceTop = levels[0].{Name of Enemy}SpawnChanceTop;
        {Name of Enemy}SpawnChanceRight = levels[0].{Name of Enemy}SpawnChanceRight;
        {Name of Enemy}SpawnChanceBottom = levels[0].{Name of Enemy}SpawnChanceBottom;
        {Name of Enemy}SpawnChanceLeft = levels[0].{Name of Enemy}SpawnChanceLeft;
        {Name of Enemy}MaxAmountToSpawn = levels[0].{Name of Enemy}MaxAmountToSpawn;
    }
```
*the spawner is always updating these values every frame, when the value of levels[0] changes, the spawn values also change*

# How Levels are Changed

The GameManager class determines when a level is over. The LevelSO is a template that we can make multiple instances of and store them in a list called **levels**. If one is familiar with Unity, instances can be made within the engine itself rather than instantiated in a C# script. Instead of iterating through a list, we simply remove the first element of the list, and in the next frame, the value of levels[0] is a new instance of LevelSO and the spawn configuration for all enemies are updated.

Also see GameManager **(WIP)**