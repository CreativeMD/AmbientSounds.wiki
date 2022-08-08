THIS TUTORIAL IS WAY OUTDATED. I will try to rework it soon.

# Setting up your own engine

AmbientSounds 3 offers you to create your own configuration. From small changes to complete different scenarios, everything is possible. The library might be expanded even further if people request so.

This tutorial should introduce you into the system. The original engine can be found [here](https://github.com/CreativeMD/AmbientSounds/blob/1.12/src/main/resources/assets/ambientsounds/engine.json). You can replace it by using a resourcepack which includes a `assets/ambientsounds/engine.json` file and share it with your friends (or include it in your modpack).

Feel free to send your engine to me, so I can add it to the curseforge page. Anyway let's get started.

## Types

If you are not known to the basics of programming or have never worked with json this might be interesting for you:
* Integer
  * A "whole" number. Examples: `..,-3,-2,-1,0,1,2,3,...`
* Boolean
  * `true` or `false`
* Decimal
  * a decimal number, split with a dot: `0.1`
* String
  * text in quotes. Example: `"A random text"`
* Array
  * basically multiple things within brackets separated by a comma. Example: `[ "first random text", "second", "something else" ]`

## Dimensions

This is the first layer of the engine. It determines the general environment settings. Vanilla minecraft has 3 dimensions (the end, hell (Nether) and overworld), but it also possible to support mod added ones.

### Selectors

Only one dimension can be active at the same time. AmbientSounds will go through each of your specified dimensions (in the same order as you wrote them) and check if they are selected or not.

* **id (integer)**: _Checks for dimension id. Hell: -1, Overworld: 0, The End: 1_
* **dimension-ids (integer array)**: _Works in the same way as `id`, but you can specify multiple ids `"id": [ 0, 1, 3 ],`)._
* **bad-dimension-ids (integer array)**: _Dimension will be skipped if one of the specified ids is the current one._
* **dimension-names (string array)**: _Checks for dimension name (current one can be seen if `/ambient-debug` command is used)._
* **bad-dimension-names (string array)**: _Dimension will be skipped if one of the specified names matches the current one._

If you have not specified any selector, the dimension will always be active if all before are inactive. By default the overworld dimension jumps in every time no special dimension could be found.

