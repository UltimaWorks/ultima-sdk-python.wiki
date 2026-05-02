🎬 **Animations Module**

The **Animations Module** manages creature and player animations for Ultima Online. It handles loading, caching, and retrieving animation data from classic UO animation files (.idx and .mul formats), with support for multiple animation sets and body conversion tables.

## Overview

The Animations module provides a robust interface for:
- Loading animation data from `anim.mul`, `anim2.mul`, `anim3.mul`, `anim4.mul`, and `anim5.mul` files
- Managing animation frames with proper offset and dimension data
- Caching animations to improve performance
- Supporting body conversion via `bodyconv.def` for body ID remapping
- Handling animation entry resolution based on body ranges with different action counts

Animation data is stored in a complex indexed format with frame-level RLE (Run-Length Encoded) pixel data. The module abstracts this complexity into simple frame and animation objects.

## Initialization

Before retrieving any animations, initialize the module:

```python
from ultima_sdk import Animations

# Initialize animation data
success = Animations.initialize()
if not success:
    print("No animation sets loaded")
```

**Return Value:**
- `bool`: `True` if at least one animation set was loaded, `False` otherwise

The initialization process:
1. Loads all available `anim*.idx` and `anim*.mul` file pairs
2. Loads `bodyconv.def` for body conversion (if present)
3. Loads `body.def` for body translation (if present)
4. Sets internal caching structures for performance

## Basic Usage

### Retrieve an Animation

```python
from ultima_sdk import Animations

# Initialize
Animations.initialize()

# Get animation data
anim = Animations.get_animation(body=400, action=1, direction=2)

if anim:
    print(f"Body: {anim.body_id}, Action: {anim.action}, Direction: {anim.direction}")
    print(f"Frame count: {len(anim.frames)}")
    
    # Access individual frames
    for i, frame in enumerate(anim.frames):
        print(f"  Frame {i}: {frame.width}x{frame.height} at ({frame.x_offset}, {frame.y_offset})")
else:
    print("Animation not found")
```

### Save Animation as GIF

```python
# Save to animated GIF
success = Animations.save_gif(
    body=400,
    action=1,
    direction=2,
    path="animation.gif",
    duration_ms=100,  # Frame duration in milliseconds
    loop=0             # 0 = infinite loop
)

if success:
    print("GIF saved successfully")
else:
    print("Animation not found or save failed")
```

## Classes and Data Structures

### AnimationFrame

Represents a single animation frame with pixel data and positioning.

**Properties:**
- `graphic` (int): Graphic ID (currently 0, reserved for future use)
- `x_offset` (int): Horizontal center offset from the frame's origin
- `y_offset` (int): Vertical center offset from the frame's origin
- `width` (int): Frame width in pixels
- `height` (int): Frame height in pixels
- `pixels` (bytes): Raw 16-bit pixel data (width × height × 2 bytes), stored as RLE-decoded bytes

### AnimationData

Represents a complete animation sequence for a specific body, action, and direction.

**Properties:**
- `body_id` (int): Body ID of the animation
- `action` (int): Action/animation index
- `direction` (int): Direction (0-4, normalized to 5 directions)
- `frames` (List[AnimationFrame]): List of animation frames in sequence

### Animations (Static Class)

Main static class for animation management.

**Class Variables:**
- `_ACTIONS_PER_BODY` = 22: Standard number of actions per body in classic animations
- `_DIRS_PER_ACTION` = 5: Number of directions per action (0-4)
- `_ENTRIES_PER_BODY` = 110: Total entries per body (22 actions × 5 directions)

**Public Methods:**

#### `initialize() -> bool`
Initializes animation data by loading all available animation files.

```python
success = Animations.initialize()
```

**Returns:** `True` if any animation sets loaded, `False` otherwise

---

#### `get_animation(body: int, action: int, direction: int) -> Optional[AnimationData]`
Retrieves animation data for a specific body, action, and direction.

