# Light Module

Dynamic lighting data for Ultima Online.

## Overview

The Light Module provides access to light source definitions and properties from the Ultima Online client. This includes static light sources used for illuminating the game world.

## Initialization

```python
from ultima_sdk import Light

Light.initialize()
```

## Basic Usage

```python
from ultima_sdk import Light

Light.initialize()

# Get a light source
light = Light.get_light(0)
if light:
    print(f"Light ID: {light.id}")

# List all lights
for light_id in range(0, 100):
    light = Light.get_light(light_id)
    if light:
        print(f"ID {light_id}: {light}")
```

## Light Properties

- **id** - Unique light identifier
- **radius** - Light radius
- **color** - Light color value

## Use Cases

- **Map Visualization** - Render dynamic lighting
- **Game Tools** - Light source placement tools
- **Content Analysis** - Analyze light distribution

## Related Modules

- **[Art Module](Art-Module)** - Often used with lighting
- **[Map Module](Map-Module)** - Map-based lighting