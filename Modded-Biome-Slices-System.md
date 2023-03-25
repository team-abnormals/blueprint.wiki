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

The image above is a simulation of the distribution used in `ModdedBiomeSource`, where each noise blob is colored corresponding to a separate slice.
Red, green, and blue are separate slices, each with a weight of 10. The other slices have a weight of 3, so they're smaller. We chose to distribute the slices in this style because it's fast, easy to interact and maintain on a core technical level, offers good configuration, and fits well with most noise-based biome distributions. You can imagine an existing dimension's biomes overlayed with this slice distribution, where a high-weight slice uses the dimension's original biomes. Other slices would have custom distributions—a natural flow of original biomes into mod-affected areas.

### Deeper Technical Information and Configuration
The `ModdedBiomeSource` seems simple on a surface level but is not perfect and quite complex internally. The algorithm used to evaluate the slice at a block position is custom but is based on zoom-based noise. In zoom-based noise, each position is given an initial value, and a "zoom-out" process gets done to spread each value into irregular, random shapes that look natural. More info under [this page's](http://mc-server.xoft.cz/docs/Generator.html) _Grown Biomes_ section gives detailed information on the process. This style of noise got used substantially in Minecraft versions before 1.18. Blueprint's algorithm takes slightly different approaches, zooming the coordinates alone and then picking a slice at the zoomed coordinate.

So why doesn't it always work great? Well, there's only so much room for every slice, and not everyone will want their slices to be the same size. The former issue is, unfortunately, unsolvable and has been a burden since the dawn of modding Minecraft biomes. To mitigate it, slices can relinquish their territories at a block position, and the size of the slices automatically increases by _ceil(log(slice_count) / log(2))_. To fix the latter issue, players can configure each individual dimension's slice size (more detail below).

**Configuring Slice Sizes per Dimension**

To configure a dimension's slice size, you have to add values under the `[modded_biome_slice_sizes]` in Blueprint's common config. If you don't know where mod configs are, you can find them in your Minecraft app data's `config/` folder.

Sample `[modded_biome_slice_sizes]` section in Blueprint's common config:

```toml
#The modded biome slice sizes for dimensions
#Blueprint's Modded Biome Slice System allows for datapacks and mods to add new biome areas to any dimension
#Changing the size values will affect the size of all modded biome areas in their respected dimension
#If a slice size isn't a positive integer, it will get ignored and the default slice size will get used instead
[modded_biome_slice_sizes]
	#For example, the overworld's slice size would be formatted like this
	"minecraft:overworld" = 8
	#If the slice size for a dimension isn't defined, this value will get used for that dimension
	default = 8
```

## The _Original Source Marker_ Biome
If you've read the sections above, you've heard of the ability for slices to "relinquish" their territory at a block position. However, you have yet to learn what that means or how the _Original Source Marker_ biome gets involved. Blueprint introduces a new concept: marking a position within a slice to use the original biome source. Biome providers return the _Original Source Marker_ biome to mark a position. In the next update, the marker will cause a re-rolling process instead, allowing slices to relinquish their territory so that other randomly selected slices can get more territory. This also assists modders in having their biome frequency be more precise because they don't need their slices taking up space that's mostly default. Most importantly, the marker improves the compatibility with other modded biome systems because any `OriginalModdedBiomeProvider` instances will let other systems run, such as Terrablender, guaranteeing they get proper configurable territory alongside Blueprint.

You can reference the _Original Source Marker_ biome in your mods from the `BlueprintBiomes` class.

### Mark Whenever Possible!
Another crucial detail is that the compatibility granted by `ModdedBiomeSource` only holds if you follow the protocol of the _Original Source Marker_! Whenever you don't need to change a biome at a position or are placing a vanilla biome at its normal position, please use the _Original Source Marker_ instead.

# Modded Biome Slice Datagen
Now that you've, ideally, read all the sections above, we can discuss making your life easier when it comes to making modded biome slices. The `.json` files for slices are complicated and generally quite long, so data generators are potent here, not to mention, who doesn't like spending less time?

## The `ModdedBiomeSliceProvider`
To create a new data generator for slices, you must create an instance of the `ModdedBiomeSliceProvider` abstract class. This class is structured like vanilla's data generators, so there's a method to override where you call registration methods.

Step-by-step process for making your own `ModdedBiomeSliceProvider` extensions:
1. First, create a new class and have it extend `ModdedBiomeSliceProvider`.
```Java
public final class TestModdedBiomeSlicesProvider extends ModdedBiomeSliceProvider {
	public TestModdedBiomeSlicesProvider(DataGenerator dataGenerator) {
		super(dataGenerator, BlueprintTest.MOD_ID);
	}
}
```
2. Override the `registerSlices()` method.
```Java
public final class TestModdedBiomeSlicesProvider extends ModdedBiomeSliceProvider {
	public TestModdedBiomeSlicesProvider(DataGenerator dataGenerator) {
		super(dataGenerator, BlueprintTest.MOD_ID);
	}

	@Override
	protected void registerSlices() {
	}
}
```
3. Register your slices using either of two methods. Both methods are named `registerSlice()`, but their parameters differ.
  * The full method
    * `protected void registerSlice(String name, ConditionedResourceSelector selector, int weight, BiomeUtil.ModdedBiomeProvider provider)`
    * `name`: The name of the slice.
    * `selector`: A `ConditionedResourceSelector` instance for which dimensions the slice will get added to.
    * `weight`: The weight of the slice.
    * `provider`: A `ModdedBiomeProvider` instance that will provide the slice's biomes. We discussed these earlier; this is where the Codecs in the providers become helpful!
  * The simpler method
    * `protected final void registerSlice(String name, int weight, BiomeUtil.ModdedBiomeProvider provider, ResourceLocation... levels)`
    * `name`: The name of the slice.
    * `weight`: The weight of the slice.
    * `provider`: A `ModdedBiomeProvider` instance that will provide the slice's biomes. We discussed these earlier; this is where the Codecs in the providers become helpful!
    * `levels`: An array of `ResourceLocation` instances to identify which dimensions this slice will get added to.
```Java
public final class TestModdedBiomeSlicesProvider extends ModdedBiomeSliceProvider {
	public TestModdedBiomeSlicesProvider(DataGenerator dataGenerator) {
		super(dataGenerator, BlueprintTest.MOD_ID);
	}

	@Override
	protected void registerSlices() {
		var biomes = RegistryAccess.BUILTIN.get().registryOrThrow(Registry.BIOME_REGISTRY);
		// Tells the generator to generate a slice weighing 5 that will provide a checkboard-based biome source in biomes with end cities in the end.
		// Just a silly little example!
		this.registerSlice(
			"end_checkerboard", 5,
			new BiomeUtil.OverlayModdedBiomeProvider(
				List.of(
					Pair.of(
						biomes.getOrCreateTag(BiomeTags.HAS_END_CITY),
						new CheckerboardColumnBiomeSource(biomes.getOrCreateTag(BiomeTags.HAS_STRONGHOLD), 2)
					)
				)
			),
			LevelStem.END.location()
		);
	}
}
```
4. Add your generator to Forge's `GatherDataEvent`.
```Java
private void dataSetup(GatherDataEvent event) {
	DataGenerator generator = event.getGenerator();
	boolean includeServer = event.includeServer();
	generator.addProvider(includeServer, new TestModdedBiomeSlicesProvider(generator));
}
```
5. Run the data generator and enjoy your fresh, hot, and ready slices!

## Handling Multi-Noise Slices
Now that was all cool, but you might still wonder how to generate multi-noise-based slices for more complicated distributions, such as in the Overworld and Nether. Unfortunately, that's a very long question because multi-noise is vanilla's beast. However, we will provide brief guidance and list examples from our mods.

The `MultiNoiseModdedBiomeProvider` is what we recommend using for providing multi-noise distribution within your slice. It only takes in one parameter in its constructor: a `Climate.ParameterList<ResourceKey<Biome>>` instance. Understanding how to design these parameter lists is complicated and is best learned through experience and examples.

In our mods, our style is to make a copy of vanilla's `OverworldBiomeBuilder`, change the biomes we want, and change all the other biomes to the _Original Source Marker_. We commended looking at [Environmental](https://github.com/team-abnormals/environmental/blob/1.19.x/src/main/java/com/teamabnormals/environmental/core/data/server/modifiers/EnvironmentalModdedBiomeSliceProvider.java) and [Autumnity](https://github.com/team-abnormals/autumnity/blob/1.19.x/src/main/java/com/teamabnormals/autumnity/core/data/server/modifiers/AutumnityModdedBiomeSliceProvider.java) for simple replacements and looking at [Atmospheric](https://github.com/team-abnormals/atmospheric/blob/1.19.x/src/main/java/com/teamabnormals/atmospheric/core/data/server/modifiers/AtmosphericModdedBiomeSliceProvider.java) for more advanced edits.