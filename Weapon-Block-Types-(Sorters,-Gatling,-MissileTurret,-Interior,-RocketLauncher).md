# **Weapon Block Types**

The Basis, of your Weapon , in the Cubeblock SBC; Is the Definition Header, and TypeID.

Each has their own requirements; Vanilla Turrets, have a required Node Tree (Of subparts)
Italics, in (), Indicate it is not part of the Subpart Name, but identifies what this part does (Makes Conversion from Vanilla easier)

A Note; You must disable the AI, on any Vanilla Class Turret, this is achieved by adding to their Cubeblock Definition, this line
`  <AiEnabled>false</AiEnabled>`.

The turret will now, no longer have Keen's AI, which will fight with WeaponCore.


## Interior Turret

` <Definition xsi:type="MyObjectBuilder_LargeTurretBaseDefinition">
      <Id>
        <TypeId>InteriorTurret</TypeId>`

* subpart_InteriorTurretBase1 _(Rotation)_
* subpart_InteriorTurretBase2 _(Elevation, Muzzle Location)_
* Has no Conveyor Support
* Supports Terminal Access


## Gatling Turret (Turret)

`   <Definition xsi:type="MyObjectBuilder_LargeTurretBaseDefinition">
      <Id>
        <TypeId>LargeGatlingTurret</TypeId>`

* subpart_GatlingTurretBase1 _(Rotation)_
* subpart_GatlingTurretBase2 _(Elevation)_
* subpart_GatlingBarrel _(Muzzle Location)_
* Has Conveyor Support
* Supports Terminal Access
* Hard-Coded Spin on Barrel Subpart, if not replaced with Custom subpart (Vanilla Node is still required)

## Missile Turret (Turret)

` <Definition xsi:type="MyObjectBuilder_LargeTurretBaseDefinition">
      <Id>
        <TypeId>LargeMissileTurret</TypeId>`

* subpart_MissileTurretBase1 _(Rotation)_
* subpart_MissileTurretBarrels _(Elevation, Muzzle Location)_
* Has Conveyor Support
* Supports Terminal Access

## Gatling Gun (Fixed Mount)

`   <Definition xsi:type="MyObjectBuilder_WeaponBlockDefinition">
      <Id>
        <TypeId>SmallGatlingGun</TypeId>`

* subpart_Barrel _(Hard-Coded Spinner, Muzzle Location)_
* Has Conveyor Support
* Supports Terminal Access
* Suffers from same issue as Gatling

## Rocket Launcher (Fixed Mount)
`  <Definition xsi:type="MyObjectBuilder_WeaponBlockDefinition">
      <Id>
        <TypeId>SmallMissileLauncher</TypeId>`

* Has no Required Subparts
* Has Conveyor Support
* Supports Terminal Access

## Reloadable Rocket Launcher (Fixed Mount)
`  <Definition xsi:type="MyObjectBuilder_WeaponBlockDefinition">
      <Id>
        <TypeId>SmallMissileLauncherReload</TypeId>`

* Has no Required Subparts
* Has Conveyor Support
* Supports Terminal Access


## Sorter (Fixed Mount, Turret, Hybrid)

`<Definition xsi:type="MyObjectBuilder_ConveyorSorterDefinition">
<Id>
<TypeId>ConveyorSorter</TypeId>`

* Has no Required Subparts
* Turret Usage, **requires** User-Defined Subpart Tree
* Has Conveyor Support
* Supports Terminal Access
* Highest Performance Savings
* More Stable Animations
* More Stable Multi-Turret Support
* Direct Target-Painter Support


***

```xml
<Definition xsi:type="MyObjectBuilder_ConveyorSorterDefinition">
<Id>
<TypeId>ConveyorSorter</TypeId>
        <SubtypeId>YourSubtypeID</SubtypeId>
      </Id>
      <DisplayName>Gun In-game Name</DisplayName>
	  <Description>Optional Text Here
	 </Description>
     <Icon>Textures\GUI\Icons\Cubes\warhead.dds</Icon>
      <CubeSize>Large</CubeSize>
	  <GuiVisible>true</GuiVisible>
      <BlockTopology>TriangleMesh</BlockTopology>
      <Size x="3" y="3" z="3" />
      <ModelOffset x="0" y="0" z="0" />
	   <Model>Models\ModelFileName</Model>
       <Components>
       <Component Subtype="SteelPlate" Count="65" />
        <Component Subtype="Construction" Count="115" />
         <Component Subtype="Computer" Count="100" />
        <Component Subtype="Construction" Count="90" />
        <Component Subtype="SteelPlate" Count="100" />
      </Components>
      <CriticalComponent Subtype="Computer" Index="0" /> 
	   <MountPoints>
        <MountPoint Side="Bottom" StartX="0" StartY="0" EndX="3" EndY="3" />
      </MountPoints>
      <BlockPairName>YourBlockPairName</BlockPairName>
	   <EdgeType>Light</EdgeType>
      <BuildTimeSeconds>25</BuildTimeSeconds>
      <DisassembleRatio>5</DisassembleRatio>
      <NavigationDefinition>Default</NavigationDefinition>
	   <WeaponDefinitionId Subtype="YourWeaponID" />
      <ResourceSinkGroup>Defense</ResourceSinkGroup>
      <InventoryMaxVolume>1</InventoryMaxVolume>
      <MinElevationDegrees>-15</MinElevationDegrees>
      <MaxElevationDegrees>75</MaxElevationDegrees>
      <MinAzimuthDegrees>-180</MinAzimuthDegrees>
      <MaxAzimuthDegrees>180</MaxAzimuthDegrees>
      <IdleRotation>false</IdleRotation>
	  <AiEnabled>false</AiEnabled>
      <MaxRangeMeters>3000</MaxRangeMeters>
      <RotationSpeed>0.0005</RotationSpeed>
      <ElevationSpeed>0.0002 </ElevationSpeed>
      <MinFov>0.1</MinFov>
      <MaxFov>1.04719755</MaxFov>
    </Definition>
```

