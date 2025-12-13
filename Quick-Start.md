# Quick Start

Get up and running with Ultima SDK Python in 5 minutes! This guide will show you the basics of loading and working with Ultima Online client data.

## 📋 Prerequisites

Before starting, make sure you've:
1. [[Installation Guide|Installed Ultima SDK Python]]
2. Have access to an Ultima Online client installation

## 🚀 Your First Script

Let's create a simple script that loads and displays tile information:

```python
from ultima_sdk import Files, TileData

# Step 1: Initialize the Files module with your UO directory
Files.initialize("/path/to/Ultima Online")

# Step 2: Initialize TileData module
TileData.initialize()

# Step 3: Get information about a land tile
land_tile = TileData.get_land_tile(0)  # Tile ID 0
print(f"Tile Name: {land_tile['name']}")
print(f"Tile Flags: {hex(land_tile['flags'])}")

# Step 4: Get information about an item
item_tile = TileData.get_item_tile(0x4001)  # Item ID
print(f"\nItem Name: {item_tile['name']}")
print(f"Item Weight: {item_tile['weight']}")
print(f"Item Height: {item_tile['height']}")
```

## 🎨 Working with Art

Load static art and land tiles:

```python
from ultima_sdk import Files, Art
from PIL import Image

# Initialize
Files.initialize("/path/to/Ultima Online")
Art.initialize()

# Load land tile (IDs 0-0x3FFF)
land_art = Art.get_land(0x0000)
if land_art:
    print(f"Loaded land tile, size: {land_art.width}x{land_art.height}")
    # Convert to PIL Image if needed
    # image = Image.frombytes('RGBA', (land_art.width, land_art.height), land_art.data)

# Load static item (IDs 0x4000+)
static_art = Art.get_static(0x4001)
if static_art:
    print(f"Loaded static art, size: {static_art.width}x{static_art.height}")

# Alternative: Use get_art which handles both
art_data = Art.get_art(0x4001)  # Automatically determines type
```

## 🎨 Working with Colors (Hues)

Access the color palette system:

```python
from ultima_sdk import Files, Hues

# Initialize
Files.initialize("/path/to/Ultima Online")
Hues.initialize()

# Get a hue entry
hue = Hues.get_hue(0)
print(f"Hue Name: {hue.name}")

# Get specific color from hue
color = hue.get_color(15)  # Index 0-31
print(f"RGB Color: {color}")

# Get all hues
all_hues = Hues.get_list()
print(f"Total hues available: {len(all_hues)}")
```

## 🎬 Working with Animations

Load character animations:

```python
from ultima_sdk import Files, Animations

# Initialize
Files.initialize("/path/to/Ultima Online")
Animations.initialize()

# Load an animation
# Parameters: body ID, action ID, direction (0-7)
anim = Animations.get_animation(body=1, action=0, direction=0)

if anim:
    frames = anim.frames
    print(f"Animation has {len(frames)} frames")
    
    for i, frame in enumerate(frames):
        print(f"Frame {i}: {frame.width}x{frame.height} at ({frame.center_x}, {frame.center_y})")
```

## 🗺️ Working with Maps

Access map and terrain data:

```python
from ultima_sdk import Files, Map

# Initialize
Files.initialize("/path/to/Ultima Online")
Map.initialize()

# Get a specific map (0=Felucca, 1=Trammel, etc.)
map_data = Map.get_map(0)

# Get tile at specific coordinates
x, y = 1000, 1000
tile = map_data.get_tile(x, y)

print(f"Tile at ({x}, {y}):")
print(f"  ID: {tile.tile_id}")
print(f"  Z: {tile.z}")

# Get statics at location
statics = map_data.get_statics(x, y)
for static in statics:
    print(f"Static: ID={static.id}, Z={static.z}")
```

## 🔊 Working with Sound

Access audio files:

```python
from ultima_sdk import Files, Sound

# Initialize
Files.initialize("/path/to/Ultima Online")
Sound.initialize()

# Get sound data
sound_id = 0x0000
sound_data = Sound.get_sound(sound_id)

if sound_data:
    print(f"Sound length: {len(sound_data)} bytes")
    # sound_data is raw audio data that can be played or saved
```

## 🖥️ Working with Gumps (UI Graphics)

Load UI elements:

```python
from ultima_sdk import Files, Gumps

# Initialize
Files.initialize("/path/to/Ultima Online")
Gumps.initialize()

# Load a gump
gump_id = 0x0000
gump = Gumps.get_gump(gump_id)

if gump:
    print(f"Gump size: {gump.width}x{gump.height}")
    # gump contains image data for UI elements
```

