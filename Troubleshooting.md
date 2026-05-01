# Troubleshooting

Common issues and their solutions.

## Installation Issues

### `ModuleNotFoundError: No module named 'pillow'`

Pillow is a required dependency. Make sure you installed the package in editable mode:

```bash
pip install -e .
```

Or install Pillow separately:

```bash
pip install pillow>=10.0.0
```

### `ModuleNotFoundError: No module named 'ultima_sdk'`

The package was not installed in the Python environment you're running the script from. Verify:

```bash
python -c "from ultima_sdk import Files; print('OK')"
```

If this fails, reinstall:

```bash
pip uninstall ultima-sdk-python
pip install -e .
```

## File Discovery Issues

### SDK cannot find UO client files automatically

On Windows, the SDK uses the registry to find your Ultima Online installation. If auto-detection fails, set the directory manually:

```python
from ultima_sdk import Files
Files.initialize("C:/Program Files/Ultima Online")
```

On Linux/macOS, you must always specify the path manually.

### `FileNotFoundError` when loading art/animations

Ensure your UO client directory contains the required `.mul` and `.idx` files:

- `art.mul` / `artidx.mul` - Art graphics
- `anim.mul` / `anim.idx` - Animations
- `tiledata.mul` - Tile definitions
- `hues.mul` - Color palettes

## Platform-Specific Issues

### Linux/macOS: Permission errors reading files

Ensure the UO client files are readable by your user:

```bash
chmod -R +r /path/to/ultima_online
```

### Windows: Registry key not found

The SDK looks for the UO client at `HKCU\Software\Origin Worlds Online\Ultima Online\1.0` or `HKCU\Software\Electronic Arts\Origin Worlds Online\Ultima Online\KR\1.0`. If your client was installed with a different client (like Razor Enhanced), it may not be registered. Use manual path configuration instead.

## API Usage Issues

### `Art.get_art()` returns `None`

This usually means the graphic ID is invalid or the art file isn't loaded. Check that:

1. You called `Art.initialize()` first
2. The graphic ID exists (0x4000 is the first valid art ID for static items)
3. The `art.mul` and `artidx.mul` files exist in your client directory

```python
from ultima_sdk import Art
Art.initialize()
art = Art.get_art(0x4001)
print(art)  # Should not be None
```

### Images are corrupted or wrong size

The SDK reads raw pixel buffers from UO client files. If images appear distorted, try:

1. Verify the source `art.mul` is not corrupted
2. Try a known-good graphic ID: `0x4051` (the classic UO sword icon)
3. Check that Pillow 10.0+ is installed

## Performance Issues

### Slow initialization

Modules use lazy loading by default. If you're initializing many modules at once:

```python
# Initialize only what you need
from ultima_sdk import Art
Art.initialize()  # Don't init everything if you only need Art
```

### High memory usage

The SDK does not cache file contents by default. If you're processing many files in a loop, the memory should stay stable. If you see memory growth, check for leaks in your application code.

## Getting Help

If you can't find a solution here:

- Search the [open issues](https://github.com/UltimaWorks/ultima-sdk-python/issues)
- Open a [new issue](https://github.com/UltimaWorks/ultima-sdk-python/issues/new) with:
  - Your Python version
  - Your UO client version/patch
  - The full error traceback
  - A minimal code example that reproduces the issue