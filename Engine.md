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

