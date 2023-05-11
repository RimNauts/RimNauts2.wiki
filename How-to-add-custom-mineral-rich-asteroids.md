This requires just XML and is explained below through the code that adds steel mineral-rich asteroids.

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
    <GenStepDef>
        <defName>RimNauts2_OreSteel_GenStep_RocksFromGrid</defName>
        <order>10</order>
        <genStep Class="RimNauts2.AsteroidOre.RocksFromGrid">
            <!-- asteroid rock type -->
            <rock_def_name>Limestone</rock_def_name>
            <!-- mineral type -->
            <ore_def_name>MineableSteel</ore_def_name>
            <!-- chance of mineral to spawn on the outer side of the asteroid -->
            <ore_chance_outer>(0.01, 0.02)</ore_chance_outer>
            <!-- chance of mineral to spawn inside the asteroid -->
            <ore_chance_inner>(0.30, 0.50)</ore_chance_inner>
            <!-- the size of the inner core (higher value means smaller core) -->
            <inner_elevation>0.75</inner_elevation>
            <!-- elevation where the thin roof will be set (very high value is the same as not having a roof) -->
            <roof_elevation>0.55</roof_elevation>
        </genStep>
    </GenStepDef>
</Defs>
```
[Source](https://github.com/RimNauts/RimNauts2/blob/main/Defs/MapGen/GenStep.xml#L98)
***
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
    <MapGeneratorDef ParentName="RimNauts2_Ore_MapGen">
        <defName>RimNauts2_OreSteel_MapGen</defName>
        <genSteps>
            <!-- the def name of the gen step above -->
            <li>RimNauts2_OreSteel_GenStep_RocksFromGrid</li>
        </genSteps>
    </MapGeneratorDef>
</Defs>
```
[Source](https://github.com/RimNauts/RimNauts2/blob/main/Defs/MapGen/Ore.xml#L28)
***
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
    <RimNauts2.Defs.ObjectHolder ParentName="RimNauts2_ObjectHolder_AsteroidOre_Root">
        <defName>RimNauts2_ObjectHolder_AsteroidOre_Steel</defName>
        <label>steel ore asteroid</label>
        <!-- the def name of the map generator above -->
        <map_generator>RimNauts2_OreSteel_MapGen</map_generator>
        <!-- paths to all the different textures it can spawn as -->
        <texture_paths>
            <li>Satellites/Ores/RimNauts2_OreSteel_1</li>
            <li>Satellites/Ores/RimNauts2_OreSteel_2</li>
            <li>Satellites/Ores/RimNauts2_OreSteel_3</li>
        </texture_paths>
        <!-- the weight of this asteroid to be spawned, higher = more likely to spawn compared to the other ores. Gold is 250 for reference -->
	<spawn_weight>1000</spawn_weight>
    </RimNauts2.Defs.ObjectHolder>
</Defs>
```
[Source](https://github.com/RimNauts/RimNauts2/blob/main/Defs/ObjectHolder/AsteroidOre.xml#L12)

## TEST
