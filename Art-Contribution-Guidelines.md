## Items

### Overview
Items can have two tiles:
- Main Tile
- Floor Tile

### Main Tile

- Full size image, which is displayed in the inventory
- Can be automatically resized to a floor tile, if the floor tile is not provided
- 64x48 pixels
- 32-bit transparent PNG (24-bit PNG with alpha channel)
- Original file as PSD, if possible (other formats are fine as well)
- Should have clear borders

#### Example: Fedora Main Tile

![Fedora Main Tile](https://github.com/hyvanmielenpelit/GnollHackTileSet/blob/main/Objects/armor/fedora/armor_fedora.png)

### Floor Tile

- Optional, needed if item looks different in the inventory and on the floor and cannot be automatically resized
- 64x48 pixels
- 32-bit transparent PNG (24-bit PNG with alpha channel)
- Original file as PSD, if possible (other formats are fine as well)

#### Example: Fedora Floor Tile

![Fedora Floor Tile](https://github.com/hyvanmielenpelit/GnollHackTileSet/blob/main/Objects/armor/fedora/armor_fedora_floor.png)

### Notes

Make sure that the tiles do not have any pixels that are almost but not fully transparent. GnollHack does not support partial transparency.

### Reference

- [GnollHack Tile Set Objects](https://github.com/hyvanmielenpelit/GnollHackTileSet/tree/main/Objects)
- [GnollHack Tile Set Artifacts](https://github.com/hyvanmielenpelit/GnollHackTileSet/tree/main/Artifacts)
