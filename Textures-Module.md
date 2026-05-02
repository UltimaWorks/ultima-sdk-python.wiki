# Textures Module

Texture and seamless surface data for Ultima Online.

## Overview

The Textures Module provides access to texture data for terrain and surfaces from the Ultima Online client.

## Initialization

```python
from ultima_sdk import Textures

Textures.initialize()
```

## Basic Usage

```python
from ultima_sdk import Textures

Textures.initialize()

# Get a texture
texture = Textures.get_texture(0)
if texture:
    img = texture.to_image()
    img.save("texture_0.png")
```

## Use Cases

- **Map Visualization** - Render terrain textures
- **Asset Export** - Export texture atlases
- **Content Creation** - Custom texture tools
- **Analysis** - Analyze texture properties

## Related Modules

- **[Art Module](Art-Module)** - Graphics handling
- **[Rendering](Rendering)** - Image rendering