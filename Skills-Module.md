# Skills Module

Skill definitions and metadata for Ultima Online.

## Overview

The Skills Module provides access to skill definitions, gain rates, and properties from the Ultima Online client data. This includes all character skills and their associated metadata.

## Initialization

```python
from ultima_sdk import Skills

Skills.initialize()
```

## Basic Usage

### Getting Skill Information

```python
from ultima_sdk import Skills

Skills.initialize()

# Get a specific skill by ID
skill = Skills.get_skill(0)  # Alchemy skill
if skill:
    print(f"Name: {skill.name}")
    print(f"Gain Rate: {skill.gain_rate}")
    print(f"Category: {skill.category if hasattr(skill, 'category') else 'N/A'}")

# List all skills
for skill_id in range(0, 150):
    skill = Skills.get_skill(skill_id)
    if skill:
        print(f"ID {skill_id}: {skill.name}")
```

### Iterating Through Skills

```python
from ultima_sdk import Skills

Skills.initialize()

alchemy_skills = []
for skill_id in range(0, 150):
    skill = Skills.get_skill(skill_id)
    if skill and 'Alchemy' in skill.name:
        alchemy_skills.append(skill)

print(f"Found {len(alchemy_skills)} alchemy-related skills")
```

## Skill Properties

Each skill object contains:

- **id** - Unique skill identifier (0-149)
- **name** - Skill name (e.g., "Alchemy", "Magery")
- **gain_rate** - Difficulty/gain rate value
- **category** - Skill category (if available)

## Common Skill IDs

| ID | Skill | Category |
|----|-------|----------|
| 0 | Alchemy | Craft |
| 1 | Anatomy | Knowledge |
| 2 | Animal Lore | Knowledge |
| 3 | Item ID | Knowledge |
| 4 | Arms Lore | Knowledge |
| 5 | Parry | Combat |
| 6 | Begging | Social |
| 7 | Blacksmith | Craft |
| 8 | Bowcraft | Craft |
| 9 | Peacemaking | Social |
| 10 | Camping | Survival |

## Use Cases

- **Server Development** - Skill gain calculations and progression
- **Tool Creation** - Skill database tools and GUIs
- **Content Analysis** - Analyzing skill distributions and metadata
- **Character Tools** - Building character skill planners
- **Documentation** - Creating skill reference guides

## Performance Tips

- Cache skill data after initialization
- Use bulk loading for all skills if needed
- Reference by ID for fastest lookups

## Related Modules

- **[Files Module](Files-Module)** - For file path management
- **[TileData Module](TileData-Module)** - Similar property-based module
- **[API Reference](API-Reference)** - Complete Skills class documentation