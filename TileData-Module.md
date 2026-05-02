# TileData Module

Terrain and static item property definitions for Ultima Online.

## Overview

The TileData Module provides access to tile property data (flags, names, weight, light intensity, etc.) for both land tiles and static items from the Ultima Online client files. This is essential for understanding tile behaviors and properties.

## Initialization

```python
from ultima_sdk import TileData

TileData.initialize()
```

## Basic Usage

### Getting Land Tile Information

```python
from ultima_sdk import TileData

TileData.initialize()

# Get a land tile (terrain)
land_tile = TileData.get_land_tile(0)  # Grass tile
if land_tile:
    print(f"Name: {land_tile['name']}")
    print(f"Flags: {hex(land_tile['flags'])}")
    print(f"Texture ID: {land_tile['texture_id']}")
```

### Getting Static Item Information

```python
from ultima_sdk import TileData

TileData.initialize()

# Get a static item tile
static_tile = TileData.get_item_tile(3388)  # Wooden chest
if static_tile:
    print(f"Name: {static_tile['name']}")
    print(f"Height: {static_tile['height']}")
    print(f"Weight: {static_tile['weight']}")
    print(f"Flags: {hex(static_tile['flags'])}")
```

### Iterating Through Tiles

```python
from ultima_sdk import TileData

TileData.initialize()

# Find all walkable land tiles
walkable_count = 0
for tile_id in range(0, 512):
    tile = TileData.get_land_tile(tile_id)
    if tile and not (tile['flags'] & 0x01):  # Check walkable flag
        walkable_count += 1

print(f"Found {walkable_count} walkable tiles")

# Find all items that are passable
passable_items = []
for item_id in range(0, 16384):
    item = TileData.get_item_tile(item_id)
    if item and (item['flags'] & 0x04):  # Surface flag
        passable_items.append(item)
```

## Tile Properties

Returns are dictionaries with the following structure:

### Land Tile Properties

| Property | Description |
|----------|-------------|
| **flags** | Bitfield of tile properties |
| **texture_id** | Texture reference (uint16) |
| **name** | Display name of the tile (20-byte string) |

### Static Item Properties

| Property | Description |
|----------|-------------|
| **flags** | Bitfield of item properties (uint32) |
| **weight** | Item weight |
| **quality** | Item quality |
| **quantity** | Stacking quantity |
| **height** | Item height in units |
| **name** | Item name (20-byte string) |

## Tile Flags Reference

The TileFlag class defines these constants:

| Flag | Value | Meaning |
|------|-------|---------|
| **NONE** | 0x00000000 | No flags |
| **BACKGROUND** | 0x00000001 | Background tile |
| **WEAPON** | 0x00000002 | Is a weapon |
| **TRANSPARENT** | 0x00000004 | Is transparent |
| **TRANSLUCENT** | 0x00000008 | Is translucent |
| **WALL** | 0x00000010 | Is a wall |
| **DAMAGING** | 0x00000020 | Damaging (lava, etc.) |
| **IMPASSABLE** | 0x00000040 | Cannot walk through |
| **WET** | 0x00000080 | Water tile |
| **SURFACE** | 0x00000100 | Acts as surface |
| **BRIDGE** | 0x00000200 | Is a bridge |
| **STACKABLE** | 0x00000400 | Can stack multiple |
| **WINDOW** | 0x00000800 | Is a window |
| **NO_SHOOT** | 0x00001000 | Cannot shoot through |
| **ARTICULATED** | 0x00004000 | Articulated/animated |
| **FOLIAGE** | 0x00008000 | Is foliage |
| **PARTIAL_HUE** | 0x00010000 | Partial hue |
| **MAP** | 0x00040000 | Map item |
| **CONTAINER** | 0x00080000 | Is a container |
| **WEARABLE** | 0x00100000 | Is wearable |
| **LIGHT_SOURCE** | 0x00200000 | Emits light |
| **ANIMATED** | 0x00400000 | Is animated |
| **HOVEROVER** | 0x00800000 | Hoverover effect |
| **ARMOR** | 0x02000000 | Is armor |
| **ROOF** | 0x04000000 | Is roof |
| **DOOR** | 0x08000000 | Is door |
| **STAIRS** | 0x10000000 | Is stairs |
| **LAVA** | 0x20000000 | Is lava |

## Common Use Cases

### Server Development
- Tile flag checking for movement validation
- Weight calculations for encumbrance
- Item interaction properties
- Container detection

### Tool Development
- Tile property viewers and editors
- Map analysis tools
- Asset inventory tools

### Map Rendering
- Terrain visualization
- Static item placement validation
- Collision detection setup
- Light source identification

### Content Analysis
- Understanding tile relationships
- Analyzing item hierarchies
- Documentation generation

## Advanced Examples

### Finding Items by Property

```python
from ultima_sdk import TileData

TileData.initialize()

# Find all items that emit light
glowing_items = []
for item_id in range(0, 16384):
    item = TileData.get_item_tile(item_id)
    if item and (item['flags'] & 0x00200000):  # LIGHT_SOURCE flag
        glowing_items.append((item_id, item['name']))

print(f"Found {len(glowing_items)} glowing items")
for item_id, name in glowing_items[:10]:
    print(f"  {item_id}: {name}")
```

### Batch Processing

```python
from ultima_sdk import TileData

TileData.initialize()

# Create a report of all tile names
tile_report = {}
for tile_id in range(0, 16384):
    item = TileData.get_item_tile(tile_id)
    if item:
        name = item['name']
        if name not in tile_report:
            tile_report[name] = []
        tile_report[name].append(tile_id)

# Find items with duplicate names
duplicates = {name: ids for name, ids in tile_report.items() if len(ids) > 1}
print(f"Found {len(duplicates)} tile names with multiple IDs")
```

### Flag Checking

```python
from ultima_sdk import TileData

TileData.initialize()

def is_impassable(tile_id):
    """Check if a static item is impassable"""
    item = TileData.get_item_tile(tile_id)
    if not item:
        return False
    
    # Items with WALL flag or IMPASSABLE flag are impassable
    return bool(item['flags'] & 0x00000010) or bool(item['flags'] & 0x00000040)

# Test some common items
test_ids = [3388, 3089, 2571]  # Chest, door, wall
for item_id in test_ids:
    passable = not is_impassable(item_id)
    print(f"Item {item_id}: {'Passable' if passable else 'Impassable'}")
```

## Performance Tips

- Initialize TileData once at startup, not per query
- Returns are dictionaries - access properties with string keys: `tile['name']`, `tile['flags']`
- Tile IDs are static - safe to hardcode references
- Land tile IDs range 0-511; item tile IDs range 0-16383

## Common Patterns

### Tile Validation

```python
def is_valid_tile(tile_id, is_static=True):
    """Check if a tile ID is valid"""
    from ultima_sdk import TileData
    if is_static:
        return TileData.get_item_tile(tile_id) is not None
    else:
        return TileData.get_land_tile(tile_id) is not None
```

### Getting Display Name

```python
def get_tile_display_name(tile_id, is_static=True):
    """Get the display name for a tile"""
    from ultima_sdk import TileData
    if is_static:
        tile = TileData.get_item_tile(tile_id)
    else:
        tile = TileData.get_land_tile(tile_id)
    
    return tile['name'] if tile else f"Unknown ({tile_id})"
```

## Related Modules

- **[Files Module](Files-Module)** - File access and management
- **[Hues Module](Hues-Module)** - Color palette system
- **[Map Module](Map-Module)** - Uses tiledata for map rendering
- **[Art Module](Art-Module)** - Visual representation of tiles
- **[API Reference](API-Reference)** - Complete TileData documentation