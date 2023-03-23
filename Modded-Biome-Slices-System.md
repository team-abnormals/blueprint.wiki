# Introduction
In the release of Minecraft 1.18: The Caves & Cliffs Part 2, Mojang completely reworked the Overworld and Nether's distribution of biomes, and it gets praised for its intricate and data-driven generation. Unfortunately, the system Mojang uses for picking the biomes in the Overworld and Nether (and, to a more significant extent, all dimensions) is difficult to manipulate in a compatibility-friendly way. The core issue here is the `BiomeSource` class, used for selecting and storing the possible biomes in a level/dimension. An unknown amount of `BiomeSource` subclasses can exist, each with unique ways of selecting biomes, making it impossible to reliably modify the biome distribution of any source.

**Blueprint offers a solution to this problem for noise-based biome sources (the most common style of biome distribution).** This system is named, as you will see, fittingly, the _Modded Biome Slices System_. The rest of this page details the system's core components, guiding developers on how to make the most of it.

**HEADS UP: This page assumes you know what a `BiomeSource` is. If you don't know, please watch this [video section](https://youtu.be/hf4jinDtR14?t=632) by slicedlime.**

# Modded Biome Slices
To begin, a _Modded Biome Slice_ is a weighted slice/area with nearly complete control over the biomes within it.

Each _Modded Biome Slice_ comprises four key components: `name`, `selector`, `weight`, and `provider`.

Understanding what each of these components does is essential to understanding future concepts.
* `name`: This resource location is used for the slice's name. It will be removed in the next update to this system and use the file's name instead, so for now, give your slice a fitting name and ignore it.
* `selector`: This is a Blueprint `ResourceSelector` used to select which `LevelStem`s (dimensions) this slice will be in. Each dimension this slice selects will have its chunk generator's biome source transformed into a _Modded Biome Source_ and add this slice to the source.
* `weight`: The probabilistic weight of this slice determines its rarity, stored as an integer. Lower weights make this slice rarer, and higher weights make it more common. A slice's theoretical proportion of influence on a dimension's biomes equals the slice's weight divided by the sum of all other slice weights in the dimension. We say "influence" in addition to "proportion" because a slice may relinquish its territory at a block position. Further information about this "relinquish" behavior is in the section about the _Original Source Marker Biome_.
* `provider`: A `ModdedBiomeProvider` provides the distribution of the biomes within this slice. _Modded Biome Providers_ are complicated, so they deserve a section.

## In Practice
To have Blueprint load a slice, a `.json` file representation of the slice goes into a `modded_biome_slices` folder in a resources data folder.

