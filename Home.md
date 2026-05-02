# Welcome to Ultima SDK Python Wiki

## 🎮 Your Gateway to Ultima Online Client Data

Ultima SDK Python is a comprehensive 1:1 conversion of the C# Ultima Online SDK into pure Python. This library provides complete access to all Ultima Online client data files (`.mul`, `.idx`, `.uop` formats), enabling developers to build tools, create custom content, and analyze game assets programmatically.

**Version:** v1.1.0 | **License:** Pickleware | **Status:** Active Development

---

## 📚 Quick Navigation

### Getting Started
* **[Installation Guide](Installation-Guide)** - Install and configure Ultima SDK Python
* **[Quick Start](Quick-Start)** - Get up and running in 5 minutes with working code examples
* **[Configuration](Configuration)** - Client directory setup and environment configuration

### Core Modules
* **[Files Module](Files-Module)** - File management and path resolution
* **[TileData Module](TileData-Module)** - Terrain and static item properties
* **[Art Module](Art-Module)** - Static art and land tile graphics
* **[Hues Module](Hues-Module)** - Color palettes and hue management
* **[Animations Module](Animations-Module)** - Character and creature animations
* **[Gumps Module](Gumps-Module)** - UI graphics and interface elements
* **[Map Module](Map-Module)** - Terrain data and static placement
* **[Sound Module](Sound-Module)** - Audio and music files
* **[Skills Module](Skills-Module)** - Skill definitions and metadata
* **[Light Module](Light-Module)** - Dynamic lighting data

### Advanced Topics
* **[Working with Images](Working-with-Images)** - Rendering and exporting graphics
* **[Map Rendering](Map-Rendering)** - Create custom maps and minimaps
* **[Animation Processing](Animation-Processing)** - Extract and manipulate animations
* **[Multi Objects](Multi-Objects)** - Houses, ships, and composite structures
* **[Binary File Formats](Binary-File-Formats)** - Understanding UO file structure

### Development
* **[API Reference](API-Reference)** - Complete module and class documentation
* **[Examples & Tutorials](Examples-&-Tutorials)** - 30+ practical code examples
* **[Migration from C# SDK](Migration-from-C-Sharp-SDK)** - Guide for C# developers
* **[Contributing Guide](Contributing-Guide)** - How to contribute to the project
* **[Testing](Testing)** - Writing and running tests

### Resources
* **[Troubleshooting](Troubleshooting)** - Common issues and solutions
* **[FAQ](FAQ)** - Frequently asked questions
* **[Performance Tips](Performance-Tips)** - Optimization best practices
* **[Changelog](Changelog)** - Version history and release notes

---

## 🚀 Quick Example

```python
from ultima_sdk import Files, TileData, Art, Hues, Animations

# Initialize with auto-detection (Windows) or manual path
Files.initialize()
# Or: Files.initialize("/path/to/Ultima Online")

# Load game data
TileData.initialize()
Hues.initialize()
Art.initialize()
Animations.initialize()

# Get land tile info
land_tile = TileData.get_land_tile(0)  # Grass
print(f"Tile: {land_tile.name}, Flags: {hex(land_tile.flags)}")

# Load and render art
art = Art.get_art(0x4001)
if art:
    img = art.to_image()  # PIL Image
    img.save("item.png")

# Load animation frame
anim = Animations.get_animation(body=1, action=0, direction=0)
```

---

## 🌟 Key Features

✅ **Complete Coverage** - Access to all Ultima Online client file formats  
✅ **Pure Python** - No C# dependencies, cross-platform  
✅ **Modern Format Support** - Both legacy `.mul/.idx` and `.uop` formats  
✅ **Type-Safe** - Full type hints and error handling  
✅ **Well-Documented** - 30+ examples for every module  
✅ **Performance-Optimized** - Lazy loading and efficient caching  
✅ **Auto-Detection** - Windows registry lookup for client installation  

---

## 📦 What You Can Do

**Asset Management**
- Extract graphics (art, gumps, textures, animations)
- Read and export tile properties
- Manage color palettes and hues
- Process map data and static placement

**Tool Development**
- Build UO client tools and utilities
- Create custom asset pipelines
- Render maps and minimaps
- Analyze game data

**Server Development**
- Access tile and skill definitions
- Load animation data
- Work with multi objects
- Support custom content

---

## 🔗 Quick Links

* [GitHub Repository](https://github.com/UltimaWorks/ultima-sdk-python)
* [PyPI Package](https://pypi.org/project/ultima-sdk-python/) (Coming soon)
* [Issue Tracker](https://github.com/UltimaWorks/ultima-sdk-python/issues)
* [Discussions](https://github.com/UltimaWorks/ultima-sdk-python/discussions)
* [Original C# SDK](https://github.com/jedi661/UOFiddler)
* [License](https://github.com/UltimaWorks/ultima-sdk-python/blob/main/LICENSE)

---

## ⚡ Getting Started

**Ready to begin?** Head to the [Installation Guide](Installation-Guide) to set up Ultima SDK Python on your system.

**Want quick results?** Check out the [Quick Start](Quick-Start) guide for a working 5-minute example.

**Looking for specific examples?** Browse [30+ code examples](Examples-&-Tutorials) covering every module.