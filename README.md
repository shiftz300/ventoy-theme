# Ventoy Lily

A monochrome Ventoy theme with pixel flowers and character art. Supports 13 resolutions from 800×600 to 3840×2400.

**[Download the theme (.zip)](https://github.com/shiftz300/ventoy-theme/raw/refs/heads/main/ventoy-lily.zip)**

## Installation

1. Extract the ZIP and open the first partition of your Ventoy USB drive.
2. Copy the extracted `ventoy` folder to the root of that partition. If you already have `/ventoy/ventoy.json`, back it up and merge the new `theme` section into your existing configuration. **Keep `ventoy_wimboot.img` and other plugin files.**
3. Boot from the USB drive.

The bundled configuration uses Simplified Chinese and searches `/ISO` up to two subfolders deep. To change these settings, edit `VTOY_MENU_LANGUAGE` and `VTOY_DEFAULT_SEARCH_ROOT` in `/ventoy/ventoy.json`.
