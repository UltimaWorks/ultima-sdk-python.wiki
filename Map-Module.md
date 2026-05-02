🗺️ **Map Module**

The **Map Module** manages map and terrain data for Ultima Online. It provides access to map files containing terrain and static object placement information across multiple pre-defined map dimensions and coordinates.

## Overview

The Map module provides a robust interface for:
- Loading map data from `map*.mul` files (classic format)
- Supporting modern `.uop` format for newer client versions
- Accessing terrain tiles at specific world coordinates
- Handling multiple maps with different dimensions
- Inferring map sizes from file data automatically
- Caching map data for efficient access

Maps in Ultima Online store information about terrain tiles and static object placement. The module abstracts the complex file structure into simple tile lookup functions.

## Initialization

Before retrieving any map data, initialize the module:

```python
from ultima_sdk import Map

# Initialize with auto-detection
success = Map.initialize()
if not success:
    print("No map data loaded")
```

**Return Value:**
- `bool`: `True` if map data was successfully loaded, `False` otherwise

The initialization process:
1. Scans for all available `map*.mul` and `map*legacymul.uop` files (0-10)
2. Automatically infers map dimensions from file sizes
3. Creates TileMatrix instances for each loaded map
4. Prepares caching structures for performance
5. Falls back to default map sizes if inference fails

## Basic Usage

### Retrieve Map Data

```python
from ultima_sdk import Map

# Initialize
Map.initialize()

# Get map data
map_data = Map.get_map(map_id=0)

if map_data:
    print(f"Map ID: {map_data.map_id}")
    # Get tile at coordinates
    tile = map_data.get_tile(x=100, y=200)
    if tile:
        tile_id, altitude = tile
        print(f"Tile: {tile_id}, Altitude: {altitude}")
else:
    print("Map not found")
```

### Query Terrain Coordinates

```python
from ultima_sdk import Map

Map.initialize()

# Get different maps
felucca = Map.get_map(0)
trammel = Map.get_map(1)
ilshenar = Map.get_map(2)

# Query terrain
if felucca:
    tile = felucca.get_tile(1000, 1500)
    if tile:
        tile_id, alt = tile
        print(f"Felucca (1000, 1500): Tile {tile_id} at altitude {alt}")
```

## Classes and Data Structures

### MapData

Represents a single map instance with terrain data.

**Properties:**
- `map_id` (int): Map identifier (0=Felucca, 1=Trammel, 2=Ilshenar, etc.)
- `tile_matrix` (TileMatrix, optional): Matrix containing tile data for this map

**Methods:**

#### `get_tile(x: int, y: int) -> Optional[Tuple[int, int]]`
Retrieves terrain tile ID and altitude at the given coordinates.

```python
tile = map_data.get_tile(100, 200)
if tile:
    tile_id, altitude = tile
```

**Parameters:**
- `x` (int): X coordinate in the map
- `y` (int): Y coordinate in the map

**Returns:** Tuple of (tile_id: int, altitude: int) if valid, None otherwise

### Map (Static Class)

Main static class for map data management.

**Class Constants:**

#### `DEFAULT_MAP_SIZES`
Dictionary of default map dimensions (width × height in tiles) for standard maps:

```
Map 0 (Felucca):   6144 × 4096 tiles
Map 1 (Trammel):   6144 × 4096 tiles
Map 2 (Ilshenar):  2304 × 1600 tiles
Map 3 (Malas):     2560 × 2048 tiles
Map 4 (Tokuno):    1448 × 1448 tiles
Map 5 (TerMur):    1280 × 4096 tiles
```

**Public Methods:**

#### `initialize() -> bool`
Initializes all available map data.

```python
success = Map.initialize()
```

**Returns:** `True` if any maps were loaded, `False` otherwise

**Behavior:**
- Loads all map files (map0.mul through map10.mul)
- Falls back to UOP format if classic files unavailable
- Auto-detects map dimensions from file sizes
- Can be called multiple times safely

---

#### `get_map(map_id: int) -> Optional[MapData]`
Retrieves a map by its ID.

