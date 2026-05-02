# Sound Module

Audio data and music files management for Ultima Online.

## Overview

The Sound Module provides access to sound effects and music from the Ultima Online client files. This includes environmental sounds, combat audio, spell effects, and background music.

## Initialization

```python
from ultima_sdk import Sound

Sound.initialize()
```

## Basic Usage

### Loading Sound by ID

```python
from ultima_sdk import Sound

Sound.initialize()

# Load a sound by ID
sound = Sound.get_sound(10)  # Get sound effect
if sound:
    print(f"Sound ID: {sound.id}")
    # Access sound data
    data = sound.get_data()
```

### Listing Available Sounds

```python
from ultima_sdk import Sound

Sound.initialize()

# Iterate through available sounds
for sound_id in range(0, 100):
    sound = Sound.get_sound(sound_id)
    if sound:
        print(f"ID {sound_id}: {sound}")
```

## Sound Properties

Each sound object contains:

- **id** - Unique sound identifier
- **data** - Raw audio data
- **format** - Audio format (WAVE, etc.)

## Supported Formats

- **WAV** - RIFF WAVE format (most common)
- **Legacy .mul/.idx** - Original Ultima Online format
- **UOP** - Modern Universal Object Protocol format

## Exporting Sounds

```python
from ultima_sdk import Sound

Sound.initialize()

# Load and export sound
sound = Sound.get_sound(10)
if sound:
    with open(f"sound_{sound.id}.wav", "wb") as f:
        f.write(sound.get_data())
```

## Common Use Cases

- **Sound Library Tools** - Extract all UO sounds
- **Audio Analysis** - Analyze game audio
- **Content Creation** - Use UO sounds in mods/tools
- **Catalog Building** - Create sound effect databases

## Performance Tips

- Cache frequently accessed sounds
- Load sounds lazily as needed
- Consider batch processing for large exports

## Related Modules

- **[Animations Module](Animations-Module)** - Often used alongside sound for synchronized effects
- **[Files Module](Files-Module)** - For file path management
- **[API Reference](API-Reference)** - Complete Sound class documentation