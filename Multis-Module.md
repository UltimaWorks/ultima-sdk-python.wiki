# Multis Module

Multi-object definitions for houses, ships, and composite structures.

## Overview

The Multis Module provides access to multi-object definitions (houses, ships, dungeon sections, etc.) from the Ultima Online client. Multis are composite structures made of multiple tiles.

## Initialization

```python
from ultima_sdk import Multis

Multis.initialize()
```

## Basic Usage

```python
from ultima_sdk import Multis

Multis.initialize()

# Get a multi definition by ID
multi = Multis.get_multi(0)
if multi:
    print(f"Multi ID: {multi.id}")
    tiles = multi.get_tiles()
    print(f"Contains {len(tiles)} tiles")
```

## Multi Properties

- **id** - Unique multi ID
- **tiles** - List of tile components
- **width** - Multi width
- **height** - Multi height

## Use Cases

- **Server Development** - House and ship placement
- **Tool Development** - Multi placement tools
- **Map Design** - Building custom structures
- **Analysis** - Understanding composite structures

## Related Modules

- **[Map Module](Map-Module)** - Map integration
- **[TileData Module](TileData-Module)** - Tile reference