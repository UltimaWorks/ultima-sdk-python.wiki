# Files Module

The Files module is the foundation of Ultima SDK Python, managing file paths and UO client directory discovery.

## 📝 Overview

**Module:** `ultima_sdk.files`  
**Purpose:** File path management and client directory discovery  
**Must Initialize First:** Yes - All other modules depend on Files being initialized

## 🚀 Quick Start

```python
from ultima_sdk import Files

# Auto-detect on Windows
Files.initialize()

# Or explicitly set path
Files.initialize("/path/to/Ultima Online")

# Get file path
art_path = Files.get_file_path("art.mul")
print(f"Art file: {art_path}")
```

## 📚 Methods

### `Files.initialize(directory=None)`

Initialize the Files module with the UO client directory.

**Parameters:**
- `directory` (str, optional): Full path to Ultima Online client directory
  - If None, attempts auto-detection (Windows only)
  - Must contain UO client files (art.mul, client.exe, etc.)

**Returns:** None

**Raises:**
- `UltimaSdkException`: If directory is invalid or cannot be found

**Examples:**

```python
# Windows auto-detection
Files.initialize()

# Explicit path (Windows)
Files.initialize("C:\\Program Files (x86)\\Electronic Arts\\Ultima Online Classic")

# Linux/macOS
Files.initialize("/home/user/uo-client")

# Relative path
Files.initialize("./uo_files")
```

### `Files.set_directory(directory)`

Manually set the UO client directory after initialization.

**Parameters:**
- `directory` (str): Full path to UO client directory

**Returns:** None

**Example:**

```python
Files.initialize()  # Auto-detect
Files.set_directory("/custom/path/to/UO")  # Override
```

### `Files.get_file_path(filename)`

Get the full path to a specific UO data file.

**Parameters:**
- `filename` (str): Name of the file (e.g., "art.mul", "tiledata.mul")

**Returns:** str - Full absolute path to the file

**Raises:**
- `UltimaSdkException`: If file doesn't exist

**Examples:**

```python
# Get various file paths
art = Files.get_file_path("art.mul")
tiledata = Files.get_file_path("tiledata.mul")
hues = Files.get_file_path("hues.mul")
map0 = Files.get_file_path("map0.mul")

print(f"Art: {art}")
print(f"TileData: {tiledata}")
```

### `Files.get_directory()`

Get the current UO client directory.

**Returns:** str - Current UO directory path

**Example:**

```python
Files.initialize("/path/to/UO")
dir_path = Files.get_directory()
print(f"Using directory: {dir_path}")
```

## 🔍 Client Directory Detection

### Windows Auto-Detection

On Windows, Files.initialize() attempts to find the UO client via:

1. **Registry keys:**
   - `HKEY_LOCAL_MACHINE\SOFTWARE\Origin Worlds Online\Ultima Online\1.0`
   - `HKEY_LOCAL_MACHINE\SOFTWARE\EA GAMES\Ultima Online: Samurai Empire`
   - `HKEY_LOCAL_MACHINE\SOFTWARE\EA GAMES\Ultima Online`

2. **Common installation paths:**
   - `C:\Program Files (x86)\Electronic Arts\Ultima Online Classic`
   - `C:\Program Files\Electronic Arts\Ultima Online Classic`
   - `C:\Ultima Online`

### Linux/macOS

Manual configuration required:

```python
# Option 1: Direct initialization
Files.initialize("/home/user/.wine/drive_c/UO")

# Option 2: Environment variable
import os
os.environ['UO_DIR'] = '/home/user/.wine/drive_c/UO'
Files.initialize()  # Uses UO_DIR
```

## 📁 Required Files

The UO directory must contain these core files:

### MUL Files (Classic)
```
art.mul / artidx.mul        - Static art and land tiles
anim.mul / anim.idx         - Animations
anim2.mul / anim2.idx       - Additional animations
anim3.mul / anim3.idx       - Enhanced animations
anim4.mul / anim4.idx       - More animations
anim5.mul / anim5.idx       - Latest animations
gump.mul / gumpidx.mul      - UI graphics
map*.mul                    - Map files (0-5)
staidx*.mul / statics*.mul  - Static objects
tiledata.mul                - Tile properties
hues.mul                    - Color palettes
sound.mul / soundidx.mul    - Audio
light.mul / lightidx.mul    - Light sources
texture.mul / texidx.mul    - Textures
multi.mul / multi.idx       - Multi-tile objects
skills.mul / skills.idx     - Skill definitions
```

### UOP Files (Modern)
```
*.uop                       - Universal Object Package files
```

## ⚙️ Configuration

### Environment Variables

**UO_DIR** - Set the UO client directory

```bash
# Linux/macOS
export UO_DIR="/path/to/UO"

# Windows (Command Prompt)
set UO_DIR=C:\Path\To\UO

# Windows (PowerShell)
$env:UO_DIR = "C:\Path\To\UO"
```

```python
import os
from ultima_sdk import Files

# Will use UO_DIR if set
Files.initialize()
```

### Validation

Verify your setup:

