# Installation Guide

## Prerequisites

Before installing Ultima SDK Python, ensure you have:

- **Python 3.10 or higher** - Check with `python --version`
- **pip** - Python package installer
- **Pillow 10.0+** - Required for image rendering
- **Ultima Online client** - A valid UO client installation

## Quick Install

### Option 1: Install from Source (Recommended)

Clone the repository and install in development mode:

```bash
git clone https://github.com/UltimaWorks/ultima-sdk-python.git
cd ultima-sdk-python
pip install -e .
```

This will automatically install all dependencies including Pillow. Any changes to the source code will be reflected immediately without reinstalling.

### Option 2: Install from PyPI (Coming Soon)

```bash
pip install ultima-sdk-python
```

## Version Compatibility

| SDK Version | Python | Status |
|---|---|---|
| 1.1.0+ | 3.10-3.13 | Supported |
| 1.0.x | 3.8-3.12 | Legacy |

## Requirements Details

### Python

- **Minimum:** Python 3.10
- **Recommended:** Python 3.12+
- **Supported versions:** 3.10, 3.11, 3.12, 3.13

Python 3.8 and 3.9 are no longer supported as of v1.1.0.

### Pillow

Pillow 10.0+ is required for all image rendering operations. It will be installed automatically via `pip install -e .`

```bash
pip install pillow>=10.0.0
```

### Ultima Online Client

You must have a copy of Ultima Online client files. The SDK reads `.mul`, `.idx`, and `.uop` files from your client installation.

- **Windows:** Auto-detected via registry
- **Linux/macOS:** Requires manual path configuration

## Post-Installation

Verify the installation:

```bash
python -c "from ultima_sdk import Files, Art; print('SDK installed successfully!')"
```

## Next Steps

- [Quick Start](Quick-Start) - Get up and running in 5 minutes
- [Configuration](Configuration) - Set up your client directory
- [SDK Modules](SDK-Modules) - Explore available modules