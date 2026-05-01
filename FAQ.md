# FAQ

Frequently Asked Questions about Ultima SDK Python.

## General

### What is Ultima SDK Python?

A pure Python conversion of the C# Ultima Online SDK (originally from the UoFiddler project). It reads UO client data files (`art.mul`, `anim.mul`, `tiledata.mul`, etc.) to extract graphics, animations, tile data, and more.

### Do I need a UO client installation?

Yes. The SDK reads the `.mul` and `.idx` files from a live UO client installation. You do NOT need to run the client — just the data files.

### Is this for playing Ultima Online?

No. This is a **development toolkit** for building tools, servers, editors, and utilities around UO data. It is not a game client.

### Is this compatible with ServUO?

Yes! Many of our modules closely mirror ServUO's file handling patterns. The `Files`, `TileData`, `Art`, and `Map` modules are particularly useful for ServUO tooling.

## Installation & Setup

### What Python version do I need?

**Python 3.10 or higher** (3.10, 3.11, 3.12, 3.13). Versions 3.8 and 3.9 are no longer supported as of v1.1.0.

### Does it work on Linux and macOS?

Yes, but you'll need to manually specify your UO client directory since registry-based auto-discovery is Windows-only.

```python
from ultima_sdk import Files
Files.initialize("/path/to/your/uopolis")
```

### Can I use this with Kriline (KR) or T2A?

Yes. The SDK reads the raw `.mul` files regardless of which UO client version they came from. KR-specific features are read from `KR` subdirectories if present.

## Usage

### What's the minimum code to load some art?

```python
from ultima_sdk import Files, Art

Files.initialize()  # Auto-detects on Windows
Art.initialize()
art = Art.get_art(0x4051)
img = art.to_image()
img.save("picture.png")
```

### How do I render animations to GIF?

```python
from ultima_sdk import Animations

Animations.initialize()
# Export a character animation as GIF
Animations.export_gif(body=1, action=5, filename="character.gif")
```

### Can I modify .mul files with this SDK?

This SDK is primarily **read-only**. Write support is being worked on in future releases. For writing, consider the original C# SDK with Mono on Linux.

## Licensing

### What license is this under?

The Pickleware License. See [LICENSE](https://github.com/UltimaWorks/ultima-sdk-python/blob/main/LICENSE) for the full terms. In short: free for personal and commercial use, attribution appreciated.

### Can I use this in a commercial product?

Yes! The Pickleware License is very permissive. Commercial use is allowed.

## Contributing

### How do I contribute?

See [CONTRIBUTING.md](https://github.com/UltimaWorks/ultima-sdk-python/blob/main/CONTRIBUTING.md) on GitHub. Short version:

1. Fork the repo
2. Create a branch
3. Write your code with tests
4. Open a PR

### Are you looking for maintainers?

Yes! If you're interested in helping maintain and grow this project, open an issue or reach out. All skill levels welcome.

## Got Another Question?

If your question isn't answered here, check the [Troubleshooting](Troubleshooting) page or [open an issue](https://github.com/UltimaWorks/ultima-sdk-python/issues/new) on GitHub.