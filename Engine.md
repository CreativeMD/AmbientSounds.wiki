You can find everything related to the engine here.

# Definition of an engine

## config.json

```json
{
    "default-engine": "basic",
    "engines": [
        "basic"
    ]
}
```

## Definition

```json
{
    "name": "basic",
    "version": "2.1.1",
```

# Ticker

```json
    "enviroment-tick-time": 40,
    "sound-tick-time": 4,
```

# Average height scan

```json
    "average-height-scan-distance": 2,
    "average-height-scan-count": 5,
```

# Biome scan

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

