# Setting up your own engine

AmbientSounds 2 offers you to create your own configuration. From small changes to complete different scenarios is everything should possible. The library might be expanded even further if people request so. This tutorial explains you how everything works. The original engine can be found [here](https://github.com/CreativeMD/AmbientSounds/blob/1.11/src/main/resources/assets/ambientsounds/engine.json). You can replace it by using a resourcepack including the `assets/ambientsounds/engine.json` file. Feel free to send me your own engine. Anyway let's get started.

## Types

If you are not known to the basics of programming or have never worked with json this might be interesting for you:
* Integer
  * A "whole" number. Examples: `..,-3,-2,-1,0,1,2,3,...`
* Boolean
  * `true` or `false`
* Float
  * a decimal number
* String
  * text in quotes. Example: `"A random text"`
* Array
  * basically multiple things within brackets separated by a comma. Example: `[ "first random text", "second", "something else" ]`

## Dimensions

This is the first layer of the engine. It determines the general environment settings. Vanilla minecraft has 3 dimensions (the end, hell and overworld), but it also possible to support mod added ones.

### Selectors

Only one dimension can be active at the same time. AmbientSounds will go through each of your specified dimensions (in the same order as you wrote them) and check if they are selected or not.

Currently there is only one selector you can add to your dimension:
* **id (integer, integer array)**: _will be active if the current dimension (of minecraft) equals the specified number (you can also define multiple ids as an array like so: `"id": [ 0, 1, 3 ],`). Hell: -1, Overworld: 0, The End: 1_

If you have not specified any selector, the dimension will always be active if none of the ones before are active. The default engines uses this, so all dimension which don't have an id of `-1` or `1` will be treated as an overworld dimensions.

### Properties
* **name (string)**: _A unique identifier for the dimension, useful to keep everything organised_
* **rain (boolean)**: _True means it is always raining, while false means it is never raining. Used for Hell and The End._
* **storm (boolean)**: _True means it is always storming, while false means it is never storming. Used for Hell and The End._
* **average-height (float)**: _Will set the average-height to a constant number. The average-height is the distance between the player and the surface. Used for Hell and The End to avoid cave sounds by setting it to zero, which means the player is always standing on the top._
* **biome-selector (ambient-selector)**: _Those will be explained down [here](#ambient-selectors). The selector will determine if the `biomes` property is active and what volume multiplicator it has. Normally you want it to be the region surface._

### Example

```json
  "dimensions": [
    {
      "name": "nether",
      "id": -1,
      "rain": false,
      "storm": false,
      "average-height": 0
    },
    {
      "name": "the end",
      "id": 1,
      "rain": false,
      "storm": false,
      "average-height": 0
    }, 
    {
      "name": "surface",
      "biome-selector": {
        "regions": [ "surface" ]
      }
    }
  ],
```

The rest is still WIP, will be available soon.

## Regions

* name (string)
* variants (selector array)

## Ambient-Selectors

* position (position object)
* top-block (string)
* treesPerChunk (equations)
* temperature (equations)
* biomes (string array)
* regions (string array)
* bad-regions (string array)
* isStorming (boolean)
* isRaining (boolean)
* underwater (boolean)

## Sounds

* source (string)
* selector (selector, selector array)
* volume (float)
* day (float)
* night (float)
* full (boolean)
* minPause (integer)
* maxPause (integer)

## Position

* relativePosition (integer)
* absolutePosition (integer)
* fadeValue (float)


Will be available soon.