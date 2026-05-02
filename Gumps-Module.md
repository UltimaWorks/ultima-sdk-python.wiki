🎮 **Gumps Module**

The **Gumps Module** manages UI gump (interface) graphics for Ultima Online. It provides access to all in-game interface elements, buttons, menus, and visual components used in the client UI.

## Overview

The Gumps module provides a robust interface for:
- Loading gump data from `gumpidx.mul` and `gumpart.mul` files (classic format)
- Supporting modern `.uop` format for newer client versions (via fallback)
- Decoding both classic RLE-encoded gumps and raw pixel formats
- Converting gumps to PIL images for rendering or export
- Caching gump data for performance optimization

Gumps are UI elements that range from simple buttons and labels to complex inventory windows and paperdoll interfaces. Each gump has a unique ID and contains 16-bit color pixel data.

## Initialization

Before retrieving any gumps, initialize the module:

```python
from ultima_sdk import Gumps

# Initialize with auto-detection
success = Gumps.initialize()
if not success:
    print("No gump data loaded")

# Or initialize with custom paths
success = Gumps.initialize(
    idx_path="/path/to/gumpidx.mul",
    mul_path="/path/to/gumpart.mul"
)
```

**Return Value:**
- `bool`: `True` if gump data was successfully loaded, `False` otherwise

The initialization process:
1. First attempts to load classic `gumpidx.mul` and `gumpart.mul` files
2. Falls back to modern `.uop` format if classic files are unavailable
3. Uses FileIndex for efficient lookup and decoding
4. Supports both byte-unit and dword-unit offset variations in different client versions

## Basic Usage

### Retrieve a Gump

```python
from ultima_sdk import Gumps

# Initialize
Gumps.initialize()

# Get gump data
gump = Gumps.get_gump(gump_id=10001)

if gump:
    print(f"Gump ID: {gump.gump_id}")
    print(f"Dimensions: {gump.width}x{gump.height}")
    print(f"Pixel data size: {len(gump.pixels)} bytes")
else:
    print("Gump not found")
```

### Convert to Image and Save

```python
from ultima_sdk import Gumps

Gumps.initialize()

# Save directly as PNG
success = Gumps.save_png(gump_id=10001, path="gump.png")

if success:
    print("Gump saved successfully")
else:
    print("Gump not found or save failed")

# Or convert to PIL image for further processing
gump = Gumps.get_gump(10001)
if gump:
    img = gump.to_image()
    img.show()  # Display the gump
    img.save("custom_output.png")
    img.save("custom_output.tga", format="TGA")
```

## Classes and Data Structures

### GumpData

Represents a single gump image with pixel data.

**Properties:**
- `gump_id` (int): Unique identifier for the gump
- `width` (int): Gump width in pixels
- `height` (int): Gump height in pixels
- `pixels` (bytes): Raw 16-bit pixel data (width × height × 2 bytes)

**Methods:**

#### `to_image() -> PIL.Image`
Converts the gump's pixel data to a PIL Image object for rendering or manipulation.

```python
gump = Gumps.get_gump(10001)
img = gump.to_image()
img.save("output.png")
```

### Gumps (Static Class)

Main static class for gump data management.

**Public Methods:**

#### `initialize(idx_path: str | None = None, mul_path: str | None = None) -> bool`
Initializes the gump system with optional custom file paths.

```python
success = Gumps.initialize()
# or
success = Gumps.initialize("/path/to/gumpidx.mul", "/path/to/gumpart.mul")
```

**Parameters:**
- `idx_path` (str, optional): Path to gumpidx.mul file (auto-detected if None)
- `mul_path` (str, optional): Path to gumpart.mul file (auto-detected if None)

**Returns:** `True` if data loaded successfully, `False` otherwise

**Behavior:**
- If classic files are not found, attempts to load from `.uop` format
- Caches the file index for efficient lookups
- Can be called multiple times safely (idempotent after first call)

---

#### `get_gump(gump_id: int) -> Optional[GumpData]`
Retrieves a gump by its ID.

```python
gump = Gumps.get_gump(10001)
```

**Parameters:**
- `gump_id` (int): ID of the gump to retrieve

**Returns:** `GumpData` object if found, `None` if not found

