# Configuration Guide

## Setting Up Ultima SDK Python

Before you can use Ultima SDK Python, you need to configure the path to your Ultima Online client installation. This guide walks you through the setup process.

---

## Automatic Configuration (Windows)

If you're running on **Windows**, Ultima SDK Python can automatically detect your UO client installation through the Windows Registry.

```python
from ultima_sdk import Files

# Auto-detect client directory (Windows only)
Files.initialize()
```

This will look for the Ultima Online client installation path in the Windows Registry at:
```
HKEY_LOCAL_MACHINE\SOFTWARE\Origin Worlds Online\The Ultima Online\1.0
```

---

## Manual Configuration

If you're on **Linux/macOS** or prefer to specify the path manually:

```python
from ultima_sdk import Files

# Specify client directory explicitly
Files.initialize("/path/to/Ultima Online")
# Windows example: Files.initialize("C:\\Ultima Online")
# Linux example: Files.initialize("/home/user/.wine/drive_c/Ultima Online")
# macOS example: Files.initialize("/Users/username/Ultima Online")
```

---

## Verifying Installation

After initializing Files, you can verify that the client files are accessible:

```python
from ultima_sdk import Files

Files.initialize()

# Check if Art files exist
if Files.file_exists("art.mul"):
    print("✓ Art files found!")
    art_path = Files.get_file_path("art.mul")
    print(f"  Location: {art_path}")

# Check for all major file types
file_types = ["art.mul", "map.mul", "tiledata.mul", "hues.mul", "gumps.mul"]
for file_type in file_types:
    exists = Files.file_exists(file_type)
    status = "✓" if exists else "✗"
    print(f"{status} {file_type}")
```

---

## Required Client Files

The following files must be present in your Ultima Online client directory:

| File | Purpose |
|------|---------|
| **art.mul / art.uop** | Static art graphics |
| **artidx.mul** | Art index file |
| **map0.mul - map5.mul** | Terrain map data (6 facets) |
| **map0.uop - map5.uop** | Map data (UOP format) |
| **statics0.mul - statics5.mul** | Static object placement |
| **tiledata.mul** | Tile property definitions |
| **hues.mul** | Color palette data |
| **gumps.mul** | UI graphics |
| **sound.mul / sound.uop** | Sound and music files |
| **animdata.mul** | Animation metadata |
| **anim.mul / anim.uop** | Animation frame data |
| **multi.mul / multi.uop** | Multi-object definitions (houses, ships) |

---

## Client Path Discovery

The library supports multiple ways to reference the client directory:

### Environment Variable
Set an environment variable to specify the client path:

```bash
# Windows
set UO_PATH=C:\Ultima Online

# Linux/macOS
export UO_PATH=/path/to/Ultima Online
```

Then in your code:
```python
import os
from ultima_sdk import Files

uo_path = os.getenv("UO_PATH")
if uo_path:
    Files.initialize(uo_path)
```

### Configuration File
Create a `config.json` in your project:

```json
{
  "ultima_online_path": "/path/to/Ultima Online",
  "enable_logging": true
}
```

Then load it:
```python
import json
from ultima_sdk import Files

with open("config.json") as f:
    config = json.load(f)

Files.initialize(config["ultima_online_path"])
```

---

## File Format Support

Ultima SDK Python supports both legacy and modern file formats:

- **Legacy Format**: `.mul` files with `.idx` index files
- **Modern Format**: `.uop` files (Universal Object Protocol)

The library automatically handles both formats:

```python
from ultima_sdk import Art, Gumps

Art.initialize()
# Automatically uses art.mul + artidx.mul OR art.uop, whichever exists

Gumps.initialize()
# Automatically uses gumps.mul + gumpidx.mul OR gumps.uop
```

---

## Verdata Support

If you have a `verdata.mul` file with custom client data:

```python
from ultima_sdk import Files, Verdata

Files.initialize()
Verdata.initialize()  # Load custom data overrides

# The library now uses verdata data when available
```

---

## Troubleshooting Configuration

### "Client files not found"
- Verify the path is correct: `Files.get_file_path("art.mul")`
- Check file permissions (should be readable)
- Ensure the path uses correct separators (/ for Linux/macOS, \\ for Windows in strings)

### "Registry lookup failed"
- You're on Windows but the registry key doesn't exist
- Use manual path: `Files.initialize("C:\\Ultima Online")`

### "Version mismatch"
- Your client files might be from a very old/new UO version
- The library supports versions 7.0 and later

---

## Next Steps

Once configuration is complete, proceed to:
- **[Quick Start](Quick-Start)** - Get running with your first example
- **[Installation Guide](Installation-Guide)** - Complete installation details
- **[API Reference](API-Reference)** - Full module documentation