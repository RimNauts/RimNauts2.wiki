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
    <Universum.Defs.Component ParentName="RimNauts2_Component_AsteroidOre">
        <defName>RimNauts2_Component_AsteroidOre_Steel</defName>
        <overwriteText>Steel</overwriteText>
        <color>(211, 211, 211)</color>
    </Universum.Defs.Component>
</Defs>
```
[Source](https://github.com/RimNauts/RimNauts2/blob/main/Defs/CelestialComponentDefs/AsteroidOre.xml#L13)
***
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
    <Universum.Defs.Mesh ParentName="RimNauts2_Mesh_Asteroid_2">
        <defName>RimNauts2_Mesh_AsteroidOre_Steel</defName>
        <materialDefName>RimNauts2_Material_Surface_Metal</materialDefName>
        <maxElevationColor>(188, 143, 143)</maxElevationColor>
        <minElevationColor>(157, 108, 108)</minElevationColor>
    </Universum.Defs.Mesh>
</Defs>
```
[Source](https://github.com/RimNauts/RimNauts2/blob/main/Defs/MeshDefs/AsteroidOres.xml#L9)
***
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
    <Universum.Defs.CelestialObject Name="RimNauts2_CelestialObject_AsteroidOre_Steel" ParentName="RimNauts2_CelestialObject_AsteroidOre">
        <defName>RimNauts2_CelestialObject_AsteroidOre_Steel</defName>
        <objectHolder>
            <mapGeneratorDef>RimNauts2_OreSteel_MapGen</mapGeneratorDef>
            <description>Steel ore asteroid</description>
        </objectHolder>
        <components>
            <li>RimNauts2_Component_AsteroidOre_Steel</li>
        </components>
        <shape>
            <meshes>
                <li>RimNauts2_Mesh_AsteroidOre_Steel</li>
            </meshes>
        </shape>
    </Universum.Defs.CelestialObject>
</Defs>
```
[Source](https://github.com/RimNauts/RimNauts2/blob/main/Defs/CelestialObjectDefs/AsteroidOre.xml#L28)
