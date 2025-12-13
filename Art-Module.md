# Art Module

Load and manipulate UO graphics - land tiles and static items.

## Quick Start

```python
from ultima_sdk import Files, Art

Files.initialize("/path/to/UO")
Art.initialize()

# Load graphics
land = Art.get_land(0x0003)  # Grass
item = Art.get_static(0x4001)  # Static item
```

## Graphics Types

* **Land Tiles** (0x0000-0x3FFF): Terrain (grass, water, dirt)
* **Static Items** (0x4000+): Objects, furniture, buildings

## Key Methods

### `Art.get_art(graphic_id, hue=0)`
Load any graphic (auto-detects land vs static).

### `Art.get_land(land_id, hue=0)`  
Load land tile (0x0000-0x3FFF).

### `Art.get_static(item_id, hue=0)`
Load static item (0x4000+).

## ArtData Object

```python
art = Art.get_art(0x4001)
if art:
    print(f"{art.width}x{art.height}")
    # art.data contains RGBA pixel bytes
```

## Export to PIL

```python
from PIL import Image

art = Art.get_static(0x4001)
if art:
    img = Image.frombytes('RGBA', (art.width, art.height), art.data)
    img.save("item.png")
```

## Common Graphics

```python
# Land
grass = 0x0003
water = 0x00A8
dirt = 0x0071

# Items
tree = 0x4CCE
chair = 0x0B4D
table = 0x0B90
```

## Related

* [[TileData Module]] - Tile properties
* [[Hues Module]] - Color transformations
* [[API Reference]] - Full API docs