# Welcome to Ultima SDK Python Wiki

## 🎮 Your Gateway to Ultima Online Client Data

Ultima SDK Python is a comprehensive 1:1 conversion of the C# Ultima Online SDK into pure Python. This library provides complete access to all Ultima Online client data files, enabling developers to build tools, create custom content, and analyze game assets programmatically.

## 📚 Documentation Navigation

### Getting Started
* [[Installation Guide]] - Install and configure Ultima SDK Python
* [[Quick Start]] - Get up and running in 5 minutes
* [[Configuration]] - Client directory setup and environment configuration

### Core Modules
* [[Files Module]] - File management and path resolution
* [[TileData Module]] - Access tile properties and item information
* [[Hues Module]] - Color palettes and hue management
* [[Art Module]] - Static art and land tiles
* [[Animations Module]] - Character animations and body types
* [[Gumps Module]] - UI graphics and interface elements
* [[Map Module]] - Map data and terrain information
* [[Sound Module]] - Audio and music files
* [[Client Module]] - Interact with running UO client

### Advanced Topics
* [[Working with Images]] - Rendering and exporting graphics
* [[Map Rendering]] - Create custom maps and minimaps
* [[Animation Processing]] - Extract and manipulate animations
* [[Multi Objects]] - Houses, ships, and composite structures
* [[Binary File Formats]] - Understanding UO file structures

### Development
* [[API Reference]] - Complete API documentation
* [[Examples & Tutorials]] - Practical code examples
* [[Migration from C# SDK]] - Guide for C# SDK users
* [[Contributing Guide]] - How to contribute to the project
* [[Testing]] - Running and writing tests

### Resources
* [[Troubleshooting]] - Common issues and solutions
* [[FAQ]] - Frequently asked questions
* [[Performance Tips]] - Optimization best practices
* [[Changelog]] - Version history and updates

## 🚀 Quick Example

```python
from ultima_sdk import Files, Art, TileData, Hues

# Initialize with your UO client directory
Files.initialize("/path/to/Ultima Online")

# Load modules
TileData.initialize()
Hues.initialize()
Art.initialize()

# Get tile information
land_tile = TileData.get_land_tile(0)
print(f"Land: {land_tile['name']}, Flags: {hex(land_tile['flags'])}")

# Load art with hue
art_data = Art.get_art(0x4001)
hue = Hues.get_hue(0)
```

## 🌟 Features

* **Complete Coverage** - Access to all UO client file formats
* **Pure Python** - No external dependencies beyond standard library
* **Cross-Platform** - Works on Windows, Linux, and macOS
* **Well-Documented** - Extensive documentation and examples
* **Type-Safe** - Proper error handling and validation
* **Performance** - Optimized for speed with lazy loading

## 📦 What's Inside

### Asset Access
* **Graphics**: Static art, land tiles, gumps, textures, light sources
* **Animations**: Character animations with all body types and actions
* **Maps**: Terrain data for all facets (Felucca, Trammel, etc.)
* **Sound**: Music and sound effects
* **Data**: Tile properties, hues, skills, strings

### File Formats Supported
* MUL files (art.mul, map.mul, statics.mul, etc.)
* UOP files (Modern UO format)
* IDX index files
* Binary data structures

## 🔧 Use Cases

* **Server Development** - Extract assets for custom shards
* **Tool Creation** - Build editors, viewers, and converters
* **Data Analysis** - Analyze game content and statistics
* **Asset Export** - Extract graphics and sounds
* **Map Rendering** - Generate custom maps and minimaps
* **Bot Development** - Client automation and scripting

## 💡 Project Goals

1. **API Compatibility** - Maintain compatibility with C# SDK patterns
2. **Python Idioms** - Follow Pythonic conventions and best practices
3. **Documentation** - Comprehensive guides and examples
4. **Testing** - Full test coverage for reliability
5. **Community** - Active maintenance and community support

## 🤝 Getting Help

* **Issues**: Report bugs on [GitHub Issues](https://github.com/UltimaWorks/ultima-sdk-python/issues)
* **Discussions**: Ask questions in [GitHub Discussions](https://github.com/UltimaWorks/ultima-sdk-python/discussions)
* **Wiki**: Browse this wiki for detailed documentation
* **Examples**: Check the `examples/` directory in the repository

## 📖 About This Wiki

This wiki is the official documentation for Ultima SDK Python. It's organized to help you:

* **Learn** - Step-by-step tutorials and guides
* **Reference** - Complete API documentation
* **Understand** - Architecture and design decisions
* **Contribute** - Guidelines for contributing

## 🔗 Quick Links

* [Repository](https://github.com/UltimaWorks/ultima-sdk-python)
* [PyPI Package](https://pypi.org/project/ultima-sdk-python/) (Coming soon)
* [Original C# SDK](https://github.com/jedi661/UoFiddlerPixel)
* [License](https://github.com/UltimaWorks/ultima-sdk-python/blob/main/LICENSE)

---

**Ready to get started?** Head over to the [[Installation Guide]] to install Ultima SDK Python and begin exploring Ultima Online's rich asset library!