# Art Module

The **Art Module** is a core component of the Ultima SDK that manages static item art data from Ultima Online client files. It provides a robust interface for loading, caching, and manipulating graphics including land tiles and static items.

## Overview

The Art module reads data from `art.mul` and `artidx.mul` files to provide access to:
- **Land Tiles** (IDs 0x0000-0x3FFF): Terrain graphics like grass, water, dirt, and stone
- **Static Items** (IDs 0x4000+): Objects, furniture, buildings, and decorative elements

## Architecture

The module consists of three main components:

### 1. Art (Static Manager)
The main interface for accessing art data. Handles initialization and provides high-level methods for retrieving graphics.

### 2. ArtData Class
Represents individual art graphics with properties:
- `graphic_id`: The unique identifier for the graphic
- `width`: Width in pixels
- `height`: Height in pixels
- `pixels`: Raw RGBA pixel data (bytes)

### 3. ArtLoader Class
Low-level loader for reading art tiles directly from files.

### 4. ArtTile Class
Simple dataclass representation of an art tile:
- `tile_id`: The tile identifier
- `data`: Raw tile data (bytes)

## Quick Start

### Basic Initialization

```python
from ultima_sdk import Files, Art

# Initialize the file system
Files.initialize("/path/to/UO")

# Initialize the Art module
Art.initialize()
```

### Loading Graphics

```python
# Load a land tile (terrain)
grass = Art.get_land(0x0003)

# Load a static item
chair = Art.get_static(0x4001)

# Auto-detect type and load any graphic
item = Art.get_art(0x4001)
```

## API Reference

### Initialization

#### `Art.initialize() -> bool`
Initializes the Art module by loading the art index files.

**Returns:** `True` if initialization succeeded

**Raises:** `FileAccessException` if art files cannot be accessed

**Example:**
```python
if Art.initialize():
    print("Art module ready")
```

### Loading Methods

#### `Art.get_art(graphic_id: int, hue: int = 0) -> Optional[ArtData]`
Load any graphic by ID. Automatically detects whether it's a land tile or static item.

**Parameters:**
- `graphic_id`: The graphic ID (0x0000-0xFFFF+)
- `hue`: Optional hue/color transformation (default: 0 = no hue)

**Returns:** `ArtData` object or `None` if not found

**Example:**
```python
art = Art.get_art(0x4CCE)  # Tree
if art:
    print(f"Size: {art.width}x{art.height}")
```

#### `Art.get_land(land_id: int, hue: int = 0) -> Optional[ArtData]`
Load a land tile graphic (terrain).

**Parameters:**
- `land_id`: Land tile ID (0x0000-0x3FFF)
- `hue`: Optional hue/color transformation

**Returns:** `ArtData` object or `None` if not found

**Example:**
```python
water = Art.get_land(0x00A8)
dirt = Art.get_land(0x0071, hue=1234)  # With custom hue
```

#### `Art.get_static(item_id: int, hue: int = 0) -> Optional[ArtData]`
Load a static item graphic.

**Parameters:**
- `item_id`: Static item ID (typically 0x4000+)
- `hue`: Optional hue/color transformation

**Returns:** `ArtData` object or `None` if not found

**Example:**
```python
table = Art.get_static(0x0B90)
```

## Working with ArtData

### Accessing Properties

```python
art = Art.get_static(0x4001)
if art:
    # Access dimensions
    width = art.width
    height = art.height
    
    # Access raw pixel data (RGBA format)
    pixel_data = art.pixels
    
    # Get graphic ID
    id = art.graphic_id
```

### Converting to PIL Image

The pixel data can be easily converted to a PIL Image for further processing:

```python
from PIL import Image
from ultima_sdk import Art

art = Art.get_static(0x4001)
if art:
    # Create PIL Image from RGBA pixel data
    img = Image.frombytes('RGBA', (art.width, art.height), art.pixels)
    
    # Save to file
    img.save("item.png")
    
    # Or manipulate further
    img = img.resize((128, 128))
    img.show()
```

### Batch Processing

```python
# Load multiple items
item_ids = [0x4001, 0x4002, 0x4003, 0x4004]
items = []

for item_id in item_ids:
    art = Art.get_static(item_id)
    if art:
        items.append(art)
        print(f"Loaded item {item_id:04X}: {art.width}x{art.height}")
```

## Common Graphics Reference

### Land Tiles (Terrain)

| Hex ID | Decimal | Description |
|--------|---------|-------------|
| 0x0003 | 3 | Grass |
| 0x0071 | 113 | Dirt |
| 0x00A8 | 168 | Water |
| 0x015E | 350 | Stone pavement |
| 0x01A4 | 420 | Cave floor |

### Static Items (Objects)

