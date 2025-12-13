# API Reference

Complete reference documentation for all Ultima SDK Python modules.

## 📚 Module Overview

Ultima SDK Python is organized into specialized modules, each handling specific aspects of UO client data:

| Module | Purpose | Key Functions |
|--------|---------|---------------|
| [[Files Module]] | File path management | `initialize()`, `get_file_path()` |
| [[TileData Module]] | Tile properties | `get_land_tile()`, `get_item_tile()` |
| [[Hues Module]] | Color palettes | `get_hue()`, `get_list()` |
| [[Art Module]] | Graphics loading | `get_art()`, `get_land()`, `get_static()` |
| [[Animations Module]] | Character animations | `get_animation()` |
| [[Gumps Module]] | UI graphics | `get_gump()` |
| [[Map Module]] | Map/terrain data | `get_map()`, `get_tile()` |
| [[Sound Module]] | Audio files | `get_sound()` |
| [[Client Module]] | Client interaction | `is_running()`, `send_text()` |
| Skills | Skill definitions | `get_skill()`, `find_skill()` |
| Multis | Multi-tile objects | `get_multi()` |
| Textures | Texture graphics | `get_texture()` |
| Light | Light sources | `get_light()` |

## 🛠️ Core Concepts

### Initialization Pattern

All modules follow a consistent initialization pattern:

```python
from ultima_sdk import Files, ModuleName

# 1. Always initialize Files first
Files.initialize("/path/to/UO")

# 2. Initialize other modules
ModuleName.initialize()

# 3. Use module functions
data = ModuleName.get_data(...)
```

### Lazy Loading

Modules use lazy loading - data is only read from disk when first accessed:

```python
# Module initialized, but no data loaded yet
Art.initialize()

# Data loaded on first access
art = Art.get_art(0x4001)  # Reads from disk
art2 = Art.get_art(0x4001)  # Returns cached data
```

### Error Handling

Modules raise `UltimaSdkException` for errors:

```python
from ultima_sdk import Files, UltimaSdkException

try:
    Files.initialize("/invalid/path")
except UltimaSdkException as e:
    print(f"Error: {e}")
```

## 📂 Files Module

### Purpose
Manages file paths and UO client directory discovery.

### Key Methods

#### `Files.initialize(directory=None)`
Initialize with UO client directory.

**Parameters:**
- `directory` (str, optional): Path to UO client. If None, auto-detects on Windows.

**Example:**
```python
Files.initialize("/path/to/Ultima Online")
```

#### `Files.get_file_path(filename)`
Get full path to a UO data file.

**Parameters:**
- `filename` (str): Name of file (e.g., "art.mul")

**Returns:** str - Full path to file

**Example:**
```python
path = Files.get_file_path("art.mul")
```

#### `Files.set_directory(directory)`
Manually set UO client directory.

## 🎲 TileData Module

### Purpose
Access tile properties, flags, and metadata.

### Data Structure

**Land Tile:**
```python
{
    'name': str,
    'flags': int,
    'texture_id': int
}
```

**Item Tile:**
```python
{
    'name': str,
    'flags': int,
    'weight': int,
    'quality': int,
    'quantity': int,
    'height': int,
    'animation': int
}
```

### Key Methods

#### `TileData.get_land_tile(tile_id)`
Get land tile properties.

**Parameters:**
- `tile_id` (int): Tile ID (0-0x3FFF)

**Returns:** dict

#### `TileData.get_item_tile(item_id)`
Get item tile properties.

**Parameters:**
- `item_id` (int): Item ID (0x4000+)

**Returns:** dict

## 🎨 Art Module

### Purpose
Load static art, land tiles, and graphics.

### Data Structure

**Art Data:**
```python
class ArtData:
    width: int
    height: int
    data: bytes  # RGBA pixel data
```

### Key Methods

#### `Art.get_art(graphic_id, hue=0)`
Get art for any graphic ID (auto-detects land vs static).

**Parameters:**
- `graphic_id` (int): Graphic ID
- `hue` (int, optional): Hue to apply

**Returns:** ArtData or None

#### `Art.get_land(land_id)`
Get land tile art (0-0x3FFF).

#### `Art.get_static(item_id, hue=0)`  
Get static item art (0x4000+).

## 🌈 Hues Module

### Purpose
Manage color palettes and hue transformations.

### Data Structure

**Hue Entry:**
```python
class Hue:
    name: str
    colors: list[int]  # 32 RGB555 colors
    
    def get_color(index: int) -> int
```

### Key Methods

#### `Hues.get_hue(hue_id)`
Get hue entry.

**Parameters:**
- `hue_id` (int): Hue ID (0-3000+)

**Returns:** Hue object