```python
from ultima_sdk import Files
import os

def validate_uo_directory():
    """Validate UO directory setup"""
    try:
        Files.initialize()
        directory = Files.get_directory()
        print(f"✓ UO Directory: {directory}")
        
        # Check critical files
        required_files = [
            "art.mul",
            "tiledata.mul",
            "hues.mul",
            "map0.mul"
        ]
        
        for filename in required_files:
            try:
                path = Files.get_file_path(filename)
                if os.path.exists(path):
                    print(f"✓ Found: {filename}")
                else:
                    print(f"✗ Missing: {filename}")
            except Exception as e:
                print(f"✗ Error with {filename}: {e}")
                
    except Exception as e:
        print(f"✗ Failed to initialize: {e}")

validate_uo_directory()
```

## 🐞 Common Issues

### Issue: "Client directory not found"

**Problem:** Files.initialize() cannot locate the UO client.

**Solutions:**

```python
# 1. Explicitly set the path
Files.initialize("C:\\UO")

# 2. Set environment variable
import os
os.environ['UO_DIR'] = "C:\\UO"
Files.initialize()

# 3. Check if directory exists
import os
uo_path = "C:\\UO"
if os.path.isdir(uo_path):
    Files.initialize(uo_path)
else:
    print(f"Directory not found: {uo_path}")
```

### Issue: "File not found: art.mul"

**Problem:** Directory doesn't contain required files.

**Solution:** Ensure you're pointing to the correct UO installation:

```python
import os
from ultima_sdk import Files

def find_uo_directory():
    """Search common locations for UO"""
    possible_paths = [
        "C:\\Program Files (x86)\\Electronic Arts\\Ultima Online Classic",
        "C:\\Program Files\\Electronic Arts\\Ultima Online Classic",
        "C:\\UO",
        "C:\\Ultima Online",
    ]
    
    for path in possible_paths:
        if os.path.isdir(path):
            art_path = os.path.join(path, "art.mul")
            if os.path.exists(art_path):
                print(f"Found UO at: {path}")
                return path
    
    return None

uo_dir = find_uo_directory()
if uo_dir:
    Files.initialize(uo_dir)
```

### Issue: Permission Denied

**Problem:** No read access to UO files.

**Solution:**

```python
import os

# Check permissions
uo_path = "C:\\UO\\art.mul"
if os.access(uo_path, os.R_OK):
    print("File is readable")
else:
    print("No read permission")
    # Try running as administrator or changing permissions
```

## 💡 Best Practices

### 1. Initialize Once, Early

```python
# ✅ GOOD - Initialize once at startup
from ultima_sdk import Files

Files.initialize("/path/to/UO")
# ... rest of your application

# ❌ BAD - Don't re-initialize
for i in range(100):
    Files.initialize("/path/to/UO")  # Wasteful!
```

### 2. Handle Initialization Errors

```python
# ✅ GOOD - Graceful error handling
from ultima_sdk import Files, UltimaSdkException

try:
    Files.initialize()
except UltimaSdkException:
    # Prompt user for directory
    user_path = input("Enter UO directory: ")
    Files.initialize(user_path)
```

### 3. Verify Before Using

```python
# ✅ GOOD - Check file exists
import os
from ultima_sdk import Files

Files.initialize("/path/to/UO")
art_path = Files.get_file_path("art.mul")

if os.path.exists(art_path):
    # Safe to use
    with open(art_path, 'rb') as f:
        data = f.read()
```

### 4. Use Environment Variables for Deployment

```python
# ✅ GOOD - Flexible configuration
import os
from ultima_sdk import Files

# Read from env var with fallback
uo_dir = os.environ.get('UO_DIR', '/default/path/to/UO')
Files.initialize(uo_dir)
```

## 🔗 Related

* [[Installation Guide]] - Setting up the SDK
* [[Quick Start]] - Getting started
* [[API Reference]] - Complete API docs
* [[Troubleshooting]] - Common issues

## 📚 Example: Interactive Setup

```python
import os
from ultima_sdk import Files, UltimaSdkException

def interactive_setup():
    """Interactive UO directory setup"""
    
    # Try auto-detect first
    try:
        Files.initialize()
        print(f"✓ Auto-detected UO at: {Files.get_directory()}")
        return
    except UltimaSdkException:
        print("Could not auto-detect UO installation")
    
    # Prompt user
    while True:
        path = input("Enter path to Ultima Online directory: ").strip()
        
        if not path:
            print("Path cannot be empty")
            continue
        
        if not os.path.isdir(path):
            print(f"Directory does not exist: {path}")
            continue
        
        # Verify it's a valid UO directory
        art_file = os.path.join(path, "art.mul")
        if not os.path.exists(art_file):
            print(f"Not a valid UO directory (art.mul not found)")
            continue
        
        # Try to initialize
        try:
            Files.initialize(path)
            print(f"✓ Successfully initialized with: {path}")
            
            # Save to environment for next time
            os.environ['UO_DIR'] = path
            break
        except Exception as e:
            print(f"Error: {e}")

if __name__ == "__main__":
    interactive_setup()
```

---

**Next Steps:** Once Files is initialized, explore other modules:
* [[TileData Module]] - Tile properties
* [[Art Module]] - Load graphics
* [[Map Module]] - Access maps