| Hex ID | Decimal | Description |
|--------|---------|-------------|
| 0x0B4D | 2893 | Wooden chair |
| 0x0B90 | 2960 | Wooden table |
| 0x4CCE | 19662 | Tree |
| 0x0FEF | 4079 | Bed |
| 0x1797 | 6039 | Door |

## Advanced Usage

### Using ArtLoader Directly

For low-level access, you can use the ArtLoader class:

```python
from pathlib import Path
from ultima_sdk.art import ArtLoader

# Initialize loader with path to art files
loader = ArtLoader(Path("/path/to/UO"))

# Load specific tile
tile = loader.load_tile(0x4001)
if tile:
    print(f"Tile {tile.tile_id}: {len(tile.data)} bytes")
```

### Color Hues

The hue parameter allows you to apply color transformations:

```python
# Load item with default color
normal = Art.get_static(0x4001)

# Load same item with different hue (color)
colored = Art.get_static(0x4001, hue=1234)
```

Note: Hue application requires the [[Hues Module]] to be initialized.

### Error Handling

```python
from ultima_sdk import Art
from ultima_sdk.exceptions import FileAccessException

try:
    Art.initialize()
    art = Art.get_art(0x4001)
    if art:
        print("Loaded successfully")
    else:
        print("Art not found")
except FileAccessException as e:
    print(f"Failed to access art files: {e}")
```

## Performance Considerations

- **Caching:** The Art module caches loaded graphics to improve performance
- **Memory:** Large batches of art can consume significant memory. Load only what you need.
- **Initialization:** Call `initialize()` once at startup, not repeatedly

## Integration with Other Modules

The Art module works seamlessly with other Ultima SDK components:

- **[[TileData Module]]**: Get properties and flags for art tiles
- **[[Hues Module]]**: Apply color transformations to graphics
- **[[Map Module]]**: Render terrain using land tiles
- **[[Animations Module]]**: Access related animated graphics

## Troubleshooting

### Common Issues

**Problem:** `FileAccessException` during initialization
- **Solution:** Verify that `art.mul` and `artidx.mul` exist in your UO directory
- **Solution:** Ensure `Files.initialize()` was called first with correct path

**Problem:** `get_art()` returns `None`
- **Solution:** Check that the graphic ID is valid
- **Solution:** Verify the art files contain the requested graphic

**Problem:** Pixel data appears corrupted
- **Solution:** Ensure you're using the correct image format (RGBA)
- **Solution:** Check that width and height match the pixel data length

## File Format Details

The Art module reads from two files:
- **artidx.mul**: Index file containing lookup table for art positions
- **art.mul**: Data file containing actual graphic pixel data

Land tiles are stored first (0x0000-0x3FFF), followed by static items (0x4000+).

## Examples

### Example 1: Export All Trees

```python
from ultima_sdk import Files, Art
from PIL import Image

Files.initialize("/path/to/UO")
Art.initialize()

# Tree IDs typically range around 0x4CCC-0x4CFF
for tree_id in range(0x4CCC, 0x4D00):
    art = Art.get_static(tree_id)
    if art:
        img = Image.frombytes('RGBA', (art.width, art.height), art.pixels)
        img.save(f"tree_{tree_id:04X}.png")
```

### Example 2: Create Sprite Sheet

```python
from PIL import Image
from ultima_sdk import Art

# Load multiple items
items = [Art.get_static(i) for i in range(0x4000, 0x4010)]
items = [art for art in items if art]  # Filter None

# Calculate sprite sheet dimensions
cols = 4
rows = (len(items) + cols - 1) // cols
tile_size = 64

# Create sprite sheet
sheet = Image.new('RGBA', (cols * tile_size, rows * tile_size), (0, 0, 0, 0))

for idx, art in enumerate(items):
    img = Image.frombytes('RGBA', (art.width, art.height), art.pixels)
    img.thumbnail((tile_size, tile_size))
    
    x = (idx % cols) * tile_size
    y = (idx // cols) * tile_size
    sheet.paste(img, (x, y))

sheet.save("sprite_sheet.png")
```

### Example 3: Analyze Art Dimensions

```python
from ultima_sdk import Art

Art.initialize()

# Analyze size distribution of static items
sizes = {}
for item_id in range(0x4000, 0x5000):
    art = Art.get_static(item_id)
    if art:
        size = (art.width, art.height)
        sizes[size] = sizes.get(size, 0) + 1

# Print common sizes
print("Most common art sizes:")
for size, count in sorted(sizes.items(), key=lambda x: x[1], reverse=True)[:10]:
    print(f"  {size[0]}x{size[1]}: {count} items")
```

## See Also

- [[TileData Module]] - Access tile properties and flags
- [[Hues Module]] - Apply color transformations
- [[Files Module]] - File system initialization
- [[API Reference]] - Complete API documentation
- [[Getting Started]] - SDK setup guide

---

**Next:** Learn about [[TileData Module]] to access tile properties and combine with art graphics.