Sorter Cubeblock Example

***

```xml
   <Definition xsi:type="MyObjectBuilder_LargeTurretBaseDefinition">
      <Id>
        <TypeId>LargeMissileTurret</TypeId>
        <SubtypeId>YourSubtypeID</SubtypeId>
      </Id>
      <DisplayName>Your Gun Name Here</DisplayName>
      <Icon>Textures\GUI\Icons\Cubes\PDC_turret.dds</Icon>
      <CubeSize>Small</CubeSize>
      <BlockTopology>TriangleMesh</BlockTopology>
      <Size x="3" y="3" z="3" />
      <ModelOffset x="0" y="0" z="0" />
      <Model>Models\Cubes\YourModlHere.mwm</Model>
      <UseModelIntersection>true</UseModelIntersection>
      <Components>
        <Component Subtype="SteelPlate" Count="30" />
        <Component Subtype="Construction" Count="10" />
        <Component Subtype="LargeTube" Count="3" />
		<Component Subtype="MetalGrid" Count="4" />
        <Component Subtype="Motor" Count="8" />
        <Component Subtype="Computer" Count="300" />
        <Component Subtype="Construction" Count="10" />
        <Component Subtype="SteelPlate" Count="10" />
      </Components>
      <CriticalComponent Subtype="Computer" Index="0" />
      <MountPoints>
        <MountPoint Side="Bottom" StartX="1" StartY="1" EndX="4" EndY="4" />
      </MountPoints>
      <BuildProgressModels>
        <Model BuildPercentUpperBound="0.33" File="Models\YourConstructionModel1.mwm" />
        <Model BuildPercentUpperBound="0.66" File="Models\YourConstructionModel2.mwm" />
        <Model BuildPercentUpperBound="1.00" File="Models\YourConstructionModel3.mwm" />
      </BuildProgressModels>
      <BlockPairName>YourBlockPairHere</BlockPairName>
      <Description>Optional Text Here</Description>
      <MirroringY>Z</MirroringY>
      <MirroringZ>Y</MirroringZ>
      <EdgeType>Light</EdgeType>
	  <EmissiveColorPreset>Extended</EmissiveColorPreset>
      <BuildTimeSeconds>30</BuildTimeSeconds>
      <WeaponDefinitionId Subtype="YourWeaponIDHere" />
      <InventoryMaxVolume>0.384</InventoryMaxVolume>
      <MinElevationDegrees>-9</MinElevationDegrees>
      <MaxElevationDegrees>50</MaxElevationDegrees>
      <MinAzimuthDegrees>-180</MinAzimuthDegrees>
      <MaxAzimuthDegrees>180</MaxAzimuthDegrees>
      <RotationSpeed>0.005</RotationSpeed>
      <ElevationSpeed>0.004</ElevationSpeed>
	  <MaxRangeMeters>5000</MaxRangeMeters>
      <IdlePower>2</IdlePower>
	  <UsePower>6</UsePower>
      <MinFov>0.1</MinFov>
      <MaxFov>1.04719755</MaxFov>
	  <AiEnabled>false</AiEnabled>
      <EmissiveColorPreset>Default</EmissiveColorPreset>
      <MaxRangeMeters>800</MaxRangeMeters>
      <PCU>225</PCU>
    </Definition>
```
Missile Turret Example

***
Original Text, from Wizard, is below: However, Can not confirm on that aspect of 'Don't need most', depends on your Weapon system.
# SBC Setup

```xml
<Definition xsi:type="MyObjectBuilder_ConveyorSorterDefinition">
	<Id>
		<TypeId>ConveyorSorter</TypeId>
		<SubtypeId>YourWeaponSubtypeID</SubtypeId>
	</Id>
```

You dont need most of the weird keen turret SBC entries either, its pretty simple

[Static sorter weapon reference](https://github.com/TheWizardLizard/AIM9L/blob/master/Data/AIM-9_Cubeblocks.sbc)