## 🔧 Working with Skills

Access skill definitions:

```python
from ultima_sdk import Files, Skills

# Initialize
Files.initialize("/path/to/Ultima Online")
Skills.initialize()

# Get a specific skill
skill = Skills.get_skill(0)  # Alchemy
print(f"Skill: {skill.name}")
print(f"Can use: {skill.use_button}")

# Find a skill by name
magery = Skills.find_skill("Magery")
if magery:
    print(f"Magery skill index: {magery.index}")

# Get all skills
all_skills = Skills.get_skills()
for idx, skill in enumerate(all_skills):
    print(f"{idx}: {skill.name}")
```

## 💻 Client Interaction

Interact with a running UO client:

```python
from ultima_sdk import Client
import time

# Check if client is running
if Client.is_running():
    print("Client is running!")
    
    # Bring client window to front
    Client.bring_to_top()
    
    # Send text to client
    Client.send_text("Hello from Python!")
    time.sleep(1)
    
    # Send keys
    Client.send_keys("{ENTER}")
else:
    print("Client is not running")
```

## 📊 Complete Example: Tile Inspector

Here's a complete script that inspects tiles and displays information:

```python
from ultima_sdk import Files, TileData, Art, Hues

def inspect_tile(tile_id):
    """Inspect a tile and display all its information"""
    
    # Get tile data
    if tile_id < 0x4000:
        tile = TileData.get_land_tile(tile_id)
        tile_type = "Land"
    else:
        tile = TileData.get_item_tile(tile_id)
        tile_type = "Item"
    
    print(f"\n{'='*50}")
    print(f"Tile ID: 0x{tile_id:04X} ({tile_id})")
    print(f"Type: {tile_type}")
    print(f"{'='*50}")
    
    # Display properties
    print(f"Name: {tile['name']}")
    print(f"Flags: {hex(tile['flags'])}")
    
    if tile_type == "Item":
        print(f"Weight: {tile.get('weight', 0)}")
        print(f"Quality: {tile.get('quality', 0)}")
        print(f"Height: {tile.get('height', 0)}")
    
    # Try to load art
    art = Art.get_art(tile_id)
    if art:
        print(f"Art: {art.width}x{art.height}")
    else:
        print("Art: Not available")

# Initialize all modules
Files.initialize("/path/to/Ultima Online")
TileData.initialize()
Art.initialize()
Hues.initialize()

# Inspect some tiles
inspect_tile(0x0000)  # Land tile
inspect_tile(0x4001)  # Static item
inspect_tile(0x1000)  # Another item
```

## ⚠️ Common Pitfalls

### 1. Forgetting to Initialize

Always initialize Files first, then other modules:

```python
# ❌ WRONG - Will fail
Art.initialize()
Files.initialize("/path/to/UO")

# ✅ CORRECT
Files.initialize("/path/to/UO")
Art.initialize()
```

### 2. Invalid Tile IDs

```python
# Land tiles: 0x0000 - 0x3FFF
land = Art.get_land(0x0000)  # Valid
land = Art.get_land(0x5000)  # Invalid - too high

# Static items: 0x4000+
static = Art.get_static(0x4001)  # Valid
static = Art.get_static(0x0100)  # Invalid - too low
```

### 3. Missing Error Handling

Always check if data exists:

```python
# ❌ WRONG - May crash
art = Art.get_art(0x4001)
width = art.width  # Crashes if art is None

# ✅ CORRECT
art = Art.get_art(0x4001)
if art:
    width = art.width
else:
    print("Art not found")
```

## 📖 Next Steps

Now that you know the basics:

1. **[[API Reference]]** - Explore the complete API
2. **[[Examples & Tutorials]]** - Learn advanced techniques  
3. **[[Working with Images]]** - Export and manipulate graphics
4. **[[Map Rendering]]** - Create custom maps
5. **Module Guides**:
   - [[Files Module]] - File management
   - [[TileData Module]] - Tile properties
   - [[Art Module]] - Graphics loading
   - [[Animations Module]] - Animation system
   - [[Map Module]] - Map access

## 💡 Tips

* **Use lazy loading**: Modules only load data when first accessed
* **Cache results**: If accessing the same data repeatedly, store it
* **Check the examples folder**: The repository has practical examples
* **Read error messages**: They usually tell you exactly what's wrong

---

**Ready to build something?** Check out [[Examples & Tutorials]] for complete project ideas!