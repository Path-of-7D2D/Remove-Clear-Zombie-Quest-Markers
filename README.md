# Remove Clear Zombie Quest Markers

Remove Clear Zombie Quest Markers is a small 7 Days To Die V3.0 XML modlet that hides the enemy-dot helper markers used by clear quests.

The mod keeps the quest flow intact, including POI selection, rally markers, quest completion, and trader turn-in markers. It only hides the sleeper reveal markers that point players toward remaining clear-quest enemies.

## Features

- Hides clear-quest sleeper entity markers.
- Hides clear-objective sleeper volume helper markers.
- Keeps normal quest location, rally, and return-to-trader markers.
- XML-only modlet. No DLL required.

## Requirements

- 7 Days To Die V3.0.

Easy Anti-Cheat can stay enabled because this is an XML-only mod.

## Installation

1. Download the latest `RemoveClearZombieQuestMarkers-*.zip` from the [GitHub Releases](https://github.com/Path-of-7D2D/Remove-Clear-Zombie-Quest-Markers/releases) page.
2. Extract the release zip.
3. Copy the `1A-RemoveClearZombieQuestMarkers` folder into your `Mods` folder:

```text
7 Days To Die/Mods/1A-RemoveClearZombieQuestMarkers/
```

The folder is installed correctly when this file exists:

```text
7 Days To Die/Mods/1A-RemoveClearZombieQuestMarkers/ModInfo.xml
```

## Multiplayer

Install the mod on the server and every connecting client so clear-quest marker behavior is consistent for all players.

## Compatibility

This mod patches `nav_objects.xml` and changes only the `clear_sleeper` and `sleeper_volume` nav-object display settings.

It may conflict with another mod that rewrites those same nav-object classes.

## Nexus Media

Nexus-ready artwork is included under `media/nexus/`:

- `remove-clear-zombie-quest-markers-header-1400x400.jpg`
- `remove-clear-zombie-quest-markers-thumbnail-1920x1080.jpg`