#### `Hues.get_list()`
Get all hues.

**Returns:** list[Hue]

## 🎬 Animations Module

### Purpose
Load character animations and movement data.

### Data Structure

**Animation:**
```python
class Animation:
    frames: list[Frame]
    
class Frame:
    width: int
    height: int
    center_x: int
    center_y: int
    data: bytes
```

### Key Methods

#### `Animations.get_animation(body, action, direction)`
Get animation for body type and action.

**Parameters:**
- `body` (int): Body type ID
- `action` (int): Action ID (0=walk, 1=stand, etc.)
- `direction` (int): Direction (0-7)

**Returns:** Animation or None

## 🗺️ Map Module

### Purpose
Access map terrain and static object data.

### Key Methods

#### `Map.get_map(map_id)`
Get map instance.

**Parameters:**
- `map_id` (int): Map ID (0=Felucca, 1=Trammel, etc.)

**Returns:** Map object

#### `Map.get_tile(x, y)`
Get terrain tile at coordinates.

**Returns:** Tile data with id, z

#### `Map.get_statics(x, y)`
Get static objects at coordinates.

**Returns:** list of static objects

## 🔊 Sound Module

### Key Methods

#### `Sound.get_sound(sound_id)`
Get audio data.

**Parameters:**
- `sound_id` (int): Sound ID

**Returns:** bytes (raw audio data)

## 🖥️ Gumps Module

### Purpose
Load UI graphics and interface elements.

### Key Methods

#### `Gumps.get_gump(gump_id)`
Get gump graphic.

**Parameters:**
- `gump_id` (int): Gump ID

**Returns:** Gump image data

## 💻 Client Module

### Purpose
Interact with running UO client.

### Key Methods

#### `Client.is_running()`
Check if client is running.

**Returns:** bool

#### `Client.bring_to_top()`
Bring client window to foreground.

#### `Client.send_text(text)`
Send text to client.

**Parameters:**
- `text` (str): Text to send

#### `Client.send_keys(keys)`
Send keystrokes to client.

## 📦 Data Types

### Common Types

```python
# RGB555 Color (16-bit)
color: int  # 0bRRRRRGGGGGBBBBB

# RGBA Color (32-bit)  
rgba: tuple[int, int, int, int]  # (R, G, B, A)

# Coordinates
point: tuple[int, int]  # (x, y)
point3d: tuple[int, int, int]  # (x, y, z)
```

### Tile Flags

```python
class TileFlag:
    Background = 0x00000001
    Weapon = 0x00000002
    Transparent = 0x00000004
    Translucent = 0x00000008
    Wall = 0x00000010
    Damaging = 0x00000020
    Impassable = 0x00000040
    Wet = 0x00000080
    Surface = 0x00000200
    Bridge = 0x00000400
    Generic = 0x00000800
    Window = 0x00001000
    NoShoot = 0x00002000
    ArticleA = 0x00004000
    ArticleAn = 0x00008000
    Internal = 0x00010000
    Foliage = 0x00020000
    PartialHue = 0x00040000
    NoHouse = 0x00080000
    Map = 0x00100000
    Container = 0x00200000
    Wearable = 0x00400000
    LightSource = 0x00800000
    Animation = 0x01000000
    NoDiagonal = 0x02000000
    Armor = 0x08000000
    Roof = 0x10000000
    Door = 0x20000000
    StairBack = 0x40000000
    StairRight = 0x80000000
```

## 📈 Best Practices

### 1. Initialize Once

```python
# ✅ Good
Files.initialize("/path/to/UO")
TileData.initialize()
Art.initialize()

# ❌ Bad - Don't re-initialize
for i in range(100):
    Art.initialize()  # Wasteful
```

### 2. Cache Expensive Operations

```python
# ✅ Good - Cache frequently used data
hues = Hues.get_list()  # Load once
for item in items:
    hue = hues[item.hue_id]  # Use cached

# ❌ Bad - Repeated loading
for item in items:
    hue = Hues.get_hue(item.hue_id)  # Loads each time
```

### 3. Check for None

```python
# ✅ Good
art = Art.get_art(item_id)
if art:
    render(art)

# ❌ Bad
art = Art.get_art(item_id)
render(art)  # Crashes if None
```

## 🔗 See Also

* [[Quick Start]] - Getting started guide
* [[Examples & Tutorials]] - Practical examples
* Individual module pages:
  * [[Files Module]]
  * [[TileData Module]]
  * [[Art Module]]
  * [[Animations Module]]
  * [[Map Module]]
  * [[Hues Module]]

---

**Need help?** Check [[Troubleshooting]] or ask in [Discussions](https://github.com/UltimaWorks/ultima-sdk-python/discussions).