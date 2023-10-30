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
        <!-- overwrites the label instead of using the random name generated -->
        <overwriteText>Steel</overwriteText>
        <!-- changes the color of the label (keep this bright) -->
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
        <!-- sets the material. if you don't know what this means, just use this material -->
        <materialDefName>RimNauts2_Material_Surface_Metal</materialDefName>
        <!-- defines the color on the rim of the crater -->
        <maxElevationColor>(188, 143, 143)</maxElevationColor>
        <!-- defines the color on the center of the crater (this should be darker) -->
        <minElevationColor>(157, 108, 108)</minElevationColor>
    </Universum.Defs.Mesh>
</Defs>
```
[Source](https://github.com/RimNauts/RimNauts2/blob/main/Defs/MeshDefs/AsteroidOres.xml#L9)
***
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Defs>
    <Universum.Defs.CelestialObject ParentName="RimNauts2_CelestialObject_AsteroidOre">
        <defName>RimNauts2_CelestialObject_AsteroidOre_Steel</defName>
        <objectHolder>
            <!-- uses the mapgen from before -->
            <mapGeneratorDef>RimNauts2_OreSteel_MapGen</mapGeneratorDef>
            <!-- description for the object -->
            <description>Steel ore asteroid</description>
        </objectHolder>
        <components>
            <!-- component from before -->
            <li>RimNauts2_Component_AsteroidOre_Steel</li>
        </components>
        <shape>
            <meshes>
                <!-- mesh from before -->
                <li>RimNauts2_Mesh_AsteroidOre_Steel</li>
            </meshes>
        </shape>
    </Universum.Defs.CelestialObject>
</Defs>
```
[Source](https://github.com/RimNauts/RimNauts2/blob/main/Defs/CelestialObjectDefs/AsteroidOre.xml#L28)
***
In the end you need to add a patch so it can be added to the generation step.
```xml
<?xml version="1.0" encoding="utf-8" ?>
<Patch>
    <Operation Class="PatchOperationFindMod">
        <mods>
            <li>RimNauts 2</li>
        </mods>
        <match Class="PatchOperationAdd">
            <xpath>Defs/Universum.Defs.ObjectGeneration[defName="RimNauts2_ObjectGeneration_AsteroidOre"]/objectGroup</xpath>
            <value>
                <li>
                    <!-- celestial object def from before -->
                    <celestialDefName>RimNauts2_CelestialObject_AsteroidOre_Steel</celestialDefName>
                    <!-- decides the chance of picking this object when randomly picking the next asteroid to spawn. Gold has 250 as a reference -->
                    <tickets>1000</tickets>
                </li>
            </value>
        </match>
    </Operation>
</Patch>
```
