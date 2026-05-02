# Hues Module

Color palette and hue management for Ultima Online.

## Overview

The Hues Module provides access to color palette data from the Ultima Online client files. Hues define the color mappings used to tint static art, animations, and other graphics in the game. This module allows you to read hue data, access individual hue entries, and understand the color palette system.

## Initialization

```python
from ultima_sdk import Hues

success = Hues.initialize()
if success:
    print("Hues loaded successfully")
```

The `initialize()` method returns `bool` - `True` if hues were loaded, `False` if an error occurred.

## Basic Usage

### Getting a Hue

```python
from ultima_sdk import Hues

Hues.initialize()

# Get a hue by ID (0-3000)
hue = Hues.get_hue(0)
if hue:
    print(f"Hue ID: {hue.id}")
    print(f"Name: {hue.name}")
    # Get the color table
    colors = hue.get_color()
    if colors:
        for idx, color in enumerate(colors[:5]):
            print(f"  Color {idx}: RGB={hex(color)}")
```

### Setting Hue Colors

```python
from ultima_sdk import Hues

Hues.initialize()

hue = Hues.get_hue(0)
if hue:
    # Set a color in the hue
    color_value = 0xFF0000  # Red in 16-bit format
    hue.set_color(0, color_value)  # Set first color
```

### Iterating Through Hues

```python
from ultima_sdk import Hues

Hues.initialize()

# Iterate through hues (there are 3000 total)
for hue_id in range(0, 50):  # First 50 hues
    hue = Hues.get_hue(hue_id)
    if hue:
        print(f"{hue_id}: {hue.name}")
```

## Hue Structure

### File Format

The `hues.mul` file contains:
- **375 hue groups** (each group header = 4 bytes)
- **8 hues per group** (8 * 88 bytes each)
- **3000 hue entries total** (375 groups × 8 hues)

### HueEntry Structure

Each hue entry is **88 bytes**:

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0-31 | 32 bytes | **colors** | 16 × uint16 color values |
| 32-33 | 2 bytes | **table_start** | Color table start offset |
| 34-35 | 2 bytes | **table_end** | Color table end offset |
| 36-55 | 20 bytes | **name** | Null-padded hue name |
| 56-87 | 32 bytes | **color_table** | Duplicate color table |

### HueEntry Properties

The `HueEntry` object returned by `get_hue()` has:

- **id** - Hue ID (0-2999)
- **name** - Hue name (up to 20 bytes)
- **get_color()** - Returns list of color values
- **set_color(index, value)** - Sets a color value

## Common Use Cases

### Art Tinting
- Apply hue-based color tinting to graphics
- Create color variations of static art
- Manage NPC and character coloring

### Visualization
- Create hue preview tools
- Display color palettes
- Build hue selection interfaces

### Color Conversion
- Convert between RGB and UO hue format
- Create custom color mappings
- Analyze color distribution

### Content Creation
- Assign hues to custom items
- Create color variants
- Document color schemes

## Color Specifications

### Hue ID Ranges

| Range | Usage | Notes |
|-------|-------|-------|
| 0-2 | Neutral/Grayscale | Basic colors |
| 3-499 | Standard Hues | Most common colors |
| 500+ | Special Effects | Glowing, magical, etc. |
| 2000-2999 | Custom/Extended | Later hues |

### Color Format

Ultima Online uses **16-bit RGB565** color format:
- **Red**: 5 bits (bit 11-15)
- **Green**: 6 bits (bit 5-10)  
- **Blue**: 5 bits (bit 0-4)

Example: `0xF800` = Pure Red, `0x07E0` = Pure Green, `0x001F` = Pure Blue

## Advanced Examples

### Finding Hues by Name

```python
from ultima_sdk import Hues

Hues.initialize()

# Find hues matching a name pattern
target_hues = []
for hue_id in range(0, 3000):
    hue = Hues.get_hue(hue_id)
    if hue and 'red' in hue.name.lower():
        target_hues.append((hue_id, hue.name))

print(f"Found {len(target_hues)} red-related hues")
```

### Color Analysis

```python
from ultima_sdk import Hues

Hues.initialize()

def analyze_hue(hue_id):
    """Analyze the colors in a hue"""
    hue = Hues.get_hue(hue_id)
    if not hue:
        return None
    
    colors = hue.get_color()
    if not colors:
        return None
    
    # Calculate average color
    total_r, total_g, total_b = 0, 0, 0
    for color in colors:
        r = (color >> 11) & 0x1F
        g = (color >> 5) & 0x3F
        b = color & 0x1F
        total_r += r
        total_g += g
        total_b += b
    
    avg_r = total_r // len(colors)
    avg_g = total_g // len(colors)
    avg_b = total_b // len(colors)
    
    return {
        'id': hue_id,
        'name': hue.name,
        'avg_r': avg_r,
        'avg_g': avg_g,
        'avg_b': avg_b
    }

# Analyze first hue
result = analyze_hue(0)
if result:
    print(f"Hue {result['id']}: {result['name']}")
    print(f"  Average color: R={result['avg_r']}, G={result['avg_g']}, B={result['avg_b']}")
```

### Creating Hue Palettes

```python
from ultima_sdk import Hues

Hues.initialize()

def export_hue_palette(hue_id, output_file):
    """Export hue as a palette file"""
    hue = Hues.get_hue(hue_id)
    if not hue:
        return False
    
    colors = hue.get_color()
    if not colors:
        return False
    
    # Save as CSV
    with open(output_file, 'w') as f:
        f.write("index,color_hex,color_565\n")
        for idx, color in enumerate(colors):
            f.write(f"{idx},{hex(color)},{color}\n")
    
    return True
```

## Performance Tips

- Initialize Hues once at startup, not per query
- Cache frequently accessed hues
- Hue IDs are static (0-2999) - safe to hardcode
- Color values are stored as 16-bit integers

## Common Patterns

### Safe Hue Access

```python
def get_hue_safe(hue_id: int):
    """Safely get a hue with bounds checking"""
    from ultima_sdk import Hues
    if not (0 <= hue_id < 3000):
        return None
    return Hues.get_hue(hue_id)
```

### Color Conversion Helper

```python
def rgb565_to_rgb888(color_565: int) -> tuple:
    """Convert 16-bit RGB565 to 24-bit RGB888"""
    r = (color_565 >> 11) & 0x1F
    g = (color_565 >> 5) & 0x3F
    b = color_565 & 0x1F
    
    # Scale to 8-bit
    r = (r << 3) | (r >> 2)
    g = (g << 2) | (g >> 4)
    b = (b << 3) | (b >> 2)
    
    return (r, g, b)
```

## Related Modules

- **[TileData Module](TileData-Module)** - Tiles can reference default hues
- **[Art Module](Art-Module)** - Art graphics use hues for coloring
- **[Animations Module](Animations-Module)** - Animated objects use hues
- **[API Reference](API-Reference)** - Complete Hues class documentation