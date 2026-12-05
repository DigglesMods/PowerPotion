# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/).

## [Unreleased]
### Compatibility
- Needs DigglesModManager 1.2.1 or later. The config.json declares it (`modManagerVersion`), DigglesModManager 1.5 or later checks it.

## [v1.4.1] - 2026-11-28
### Fixes
- The Polish name "Napój mocy" was shown as "NapÃ³j mocy" in the game (wrong encoding of the messages file).

### Changes
- config.json is saved as UTF-8 with BOM like the other mods (no visible change).
- Added this changelog and a release workflow.

## [v1.4] - 2021-01-11
### Added
- Support for the Russian language.
- Support for the Czech language.
- Info message about the incompatibility with savegames (new feature of DigglesModManager 1.3.0).

### Compatibility
- Only compatible with DigglesModManager 1.2.1 or later.

## [v1.3] - 2020-05-12
### Added
- HD icons (compatibility with the HD mod).

### Fixes
- The beer icon was shown instead of the Power Potion icon.

### Compatibility
- **Attention!** Incompatible with savegames that used version 1.2 or lower of this mod.

## [v1.2] - 2019-03-12
### Added
- Support for the Polish game version. (thanks to Saguro)

### Fixes
- The tutorial can be played to the end again. (thanks to P1tt187)

## [v1.1] - 2018-08-18
### Fixes
- Brewing beer in the tutorial was broken.

## [v1.0] - 2018-07-26
### Added
- New item "Power Potion", producible in the brewery: mood +0.5, nutrition +0.05, alertness +0.5.