```python
anim = Animations.get_animation(400, 1, 2)
```

**Parameters:**
- `body` (int): Body ID
- `action` (int): Action index (0-21 for most bodies)
- `direction` (int): Direction (0-4, automatically normalized)

**Returns:** `AnimationData` object if found, `None` otherwise

**Features:**
- Automatically resolves body IDs using body.def and bodyconv.def tables
- Caches retrieved animations for fast repeated access
- Handles body ranges with different action counts:
  - Bodies 0-199: 22 actions
  - Bodies 200-399: 13 actions
  - Bodies 400-599: 22 actions
  - Bodies 600-799: 13 actions
  - Bodies 800+: 22 actions

---

#### `save_gif(body: int, action: int, direction: int, path, *, duration_ms: int = 100, loop: int = 0) -> bool`
Fetches an animation and saves it as an animated GIF file.

```python
success = Animations.save_gif(400, 1, 2, "walk.gif", duration_ms=100, loop=0)
```

**Parameters:**
- `body` (int): Body ID
- `action` (int): Action index
- `direction` (int): Direction (0-4)
- `path`: File path for the output GIF
- `duration_ms` (int): Duration of each frame in milliseconds (default: 100)
- `loop` (int): GIF loop count (0 = infinite, default: 0)

**Returns:** `True` if successful, `False` if animation not found or save failed

## Animation File Structure

Classic UO animation files use a specific binary format:

**Anim Entry Structure:**
- Frame count (int32)
- Frame offsets (int32[frame_count]) - relative to entry start
- For each frame:
  - Center X, Center Y (int16 each)
  - Width, Height (int16 each)
  - Line offsets (int32[height]) - relative to frame start
  - RLE scanline data for each line

**RLE Scanline Format:**
- `(x_offset: int16, run_len: int16, pixels: uint16[run_len])` pairs
- Terminated by `(0, 0)`

## Performance Considerations

- **Caching:** Retrieved animations are cached automatically. Repeated calls with the same parameters have minimal overhead.
- **Lazy Initialization:** Animations are only decoded when requested, not during initialization.
- **Memory:** Pixel data is stored as compressed bytes. Each frame uses `width × height × 2` bytes after RLE decoding.
- **File I/O:** Multiple animation sets (anim.mul, anim2.mul, etc.) are loaded on demand from the file index.

## Examples

### Iterate Over All Frames of an Animation

```python
from ultima_sdk import Animations

Animations.initialize()
anim = Animations.get_animation(body=400, action=0, direction=0)

if anim:
    for i, frame in enumerate(anim.frames):
        # Process each frame's pixel data
        pixel_count = frame.width * frame.height
        print(f"Frame {i}: {pixel_count} pixels at offset ({frame.x_offset}, {frame.y_offset})")
```

### Check for Missing Animations

```python
from ultima_sdk import Animations

Animations.initialize()

# Some body/action combinations may not exist
for body in [400, 401, 402]:
    for action in range(22):
        for direction in range(5):
            anim = Animations.get_animation(body, action, direction)
            if anim is None:
                print(f"Missing: Body {body}, Action {action}, Direction {direction}")
```

### Export Animation Metadata

```python
from ultima_sdk import Animations

Animations.initialize()

def get_animation_info(body, action, direction):
    anim = Animations.get_animation(body, action, direction)
    if not anim:
        return None
    
    return {
        "body_id": anim.body_id,
        "action": anim.action,
        "direction": anim.direction,
        "frame_count": len(anim.frames),
        "dimensions": [
            {"width": frame.width, "height": frame.height}
            for frame in anim.frames
        ]
    }

info = get_animation_info(400, 1, 2)
print(info)
```

## Related Modules

- **[[Animation Processing]]** - Advanced animation editing and conversion tools
- **[[Files Module]]** - File system and data file management
- **[[TileData Module]]** - Static item and land tile data
- **[[Hues Module]]** - Color palette management
- **[[Art Module]]** - Static art and graphics data