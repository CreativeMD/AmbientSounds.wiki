You can find everything related to the engine here.

# Basics

Multiple engines can be defined. Using the command `/cmdclientconfig` the user can switch between the available engines, by default there is only one called `basic`.

## Debug

You can use the command `/ambient-debug` to see what AmbientSounds has scanned. If you adjust the engine in anyway this is useful to see if the change has the expected result.

![2022-08-10_13 30 05](https://user-images.githubusercontent.com/1353495/184822931-493d681f-2387-4b23-8cfa-7492799ed97c.png)

## config.json

This file is located in `assets/ambientsounds/` and stores some basic information. The default engine and all available engines.

```json
{
    "default-engine": "basic",
    "engines": [
        "basic"
    ]
}
```

## Definition

The engine itself is located in a subfolder. In the case of `basic` that is `assets/ambientsounds/basic/`. It is good practice to look at the `basic` engine to get an idea of how things work ([source](https://github.com/CreativeMD/AmbientSounds/blob/1.19/src/main/resources/assets/ambientsounds/basic/engine.json)).

Every engine folder must contain the file `engine.json`, which must include the name and version at least:
```json
{
    "name": "basic",
    "version": "2.1.1",
```

The engine file can used to configuration how AmbientSounds scans the environment, provide default sound properties and much more.

# Ticker

There are two types of processors (tickers).

1. The `environment-tick` kicks off some scans of the environment. By default this is done every 40 ticks, which is exactly every 2 seconds. This processor does need quite some performance, decreasing the tick delay will result in noticeable performance drops. It does include the air-pocket and biome-type scan.
2. The `sound-tick` does some less intense updates. For example check if the player is underwater and how deep, if it is raining or storming, scans the average height, ...

```json
    "environment-tick-time": 40,
    "sound-tick-time": 4,
```

To make it clear, if you do not know what you are doing, leave these two values as they are. Only in custom scenarios the might need some adjustments.

# Average height scan

Scans the height of the area around the player and calculates and average height. This is used to determine whether the player is underground, walking at the surface or high up in the air.

```json
    "average-height-scan-distance": 2,
    "average-height-scan-count": 5,
```

These two variables determine the distance between each scan point and how many points there are in one direction. Here is an example (note that the variables are not as the default ones to make it easier to understand):

![image](https://user-images.githubusercontent.com/1353495/184823893-09ccfba1-c374-435a-9f3d-25186a7b059e.png)


# Biome scan

The biome scan works in the exact same way as the average height scan, but instead of checking the height it will search for the biome at the given position. The further outside a biome is detected the lower the volume will be. The volume will be determined by the closest distance of the biome.

```json
    "biome-scan-distance": 5,
    "biome-scan-count": 3,
```

# Air pocket scan

This scan is used to detect if the player is in a small room, large hall or outside. Furthermore, it detects the blocks in the surrounding. Here is an example of how it looks like. Notice the tree even though it is close enough is never detected because there is no air connection to the player.
![image](https://user-images.githubusercontent.com/1353495/191936033-dcd2cd63-43eb-45bb-b0dd-30facfb175e9.png)

The scan is handled off thread and there are several parameters to adjust it as you please.

The `air-pocket-count` (default is `50000`) limits how many blocks will be scanned at maximum. The higher the number the longer the longer the scan will take.

`air-pocket-distance` (default is `13`) is used to determine whether the playing is standing in an open or closed area. Only blocks lower or equal the distance of `13` will be considered as air around the player. Once the scan is complete the counted air will be divided by the highest possible air count based on the given distance.

If we refer back to the image above, there are 55 blocks to be considered air (only air with a distance of 13 or lower). A `air-pocket-distance` of `13` can have `3003` blocks of air at maximum. If we divide these two values, we get the percentage of air around the player, which is: `found / possible = 55 / 3003 = 0.0183 = 1.83 %`. This will be considered a closed area in the default engine.

Air pocket scan is also used to scan the blocks around the player. Therefore, every adjacent block is considered:

![image](https://user-images.githubusercontent.com/1353495/191936645-236b2b2a-9b99-44f7-9af8-f59cd09e51e0.png)

If we count the scanned blocks it would look like this.
Material|Count
---|---
stone|32
diorite|5
water|2

But there is a problem. If you want to implement a water sound for example, which is supposed to play if water is around. A block of water 100 meters away would have the same impact as a water block next to the player. As you can imagine this is not a good way to tell water is around or not. To get around this issue there are so called `air-pocket-groups`. Basically, it is a priority system. Blocks nearby should be more important than blocks far away.

You can define these groups like so:
```json
    "air-pocket-groups": [
        {
            "distance": 5,
            "weight": 10
        },
        {
            "distance": 5,
            "weight": 5
        },
        {
            "distance": 5,
            "weight": 2
        },
        {
            "distance": 10,
            "weight": 1
        }
    ],
```

The result will look like this. In the header is the distance and below the weight.

![image](https://user-images.githubusercontent.com/1353495/191940948-7a9831dd-460b-4694-85bc-993b983c0094.png)

A stone at a distance of `1-5` will be considered as 10x stone blocks and a stone block `15` meters away as 2x stone blocks.

![image](https://user-images.githubusercontent.com/1353495/191941323-d7c630c1-3015-4ed2-8f99-5c19f9980b6b.png)

If we now use this we can get some different results:

Material|Count
---|---
stone|
diorite|
water|


```json
    "air-pocket-count": 50000,
    "air-pocket-distance": 13,
    "air-pocket-groups": [
        {
            "distance": 5,
            "weight": 10
        },
        {
            "distance": 5,
            "weight": 5
        },
        {
            "distance": 5,
            "weight": 2
        },
        {
            "distance": 10,
            "weight": 1
        }
    ],
```

# Solids

```json
    "solids": [
        "t->doors",
        "m->buildable_glass",
        "m->glass"
    ],
```

# Biome-types

```json
    "biome-types": [
        "surface",
        "underground"
    ],
    "default-biome-type": "surface"
```

# Fade settings

```json
    "fade-volume": "0.005",
    "fade-pitch": "0.005",
```

