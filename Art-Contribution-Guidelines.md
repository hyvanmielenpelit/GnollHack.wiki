# Disclaimer
## Legal

If you contribute art to GnollHack, you must allow your art to be distributed with GnollHack. It also needs to be subject to GnollHack Tile Set's [Creative Commons Attribution-NonCommercial 4.0 International Public License](https://github.com/hyvanmielenpelit/GnollHackTileSet?tab=License-1-ov-file#readme). This means that other non-commercial projects can use your art if they attribute GnollHack Tile Set as a source. Your name will be added to the [credits](https://github.com/hyvanmielenpelit/GnollHack/blob/master/dat/credits) but it will not be required to be attributed by those who use graphics from the GnollHack Tile Set. The credits file does not list which individual art pieces have been contributued by different artists.

## AI Usage Policy

**The art must not be created with the use of AI**, but the artist can use AI tools to help their work. This means that the artist should have made the main contribution to the art.

# Guidelines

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

#### Example: Fedora Main Tile

![Fedora Main Tile](https://github.com/hyvanmielenpelit/GnollHackTileSet/blob/main/Objects/armor/fedora/armor_fedora.png)

### Floor Tile

- Optional, needed if an item looks different in the inventory and on the floor and cannot be automatically resized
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
