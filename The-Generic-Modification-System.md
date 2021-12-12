# The Generic Modification System
_Blueprint_ includes a package that contains various code files to ease the creation of data-driven modification systems.

Before continuing, we recommend reading the [[Modifier Systems]] page first.

## Modifiers
_Modifiers_ are the most important part of the _Generic Modification System_ as they represent an object that can modify a specific type of object in a configurable way.

The [IModifier](https://github.com/team-abnormals/blueprint/blob/main/src/main/java/com/teamabnormals/blueprint/core/util/modification/IModifier.java) interface represents a _Modifier_. This interface tells how to modify a specific object type using a config through its `modify()` method. Additionally, the interface contains `serialize()` and `deserialize()` methods for serialization and deserialization of its config type.

Simply put, the `IModifier` interface is an unconfigured modification procedure.

### Configuring Modifiers
The [ConfiguredModifier](https://github.com/team-abnormals/blueprint/blob/main/src/main/java/com/teamabnormals/blueprint/core/util/modification/ConfiguredModifier.java) class represents a `Configured Modifier`.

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
We recommend you leave your `ModifierRegistry` instances as public so other mods can add their own _modifiers_ to get used in your systems.

## Selecting Modifier Targets
Data-driven _modifiers_ are nothing without a way to target which objects you want to modify. Blueprint has a built-in system for targeting a specific list of named resources, known as the _Modifier Target Selector System_.

### Modifier Target Selectors
A _modifier target selector_ is represented by the [ModifierTargetSelector](https://github.com/team-abnormals/blueprint/blob/main/src/main/java/com/teamabnormals/blueprint/core/util/modification/targeting/ModifierTargetSelector.java) interface. This interface tells how to select targets using a config through its `getTargetNames()` method. Additionally, the interface contains `serialize()` and `deserialize()` methods for serialization and deserialization of its config type.

#### Built-in Modifier Target Selectors
Blueprint has a few built-in `ModifierTargetSelector` implementations:
| Type     | Usage                                                                | Config                                                                                             |
|----------|----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| `choice` | Chooses to use one of two configured selectors based on a condition. | ```{"first":(configured selector),"second":(configured selector),"condition":(Forge ICondition)}``` |
| `empty`  | Chooses no targets.                                                  | ```{}```                                                                                           |
| `multi`  | Chooses targets using multiple configured selectors.                 | ```[(configured selector)...]```                                                                   |
| `names`  | Chooses a list of configured targets.                                | ```["name"...]```                                                                                  |
| `regex`  | Chooses a list of targets based on a configured regular expression.  | ```(regular expression)```                                                                         |

### Configuring Modifier Target Selectors
A _configured modifier target selector_ is represented by the [ConfiguredModifierTargetSelector](https://github.com/team-abnormals/blueprint/blob/main/src/main/java/com/teamabnormals/blueprint/core/util/modification/targeting/ConfiguredModifierTargetSelector.java) class.

Instances of the `ConfiguredModifierTargetSelector` class contain an `ModifierTargetSelector` instance and a config object instance. This class also contains a `getTargetNames()` method for using the internal _modifier target selector_ with the internal config object to select targets.

Also, when a `ConfiguredModifierTargetSelector` instance gets deserialized, a `conditions` field is used to disable the selector if a list of conditions is true.

The JSON structure for a `ConfiguredModifierTargetSelector` instance would look like the following:
```
{
	"type": "some_type",
	"config": (uses structure of the type's config),
	"conditions": [(Forge ICondition)...]
}
```

### Targeted Modifiers
_Modifiers_ and _target selectors_ are useful on their own, but combining them allows for even greater possibilities.

The [TargetedModifier](https://github.com/team-abnormals/blueprint/blob/main/src/main/java/com/teamabnormals/blueprint/core/util/modification/TargetedModifier.java) class represents a list of _configured modifiers_ with conditions, a _target selector_, and a priority.

The `priority` field takes on one of Forge's `EventPriority` enum values. These priorities go from `HIGHEST` to `LOWEST` and are used to prioritize the processing of _configured modifiers_ to assist in resolving compatibility issues between _configured modifiers_.

`TargetedModifier` instances are not stored in memory for re-use but are used for data generators and mapping out prioritized _configured modifiers_ to specific targets.

The JSON structure for a `TargetedModifier` instance is as follows:
```
{
	"target": {
		"type": "modifier_target_selector_type",
		"config": (uses structure of the type's config)
	},
	"modifiers": [(configured modifier)...]
}
```

### Registering Modifier Target Selectors
All modification systems use the [ModifierTargetSelectorRegistry](https://github.com/team-abnormals/blueprint/blob/main/src/main/java/com/teamabnormals/blueprint/core/util/modification/targeting/ModifierTargetSelectorRegistry.java) enum as the registry for `ModifierTargetSelector` instances. This means that every registered `ModifierTargetSelector` instance can get used in every modifier system that uses the _Generic Modification System_.

Modders can register their own `ModifierTargetSelector` implementations simply by doing ```ModifierTargetSelectorRegistry.INSTANCE.register(name, selector)``` during mod loading.

## Modification Data Managers

## Data Generators for Modifiers