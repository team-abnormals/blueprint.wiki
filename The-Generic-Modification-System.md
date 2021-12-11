# The Generic Modification System
_Blueprint_ includes a package that contains various code files to ease the creation of data-driven modification systems.

Before continuing, we recommend reading the [[Modifier Systems]] page first.

## Modifiers
_Modifiers_ are the most important part of the _Generic Modification System_ as they represent an object that can modify a specific type of object in a configurable way.

A _Modifier_ is represented by the [IModifier](https://github.com/team-abnormals/blueprint/blob/main/src/main/java/com/teamabnormals/blueprint/core/util/modification/IModifier.java) interface. This interface tells how to modify a specific object type using a config through its `modify()` method. Additionally, the interface contains `serialize()` and `deserialize()` methods for serialization and deserialization of its config type.

Simply put, the `IModifier` interface is an unconfigured modification procedure.

### Configuring Modifiers
A _configured modifier_ is represented by the [ConfiguredModifier](https://github.com/team-abnormals/blueprint/blob/main/src/main/java/com/teamabnormals/blueprint/core/util/modification/ConfiguredModifier.java) class.

Instances of the `ConfiguredModifier` class contain an `IModifier` instance and a config object instance. This class also contains a `modify()` method for using the internal _modifier_ with the internal config object to modify a specific type of object.

With this in mind, a JSON structure for a `ConfiguredModifier` would look like the following:
```
{
   "type": "some_modifier_type",
   "config": (uses structure of the type's config)
}
```

### Registering Modifiers
To start a new _Modification System_, a [ModifierRegistry](https://github.com/team-abnormals/blueprint/blob/main/src/main/java/com/teamabnormals/blueprint/core/util/modification/ModifierRegistry.java) must get created.

A `ModifierRegistry` contains a `BiMap` used for looking up `IModifier` instances by name and vice-versa. This class is so important because instances of it get used for serializing and deserializing `ConfiguredModifier` instances.

A registry class for _modifiers_ that modify a specific type of object may look something like the following:
```
public final class MyModifiers {
	public static final ModifierRegistry<TypeToModify, MySerializationContext, MyDeserializationContext> REGISTRY = new ModifierRegistry<>();
	
	public static final MyModifier MY_MODIFIER_A = REGISTRY.register("my_a", new MyModifier(...));
}
```
We recommend you leave your `ModifierRegistry` instances as public so other mods can add their own _modifiers_ to get used in your system.

## Modifier Target Selectors

## Modification Data Managers

## Data Generators for Modifiers