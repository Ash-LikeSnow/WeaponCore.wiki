# Sorter Weapons and Vanilla Weapons

So in the process of making your weapon, you may be deciding what vanilla weapon to base it off of, well WeaponCore offers another option for you, the sorter!

It is, quite literally, just using the conveyor sorter as a block definition.

### Benefits of using a sorter

 * Less overhead because Keen is not trying to use its own AI
 * Custom Animation compatibility!
 * Multi-Turret compatibility! 
 * Custom subpart and empty names
 * Least impactful block that still has an inventory
 * Harder to steal without WeaponCore present, attempts to remove WeaponCore from a weapon is almost impossible

### Cons

 * No camera support yet
 * yeah thats really it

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