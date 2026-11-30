# Large Camp Tent

## Summary

Adds a separate craftable and placeable large camp tent to Enshrouded using the game's
`Prop_Enemy_Camp_Tent_02_A` asset.

## Features

- Separate craftable item named **Large Camp Tent**
- Uses the large tent model and large-tarpaulin inventory thumbnail
- Placeable outside a Flame Altar/base, subject to in-game placement restrictions
- Recoverable with a pickaxe or weapon
- Breaking a placed tent returns one reusable tent item
- Vanilla awning remains available

## Installation

Copy the `camp-tent` folder into the Enshrouded `mods` directory, then add `"camp-tent"` to the existing
`"mods"` list in `mods/eml-r.json`.

Keep the following structure:

```text
mods/
  camp-tent/
    mod.json
    eml-r.mod.json
    src/
      mod.lua
```

All players in multiplayer need the same mod version.

## Version

v0.1.0

## Status

Ready for in-game testing. Placement and persistence outside a base still need verification.

Removing the mod can remove crafted tent items and placed tents from saves. Pick up tents and remove them from
inventories before disabling or uninstalling the mod.
