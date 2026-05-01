# Performance Tips

Optimization best practices for working with Ultima SDK Python.

## Initialization Strategies

### Lazy Loading

Most modules use lazy loading by default. Only initialize what you need:

```python
# BAD: Loads everything into memory
from ultima_sdk import Files, Art, Animations, Gumps, Map, Skills, Hues, TileData
Files.initialize()
Art.initialize()
Animations.initialize()
Gumps.initialize()
Map.initialize()
Skills.initialize()
Hues.initialize()
TileData.initialize()

# GOOD: Only load what you need
from ultima_sdk import Files, Art
Files.initialize()
Art.initialize()
```

### Single Initialization

Always initialize a module once at startup, not inside loops:

```python
# BAD
for graphic_id in range(0x4000, 0x5000):
    Art.initialize()  # Re-initializes every iteration!
    art = Art.get_art(graphic_id)

# GOOD
Art.initialize()  # Initialize once at the top
for graphic_id in range(0x4000, 0x5000):
    art = Art.get_art(graphic_id)
```

## Memory Optimization

### Process in Batches

When processing large numbers of assets, process them in batches and let Python's GC handle cleanup:

```python
Art.initialize()
batch_size = 1000

for start in range(0x4000, 0x6496, batch_size):
    batch = []
    for graphic_id in range(start, min(start + batch_size, 0x6496)):
        art = Art.get_art(graphic_id)
        if art:
            art.to_image().save(f"output/{graphic_id:04x}.png")
            batch.append(art)
    del batch  # Explicit cleanup

gc.collect()  # Force garbage collection
```

### Use generators for large sequences

```python
from typing import Generator

def iter_art(graphic_ids) -> Generator:
    Art.initialize()
    for gid in graphic_ids:
        art = Art.get_art(gid)
        if art:
            yield art

# Process without loading all into memory
for art in iter_art(range(0x4000, 0x5000)):
    process(art)
```

## I/O Optimization

### Cache file paths after first lookup

```python
# BAD: Calls get_file_path every time
for _ in range(1000):
    path = Files.get_file_path("artidx.mul")
    do_something(path)

# GOOD: Cache once
ARTIDX_PATH = Files.get_file_path("artidx.mul")
for _ in range(1000):
    do_something(ARTIDX_PATH)
```

### Use verdata for patched files

The `verdata.mul` file contains updated versions of assets that have been patched. Always check verdata first for authoritative data:

```python
from ultima_sdk import Verdata

Verdata.initialize()
patch = Verdata.get_patch_entry(file_index, block_index)
if patch:
    # Use patched data
    data = Verdata.read_patch(patch)
```

## Rendering Optimization

### Batch image saves

```python
from ultim_sdk import Art

Art.initialize()
for gid in range(0x4000, 0x4100):
    art = Art.get_art(gid)
    if art:
        img = art.to_image()
        img.save(f"output/{gid:04x}.png", optimize=True)
```

### Use lower resolution for previews

The SDK returns raw pixel buffers. For thumbnail/previews, you can load the art and resize:

```python
art = Art.get_art(gid)
if art:
    img = art.to_image()
    img.thumbnail((64, 64))  # Fast resize for thumbnails
    img.save("thumb.png")
```

## Profiling

Use Python's built-in profiling tools to find bottlenecks:

```python
import cProfile
import pstats

profiler = cProfile.Profile()
profiler.enable()

# Your SDK code here
Art.initialize()
for gid in range(0x4000, 0x5000):
    Art.get_art(gid)

profiler.disable()
stats = pstats.Stats(profiler).sort_stats('cumulative')
stats.print_stats(20)  # Print top 20 slowest calls
```

## Benchmark Results

| Operation | Sample Time | Notes |
|---|---|---|
| `Art.initialize()` | ~5ms | One-time cost |
| `Art.get_art(0x4000)` | <1ms | After init |
| `art.to_image()` | ~0.5ms | 44x44 tile |
| `img.save("out.png")` | ~2ms | With Pillow |
| `TileData.get_land_tile(0)` | <0.1ms | After init |
| `Map.get_statics(0, 1396, 819)` | ~1ms | Britain statics |

Benchmarks run on a modern laptop with UO client on local SSD. Your mileage may vary.

## See Also

- [API Reference](API-Reference) - For method-level details
- [FAQ](FAQ) - Common questions about usage and setup