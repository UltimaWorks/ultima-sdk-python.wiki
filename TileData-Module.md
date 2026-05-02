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
    print(f"Name: {land_tile.name}")
    print(f"Flags: {hex(land_tile.flags)}")
    print(f"Texture ID: {land_tile.texture_id}")
```

### Getting Static Item Information

```python
from ultima_sdk import TileData

TileData.initialize()

# Get a static item tile
static_tile = TileData.get_static_tile(3388)  # Wooden chest
if static_tile:
    print(f"Name: {static_tile.name}")
    print(f"Height: {static_tile.height}")
    print(f"Weight: {static_tile.weight}")
    print(f"Flags: {hex(static_tile.flags)}")
```

### Iterating Through Tiles

```python
from ultima_sdk import TileData

TileData.initialize()

# Find all walkable land tiles
walkable_count = 0
for tile_id in range(0, 100):
    tile = TileData.get_land_tile(tile_id)
    if tile and not (tile.flags & 0x01):  # Check walkable flag
        walkable_count += 1

print(f"Found {walkable_count} walkable tiles")

# Find all items that are passable
passable_items = []
for item_id in range(0, 16384):
    item = TileData.get_static_tile(item_id)
    if item and (item.flags & 0x04):  # Surface flag
        passable_items.append(item)
```

## Tile Properties

### Land Tile Properties

| Property | Description |
|----------|-------------|
| **id** | Unique land tile ID (0-511) |
| **name** | Display name of the tile |
| **flags** | Bitfield of tile properties |
| **texture_id** | Texture reference |

### Static Item Properties

| Property | Description |
|----------|-------------|
| **id** | Unique static item ID (0-16383) |
| **name** | Item name |
| **height** | Item height in units |
| **weight** | Item weight |
| **flags** | Bitfield of item properties |
| **animation_id** | Animation reference |
| **animation_frame** | Initial animation frame |
| **hue** | Default hue ID |
| **light_index** | Light source index |
| **unknown4** | Light hue value |

## Tile Flags Reference

Common flag values:

| Flag | Value | Meaning |
|------|-------|---------|
| **Walkable** | 0x01 | Can walk on this tile |
| **Wall** | 0x02 | Is a wall |
| **Transparent** | 0x04 | Is transparent |
| **Wet** | 0x08 | Water tile |
| **Surface** | 0x10 | Acts as surface |
| **Bridge** | 0x20 | Is a bridge |
| **Stackable** | 0x40 | Can stack multiple |
| **Window** | 0x80 | Is a window |

## Common Use Cases

### Server Development
- Tile flag checking for movement validation
- Weight calculations for encumbrance
- Item interaction properties

### Tool Development
- Tile property viewers and editors
- Map analysis tools
- Asset inventory tools

### Map Rendering
- Terrain visualization
- Static item placement validation
- Collision detection setup

### Content Analysis
- Understanding tile relationships
- Analyzing item hierarchies
- Documentation generation

## Advanced Examples

### Finding Items by Property

```python
from ultima_sdk import TileData

TileData.initialize()

# Find all items that glow (have light)
glowing_items = []
for item_id in range(0, 16384):
    item = TileData.get_static_tile(item_id)
    if item and hasattr(item, 'light_index') and item.light_index > 0:
        glowing_items.append((item_id, item.name))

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
    item = TileData.get_static_tile(tile_id)
    if item:
        name = item.name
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
    item = TileData.get_static_tile(tile_id)
    if not item:
        return False
    
    # Items with wall flag or blocking flag are impassable
    return bool(item.flags & 0x02) or bool(item.flags & 0x100)

# Test some common items
test_ids = [3388, 3089, 2571]  # Chest, door, wall
for item_id in test_ids:
    passable = not is_impassable(item_id)
    print(f"Item {item_id}: {'Passable' if passable else 'Impassable'}")
```

## Performance Tips

- Initialize TileData once at startup, not per query
- Cache frequently accessed tiles
- Use batch processing for large lookups
- Tile IDs are static - safe to hardcode references

## Common Patterns

### Tile Validation

```python
def is_valid_tile(tile_id, is_static=True):
    """Check if a tile ID is valid"""
    from ultima_sdk import TileData
    if is_static:
        return TileData.get_static_tile(tile_id) is not None
    else:
        return TileData.get_land_tile(tile_id) is not None
```

### Getting Display Name

```python
def get_tile_display_name(tile_id, is_static=True):
    """Get the display name for a tile"""
    from ultima_sdk import TileData
    if is_static:
        tile = TileData.get_static_tile(tile_id)
    else:
        tile = TileData.get_land_tile(tile_id)
    
    return tile.name if tile else f"Unknown ({tile_id})"
```

## Related Modules

- **[Files Module](Files-Module)** - File access and management
- **[Hues Module](Hues-Module)** - Color palette system
- **[Map Module](Map-Module)** - Uses tiledata for map rendering
- **[Art Module](Art-Module)** - Visual representation of tiles
- **[API Reference](API-Reference)** - Complete TileData documentation