### Properties
* **name (string)**: _A unique identifier for the dimension, useful to keep everything organized._
* **disableAll (boolean)**: _If true the engine will not play any sounds in this dimension._
* **rain (boolean)**: _Forces the engine to think it's either always raining (true) or never (false)._
* **storm (boolean)**: _Forces the engine to think it's either always storming (true) or never (false)._
* **average-height (float)**: _Will set the average-height to a constant number. Normally the average-height is the distance between the player and the near surface._
* **biome-selector ([condition](#regions-ambient-condition))**: _The selector will determine if biomes are active and what volume multiplicator they have. Normally you want it to be the region `surface`._
* **regions ([region](#regions-ambient-condition))**: _Regions only active in this dimension._

## Regions (ambient condition)

Regions are the second layer and should help you to group areas of the game. Every region requires a unique `name`.

### Selectors
* **regions (string array)**: _List of regions it depends on. At least one needs to be active._
* **bad-regions (string array)**: _Backlist of regions, if one is active this region will not be active._
* **biomes (string array)**: _List of biomes. At least one of them needs to be nearby. It will also effect the volume._
* **bad-biomes (string array)**: _Blacklist of biomes. if one is nearby this region will not be active._
* **specialBiome (biome condition)**: _Select biomes by certain attributes. All of specified attributes have to be met._
  * **top-block (string array)**: _List of top blocks. Examples: plains, forest, savanna have minecraft:grass, while desert has minecraft:sand as a top block._
  * **temperature ([min-max](#min-max))**: _Might be useful to take a look at [Minecraft Wiki](http://minecraft.gamepedia.com/Biome) to find out the temperature of a specific biome._
  * **trees-per-chunk ([min-max](#min-max)) only available in 1.15**: _How many trees a biome will generate per chunk. Useful to separate a forest from other biomes._
  * **waterlily-per-chunk ([min-max](#min-max))**: _How many waterlilies a biome will generate per chunk._
  * **flowers-per-chunk ([min-max](#min-max))**: _How many flowers a biome will generate per chunk._
  * **grass-per-chunk([min-max](#min-max))**: _How much grass a biome will generate per chunk._
  * **deadbush-per-chunk([min-max](#min-max))**: _How many deadbushes a biome will generate per chunk._
  * **mushrooms-per-chunk([min-max](#min-max))**: _How many mushrooms a biome will generate per chunk._
  * **reeds-per-chunk([min-max](#min-max))**: _How many reeds a biome will generate per chunk._
  * **cacti-per-chunk([min-max](#min-max))**: _How many cacti a biome will generate per chunk._
* **storming (boolean)**: _If `true` it will be active if it is storming and inactive if it is not storming, if `false` it will be the other way around._
* **raining (boolean)**: _If `true` it will be active if it is raining and inactive if it is not raining, if `false` it will be the other way around._
* **underwater ([min-max-fade](#min-max-fade))**: _Specifies minimum/ maximum underwater level. Including a fade value (which affects volume)._
* **light ([min-max-fade](#min-max-fade))**: _Specifies minimum/ maximum light level. Including a fade value (which affects volume)._
* **outside (boolean)**: _Whether the player has to be outside (in an open area). Will affect volume._
* **relative-height ([min-max-fade](#min-max-fade))**: _Minimum and maximum relative height (relative height is the distance between the nearby surface and the player)._
* **absolute-height ([min-max-fade](#min-max-fade))**: _Minimum and maximum absolute height (absolute height is the `y` value of the player)._
* **min-height-relative ([min-max-fade](#min-max-fade))**: _Minimum and maximum of the lowest surface block nearby._
* **max-height-relative ([min-max-fade](#min-max-fade))**: _Minimum and maximum of the highest surface block nearby._
* **sound ([sound](#sound) array)**: _List of possible sounds to be played._
* **variants (ambient condition)**: An array of more selectors. At least one needs to be active.
`a { variants: [ b {}, c {} }` means either `a` and `b` or `a` and `c`.

### Properties

* **volume (decimal)**: _Volume multiplier._
* **night (decimal)**: _Volume multiplier if it's night time._
* **day (decimal)**: _Volume multiplier if it's day time._
* **fade-volume (decimal)**: _Constant fade in volume. Will affect fade in and fade out transition. Used if in/out values are not specified. Default is `0.005`._
* **fade-in-volume (decimal)**: _Specifies fade in speed. Default is `0.005`._
* **fade-out-volume (decimal)**: _Specifies fade out speed. Default is `0.005`._
* **pitch (decimal)**: _Pitch multiplier._
* **fade-pitch  (decimal)**: _Constant fade in pitch. Will affect fade in and fade out transition. Used if in/out values are not specified. Default is `0.005`._
* **fade-in-pitch (decimal)**: _Specifies fade in speed. Default is `0.005`._
* **fade-out-pitch (decimal)**: _Specifies fade out speed. Default is `0.005`._
* **underwater-pitch (climbing property)**: _Pitch multiplier depending on how deep underwater the player is._
  * **min (decimal)**: _Minimum value for property to be active._
  * **max (decimal)**: _Maximum value for property to be active._
  * **distance-factor (decimal)**: _How much the pitch will change depending on the distance (per block)_
* **transition (integer)**: _Time of transition between two sound files._
* **mute (decimal)**: _Needs to be a value between 0 (no affect) and 1 (all other sounds are completely muted)._
* **pause ([min-max](#min-max))**: _The pause between playing the sounds._
* **length ([min-max](#min-max))**: _The length of a sound._

## Sound

Sounds can have the same properties as regions, but they also come with some unique requirements:
* **files (string array)**: _All sounds files. If there are multiple sounds will not be looped but played after each other, unless a length is defined._
* **chances (decimal array)**: _Chances of each sound file to be played._

## Special Conditions

### Min-Max
* **min (decimal)**: _Minimum to be active._
* **max (decimal)**: _Maximum to be active._

### Min-Max-Fade
* **min (decimal)**: _Minimum to be active._
* **max (decimal)**: _Maximum to be active._
* **fade (decimal)**: _Size of the fade at min and max._

![](https://i.imgur.com/7bV6q70.png)

## Last words

If you want to create your own engine, I highly recommend to take the [original engine](https://github.com/CreativeMD/AmbientSounds/blob/1.12/src/main/resources/assets/ambientsounds/engine.json) and go from there. If you have more questions or suggestions feel free to ask contact us here on github or on discord.