**Behavior:**
- Auto-initializes if not already initialized
- Decodes RLE or raw pixel data as needed
- Handles both classic and modern gump formats transparently

---

#### `save_png(gump_id: int, path) -> bool`
Fetches a gump and saves it as a PNG file.

```python
success = Gumps.save_png(10001, "gump_output.png")
```

**Parameters:**
- `gump_id` (int): ID of the gump to save
- `path`: File path for the output PNG

**Returns:** `True` if successful, `False` if gump not found

## Gump File Formats

The module supports multiple gump encoding formats:

### Classic RLE Format
- **int32** width, height
- **int32[height]** lookup table (offsets to scanline data)
- For each scanline:
  - **(uint16 color, uint16 run)** pairs
  - Terminated when color=0, run=0
  - Color=0 with run>0 represents transparent pixels
  - Other colors represent opaque colored pixels

### Raw Pixel Format
- **uint16** width, height
- **uint16[width × height]** pixel data
- Direct 16-bit color values per pixel

### Gump Pixel Format
Gumps use **UO16** 16-bit color format (5-5-5 RGB with transparency):
- Bits 15: Transparency flag (1 = transparent, 0 = opaque)
- Bits 14-10: Red (5 bits)
- Bits 9-5: Green (5 bits)
- Bits 4-0: Blue (5 bits)

## Common Gump IDs

| ID Range | Category | Examples |
|-----------|----------|----------|
| 1-100 | Fonts & text | Text rendering glyphs |
| 500-599 | Buttons | Standard UI buttons |
| 1000-1999 | Generic windows | Container borders, backgrounds |
| 2000-4999 | Equipment | Paperdoll, equipment slots |
| 5000-5999 | Skills | Skill icons, skill menus |
| 6000-9999 | Spells | Spellbook, spell icons |
| 10000+ | Custom/Special | Game-specific UI elements |

## Examples

### Batch Export All Available Gumps

```python
from ultima_sdk import Gumps
from pathlib import Path

Gumps.initialize()
output_dir = Path("./gumps")
output_dir.mkdir(exist_ok=True)

# Try common gump IDs
for gump_id in range(10000, 11000):
    success = Gumps.save_png(gump_id, output_dir / f"gump_{gump_id}.png")
    if success:
        print(f"Saved gump {gump_id}")
```

### Process Gump Pixels

```python
from ultima_sdk import Gumps

Gumps.initialize()

gump = Gumps.get_gump(10050)
if gump:
    # Analyze pixel data
    pixel_count = gump.width * gump.height
    bytes_per_pixel = len(gump.pixels) // pixel_count
    
    print(f"Gump dimensions: {gump.width}x{gump.height}")
    print(f"Total pixels: {pixel_count}")
    print(f"Pixel format: {bytes_per_pixel} bytes/pixel (16-bit UO color)")
    
    # Extract first frame as image
    img = gump.to_image()
    print(f"PIL Image mode: {img.mode}")
```

### Create Composite UI from Multiple Gumps

```python
from PIL import Image
from ultima_sdk import Gumps

Gumps.initialize()

# Load multiple gumps for UI composition
background = Gumps.get_gump(10000).to_image()
button1 = Gumps.get_gump(10001).to_image()
button2 = Gumps.get_gump(10002).to_image()

# Composite together
composite = Image.new("RGBA", (400, 300))
composite.paste(background, (0, 0))
composite.paste(button1, (50, 50), button1)
composite.paste(button2, (150, 50), button2)

composite.save("ui_composite.png")
```

## Performance Considerations

- **Caching**: Gumps are cached internally after first retrieval for instant access
- **Lazy Loading**: Gumps are only decoded when requested
- **Format Detection**: The module automatically detects classic vs. RLE vs. raw formats
- **Offset Variations**: Handles both dword-unit and byte-unit offset encoding variations
- **File Access**: Files are opened and read efficiently through the FileIndex

## Related Modules

- **[[Art Module]]** - Static graphics and land tile art
- **[[Hues Module]]** - Color palette and tinting system
- **[[Working with Images]]** - Image rendering and export
- **[[Map Rendering]]** - Advanced UI and map composition
- **[[Animations Module]]** - Character and creature animations