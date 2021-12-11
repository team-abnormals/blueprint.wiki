# Modifier Systems
Minecraft has many forms of data-driven objects inside its registries, and many of these objects can only get replaced by overriding files, leading to incompatibilities. Fixing these incompatibilities is complex and requires a complex solution, and _Blueprint_ has utilities to assist in resolving these incompatibilities.

## The Generic Modification System
_Blueprint_ includes a package that contains various code files to ease the creation of data-driven modification systems.

### What is a Data-Driven Modification System?
As stated before, systems are needed to manage data-driven modifiers that modify a specific type of object. Making these systems can be tedious, so _Blueprint_ includes a utility package to remove the boilerplate code often needed for these systems.

A Data-Driven Modification System is a system that handles the serializing and deserializing of _modifiers_ from datapacks and/or resources and uses these _modifiers_ to modify a specific type of object.

Understanding the _Generic Modification System_ is not easy as it is a complex and robust system, so a page has been dedicated to it:

[[Understanding The Generic Modification System]]

There are built-in implementations of the _Generic Modification System_ listed below.
It is recommended you read up on the basics of [[The Generic Modification System]] as the built-in implementations make use of many of the concepts discussed there.

### Built-in implementations
* [[Advancement Modifiers]]
* [[Loot Table Modifiers]]
* [[Biome Modifiers]]