You can find examples of `.json` slice representations in [Blueprint's test mod's resources](https://github.com/team-abnormals/blueprint/tree/1.19.x/src/generated_test/resources/data/blueprint_test/modded_biome_slices).

JSON Skeleton of a Modded Biome Slice:
```json
{
  "name": "?",
  "provider": {
    "type": "?"
  },
  "selector": {
    "type": "?",
    "conditions": [],
    "config": {}
  },
  "weight": 1
}
```
`"config"` could be any data type depending on the `"type"`. `"provider"` is always an object containing `"type"`, but the `"type"` determines the rest of the required data in the object.

# Modded Biome Providers
The `ModdedBiomeProvider` interface is in Blueprint's `BiomeUtil` class. `ModdedBiomeProvider` instances are essentially used to mimic `BiomeSource` instances, which is why they are in `BiomeUtil`. However, the `ModdedBiomeProvider` interface is known for its usage in the `ModdedBiomeSlice` class.

`ModdedBiomeProvider` has three instance methods: `getNoiseBiome()`, `getAdditionalPossibleBiomes()`, and `codec()`.
* `getNoiseBiome()`
  * `Holder<Biome> getNoiseBiome(int x, int y, int z, Climate.Sampler sampler, BiomeSource original, Registry<Biome> registry)`
  * This method functions very similar to `getNoiseBiome()` in `BiomeSource`.
  * The `original` parameter accepts the `BiomeSource` in which this provider is being used.
  * The `registry` parameter accepts the server's biome registry.
  * All the other parts of this method function the same as `getNoiseBiome()` in `BiomeSource`.
* `getAdditionalPossibleBiomes()`
  * `Set<Holder<Biome>> getAdditionalPossibleBiomes(Registry<Biome> registry)`
  * Because these providers are considered additions to existing `BiomeSource` instances, this method is a variant of the `possibleBiomes()` method in `BiomeSource`.
  * The `registry` parameter accepts the server's biome registry.
  * The return value is the set of all biomes that can get returned from this provider's `getNoiseBiome()` method.
* `codec()`
  * `Codec<? extends ModdedBiomeProvider> codec()`
  * Returns a `Codec` instance that can serialize and deserialize instances of this provider.
  * Serialization is only used by Blueprint for data generation and is optional if you don't intend for data generators.
  * Deserialization is required as it is used during the loading phases of the server in Blueprint to load the configurations of slices into the game.
  * All `Codec` instances returned by this method should also be registered in `BiomeUtil` for safety purposes.
  * To register your own `Codec` instances, you can call the `registerBiomeProvider()` method in `BiomeUtil`.

Understanding all of the above is not very important if you do not intend to make your own `ModdedBiomeProvider` implementations.

For most modders, Blueprint's built-in implementations will suffice. Those are the following:
## `OriginalModdedBiomeProvider`
* Has no possible configurations and simply has the same biomes as the `BiomeSource` in which it's being used.
* This is used by Blueprint as the "vanilla" slice.
```json
{
  "type": "blueprint:original"
}
```
## `MultiNoiseModdedBiomeProvider`
* Works like `MultiNoiseBiomeSource`, configured by a `Climate.ParameterList<Holder<Biome>>` instance.
* Particularly useful for the Overworld and the Nether.
```json
{
  "type": "blueprint:multi_noise",
  "biomes": [
    "biome": "blueprint:original_source_marker",
    "parameters": {
      "continentalness": 0.0,
      "depth": 0.0,
      "erosion": 0.0,
      "humidity": 0.0,
      "offset": 0.0,
      "temperature": 0.0,
      "weirdness": 0.0
    }
  ]
}
```
## `OverlayModdedBiomeProvider`
* Configured by a `List<Pair<HolderSet<Biome>, BiomeSource>>` instance where each element is a pair of a set of biomes and a biome source to use when overlaying any biome in that set.
* Particularly useful for just replacing specific biomes, such as in The End.
```json
{
  "type": "blueprint:overlay",
  "overlays": [
    {
      "biome_source": {}
      "matches_biomes": "#mod_id:biome_holderset"
    }
  ]
}
```
## `BiomeSourceModdedBiomeProvider`
* Configured by a `BiomeSource` instance and simply uses that source's corresponding methods.
* Useful if there's a custom `BiomeSource` type that you wish to use.
```json
  "type": "blueprint:biome_source",
  "biome_source": {}
```

# Modded Biome Sources
Now that we've established what _Modded Biome Slices_ are and what they're made of, we can discuss how they're used.

For Blueprint to nicely distribute everyone's modifications to a biome source, it uses a new biome source, the `ModdedBiomeSource`. This biome source works by overlaying an original biome source with the slices. For now, the biome source is limited to distributing slices in a noise-blob-like pattern, similar to the old way how Minecraft distributed its biomes through randomized noise zooming. If the future demands it, the `ModdedBiomeSource` may get reworked to allow more types of slice distribution.

## The Distribution
<img src="https://user-images.githubusercontent.com/41268323/227321655-1288c0d4-fbf3-4d51-8939-25442f65d2ac.jpg" data-canonical-src="https://user-images.githubusercontent.com/41268323/227321655-1288c0d4-fbf3-4d51-8939-25442f65d2ac.jpg" width="500" height="500" />

## The _Original Source Marker_ Biome

# Modded Biome Slice Datagen

# Internal Management of Modded Biome Sources