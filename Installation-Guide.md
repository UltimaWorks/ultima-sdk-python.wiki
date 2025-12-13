# Installation Guide

## 📦 Prerequisites

Before installing Ultima SDK Python, ensure you have:

* **Python 3.7 or higher** - Check with `python --version`
* **pip** - Python package installer
* **Ultima Online client** - A valid UO client installation

## 🚀 Quick Install

### Option 1: Install from Source (Recommended)

Clone the repository and install in development mode:

```bash
git clone https://github.com/UltimaWorks/ultima-sdk-python.git
cd ultima-sdk-python
pip install -e .
```

This allows you to make changes to the code and see them immediately.

### Option 2: Direct Installation

Install directly using setup.py:

```bash
git clone https://github.com/UltimaWorks/ultima-sdk-python.git
cd ultima-sdk-python
python setup.py install
```

### Option 3: PyPI (Coming Soon)

Once available on PyPI:

```bash
pip install ultima-sdk-python
```

## ⚙️ Configuration

### Setting Up UO Client Directory

The SDK needs to know where your Ultima Online client is located.

#### Automatic Detection (Windows)

On Windows, the SDK will automatically detect your UO installation from the registry:

```python
from ultima_sdk import Files

# This will auto-detect on Windows
Files.initialize()
```

#### Manual Configuration

For Linux/macOS or custom installations:

```python
from ultima_sdk import Files

# Explicitly set the directory
Files.initialize("/path/to/Ultima Online")
```

Or set the `UO_DIR` environment variable:

```bash
export UO_DIR="/path/to/Ultima Online"
```

```python
import os
from ultima_sdk import Files

# Will use UO_DIR environment variable
Files.initialize()
```

### Verify Installation

Test that everything is working:

```python
from ultima_sdk import Files

# Initialize
Files.initialize("/path/to/Ultima Online")

# Try to get a file path
art_path = Files.get_file_path("art.mul")
print(f"Found art.mul at: {art_path}")
```

If this prints a valid path, you're all set!

## 📝 Required UO Files

The SDK works with standard UO client files:

### MUL Files (Classic Format)
* `art.mul` / `artidx.mul` - Static art and land tiles
* `anim.mul` / `anim.idx` - Character animations
* `gump.mul` / `gumpidx.mul` - UI graphics
* `map*.mul` - Map terrain data
* `statics*.mul` / `staidx*.mul` - Static objects
* `tiledata.mul` - Tile properties
* `hues.mul` - Color palettes
* `sound.mul` / `soundidx.mul` - Audio files
* `skills.mul` / `skills.idx` - Skill definitions

### UOP Files (Modern Format)
The SDK also supports modern UOP format files:
* `*.uop` files (enhanced client format)

## 🔧 Development Installation

For contributors and developers:

```bash
git clone https://github.com/UltimaWorks/ultima-sdk-python.git
cd ultima-sdk-python

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install in editable mode with dev dependencies
pip install -e .
pip install -r requirements.txt

# Run tests
python -m pytest tests/
```

## 🐞 Troubleshooting

### "Client directory not found"

**Problem**: SDK can't locate your UO client.

**Solution**:
1. Explicitly set the path: `Files.initialize("/full/path/to/UO")`
2. Check the directory contains `art.mul` or `client.exe`
3. Set the `UO_DIR` environment variable

### "File not found: art.mul"

**Problem**: Missing required client files.

**Solution**:
1. Ensure your UO client is complete and up-to-date
2. Check file permissions
3. Verify the directory path is correct

### Import Errors

**Problem**: `ModuleNotFoundError: No module named 'ultima_sdk'`

**Solution**:
1. Ensure you've installed the package: `pip install -e .`
2. Check you're using the correct Python environment
3. Verify installation: `pip list | grep ultima`

### Permission Errors

**Problem**: Can't read client files.

**Solution**:
1. Check file permissions: `ls -la /path/to/UO`
2. Run with appropriate permissions
3. Copy files to a location with read access

## 🔄 Updating

To update to the latest version:

```bash
cd ultima-sdk-python
git pull origin main
pip install -e . --upgrade
```

## ✅ Next Steps

Now that you have Ultima SDK Python installed:

1. **[[Quick Start]]** - Get coding in 5 minutes
2. **[[Configuration]]** - Advanced setup options
3. **[[Examples & Tutorials]]** - Learn by example
4. **[[API Reference]]** - Complete module documentation

## 📚 Additional Resources

* [GitHub Repository](https://github.com/UltimaWorks/ultima-sdk-python)
* [Report Issues](https://github.com/UltimaWorks/ultima-sdk-python/issues)
* [Discussions](https://github.com/UltimaWorks/ultima-sdk-python/discussions)
* [[Troubleshooting]] - Common issues and solutions

---

**Having trouble?** Check the [[Troubleshooting]] page or ask in [Discussions](https://github.com/UltimaWorks/ultima-sdk-python/discussions).