# Changelog

All notable changes to Ultima SDK Python are documented here.

## [1.1.0] - 2026-05-01

### Changed

- **BREAKING:** Dropped support for Python 3.8 and 3.9 (both EOL)
- New minimum Python version: **3.10**
- Added explicit support for Python **3.11, 3.12, and 3.13**

### Added

- Pillow 10.0+ now required and installed as a dependency
- `pip install -e .` now automatically installs all dependencies
- CI/CD updated with `setup-python@v5` and `codecov-action@v4`
- Black target versions aligned to 3.10–3.13

### Fixed

- `__version__` in package now matches `pyproject.toml` (1.1.0)

### Maintenance

- Updated `pyproject.toml` classifiers to remove 3.8/3.9
- Updated GitHub Actions workflows to current versions
- README completely rewritten with full module reference
- Installation Guide updated with Pillow requirement

## [1.0.0] - 2025-12-13

### Added

- Initial public release
- Full 1:1 conversion from C# Ultima SDK
- 30+ modules covering Art, Animations, Gumps, TileData, Hues, Map, Sound, Skills, and more
- UOP file format support
- PNG rendering via Pillow integration
- Windows registry-based client auto-discovery
- Comprehensive test suite (30+ test modules)
- 30+ example scripts
- Full documentation (Wiki, README)
- CI/CD pipeline with pytest and Codecov
- MIT License

### Modules

- `Files` - File path management and client discovery
- `TileData` - Land and static tile definitions
- `Hues` - Color palette and hue management
- `Art` - Static art graphics with PNG rendering
- `Animations` - Character and object animations
- `Gumps` - UI element graphics
- `Map` - Map data, statics, and terrain
- `Skills` - Skill definitions from skills.def
- `Multis` - Multi-tile objects (houses, ships)
- `Textures` - Texture data reader
- `Sound` - Audio and music file reader
- `StringList` - String table reader
- `Light` - Light source definitions
- `RadarCol` - Radar color data
- `AnimationEdit` - Animation editing utilities
- `EquipConv` - Equipment conversion utilities
- `UOP` - UOP archive format support
- `Verdata` - Version/patch data handling
- `VerdataIds` - Verdata ID definitions
- `BodyConverter` - Body ID conversions
- `AsciiFont` - ASCII font rendering
- `DefFiles` - .def file parsing
- `FileIndex` - MUL index file reader
- `TileMatrix` - Tile matrix utilities
- `BinaryExtensions` - Binary file helpers
- `Exceptions` - Custom exception classes
- `Rendering` - Image rendering helpers
- `SkillGroups` - Skill group definitions