```python
map_data = Map.get_map(0)
```

**Parameters:**
- `map_id` (int): Map ID to retrieve

**Returns:** `MapData` object if found, `None` if not found

**Behavior:**
- Auto-initializes if not already initialized
- Returns cached map instances for efficiency
- Supports map IDs 0-10 depending on available files

## Map File Formats

### Classic Map Format (.mul)

The classic map format stores data in 8×8 blocks:

**Structure:**
- Each block contains 64 tiles (8×8)
- Each tile entry is variable length
- Data is organized as sequential blocks
- Block size: 196 bytes per 8×8 block
- File calculation: block_count = file_size / 196

**Tile Entry Format:**
Each tile is stored with terrain ID and altitude information, allowing retrieval of ground-level terrain.

### Modern Format (.uop)

The modern format uses UOP containers:

**Structure:**
- Uses standard UOP container format
- Pattern: `build/map{id}legacymul/{entry_id:D8}.dat`
- Each entry contains multiple 196-byte blocks
- Compressed and decompressed length tracking

## Available Maps

| Map ID | Name | Size | Notes |
|--------|------|------|-------|
| 0 | Felucca | 6144 × 4096 | Original PvP ruleset |
| 1 | Trammel | 6144 × 4096 | Original PvE ruleset |
| 2 | Ilshenar | 2304 × 1600 | Expansion area |
| 3 | Malas | 2560 × 2048 | Age of Shadows area |
| 4 | Tokuno | 1448 × 1448 | Samurai Empire area |
| 5 | TerMur | 1280 × 4096 | High Seas area |
| 6-10 | Custom | Varies | Server-specific maps |

## Examples

### Get Terrain Information at Location

```python
from ultima_sdk import Map

Map.initialize()

# Query specific location
map_data = Map.get_map(0)  # Felucca
if map_data:
    x, y = 5280, 1080  # Britain Bank area
    tile = map_data.get_tile(x, y)
    
    if tile:
        tile_id, altitude = tile
        print(f"Location ({x}, {y})")
        print(f"  Tile ID: {tile_id}")
        print(f"  Altitude: {altitude}")
```

### Scan Map Region

```python
from ultima_sdk import Map

Map.initialize()

def scan_region(map_id, x1, y1, x2, y2):
    """Scan a rectangular region and report tiles."""
    map_data = Map.get_map(map_id)
    if not map_data:
        return []
    
    tiles = []
    for x in range(x1, x2 + 1):
        for y in range(y1, y2 + 1):
            tile = map_data.get_tile(x, y)
            if tile:
                tiles.append((x, y, tile[0], tile[1]))
    return tiles

# Scan 10×10 area around Britain Bank
region = scan_region(0, 5275, 1075, 5285, 1085)
for x, y, tile_id, alt in region:
    print(f"({x}, {y}): Tile {tile_id} Alt {alt}")
```

### Check Multiple Map Locations

```python
from ultima_sdk import Map

Map.initialize()

locations = [
    (0, 5280, 1080, "Britain Bank"),
    (0, 2335, 1176, "Minoc"),
    (1, 2701, 692, "Trinsic"),
    (2, 430, 250, "Ilshenar Center"),
]

for map_id, x, y, name in locations:
    map_data = Map.get_map(map_id)
    if map_data:
        tile = map_data.get_tile(x, y)
        if tile:
            tile_id, alt = tile
            print(f"{name:20} Tile: {tile_id:4d} Alt: {alt:3d}")
```

## Performance Considerations

- **Caching**: Map data is cached internally and reused efficiently
- **Auto-Detection**: Map dimensions are inferred once during initialization
- **File Format**: Automatically detects and uses available format (.mul or .uop)
- **TileMatrix**: Direct coordinate-based tile lookup is O(1) after initialization
- **Memory**: Full maps are loaded into TileMatrix for fast access

## Related Modules

- **[[TileData Module]]** - Terrain and static item properties
- **[[Files Module]]** - File system access and data management
- **[[Art Module]]** - Static graphics and visual data